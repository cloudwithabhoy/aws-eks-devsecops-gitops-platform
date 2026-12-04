# Phase 7: Complete and polish

> **ID key:** **P** = Phase, **M** = Milestone. `P7-M2` = Phase 7, Milestone 2 · `P7-06` = Phase 7, task 06.

> **Status: draft.** Written ahead of time. Review and adjust it at the end of Phase 6, before starting. Follows [ADR-0004](../adr/0004-single-always-on-production-environment.md): one always-on `prod` environment, app namespace `ledgerpay`.

**Goal:** finish the product (async notifications, web UI), prove reliability under failure without breaking production, and turn the work into a portfolio a reviewer can understand in five minutes: README, diagrams, ADRs, runbooks and a demo video.

**Exit criteria:** the project's [definition of done](../../README.md#definition-of-done):

- [ ] Production can be rebuilt from Git with one command each (`make up`, `make cluster-bootstrap`), proven by the DR drill
- [ ] A commit to any service flows through scanning, signing, an approved deploy PR and a canary rollout with no manual `kubectl`
- [ ] Unsigned or non-compliant images are rejected by the cluster
- [ ] A bad `bank-gateway-mock` revision shipped as a canary auto-aborts; a global fault on top-ups fires an SLO burn-rate alert in Slack with a traceable root cause in Grafana
- [ ] DR drill (rebuild + RDS point-in-time restore) documented and tested, with measured RTO and RPO
- [ ] README with architecture diagram, setup guide and screenshots/GIFs; ADRs and runbooks written; 5-minute demo video recorded

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P7-M1 Async events](#p7-m1-async-events) | SQS events, notification-service, KEDA | P7-01 – P7-03 |
| [P7-M2 Web app](#p7-m2-web-app) | Next.js BFF with Auth0 login | P7-04 |
| [P7-M3 Reliability](#p7-m3-reliability) | DR drill, GameDays, load tests, Karpenter tuning, OpenCost | P7-05 – P7-09 |
| [P7-M4 Showcase](#p7-m4-showcase) | Demo, README, video, v1.0.0 | P7-10 – P7-13 |

---

## P7-M1 Async events

### P7-01: SQS queue + DLQ
- **Scope:**
  - Terraform: `transfer-events` queue + DLQ (`maxReceiveCount=3`), KMS-encrypted; reached through the SQS interface endpoint
  - Pod Identity roles: transfer-service can send only; notification-service can receive and delete only
  - DLQ alarm: CloudWatch alarm → SNS → email, with the **runbook URL in the alarm description** (not a Prometheus rule)
- **Acceptance criteria:**
  - [ ] Infracost reviewed; IAM is least-privilege (Checkov clean)
- **Depends on:** Phase 2
- **Runs on:** AWS (cents/month) — **needs your approval to apply**
- **Output:** `infra/modules/sqs/`, `infra/live/prod/sqs/`

### P7-02: Event publishing + notification-service
- **Scope:**
  - transfer-service publishes `transfer.completed` after the ledger commit, with `occurred_at` in the body and `traceparent` as a message attribute
  - notification-service (Python): long-polls, dedupes by `event_id`, logs the "notification", continues the trace
  - Poison messages land in the DLQ
  - Accepted risk (ADR-0004): a crash between commit and publish loses a notification, not money; the outbox stays documented
- **Acceptance criteria:**
  - [ ] One transfer → one notification log line → **one trace** spanning the async hop
  - [ ] A forced failure lands in the DLQ and the alarm fires
- **Depends on:** P7-01
- **Output:** `services/notification-service/`, `services/transfer-service/`

### P7-03: KEDA scaling on queue depth
- **Scope:**
  - KEDA via Argo CD (Pod Identity); `ScaledObject` for notification-service on SQS depth, **minimum 1 replica** (scale-to-zero would breach the notification SLO on the first event)
  - Notification SLO measured as `now − occurred_at` at processing time (Sloth spec)
- **Acceptance criteria:**
  - [ ] A burst of 500 events scales out, then back to 1
  - [ ] The notification SLO stays green through the burst
- **Depends on:** P7-02
- **Output:** `gitops/platform/keda/`, `gitops/apps/notification-service/`, `gitops/platform/slos/`

## P7-M2 Web app

### P7-04: web-app (Next.js BFF)
- **Why:** no tokens in browser JavaScript, so an XSS bug can't steal them (D3).
- **Scope:**
  - Auth0 **Regular Web App** (`ledgerpay-prod` tenant) with the **Next.js SDK v4** (`/auth/*` routes); encrypted httpOnly session cookie; rotating refresh tokens; API calls made server-side
  - Client secret and session secret from `ledgerpay/web-app/*` via ESO
  - Dashboard (balance), send money (an `Idempotency-Key` per submit, double-submit disabled), top-up, history with pagination
  - Served at `/` through the Istio gateway; JWT policy matches exact `/api` prefixes so `/auth/*` isn't blocked; web-app added to the call matrix; callback URLs in the Auth0 Terraform
  - Built and shipped through the golden pipeline
- **Acceptance criteria:**
  - [ ] Real-browser flow: sign up → top up → send → history
  - [ ] No access or refresh token is readable from browser JavaScript
  - [ ] ZAP baseline clean
- **Depends on:** Phase 4
- **Output:** `services/web-app/`, `infra/modules/auth0/`, `gitops/apps/web-app/`

## P7-M3 Reliability

### P7-05: DR drill: rebuild, then restore
- **Why:** production state lives in managed services; the cluster is disposable. DR is proven by rebuilding on a copy, never by breaking production (D16). Velero is dropped.
- **Scope:**
  - `make up` builds a **temporary drill cluster** from the same modules (separate state, names and VPC); `make cluster-bootstrap` installs Argo CD, which syncs `gitops/` with a small drill overlay (hostnames, ExternalDNS domain filter, `ledgerpay-dev` Auth0 tenant) so nothing touches prod DNS or tokens
  - **RDS point-in-time restore** of prod into the drill VPC (prod itself is only read)
  - Verify: ledger totals balance (debits = credits) and match a checkpoint taken before the restore point; a transfer and a top-up succeed
  - Measure **RTO** (start → first successful transfer) and **RPO** (restore point vs last committed prod transaction)
  - `make destroy`, then `cost-reaper report` finds nothing left
  - ADR-0012 "DR: rebuild, then restore"
- **Acceptance criteria:**
  - [ ] Drill runbook followed end to end, with RTO/RPO recorded
  - [ ] cost-reaper reports zero leftovers
- **Depends on:** Phase 3, Phase 2 (`make up` / `make destroy`, cost-reaper)
- **Runs on:** AWS temporary cluster (~$1/hr, a few hours) — **needs your approval**
- **Output:** `Makefile`, `docs/runbooks/dr-drill.md`, `docs/adr/0012-*.md`

### P7-06: Chaos GameDays in production
- **Scope:** Chaos Mesh via Argo CD; experiments as code, each with a hypothesis stated up front, a **small blast radius** (one pod or one route, minutes, duration-capped) and an **abort rule**: stop the experiment as soon as a burn-rate alert fires
  - Kill one wallet-service pod (of ≥ 2) during synthetic traffic
  - 2 s latency on bank-gateway-mock for a few minutes (top-ups degrade, transfers don't)
  - Network partition between one transfer-service pod and fraud-service
  - Spot interruption: delete a NodeClaim of the `platform` NodePool (`ledgerpay` runs on on-demand nodes)
- **Acceptance criteria:**
  - [ ] Each hypothesis holds (or is fixed and re-run); no experiment burns more than a small, stated share of the error budget; results documented
- **Depends on:** Phase 5
- **Output:** `chaos/`, `docs/reliability/chaos-results.md`

### P7-07: k6 load tests
- **Scope:**
  - Load suites run against the **temporary drill cluster** (P7-05 tooling), never prod; `workflow_dispatch` hitting the drill hostname; thresholds tied to the SLOs; baseline numbers published
  - The low-rate synthetic smoke stays in prod (excluded from business metrics, P5-03)
- **Acceptance criteria:**
  - [ ] The drill cluster sustains the target load within SLO; results are in the README
- **Depends on:** P7-05, Phase 4 k6 scripts
- **Runs on:** AWS temporary cluster — **needs your approval**
- **Output:** `tests/k6/`, `.github/workflows/load-test.yml`

### P7-08: Karpenter tuning
- **Scope:**
  - `ledgerpay` NodePool on-demand only (D18); `platform` NodePool Spot allowed
  - Right-size requests from real prod usage
  - Every `ledgerpay` service: ≥ 2 replicas, PDB `maxUnavailable: 1`, topology spread across AZs
  - NodePool disruption budgets and consolidation policy; drift picks up new AMIs (routine patching)
- **Acceptance criteria:**
  - [ ] Measured lower monthly cost with no SLO regressions (before/after recorded)
  - [ ] A node drain (drift or consolidation) causes no failed requests
- **Depends on:** P7-07
- **Output:** `gitops/platform/karpenter/`, `charts/ledgerpay-lib/`

### P7-09: OpenCost
- **Scope:** OpenCost via Argo CD using Prometheus; per-namespace and per-service cost dashboard
- **Acceptance criteria:**
  - [ ] Node allocation per namespace adds up to within ~15% of the EC2 line on the AWS bill; NAT, NLB, interface endpoints and data stores are not included and are shown from Cost Explorer instead
- **Depends on:** Phase 5
- **Output:** `gitops/platform/opencost/`

## P7-M4 Showcase

### P7-10: The full demo, scripted
- **Scope:** `make demo` plus a runbook for the complete [demo scenario](../../README.md#demo-scenario) (D13), two injections:
  1. Push → CI → bot deploy PR → approve → canary
  2. **Injection 1:** a bad `bank-gateway-mock` revision shipped as a canary → analysis on the canary service aborts it → revert PR
  3. **Injection 2:** a global fault on top-ups → SLO fast-burn alert in Slack with runbook → Grafana → Tempo → Loki → fault removed
  - Kept short and limited to top-ups, since it runs in prod
- **Acceptance criteria:**
  - [ ] Runs end to end three times without surprises
- **Depends on:** all previous phases
- **Output:** `docs/runbooks/demo.md`, `Makefile`

### P7-11: README and docs polish
- **Scope:**
  - Final architecture diagrams (all 7, marked "built")
  - Setup guide from zero (AWS account → bootstrap → prod apply → `make cluster-bootstrap`)
  - Screenshots/GIFs (pipeline, Argo CD, canary abort, Grafana click path, Kiali, Falco alert, DR drill timings)
  - ADR index complete; every runbook linked; "what I'd do next" section, including the documented gaps (staging, second approver, WAF, outbox)
- **Acceptance criteria:**
  - [ ] Someone else follows the setup guide successfully (or a clean-account dry run)
- **Output:** `README.md`, `docs/`

### P7-12: Demo video
- **Scope:** 5-minute recording following the demo script; linked at the top of the README
- **Acceptance criteria:**
  - [ ] ≤ 5 minutes; covers pipeline, approved deploy PR, canary abort, SLO alert, observability and security rejection
- **Output:** README link

### P7-13: Definition-of-done audit + v1.0.0
- **Scope:**
  - Tick every item in the definition of done with linked evidence
  - Final monthly cost report against the ADR-0004 estimate
  - Tag `v1.0.0` with release notes; project retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria above ticked
- **Output:** GitHub Release, `docs/plan/phase-7.md`

---

## Cost of Phase 7

Always-on monthly deltas, consistent with ADR-0004, plus one-off drill costs.

| Item | ~USD |
|---|---|
| SQS + DLQ, CloudWatch alarm, SNS | cents/month |
| KEDA, Chaos Mesh, OpenCost, web-app (2 replicas) | ~+10–15/month |
| DR drill / load tests: temporary cluster + restored RDS | ~$1/hr, ~$5–10 per drill |
| Demo recording | $0 extra (runs on prod) |
