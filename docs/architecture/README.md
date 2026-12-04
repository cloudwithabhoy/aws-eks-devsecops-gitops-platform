# Architecture

LedgerPay runs as **one always-on, production-grade environment** on AWS EKS ([ADR-0004](../adr/0004-single-always-on-production-environment.md)). The diagrams go from the big picture down to one concern each. Each is a `.drawio.svg` file: GitHub renders it as an image, and draw.io opens it as an editable diagram.

**Colours:** CI / supply chain = blue · CD / GitOps = green · Security = red · Observability = purple · AWS = orange · Workloads / mesh = slate · External = yellow. AWS services use the official AWS icons.

| # | Diagram | File | Status |
|---|---|---|---|
| 0 | [Platform overview](#0-platform-overview) | `00-platform-overview.drawio.svg` | Target |
| 1 | [CI and supply chain](#1-ci-and-supply-chain) | `01-ci-supply-chain.drawio.svg` | CI v1 built (P1-05 – P1-07); the rest is the target |
| 2 | [CD: release and rollback](#2-cd-release-and-rollback) | `02-cd-release.drawio.svg` | Target, Phases 3–4 |
| 3 | [AWS infrastructure](#3-aws-infrastructure) | `03-aws-infrastructure.drawio.svg` | Target, Phase 2 |
| 4 | [Cluster layout](#4-cluster-layout) | `04-cluster-layout.drawio.svg` | Target, Phases 2–3 |
| 5 | [Identity and request flow](#5-identity-and-request-flow) | `05-identity-request-flow.drawio.svg` | Target, Phases 1, 4 and 7 |
| 6 | [Security layers](#6-security-layers) | `06-security-layers.drawio.svg` | Target, Phases 4 and 6 |
| 7 | [Observability and correlation](#7-observability-and-correlation) | `07-observability.drawio.svg` | Target, Phase 5 |

---

## 0. Platform overview

![Platform overview](00-platform-overview.drawio.svg)

How a change reaches customers:

1. **Infra CI** plans every infrastructure PR (with an Infracost comment) and applies on merge after approval in the `infra-prod` Environment. Terraform builds AWS only; it never calls the Kubernetes API.
2. **Service CI** tests and scans the code, pushes the image once, scans the pushed digest, runs the **pre-prod gate** (integration tests, ZAP, k6 smoke in Docker Compose), and only then signs it with Cosign. The signature is the release gate.
3. **`ledgerpay-bot`** opens a PR with the new digest in `gitops/apps/<svc>/values.yaml`. The owner's code-owner approval releases it.
4. **Argo CD** syncs, and **Argo Rollouts** runs a canary in production (10 → 25 → 50 → 100%). Analysis of the canary's own traffic aborts a bad release automatically.
5. **Customers** log in through the web-app, which holds their Auth0 session. Every API call carries a JWT checked at the gateway and again in the service.
6. **Every service** emits metrics, logs and traces. SLO burn-rate alerts reach Slack with a runbook link, and Grafana links a metric spike to its trace and logs.

There is no staging environment: testing shifts left into the pre-prod gate and right into the canary ([ADR-0004](../adr/0004-single-always-on-production-environment.md)).

---

## 1. CI and supply chain

![CI and supply chain](01-ci-supply-chain.drawio.svg)

- **The signature is the release gate.** Scanning and testing are checks; the signature records that they passed, and Kyverno admits only images signed by that service's own CI workflow on `main`.
- **What's scanned is what runs:** the arm64 digest that was pushed, not a separate build.
- **OIDC roles are bound to one workflow.** A custom `sub` claim template (repo, context, `job_workflow_ref`) lets each IAM trust policy name the exact workflow and ref. No AWS keys exist in GitHub.
- **ECR:** tags are immutable except Cosign's `sha256-*` artifacts; lifecycle rules match tag prefixes so a deployed digest is never expired.
- **Required checks** use the `changes → ci → result` pattern, so path-filtered workflows always report ([runbook](../runbooks/github-repo-settings.md)).

---

## 2. CD: release and rollback

![CD: release and rollback](02-cd-release.drawio.svg)

- **No staging, no promotion.** The approved bot PR is the change record; Git history is the audit log.
- **Analysis looks only at the canary** (its own Service), with guards for empty results and a minimum request count. Synthetic k6 traffic keeps it meaningful when real traffic is low.
- **Abort is not revert.** Rollouts shifts traffic back at once; Git still holds the bad digest until the bot's revert PR is approved.
- **Migrations are expand/contract**, because old and new code share one schema during a canary, and `git revert` never undoes a migration.
- **Bootstrap:** `make cluster-bootstrap` installs Argo CD once; Argo CD then manages itself, Karpenter and every add-on in sync waves. It pulls the private chart from ECR with a token refreshed by External Secrets.

---

## 3. AWS infrastructure

![AWS infrastructure](03-aws-infrastructure.drawio.svg)

Key decisions:

- **Production settings, all on:** a NAT gateway per AZ, Multi-AZ RDS with 14-day point-in-time recovery, Redis with a replica, two system nodes in different AZs. Estimated **~$550–620/month** ([ADR-0004](../adr/0004-single-always-on-production-environment.md)); Infracost shows the real delta on every infra PR.
- **AWS APIs stay private.** Interface endpoints carry ECR, STS, SQS and Secrets Manager traffic, so NetworkPolicies can allow VPC CIDRs instead of "the internet". The only internet egress from pods is to Auth0.
- **Managed data stores outside the cluster.** The cluster is disposable; all state lives in RDS, Redis, SQS and S3. That is why DR is "rebuild the cluster from Git, restore RDS to a point in time" ([ADR-0004](../adr/0004-single-always-on-production-environment.md) D16).
- **No application DB passwords.** Services log in to RDS with IAM authentication (15-minute tokens through Pod Identity). The master password is AWS-managed and rotates automatically.
- **/20 app subnets with prefix delegation**, because every pod gets a VPC IP.
- **Private EKS API endpoint**, public access limited to the owner's IP. CI never needs it: Argo CD pulls from Git.
- **Temporary drill clusters** for the DR drill and load tests are built from the same modules into a separate state and VPC, then destroyed. cost-reaper checks for leftovers.

---

## 4. Cluster layout

![Cluster layout](04-cluster-layout.drawio.svg)

- **System nodes** run what the cluster can't live without, including Karpenter (which can't run on nodes it manages). CoreDNS and every add-on placed here gets a toleration for the taint.
- **Spot only where an interruption is cheap:** stateless platform tooling. Customer workloads run on on-demand nodes.
- **One application namespace,** `ledgerpay`. Argo CD installs Karpenter and every add-on after a one-time `make cluster-bootstrap`.

---

## 5. Identity and request flow

![Identity and request flow](05-identity-request-flow.drawio.svg)

| Who | How they authenticate | Credential lifetime |
|---|---|---|
| Customers | Auth0 via the web-app BFF (code + PKCE, confidential client) | Access token 15 min; rotating refresh token; session cookie |
| API calls | RS256 JWT checked at the gateway and in the service | Per token |
| Service to service | Istio mTLS identities + AuthorizationPolicies | Workload certificate 24 h, auto-rotated |
| Pods to AWS | EKS Pod Identity; RDS IAM auth for databases | Short STS credentials; 15-min DB tokens |
| CI to AWS | GitHub OIDC, one role per workflow | 1 h session |
| Humans to AWS / EKS | IAM Identity Center with MFA → EKS access entries | 4–8 h SSO |
| Humans to Argo CD / Grafana | GitHub SSO, owner allow-listed | App session |
| Terraform to Auth0 | M2M client secret in Secrets Manager | Long-lived (the one exception; rotation runbook) |

- **Two Auth0 tenants:** `ledgerpay-prod`, and `ledgerpay-dev` for laptops and CI. A dev token is rejected in production.
- **Transfers never call `bank-gateway-mock`;** top-ups and withdrawals do.
- `/internal/*` routes are on a separate port that the gateway never exposes; only `transfer-service`'s identity may call them.

---

## 6. Security layers

![Security layers](06-security-layers.drawio.svg)

Each layer is proven by a test that tries to break it (Phase 6). Known gaps, documented rather than hidden: one environment (no staging), one approver (no two-person rule), no WAF (it can't attach to an NLB), and the transactional outbox for SQS events.

---

## 7. Observability and correlation

![Observability and correlation](07-observability.drawio.svg)

- **The click path:** a Grafana error spike → its exemplar → the trace in Tempo → that trace's log lines in Loki. Exemplars come from app histograms and Tempo span metrics; Istio metrics carry none.
- **SLIs come from app metrics** (route labels, an 800 ms bucket); Istio metrics have neither. SLOs cover transfers and top-ups over 30 days, with multi-window burn-rate alerts.
- **Tail sampling** keeps every error and slow trace plus a 10% baseline, so error exemplars always resolve to a stored trace.
- **Synthetic traffic** (k6, labelled `synthetic="true"`) counts in SLIs because it uses the real path, but is excluded from business metrics.

---

## Editing the diagrams

Open the `.drawio.svg` file in draw.io (desktop, web, or the VS Code Draw.io Integration extension), edit and save. draw.io rewrites the SVG preview and the embedded model together, so GitHub always shows the latest version. Keep the colour legend consistent, and update the status table when a diagram moves from "target" to "built".
