# ADR-0004: One always-on production environment, and the architecture review decisions

- **Status:** Accepted
- **Date:** 2026-12-04
- **Supersedes:** [ADR-0002](0002-cost-model-ephemeral-clusters.md) (ephemeral clusters)
- **Amends:** [ADR-0003](0003-auth0-for-customer-identity.md) (application type, tenants)

## Context

Two things happened at the end of P1-08.

1. **The environment model changed.** LedgerPay is now designed as if it holds real customers' money. There is **one cloud environment: production**, running 24/7 with production-grade settings. ADR-0002's model (`make up` / `make destroy`, nightly destroy, dev/staging/prod namespaces on one temporary cluster) no longer applies: production that is destroyed every night isn't production.
2. **An architecture review** of every phase plan (CI, CD, identity, Kubernetes/AWS, observability, security) found 14 blockers and ~50 smaller issues. None of them changes the tool stack; most are wiring that would fail on first contact. The review is summarised in the [architecture review](../architecture/README.md); this ADR records the decisions.

Guiding principle: **production-shaped, single-environment, every gap written down.** Where a real company would do more (separate accounts, two approvers, WAF), the gap is documented, not hidden.

## Decision 1: one always-on production environment

- **One cloud environment, `prod`.** Terragrunt has `infra/live/prod/` only; module boundaries stay, so another environment is a new folder, not a redesign.
- **One application namespace, `ledgerpay`.** GitOps config is `gitops/apps/<svc>/values.yaml`; there are no per-environment folders and no promotion between environments.
- **Pre-production testing moves left and right instead of into a staging environment:**
  - *Left:* local Docker Compose and kind for development; a **CI pre-prod gate** that runs the built image with its dependencies in Docker Compose for integration tests, OWASP ZAP baseline and a k6 smoke test before the deploy PR is opened.
  - *Right:* **progressive delivery in production**: every release is an Argo Rollouts canary with automated Prometheus analysis and auto-abort.
- **Temporary clusters still exist, for drills only.** The `make up` / `make destroy` tooling now builds a short-lived copy of production from the same code for the DR drill and load tests, then removes it. cost-reaper checks for leftovers after each drill and runs weekly against production to report orphaned resources.
- **Auth0: two tenants.** `ledgerpay-prod` for production, `ledgerpay-dev` for laptops and CI tests only. The password-grant test client exists only in `ledgerpay-dev`.

### Production-grade settings (all on)

| Area | Setting |
|---|---|
| Network | 3 AZs, **NAT gateway per AZ**, S3 gateway endpoint, **interface endpoints** for ECR api/dkr, STS, SQS, Secrets Manager |
| EKS | Private endpoint + public endpoint restricted to the owner's IP; KMS secret encryption; `api` + `audit` logs |
| System nodes | Managed node group, **2× t4g.large on-demand across AZs**, for Argo CD, Karpenter, CoreDNS and other critical add-ons |
| Workload nodes | Karpenter: `ledgerpay` workloads on **on-demand** Graviton; a `platform` NodePool for observability tooling (Spot allowed) |
| Data | RDS PostgreSQL **Multi-AZ**, deletion protection, automated backups (14 days, PITR), final snapshot; ElastiCache with a replica and automatic failover |
| Retention | Metrics 15 days on a gp3 PVC; logs and traces 30 days in S3 |

### Cost (estimate, ap-south-1 list prices, 24/7; confirm with Infracost)

| Item | ~USD/month |
|---|---|
| EKS control plane | 73 |
| NAT gateways ×3 (+ data) | ~100 |
| Interface endpoints (5 services × 3 AZs) | ~125 |
| System nodes 2× t4g.large | ~100 |
| Workload + platform nodes | ~70–100 |
| RDS Multi-AZ + ElastiCache with replica | ~55 |
| NLB + public IPv4 addresses | ~40 |
| S3, EBS, CloudWatch, Secrets Manager, Route 53, domain | ~20 |
| **Total** | **~$550–620** |

Cost controls: AWS Budgets with alerts at 50 / 80 / 100% of actual and 100% of forecast, with the amount set per phase (about $10 in Phase 1 with no cluster, raised before Phase 2 applies); Cost Anomaly Detection (free); Graviton everywhere. A Compute Savings Plan (about −25% on EC2) is the next lever once usage is stable; it's a 1-year commitment, so it's deferred.

## Decision 2: the review decisions

| # | Decision | Why |
|---|---|---|
| D1 | **Custom OIDC `sub` claim template** (repo, context, `job_workflow_ref`) set before any IAM role exists | Each role trusts one workflow file on one ref or environment; a PR or branch can't assume the push or apply role |
| D2 | **Push once on `main`, scan the arm64 image by digest, then sign. The signature is the release gate.** ECR tags immutable except `sha256-*` (Cosign artifacts); lifecycle rules by tag prefix | What's scanned is exactly what runs. A failed scan leaves an unsigned image that the cluster refuses |
| D3 | **web-app is a backend-for-frontend:** Auth0 Regular Web App, Next.js SDK v4, encrypted httpOnly session cookie, rotating refresh tokens | No tokens in browser JavaScript, so an XSS bug can't steal them |
| D4 | **Two Auth0 tenants, one audience each;** Terraform's Auth0 credentials outside `ledgerpay/*` | A test token is never valid in production |
| D5 | **Java tracing via Spring Boot's native Micrometer Tracing + OTel exporter**, not the Java agent | Exemplars and `trace_id` in logs work natively; the agent is for code you can't change |
| D6 | **Terraform builds AWS; a one-time `make cluster-bootstrap` installs Argo CD; Argo CD installs everything else, including Karpenter** (its IAM and SQS stay in Terraform) | CI never needs the Kubernetes API, so the endpoint stays private + owner IP. Infra CI plans on PRs and applies on merge behind the `infra-prod` Environment approval |
| D7 | **Two system nodes across AZs, a Karpenter `platform` NodePool, VPC CNI prefix delegation;** tolerations on CoreDNS and every add-on that must run on system nodes | One t4g.large was ~1.6× over capacity and a single point of failure |
| D8 | **ECR pull-through cache for every upstream image** | One registry under our control; no Docker Hub limits behind the NAT IPs; Kyverno can allow "our ECR only" without exceptions |
| D9 | **One namespace, `ledgerpay`; one database per service (`wallet`); secrets under `ledgerpay/<svc>/*`** | Follows from Decision 1 |
| D10 | **Release gate = a human-approved deploy PR + an automated canary.** The bot opens the PR that bumps the digest in `gitops/apps/<svc>/`; CODEOWNERS covers `gitops/apps/`; the ruleset requires code-owner review; no auto-merge. Environments gate only `tf-apply` | GitHub enforces code-owner review at merge time; Environments can't gate a merge. The approved PR is the change record. A real team adds a second approver (two-person rule); solo, that's a documented gap |
| D11 | **Expand/contract (N-1 compatible) migrations**; separate DB roles for migration (DDL) and app (DML) | During a canary, old and new code share one schema, and `git revert` never undoes a migration |
| D12 | **Istio sidecar mode with Istio CNI and native sidecars.** Ambient mode considered and rejected for now | CNI removes `NET_ADMIN` from pods (PSS `restricted` works); native sidecars let Jobs finish. Canary splitting and per-path AuthZ would need waypoint proxies in ambient anyway |
| D13 | **Two demo injections:** a bad `bank-gateway-mock` revision shipped as a canary (analysis on the canary service aborts it), then a global fault on top-ups via Istio fault injection declared in Git (SLO burn-rate alert). SLOs for transfers **and** top-ups | Transfers never call the bank mock, and a runtime flag hits stable and canary alike, so the original single-fault demo proved nothing |
| D14 | **Egress:** NetworkPolicy default-deny; AWS APIs reached through interface endpoints (VPC CIDRs only). Only pods that verify JWTs get L3 egress to the internet on 443, and Istio `REGISTRY_ONLY` narrows that to the Auth0 domains at L7 (NetworkPolicies can't match domain names) | Production egress is an allow-list, not "443 anywhere"; each layer does what it can actually enforce |
| D15 | **RDS IAM authentication for service DB users** (Pod Identity → 15-minute tokens via the AWS Advanced JDBC Wrapper). RDS-managed master password with automatic rotation | No application DB passwords exist, so there's nothing to rotate or leak; no Lambda needed |
| D16 | **DR is "rebuild, then restore": a temporary cluster built from Git plus an RDS point-in-time restore into it, with RTO and RPO measured. Velero is dropped** | Production state lives in managed services; the cluster is disposable. A Velero restore here would only prove Argo CD works. Drills run on a copy, never by breaking production |
| D17 | **Buy a domain (~$10/year); hosted zone and certificates in long-lived stacks** | Real TLS, Auth0 callbacks and ZAP targets |
| D18 | **`ledgerpay` workloads on on-demand nodes;** Spot only for stateless platform tooling | Spot where an interruption is cheap; customer payments aren't |
| D19 | **Edge protection:** Istio local rate limits on money-moving routes; AWS Shield Standard (free, automatic). No WAF | WAF can't attach to an NLB and costs money; documented gap |

### Accepted risk

The `transfer.completed` event can be lost if `transfer-service` crashes between the ledger commit and the SQS publish. The ledger stays correct, so no money is lost; only a notification is. The transactional outbox stays documented as the production fix.

## Consequences

- **Positive:** the platform is what it claims to be. 30-day SLOs, retention and alerting are meaningful because the environment persists.
- **Positive:** stronger interview story: one environment with shift-left testing and progressive delivery, CI that never touches the cluster, no application DB passwords, DR proven by rebuilding.
- **Negative:** about **$550–620/month** once the full platform runs. Budgets and anomaly detection are the guardrails.
- **Negative:** no staging means a bad release reaches real traffic, at 10% exposure, until analysis aborts it. Mitigated by the CI pre-prod gate, the human-approved deploy PR and the automated canary.
- **Negative:** the cluster is exposed 24/7, so patching (EKS versions, AMIs via Karpenter drift, Renovate) becomes routine work, not optional.
- **Changes elsewhere:** CLAUDE.md §2–§8, §11, §13–§14; ADR-0003; every phase plan; `docs/application/README.md`; the architecture diagrams. Velero leaves the approved stack; the AWS Advanced JDBC Wrapper (an application library) is added.

## Follow-up ADRs (written in the phase that builds them)

| ADR | Topic | Phase |
|---|---|---|
| 0005 | Release flow: signature gate, approved deploy PR, canary in production | 3 |
| 0006 | Istio sidecar mode with CNI and native sidecars | 4 |
| 0007 | Identity: BFF, JWT at the edge and in services, mTLS between services | 4 |
| 0008 | Observability stack instead of ELK / Datadog; exemplar sources | 5 |
| 0009 | Registry policy, pull-through cache and admission rollout | 6 |
| 0010 | Expand/contract migrations | 3 |
| 0011 | RDS IAM authentication for services | 3 |
| 0012 | DR: rebuild, then restore | 7 |
