# LedgerPay: application design

LedgerPay is a small digital wallet and peer-to-peer payments app, similar in spirit to Paytm or PhonePe wallets. Users sign up, top up their wallet from a (simulated) bank, send money to other users, and see their transaction history.

The app is deliberately small (a few endpoints per service), but it is built the way a real payments system is. That gives the platform real problems to handle: correctness of money movement, idempotent retries, risk checks, flaky external dependencies, async events, and service-to-service authorization.

> **Status:** design. Phase 1 sets up the Auth0 tenants (as code) and builds `wallet-service`; the rest arrive in later phases. Environment model and identity decisions: [ADR-0004](../adr/0004-single-always-on-production-environment.md).

## What a user can do

| Journey | Services involved |
|---|---|
| Sign up and log in | browser → web-app (BFF) → **Auth0** Universal Login (Authorization Code) |
| See balance | browser → web-app → gateway → wallet-service |
| Top up the wallet from a bank | browser → web-app → gateway → transfer-service → bank-gateway-mock → wallet-service |
| Send money to another user | browser → web-app → gateway → transfer-service → fraud-service → wallet-service → SQS → notification-service |
| See transaction history | browser → web-app → gateway → wallet-service |
| Withdraw to a bank | browser → web-app → gateway → transfer-service → wallet-service → bank-gateway-mock |

Transfers between users never call `bank-gateway-mock`; only top-ups and withdrawals do.

## Services

| Service | Language | Owns | Responsibility |
|---|---|---|---|
| `web-app` | Next.js | Session cookie | UI and **backend-for-frontend**: login, dashboard, send money, history; calls the API on the user's behalf |
| `wallet-service` | Java (Spring Boot) | Postgres DB `wallet` | Accounts, balances, **double-entry ledger**; the only writer of money |
| `transfer-service` | Go | Redis (idempotency keys) | Orchestrates transfers, top-ups and withdrawals |
| `fraud-service` | Python (FastAPI) | Redis (velocity counters) | Rule-based risk score: allow, review or block |
| `bank-gateway-mock` | Node.js | — | Fake external bank/UPI with tunable latency and failure rate |
| `notification-service` | Python | — | Consumes transfer events from SQS and "sends" notifications (structured logs) |
| **Auth0** (external SaaS) | — | User identities | Sign-up, login, MFA, issues JWT access tokens, publishes JWKS. See [ADR-0003](../adr/0003-auth0-for-customer-identity.md) |

Each service owns its data. No service reads another service's database or Redis keys. Postgres (one RDS instance) holds only the `wallet` database today; any future service that needs SQL gets its own logical database and roles on the same instance.

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|session cookie| GW[Istio Ingress Gateway<br/>JWT iss + aud checked,<br/>rate limits]
    GW -->|/, /auth/*| WEB[web-app<br/>Next.js BFF]
    WEB -.->|login, token refresh| A0[Auth0<br/>customer identity]
    WEB -->|/api/* + user's access token| GW
    GW -->|/api/wallets| WAL[wallet-service]
    GW -->|/api/transfers, /api/topups,<br/>/api/withdrawals| TR[transfer-service]
    ISTIOD[istiod] -.->|fetch JWKS| A0
    TR -->|score| FR[fraud-service]
    TR -->|post ledger entry| WAL
    TR -->|charge / payout<br/>top-ups and withdrawals only| BANK[bank-gateway-mock]
    TR -->|transfer.completed| SQS[(SQS + DLQ)]
    SQS --> NOTIF[notification-service]
    WAL --- PG2[(RDS: wallet<br/>IAM auth)]
    TR --- R1[(Redis)]
    FR --- R2[(Redis)]
```

The browser only ever holds an encrypted session cookie. The web-app's Next.js server keeps the tokens and calls the API back through the ingress gateway, so every API request crosses the same edge checks.

### Who may call whom

This table is the source of truth for Istio AuthorizationPolicies and NetworkPolicies. Anything not listed is denied.

| Caller | May call |
|---|---|
| Ingress gateway | `web-app`, `wallet-service` (public port, `/api/*`), `transfer-service` (public port, `/api/*`) |
| `web-app` | Ingress gateway (`/api/*` routes, with the user's access token); Auth0 (login, token refresh) |
| `transfer-service` | `fraud-service`, `wallet-service` (internal port, `/internal/*`), `bank-gateway-mock`, SQS |
| `notification-service` | SQS (consume) |
| `wallet-service`, `fraud-service`, `bank-gateway-mock` | nothing (leaf services; only their own data stores) |
| Prometheus (`monitoring` namespace) | every service's metrics port |
| `istiod`, and services that verify JWTs in-process (`wallet-service`, `transfer-service`) | Auth0 JWKS endpoint (egress allow-list) |

`/internal/*` routes are served on a **separate port** that is never exposed at the gateway or published in Docker Compose. Only `transfer-service`'s identity (mTLS SPIFFE ID) may call them.

## Main flow: send money

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant WA as web-app (BFF)
    participant G as Istio Gateway
    participant T as transfer-service
    participant R as Redis
    participant F as fraud-service
    participant W as wallet-service
    participant Q as SQS
    participant N as notification-service

    B->>WA: Send money (session cookie)
    WA->>G: POST /api/transfers (Bearer access token, Idempotency-Key)
    G->>G: rate limit, verify JWT iss + aud
    G->>T: original Authorization header forwarded
    T->>T: re-verify JWT, user = verified sub
    T->>R: SET idem:{key} "in-progress" NX EX 86400
    alt key already exists
        T-->>WA: replay stored response (no second debit)
    end
    T->>W: POST /internal/v1/accounts/lookup {email} (recipient)
    T->>F: POST /internal/v1/score {user, amount, counterparty}
    F-->>T: {decision: allow | review | block, reasons}
    alt block
        T-->>WA: 422 rejected (reasons)
    end
    T->>W: POST /internal/v1/ledger/transfers {transfer_id = key, from, to, amount}
    W->>W: one DB transaction: lock both accounts, check balance, write 2 postings
    W-->>T: 201 {entry_id, balances}
    T->>Q: transfer.completed {event_id, transfer_id, traceparent}
    T->>R: store final response under idem:{key}
    T-->>WA: 201 Created
    WA-->>B: updated page
    Q-->>N: deliver event
    N->>N: log notification (dedupe by event_id)
```

Top-up and withdrawal follow the same pattern. For a top-up, `bank-gateway-mock` charges the user's bank and the wallet is then credited. For a withdrawal, the wallet is debited first and then paid out; if the payout fails, it is reversed with a compensating ledger entry.

## Key design decisions

### Money is integers, in a double-entry ledger

- Amounts are stored as **integer minor units** (paise; ₹1 = 100) in `BIGINT`. Never floats.
- Single currency (INR) to keep scope small.
- Every money movement is a **journal entry** with two or more **postings** that sum to zero: debit one account, credit another. Top-ups and withdrawals post against a `bank_settlement` system account. The books always balance, and the history is append-only: corrections are new entries, never updates.
- A balance can't go negative. `wallet-service` locks the affected account rows (`SELECT … FOR UPDATE`, in a consistent order to avoid deadlocks) and checks the balance inside the same transaction.

```
accounts        (id, user_sub UNIQUE, email, type[user|bank_settlement], currency, balance_minor, created_at)  -- user_sub = Auth0 'sub'
journal_entries (id, transfer_id UNIQUE, kind[transfer|topup|withdrawal|reversal], created_at)
postings        (id, entry_id → journal_entries, account_id → accounts, amount_minor)  -- signed; per entry SUM = 0
```

`balance_minor` is a cached running total updated in the same transaction as the postings, so reads are fast. It can always be rebuilt from `postings`.

### Database access and migrations

- **No application DB password.** In the cluster, `wallet-service` connects with **RDS IAM authentication**: its EKS Pod Identity role mints a 15-minute token, refreshed automatically by the AWS Advanced JDBC Wrapper.
- **Two roles:** a migrator role (DDL) used only by the Flyway migration Job, and an app role (DML only) used by the service. The app can't change the schema.
- **Expand/contract migrations:** every migration is backward compatible with the previous release (add, backfill, switch, then remove in a later release), because during a canary old and new code share one schema, and rolling back code never undoes a migration.
- **Locally** (Docker Compose), Postgres uses a normal password from a local, git-ignored env file.

### Idempotency end to end

- `POST /api/transfers`, `/api/topups` and `/api/withdrawals` **require** an `Idempotency-Key` header (UUID). The web-app generates one per submit, so a double-click or network retry never moves money twice.
- `transfer-service` records the key in Redis with `SET NX` (24h TTL) and replays the stored response for repeats.
- The same key is passed to `wallet-service` as `transfer_id`, which has a **unique constraint**. Even if Redis were flushed, the ledger refuses a duplicate. The real guarantee lives in the database.

### Authentication: Auth0 with a backend-for-frontend

Customer identity is delegated to **Auth0**. We don't store passwords or build login flows ([ADR-0003](../adr/0003-auth0-for-customer-identity.md), amended by [ADR-0004](../adr/0004-single-always-on-production-environment.md) D3/D4).

- **Login (BFF):** `web-app` is an Auth0 **Regular Web App** (confidential client) using the Auth0 Next.js SDK v4, which mounts its routes under `/auth/*`. Login goes through Universal Login (Authorization Code). Tokens stay on the Next.js server; the browser gets only an **encrypted httpOnly session cookie**, so an XSS bug can't steal a token. Refresh tokens rotate. Sign-up, password reset, email verification and MFA are Auth0 features we configure rather than build.
- **API calls:** the Next.js server calls `/api/*` through the Istio ingress gateway with the user's **access token** (RS256 JWT for the LedgerPay API audience).
- **Validation at the edge:** an Istio `RequestAuthentication` pins the tenant's issuer **and** audience, with `forwardOriginalToken: true` so the original `Authorization` header reaches the service. An `AuthorizationPolicy` rejects `/api/*` requests without a valid token before they reach any pod. `istiod` fetches the JWKS, not the gateway.
- **Validation in the service too:** services re-verify the token (Spring Security resource server in Java, JWT middleware in Go). That's defense in depth, and it's what keeps auth working in local Docker Compose, where there is no Istio.
- **User identity comes only from the verified `sub`** (e.g. `auth0|65f…`). There is no user-id header; anything a client could set is never trusted. `wallet-service` creates the wallet on first use and stores `sub` and `email`.
- **Email claim:** an Auth0 Action adds the email to the access token **only when `email_verified` is true**, so users can send money to an email address that the owner has proven.
- **Service-to-service calls don't use Auth0.** Internal calls are authorized by Istio mTLS identities (SPIFFE IDs) and AuthorizationPolicies. That costs no Auth0 machine-to-machine tokens and works offline.
- **Tenants as code:** two tenants, each with **one audience**: `ledgerpay-prod` for production and `ledgerpay-dev` for laptops and CI tests only (the password-grant test client exists only there). A test token is therefore never valid in production. Both are managed with the Auth0 Terraform provider under `infra/`; the web-app's client secret reaches the cluster through External Secrets.

### Edge rate limits

Money-moving routes (`POST /api/transfers`, `/api/topups`, `/api/withdrawals`) have **Istio local rate limits** at the ingress gateway, so a script or a stuck client can't flood the payment path. AWS Shield Standard covers the NLB; there is no WAF (it can't attach to an NLB), a documented gap.

### Fraud rules (no ML)

`fraud-service` scores each transfer from simple, explainable rules. Velocity counters live in Redis.

| Rule | Effect |
|---|---|
| Single transfer > ₹50,000 | block |
| More than 5 transfers in 10 minutes (sliding window) | block |
| First transfer to this recipient and amount > ₹10,000 | review (allowed, flagged in logs and metrics) |
| Daily outgoing total > ₹1,00,000 | block |

Thresholds come from environment variables. The point is a realistic synchronous dependency on the payment path, with its own latency and SLO.

### bank-gateway-mock: the failure lever for demos

| Env var | Effect |
|---|---|
| `FAILURE_RATE` | Fraction (0–1) of requests that return `503` |
| `LATENCY_MS` | Added latency per request |

These two variables drive retries and timeouts, Istio circuit breaking (outlier detection) and SLO burn-rate alerts. Because transfers never call `bank-gateway-mock`, the demos use **top-ups**, in two separate injections:

1. **Bad canary:** a faulty `bank-gateway-mock` revision is shipped through a normal PR as a canary. Analysis on the canary service fails and Argo Rollouts aborts it. (A runtime flag would hit stable and canary alike, so it can't demonstrate this.)
2. **Global fault:** Istio fault injection (declared in Git) aborts a share of calls to `bank-gateway-mock` for all revisions while k6 drives top-ups, and the top-up availability SLO fires a burn-rate alert. No app config changes, so no new canary starts.

### Async events

`transfer-service` publishes events to SQS after the ledger commit:

```json
{
  "event_id": "uuid",
  "type": "transfer.completed",
  "occurred_at": "2026-10-13T10:15:00Z",
  "transfer_id": "idempotency key",
  "from_user": "uuid",
  "to_user": "uuid",
  "amount_minor": 150000,
  "currency": "INR"
}
```

- The W3C `traceparent` travels as an SQS message attribute, so the trace continues across the async hop into `notification-service`.
- Delivery is at least once. `notification-service` deduplicates by `event_id`. After 3 failed receives, a message goes to the **DLQ**, which has an alert.
- `notification-service` scales with KEDA on queue depth, with a **minimum of 1 replica**, so the first event never waits for a cold start.

#### Accepted risk: lost events

If `transfer-service` crashes between the ledger commit and the SQS publish, the `transfer.completed` event is lost. The ledger stays correct, so no money is lost; only a notification is. The production fix is a **transactional outbox**, documented as a future improvement rather than hidden.

### Failure handling

| Failure | Behaviour |
|---|---|
| `fraud-service` down or slow (>500 ms) | **Fail closed**: transfer rejected with 503. This is a payment system, so it doesn't skip risk checks. |
| `wallet-service` fails after fraud allowed | Nothing was debited; 503. The client retries with the same key, which is safe. |
| `bank-gateway-mock` slow or failing | 2 s timeout, 2 retries with backoff (Istio), circuit breaker opens on repeated 5xx |
| Payout fails after wallet debit | Compensating `reversal` ledger entry restores the balance |
| SQS publish fails | Retried with backoff; see the accepted risk above |

## API summary

Public routes go through the gateway under `/api` and need an Auth0 access token. Internal routes are mesh-only, on a separate internal port.

| Service | Method and path | Purpose |
|---|---|---|
| Auth0 | Universal Login, `/oauth/token`, `/.well-known/jwks.json` | Sign-up, login, tokens, signing keys (hosted by Auth0) |
| web-app | `/auth/login` · `/auth/callback` · `/auth/logout` | Auth0 Next.js SDK v4 routes (BFF session) |
| wallet | `GET /api/wallets/me` | Balance (creates the wallet on first call) |
| wallet | `GET /api/wallets/me/transactions?cursor=` | Paginated history |
| wallet | `POST /internal/v1/accounts/lookup` `{email}` | Resolve a recipient by email; email in the body, never in URLs, logs or traces (transfer-service only) |
| wallet | `POST /internal/v1/ledger/transfers` | Atomic debit and credit (transfer-service only) |
| wallet | `POST /internal/v1/ledger/topups` · `/withdrawals` · `/reversals` | Bank-side postings (transfer-service only) |
| transfer | `POST /api/transfers` | Send money; `Idempotency-Key` required |
| transfer | `POST /api/topups` · `POST /api/withdrawals` | Bank in and out; `Idempotency-Key` required |
| fraud | `POST /internal/v1/score` | Risk decision |
| bank-gateway-mock | `POST /v1/charges` · `POST /v1/payouts` | Simulated bank |

Exact request and response schemas are published per service as OpenAPI files in `services/<svc>/openapi.yaml` as each service is built.

## What every service must provide

These are the platform contract. CI and the Helm library chart assume them.

- `GET /healthz` (liveness: the process is up), `GET /readyz` (readiness: dependencies are reachable), `GET /metrics` (Prometheus format, including RED metrics: rate, errors, duration)
- OpenTelemetry tracing with W3C `traceparent` propagation, inbound and outbound
- Structured JSON logs to stdout with `timestamp`, `level`, `service`, `trace_id`, `span_id`, `message`
- Configuration only through environment variables; secrets injected by External Secrets
- Graceful shutdown on SIGTERM: stop accepting requests, finish in-flight ones, then exit
- Unit tests, a multi-stage distroless Dockerfile (`linux/arm64`, non-root), Helm values in `gitops/apps/<svc>/values.yaml`

## SLOs (initial targets)

| SLO | Target | Measured at |
|---|---|---|
| Transfer availability (non-5xx on `POST /api/transfers`) | 99.5% over 30 days | transfer-service HTTP metrics (route label) |
| Transfer latency | 95% of requests < 800 ms (needs an 800 ms histogram bucket) | transfer-service HTTP metrics |
| Top-up availability (non-5xx on `POST /api/topups`; exercises bank-gateway-mock) | 99.5% over 30 days | transfer-service HTTP metrics |
| Notification delivery | 99% of events processed < 60 s after `occurred_at` | notification-service metrics |

Defined as code with Sloth; multi-window burn-rate alerts go to Slack with runbook links. Istio's gateway metrics have no path label, so route-level SLIs come from the services' own metrics.

## Environments

- **One cloud environment: production.** All services run in the `ledgerpay` namespace on one always-on EKS cluster; Helm values live in `gitops/apps/<svc>/values.yaml`. There is no staging; every release is an Argo Rollouts canary with automated analysis.
- **Development is local:** Docker Compose (and kind for platform work) against the `ledgerpay-dev` Auth0 tenant. CI runs the built image with its dependencies in Compose for integration tests, OWASP ZAP and a k6 smoke test before the deploy PR is opened.

## Build order

| Phase | Application work |
|---|---|
| 1 | Auth0 tenants as code + `wallet-service` with the full service contract; Docker Compose with Postgres |
| 4 | `transfer-service`, `fraud-service`, `bank-gateway-mock` (the payment path the canary and mesh demos need) |
| 7 | `notification-service` + SQS events, `web-app` |
