# Phase 4: Payment path, mesh and progressive delivery

> **ID key:** **P** = Phase, **M** = Milestone. `P4-M3` = Phase 4, Milestone 3 · `P4-11` = Phase 4, task 11.

> **Status: draft.** Written ahead of time and revised for [ADR-0004](../adr/0004-single-always-on-production-environment.md) (one always-on `prod` environment). Review and adjust it at the end of Phase 3, before starting.

**Goal:** the full payment path runs in production behind HTTPS on our own domain. Users authenticate with Auth0 at the edge and again in each service, services talk over mTLS with an explicit allow-list, money-moving routes are rate-limited, and every release is a **canary in production** that **aborts automatically** when the canary revision misbehaves. Pre-production testing happens in CI before the deploy PR is opened.

**Exit criteria:**

- [ ] Over HTTPS with a valid certificate on the real domain: Auth0 token → top-up → send money → history, in production
- [ ] `/internal/*` is unreachable from outside (404) and from any service except `transfer-service` (403); it is served on a separate port
- [ ] A token without the right issuer and audience (e.g. from the `ledgerpay-dev` tenant) is rejected at the gateway **and** by the service
- [ ] The same `Idempotency-Key` sent twice moves money once, end to end
- [ ] A bad `bank-gateway-mock` revision shipped as a canary through a normal deploy PR fails canary-only analysis, and the rollout **aborts with no human action**; Slack prompts a bot revert PR
- [ ] A burst on a money-moving route gets `429` at the gateway without reaching a pod
- [ ] No deploy PR is opened unless the CI pre-prod gate (integration tests, ZAP baseline, k6 smoke) passes; the scheduled passive ZAP scan of production reports no High alerts
- [ ] Injected pods and hook Jobs run under PSS `restricted` (Istio CNI, native sidecars)
- [ ] The golden pipeline builds Go, Python and Node.js services, not just Java

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P4-M1 Payment services](#p4-m1-payment-services) | transfer, fraud and bank-mock services built through the golden pipeline and deployed | P4-01 – P4-06 |
| [P4-M2 Edge and mesh](#p4-m2-edge-and-mesh) | HTTPS ingress, Istio mTLS, JWT at gateway and workload, allow-list AuthZ, rate limits | P4-07 – P4-11, P4-18 |
| [P4-M3 Progressive delivery](#p4-m3-progressive-delivery) | Canary in production with canary-only analysis, synthetic traffic, auto-abort | P4-12 – P4-15, P4-19 |
| [P4-M4 Pre-prod gate and wrap-up](#p4-m4-pre-prod-gate-and-wrap-up) | CI pre-prod gate, scheduled prod ZAP, diagram #4 | P4-16 – P4-17 |

---

## P4-M1 Payment services

### P4-01: Golden pipeline for Go, Python and Node.js
- **Why:** the reusable workflow must really be reusable across languages.
- **Scope:** add a `language` input to `service-ci.yml` with per-language lint, test and coverage steps:
  - Go: golangci-lint, `go test -cover`
  - Python: ruff, mypy, pytest-cov
  - Node.js: eslint, test coverage
- **Acceptance criteria:**
  - [ ] Each language's gates are proven to fail once on a bad change
- **Depends on:** Phase 1 pipeline, P3-12
- **Runs on:** GitHub Actions
- **Output:** `.github/workflows/service-ci.yml`

### P4-02: transfer-service
- **Why:** the orchestrator on the payment path.
- **Scope:**
  - Go service with the full service contract; JWT middleware that verifies issuer, audience and signature, and takes the user **only from the verified `sub`**
  - `POST /api/transfers`, `/api/topups` and `/api/withdrawals`, each requiring `Idempotency-Key`
  - Redis `SET NX` idempotency with stored responses (TLS + AUTH)
  - Calls `fraud-service`, then `wallet-service` (internal port, `/internal`), then `bank-gateway-mock` (top-ups and withdrawals only), passing the idempotency key downstream
  - Fail closed on fraud errors; compensating reversal when a payout fails
  - HTTP metrics with a route label and an 800 ms bucket (SLIs for transfers **and** top-ups in Phase 5)
  - Distroless static image
- **Acceptance criteria:**
  - [ ] Unit + integration tests cover replay, fraud block, wallet failure and payout reversal
  - [ ] Coverage ≥ 80%
- **Depends on:** P4-01
- **Runs on:** local / GitHub Actions
- **Output:** `services/transfer-service/`

### P4-03: fraud-service
- **Why:** a realistic synchronous risk check with its own latency budget.
- **Scope:**
  - FastAPI service; `POST /internal/v1/score` on its internal port
  - The rules from the application design; thresholds from env
  - Redis sliding-window velocity counters (TLS + AUTH)
- **Acceptance criteria:**
  - [ ] Every rule has a test
  - [ ] p99 latency < 50 ms locally under a k6 smoke test
- **Depends on:** P4-01
- **Runs on:** local / GitHub Actions
- **Output:** `services/fraud-service/`

### P4-04: bank-gateway-mock
- **Why:** the failure lever for every resilience demo.
- **Scope:**
  - Node.js service; `POST /v1/charges` and `/v1/payouts`, idempotent on the caller's key
  - `FAILURE_RATE` and `LATENCY_MS` env vars set the revision's behaviour (a change to them in `values.yaml` is a new revision, so it rolls out as a canary)
- **Acceptance criteria:**
  - [ ] With `FAILURE_RATE=0.3`, about 30% of 1,000 requests return 503
- **Depends on:** P4-01
- **Runs on:** local / GitHub Actions
- **Output:** `services/bank-gateway-mock/`

### P4-05: Redis + ECR + secrets for the new services
- **Why:** production-grade data store and registries for the new services.
- **Scope:**
  - ElastiCache Redis `cache.t4g.micro` **primary + replica across AZs, automatic failover** ([ADR-0004](../adr/0004-single-always-on-production-environment.md)); TLS in transit and at rest; security group allows only the node security group Karpenter's EC2NodeClass selects
  - AUTH through per-service ElastiCache RBAC users (key-prefix ACLs); passwords in Secrets Manager under `ledgerpay/<svc>/redis`, delivered by ESO
  - ECR repositories for the three services (immutable tags except `sha256-*`, scan on push, lifecycle rules)
- **Acceptance criteria:**
  - [ ] Infracost diff reviewed
  - [ ] Redis is reachable only from the cluster, only over TLS, and only with a service's credentials
  - [ ] A manual failover keeps the services working after reconnect
- **Depends on:** Phase 2, P3-09
- **Runs on:** AWS (~$20–25/month). **AWS apply needs your approval**
- **Output:** `infra/modules/redis/`, `infra/live/prod/redis/`, `infra/bootstrap/`

### P4-06: Deploy the payment path to production
- **Why:** all four services running together through GitOps.
- **Scope:**
  - `gitops/apps/{transfer-service,fraud-service,bank-gateway-mock}/values.yaml` using the library chart
  - The release flow (bot deploy PR → approval → sync) works for each
- **Acceptance criteria:**
  - [ ] Via port-forward: top-up → transfer → withdrawal works, and balances reconcile
- **Depends on:** P4-02 – P4-05
- **Runs on:** AWS (extra workload node capacity). **Needs your approval**
- **Output:** `gitops/apps/`

## P4-M2 Edge and mesh

### P4-07: AWS Load Balancer Controller
- **Scope:** installed via Argo CD on the system nodes; Pod Identity role; creates the NLB for a `LoadBalancer` Service, tagged `project=ledgerpay`
- **Acceptance criteria:**
  - [ ] A test Service gets an internet-facing NLB
  - [ ] Deleting the Service removes the NLB, and cost-reaper reports no orphan
- **Depends on:** Phase 3
- **Runs on:** AWS (NLB + public IPv4, ~$40/month once the gateway uses it). **Needs your approval**
- **Output:** `gitops/platform/aws-load-balancer-controller/`

### P4-08: Istio (sidecar, CNI, native sidecars) + ingress gateway
- **Why:** mTLS and L7 policy without breaking PSS `restricted` or hook Jobs ([D12](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - `istio-base`, **`istio-cni`**, `istiod` and an ingress gateway (Service type `LoadBalancer` → NLB) via Argo CD, using sync waves; istiod and the CNI DaemonSet tolerate the system nodes
  - Istio CNI removes `istio-init` (no `NET_ADMIN` in app pods); **native sidecars** (`ENABLE_NATIVE_SIDECARS`) let Jobs finish
  - Global proxy resources (small requests and limits) so sidecars fit the `ledgerpay` quota
  - Proxy and Istio images from the **ECR pull-through cache** (`global.hub`, [D8](../adr/0004-single-always-on-production-environment.md))
  - Sidecar injection on `ledgerpay`; mesh-wide `PeerAuthentication` **STRICT**; Envoy metric merging off (Phase 5 needs the apps' own exemplars)
  - Hook Jobs from P3-10 switch to injected pods with native sidecars, or keep injection off (documented choice)
  - **ADR-0006** Istio sidecar mode with CNI and native sidecars (ambient considered and rejected for now)
- **Acceptance criteria:**
  - [ ] An injected pod is admitted under PSS `restricted` with no init container needing `NET_ADMIN`
  - [ ] The Flyway hook Job completes and the sync proceeds
  - [ ] Plain-text pod-to-pod traffic is refused
  - [ ] `istioctl analyze` is clean
- **Depends on:** P4-07
- **Runs on:** AWS
- **Output:** `gitops/platform/istio/`, `docs/adr/0006-istio-sidecar-cni-native-sidecars.md`

### P4-09: Domain, DNS + TLS
- **Why:** real TLS, Auth0 callbacks and ZAP targets need a real domain ([D17](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - Buy a domain (~$10/year, manual, owner); Route 53 hosted zone in a **long-lived** stack
  - ExternalDNS and cert-manager via Argo CD, each with a Pod Identity role limited to that zone
  - Let's Encrypt `ClusterIssuer` using DNS-01: **staging issuer first**, then production
  - Certificate for `api.<domain>` (and `app.<domain>` for Phase 7) on the gateway
  - **Certificate persisted:** the issued Secret is pushed to Secrets Manager (ESO `PushSecret`) and restored by an `ExternalSecret` on a rebuilt cluster, so a DR rebuild doesn't hit Let's Encrypt rate limits
- **Acceptance criteria:**
  - [ ] `https://api.<domain>` serves a valid production certificate
  - [ ] The DNS record is managed by ExternalDNS
  - [ ] Renewal is proven (forced renew with the staging issuer)
- **Depends on:** P4-08
- **Runs on:** AWS (~$0.50/month hosted zone + domain). **Buying the domain and applying the zone need your approval**
- **Output:** `gitops/platform/{external-dns,cert-manager}/`, `infra/live/prod/dns/`

### P4-10: Routing + JWT at the edge and in the workload
- **Why:** only verified users reach the API, and services can still verify the token themselves.
- **Scope:**
  - `Gateway` + `VirtualService` routing **exact prefixes**: `/api/wallets`, `/api/transfers`, `/api/topups`, `/api/withdrawals` on `api.<domain>`; everything else 404. Web-app routes (`/`, `/auth/*`, Next.js SDK v4) are separate, so JWT rules never match `/auth/*`
  - **No route** to the internal port; `/internal/*` lives only on that port
  - `RequestAuthentication` at the gateway pinning the `ledgerpay-prod` issuer **and** audience, with **`forwardOriginalToken: true`** so services receive the `Authorization` header
  - `AuthorizationPolicy` requiring a valid request principal on those prefixes at the gateway **and** at workload level (`wallet-service`, `transfer-service` public ports)
  - Identity only from the verified `sub`; no user-id header exists or is trusted
  - Call matrix in `docs/application/README.md` updated: `web-app` → gateway, Prometheus → metrics port, istiod → Auth0 JWKS
  - **ADR-0007** identity: BFF, JWT at the edge and in services, mTLS between services
- **Acceptance criteria:**
  - [ ] No token → 401 at the gateway (the pod is never hit)
  - [ ] A `ledgerpay-dev` token → 401 at the gateway; the same token sent to the service from inside the mesh → 401 from the service
  - [ ] `/internal/...` from outside → 404
- **Depends on:** P4-09
- **Runs on:** AWS
- **Output:** `gitops/platform/istio/`, `charts/ledgerpay-lib/`, `docs/application/README.md`, `docs/adr/0007-identity-bff-jwt-mtls.md`

### P4-11: Service-to-service AuthZ + resilience
- **Scope:**
  - Deny-by-default `AuthorizationPolicy` in `ledgerpay`, plus allow rules from the [call matrix](../application/README.md#who-may-call-whom) with namespace-scoped principals, generated by the library chart from values
  - Internal ports accept only `transfer-service`'s identity; metrics ports accept Prometheus from `monitoring`
  - `DestinationRule` for `bank-gateway-mock`: timeouts, 2 retries with backoff (safe because calls carry the idempotency key), outlier detection (circuit breaker)
- **Acceptance criteria:**
  - [ ] `fraud-service` calling `wallet-service` → 403
  - [ ] Prometheus can still scrape every service
  - [ ] With `LATENCY_MS=5000`, transfer-service times out in ~2 s instead of hanging
- **Depends on:** P4-10
- **Runs on:** AWS
- **Output:** `charts/ledgerpay-lib/`, `gitops/apps/*/`

### P4-18: Edge rate limits on money-moving routes
- **Why:** a script or stuck client can't flood the payment path ([D19](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - Istio local rate limit (Envoy `local_ratelimit`) at the ingress gateway on `POST /api/transfers`, `/api/topups` and `/api/withdrawals`; `429` with a `Retry-After` header
  - Limits sized well above synthetic traffic (P4-19); per-user limits stay in fraud-service velocity rules
  - AWS Shield Standard (free, automatic) on the NLB; no WAF (can't attach to an NLB, costs money): documented gap
- **Acceptance criteria:**
  - [ ] A k6 burst above the limit gets `429` without reaching a pod
  - [ ] Synthetic traffic is never limited
- **Depends on:** P4-10
- **Runs on:** AWS
- **Output:** `gitops/platform/istio/`, `docs/runbooks/`

## P4-M3 Progressive delivery

### P4-12: Minimal Prometheus
- **Scope:** kube-prometheus-stack with only Prometheus and the operator (no Grafana yet) on the `platform` NodePool; scrapes Istio and service metrics; **15-day retention on a gp3 PVC** (ADR-0004). Installed minimally here because canary analysis needs it; Phase 5 adds the rest
- **Acceptance criteria:**
  - [ ] An error-rate query scoped to one service's canary returns data
- **Depends on:** P4-08
- **Runs on:** AWS (platform NodePool + gp3 volume). **Needs your approval**
- **Output:** `gitops/platform/monitoring/`

### P4-13: Argo Rollouts + canary in the library chart
- **Scope:**
  - Argo Rollouts via Argo CD, on the system nodes, with Slack notifications
  - The library chart renders a `Rollout` instead of a `Deployment`, with **`canaryService` and `stableService`**
  - Canary steps 10 → 25 → 50 → 100% with pauses; Istio `VirtualService` traffic routing
  - Argo CD `ignoreDifferences` on the VirtualService route weights + `RespectIgnoreDifferences=true`, so self-heal doesn't fight the rollout
  - PreSync migrations (P3-10) still run before the canary starts; expand/contract (ADR-0010) keeps stable and canary on one schema
- **Acceptance criteria:**
  - [ ] A new digest for transfer-service rolls out step by step, visible in the Rollouts dashboard
  - [ ] Argo CD stays Synced during the canary (no weight flapping)
- **Depends on:** P4-11
- **Runs on:** AWS
- **Output:** `gitops/platform/argo-rollouts/`, `charts/ledgerpay-lib/`

### P4-14: AnalysisTemplates
- **Scope:** shared `ClusterAnalysisTemplate`s querying Prometheus for the **canary service only** (Istio metrics, `reporter="destination"`, `destination_service_name="<svc>-canary"`):
  - Error rate (5xx) < 1%
  - p95 latency below the service's threshold
  - **Minimum request count** per interval, otherwise the measurement is inconclusive
  - **Empty results guarded** (no data never counts as success); `failureLimit` and `inconclusiveLimit` set
  - Background analysis from the first step; synthetic traffic (P4-19) guarantees data
- **Acceptance criteria:**
  - [ ] A healthy rollout passes analysis automatically
  - [ ] A canary with no traffic does **not** pass (proven)
- **Depends on:** P4-12, P4-13, P4-19
- **Runs on:** AWS
- **Output:** `gitops/platform/argo-rollouts/`

### P4-15: The canary abort demo
- **Why:** the headline demo, proven and repeatable ([D13](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - The fault **is the canary revision:** a deploy PR for `bank-gateway-mock` with a bad config (e.g. `FAILURE_RATE: 0.3` in `values.yaml`), approved and merged like any release
  - k6 drives **top-ups** (which call `bank-gateway-mock`) as well as transfers
  - Analysis fails on the canary service → automatic abort, traffic back to stable, Rollout `Degraded`
  - **Abort ≠ revert:** Git still holds the bad revision. The Rollouts notification in Slack prompts the bot revert PR (`revert.yml`); documented in the runbook
  - The SLO burn-rate demo is separate, in Phase 5: a global fault on top-ups via **Istio fault injection** (`fault.abort` on the bank-mock route, declared in Git), which hits stable and canary alike, needs no app change, and shows in traces as an injected fault (`response_flags=FI`). The abort percentage must account for Istio retries (3 attempts at 30% each ≈ 2.7% seen by callers)
  - `make demo-canary`
- **Acceptance criteria:**
  - [ ] Three runs in a row: abort within 2 analysis intervals, traffic back to stable, no manual action until the revert PR
- **Depends on:** P4-14
- **Runs on:** AWS
- **Output:** `tests/k6/`, `docs/runbooks/demo-canary.md`, `Makefile`

### P4-19: Synthetic traffic in production
- **Why:** canary analysis needs requests on the canary, and a quiet production has none.
- **Scope:**
  - k6 in the cluster (`platform` NodePool): a low steady baseline always, plus ≥ 20 rps during a rollout (a k6 Job started by the AnalysisTemplate)
  - Drives transfers **and** top-ups between **synthetic users**: dedicated Auth0 machine-to-machine clients in the prod tenant, tokens cached for their lifetime (free-plan token quota)
  - Synthetic subjects are configured in each service, which labels their metrics `synthetic="true"`; business metrics and dashboards exclude them, canary analysis and SLOs include them
  - Rates kept low enough that ledger growth stays small (documented)
- **Acceptance criteria:**
  - [ ] Canary-scoped queries always return data during a rollout
  - [ ] Synthetic activity is absent from business metrics
- **Depends on:** P4-06, P4-10
- **Runs on:** AWS
- **Output:** `tests/k6/`, `gitops/platform/synthetic/`, `infra/` (Auth0 clients)

## P4-M4 Pre-prod gate and wrap-up

### P4-16: CI pre-prod gate + scheduled ZAP against production
- **Why:** with no staging, the built image is tested with its dependencies **before** the deploy PR exists ([ADR-0004](../adr/0004-single-always-on-production-environment.md) "shift left").
- **Scope:**
  - In `service-ci.yml`, on a GitHub arm64 runner. On PRs it runs against the locally built image (fast feedback). On `main` it runs against the **pushed digest, before signing**, so the signature means "scanned and gated": Docker Compose stack with the new image by digest, the other services at their current production digests (from `gitops/apps/*/values.yaml`), Postgres, Redis and the bank mock; tokens from the `ledgerpay-dev` tenant
  - Integration tests, **OWASP ZAP baseline** (High fails; exceptions only in `.zap/rules.tsv`), **k6 smoke** with thresholds
  - On `main`, a failed gate leaves the image unsigned (so the cluster would refuse it) and no bot PR is opened; reports are linked in the PR body
  - `dast-prod.yml`: scheduled **passive** ZAP baseline against `https://api.<domain>`; High alerts notify Slack
- **Acceptance criteria:**
  - [ ] A planted High finding blocks the deploy PR (proven)
  - [ ] The scheduled prod scan runs and attaches its report
- **Depends on:** P4-06, P4-09
- **Runs on:** GitHub Actions
- **Output:** `.github/workflows/service-ci.yml`, `.github/workflows/dast-prod.yml`, `.zap/rules.tsv`, `local/compose/`

### P4-17: Phase 4 wrap-up
- **Scope:**
  - **Diagram #4, runtime and request flow** (edge, mesh, canary)
  - ADR-0006 and ADR-0007 reviewed and linked (written in P4-08 and P4-10); ADR-0005 completed with the canary part
  - Runbooks: "canary aborted", "rate-limited clients", "certificate renewal"
  - README status; retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria ticked, with evidence (including the recorded canary abort)
- **Output:** `docs/architecture/`, `docs/adr/`, `docs/runbooks/`

---

## Cost of Phase 4

Always-on, ap-south-1 list prices, estimates; confirm with Infracost.

| Item | ~USD/month |
|---|---|
| Running total after Phase 3 | ~455–495 |
| Added: NLB + public IPv4 addresses | ~40 |
| Added: ElastiCache primary + replica (`cache.t4g.micro` ×2) | ~20–25 |
| Added: workload capacity for three more services ×2 replicas + sidecars | ~25–40 |
| Added: Prometheus on the `platform` NodePool (Spot) + gp3 volume, in-cluster k6 | ~10–15 |
| Added: domain + hosted zone | ~1.5 |
| **Running total after Phase 4** | **~550–615** (top of the ADR-0004 range; the rest of observability in Phase 5 shares the `platform` NodePool) |
