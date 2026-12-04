# Phase 2: Infrastructure

> **ID key:** **P** = Phase, **M** = Milestone. `P2-M3` = Phase 2, Milestone 3 · `P2-07` = Phase 2, task 07.

> **Status: draft.** Written ahead of time and revised for [ADR-0004](../adr/0004-single-always-on-production-environment.md) (one always-on production environment). Review and adjust it at the end of Phase 1, before starting (see the just-in-time rule in [README](README.md)).

**Goal:** the production AWS platform (VPC, EKS, Karpenter's AWS side, RDS) exists as code, runs 24/7 with production-grade settings, and every change to it goes through a reviewed plan, a cost diff and an approved apply. The same modules can build a temporary drill cluster and remove it without leaving anything behind.

**Scope boundary (ADR-0004 D6):** Terraform builds **AWS only**. Karpenter's IAM, SQS and EventBridge are Terraform; the Karpenter Helm install, NodePools and EC2NodeClass are manifests that Argo CD applies in Phase 3. A one-time `make cluster-bootstrap` (Phase 3) installs Argo CD. CI never needs the Kubernetes API, so the EKS endpoint stays private + owner IP.

**Approval rule:** every task marked **needs your approval** creates or changes AWS resources that cost money. Claude never runs `apply` or `destroy`; the owner does, after reading the plan and the Infracost diff.

**Exit criteria:**

- [ ] `infra/live/prod/` builds VPC, EKS and RDS with the ADR-0004 production settings; Checkov is clean (or each skip has a written reason)
- [ ] Terraform `plan` + Infracost comment on every infra PR; `apply` runs only on merge to `main`, behind the `infra-prod` Environment approval; no plan file is uploaded as a public artifact
- [ ] CI has no Kubernetes credentials and no network path to the API server; the endpoint rejects a non-allow-listed IP
- [ ] Karpenter's AWS side (roles, interruption queue, EventBridge rules) exists; a manually installed Karpenter (removed again before Phase 3) launches an on-demand Graviton node from a test NodePool, and the node carries `project=ledgerpay`, IMDSv2 hop limit 1, and the security group RDS trusts
- [ ] RDS is Multi-AZ, deletion-protected, 14-day backups with PITR; a pod connects over TLS with an IAM auth token, and no password exists in Terraform state
- [ ] Nightly drift detection has run and alerted on a deliberate console change
- [ ] A **drill cluster** goes up from the same modules in < 30 minutes, comes down with the safe destroy order, and `cost-reaper report` finds **nothing** left
- [ ] Measured prod cost is within the Phase 2 estimate below; the budget was raised and Cost Anomaly Detection is on **before** the first prod apply

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P2-M1 Terraform foundations](#p2-m1-terraform-foundations) | Terragrunt layout, CI roles, plan/apply pipeline, budget raised | P2-01 – P2-03 |
| [P2-M2 Network](#p2-m2-network) | Production VPC ready for EKS | P2-04 |
| [P2-M3 EKS + Karpenter](#p2-m3-eks--karpenter) | Private cluster, Pod Identity, Karpenter's AWS side | P2-05 – P2-07 |
| [P2-M4 Data](#p2-m4-data) | RDS Multi-AZ reachable only from the cluster, IAM auth | P2-08 – P2-09 |
| [P2-M5 Operations and cost safety](#p2-m5-operations-and-cost-safety) | Drill-cluster tooling, drift detection, cost-reaper, Renovate | P2-10 – P2-14 |
| [P2-M6 Wrap-up](#p2-m6-wrap-up) | Evidence, diagrams, retrospective | P2-15 |

---

## P2-M1 Terraform foundations

### P2-01: Terragrunt root and module conventions
- **Why:** one way to build every stack, and every resource tagged for cost tracking and for the cost-reaper.
- **Scope:**
  - `infra/live/terragrunt.hcl`:
    - remote state in the bootstrap bucket (SSE-KMS, one key per stack)
    - generated provider blocks with `default_tags` (`project=ledgerpay`, `env`, `stack`, `managed-by=terraform`)
  - `infra/live/prod/env.hcl` only (sizing and toggles). No dev/staging folders; another environment later is a new folder, not a redesign
  - A `drill` input (stack name + state-key prefix, tag `ledgerpay/drill=true`) so P2-10 can build a temporary copy from the same modules without touching prod state
  - Prod-critical resources tagged `ledgerpay/protected=true` (VPC, EKS, RDS, KMS keys, hosted zone)
  - Module convention: `infra/modules/<name>/` with pinned provider versions and a README; releases tagged `modules/<name>/vX.Y.Z`; `live` pins modules by `?ref=`
- **Acceptance criteria:**
  - [ ] `terragrunt run-all validate` passes for prod
  - [ ] Tagging, drill and release conventions documented in `infra/README.md`
- **Depends on:** Phase 1 (bootstrap bucket)
- **Runs on:** local
- **Output:** `infra/live/terragrunt.hcl`, `infra/live/prod/env.hcl`, `infra/README.md`

### P2-02: Terraform CI roles, budget and anomaly detection
- **Why:** CI can plan and apply without keys and with least privilege; the cost guardrails match an always-on environment before it exists.
- **Scope:** extend `infra/bootstrap` with:
  - `ledgerpay-tf-plan`: read-only plus state read/lock, trusted for this repo's infra-ci PR jobs through the **custom OIDC `sub` claim** (repo, context, `job_workflow_ref`; ADR-0004 D1)
  - `ledgerpay-tf-apply`: trusted **only** for `infra-ci.yml` running in the `infra-prod` Environment; permissions boundary blocks IAM user creation and changes to the bootstrap stack
  - GitHub Environment `infra-prod`: required reviewer (owner), **deployment-branch policy `main`** (an environment-scoped `sub` has no branch in it)
  - Auth0 Terraform credentials stay outside `ledgerpay/*` (e.g. `ci/auth0-terraform`); read-scoped client for plan, write client for apply only
  - **Budget raised** to the Phase 2 amount below (alerts at 50 / 80 / 100% actual, 100% forecast) and **Cost Anomaly Detection** monitor + email subscription
- **Acceptance criteria:**
  - [ ] A PR workflow, and a branch other than `main`, can't assume the apply role (proven)
  - [ ] Budget and anomaly monitor visible in the console; Checkov is clean
- **Depends on:** P2-01
- **Runs on:** AWS ($0) — **needs your approval to apply**
- **Output:** `infra/bootstrap/`, `docs/runbooks/github-repo-settings.md`

### P2-03: Infra CI v2: plan, cost, apply
- **Why:** infrastructure changes are reviewed with their real plan and cost impact, and only an approved, reviewed plan reaches prod.
- **Scope:** extend `infra-ci.yml`:
  - On PRs: `terragrunt plan` for affected stacks; a **masked** `terraform show` summary as a PR comment, plus an **Infracost** comment
  - Plan files stay in the encrypted state bucket (`plans/<sha>/`), **never** as GitHub artifacts (public repo: plans can contain secrets)
  - On merge to `main`: `apply` of the stored plan behind `infra-prod`; refuse if the plan is stale
  - CI only talks to AWS APIs; no `kubernetes`/`helm` providers anywhere in `infra/live/prod`
  - Required-check wiring that doesn't leave path-filtered checks pending (`changes → ci → result` job)
- **Acceptance criteria:**
  - [ ] A PR changing an instance size shows both the plan diff and the cost diff
  - [ ] A merge waits for approval in `infra-prod`; the run log holds no plan file or secret
- **Depends on:** P2-02
- **Runs on:** GitHub Actions + AWS
- **Output:** `.github/workflows/infra-ci.yml`

## P2-M2 Network

### P2-04: VPC module
- **Why:** the network design from diagram #1, as code, with no single-AZ failure point.
- **Scope:**
  - Pinned terraform-aws-modules `vpc` module, wrapped in our own thin module
  - 3 AZs; public `/24`, private-app `/20` and private-data `/24` subnets (CIDRs from the diagram)
  - **One NAT gateway per AZ**; private route tables point at their own AZ's NAT
  - **S3 gateway endpoint**; **interface endpoints** for ECR api, ECR dkr, STS, SQS and Secrets Manager (private DNS on, SG allowing 443 from VPC CIDRs only)
  - **ECR pull-through cache** rules for upstream registries (ADR-0004 D8)
  - Subnet tags for the AWS Load Balancer Controller (`kubernetes.io/role/elb`, `internal-elb`) and Karpenter discovery
  - VPC flow logs: documented toggle, off by default (cost)
- **Acceptance criteria:**
  - [ ] Infracost shows **three** NAT gateways and **five** interface endpoints
  - [ ] Checkov is clean (or each skip has a written reason)
- **Depends on:** P2-03
- **Runs on:** AWS (~$225/month for NAT + endpoints) — **needs your approval to apply**
- **Output:** `infra/modules/network/`, `infra/live/prod/network/`

## P2-M3 EKS + Karpenter

### P2-05: EKS cluster
- **Why:** the managed control plane and system nodes for the critical add-ons.
- **Scope:**
  - Pinned terraform-aws-modules `eks` module, wrapped in our own; newest Kubernetes version in **standard support**
  - **Private endpoint + public endpoint restricted to the owner's IP** (CI never calls the API; Argo CD pulls)
  - KMS envelope encryption of Kubernetes secrets; control-plane logs `api` + `audit`
  - Access entries: owner's SSO admin role only (no CI role)
  - Managed add-ons: `vpc-cni` (**prefix delegation** on, network policy support on), `coredns`, `kube-proxy`, `eks-pod-identity-agent`, `aws-ebs-csi-driver` (via Pod Identity)
  - System managed node group: **2× `t4g.large` on-demand across AZs**, tainted/labelled for critical add-ons; launch template with **IMDSv2 required, hop limit 1**
  - **CoreDNS (and other managed add-ons) tolerate the system taint via `configuration_values`**; the toleration list is documented for every Phase 3+ add-on chart
- **Acceptance criteria:**
  - [ ] `kubectl get nodes` (through SSO) shows 2 arm64 nodes in different AZs; CoreDNS is Running on them
  - [ ] Secrets are KMS-encrypted (`describe-cluster`); a pod can't reach IMDS
  - [ ] No access from a non-allow-listed IP
- **Depends on:** P2-04
- **Runs on:** AWS (~$175/month control plane + system nodes) — **needs your approval to apply**
- **Output:** `infra/modules/eks/`, `infra/live/prod/eks/`

### P2-06: Pod Identity pattern
- **Why:** each workload gets its own least-privilege AWS role, without any credentials in pods.
- **Scope:**
  - A small module `pod-identity-role` (role + policy + association for namespace/service account)
  - Used first by the EBS CSI driver and the Karpenter controller
- **Acceptance criteria:**
  - [ ] A test pod using the association calls `sts get-caller-identity` and gets the expected role
  - [ ] A pod without the association gets nothing (not even the node role, thanks to hop limit 1)
- **Depends on:** P2-05
- **Runs on:** AWS — **needs your approval to apply**
- **Output:** `infra/modules/pod-identity-role/`

### P2-07: Karpenter: AWS side and node design
- **Why:** right-sized autoscaling, with customer workloads on on-demand and only platform tooling on Spot (ADR-0004 D18).
- **Scope:**
  - Terraform: controller role (Pod Identity), node role + access entry, **interruption queue** (SQS + EventBridge rules for Spot interruption, rebalance, state change)
  - Manifests written now, applied by Argo CD in Phase 3 (Helm release, `EC2NodeClass`, NodePools):
    - `EC2NodeClass`: AL2023 arm64, **IMDSv2 hop limit 1**, gp3 root volume, tags `project=ledgerpay`; its security-group selector picks **the node SG that RDS/Redis trust**
    - NodePool `ledgerpay`: **on-demand** Graviton (`m7g`/`c7g`/`t4g`), consolidation `WhenEmpty`, CPU limit as cost cap
    - NodePool `platform`: Spot allowed with on-demand fallback, tainted for observability tooling, `WhenEmptyOrUnderutilized`
  - Proof run: install Karpenter by hand with the pinned chart, test, then uninstall (Argo CD owns it from Phase 3)
- **Acceptance criteria:**
  - [ ] Scaling a test `inflate` deployment launches an on-demand Graviton node in < 2 minutes; deleting it consolidates the node away
  - [ ] The node carries `project=ledgerpay`, hop limit 1 and the data-store-trusted SG
- **Depends on:** P2-06
- **Runs on:** AWS (nodes only while used) — **needs your approval to apply**
- **Output:** `infra/modules/karpenter/`, `infra/live/prod/karpenter/`, `gitops/platform/karpenter/` (draft, synced in Phase 3)

## P2-M4 Data

### P2-08: RDS PostgreSQL
- **Why:** the ledger database, managed, outside the cluster, and built to survive an AZ loss.
- **Scope:**
  - `db.t4g.micro` **Multi-AZ**, gp3 20 GB, storage encrypted (KMS)
  - **Deletion protection on**, automated backups **14 days + PITR**, final snapshot on delete
  - Private data subnets; SG allowing 5432 **only** from the node SG used by Karpenter and the system MNG
  - `rds.force_ssl=1`; **IAM database authentication** enabled (ADR-0004 D15)
  - **Master password managed by RDS in Secrets Manager with automatic rotation** (never in Terraform state)
  - Tagged `project=ledgerpay`, `ledgerpay/protected=true`
- **Acceptance criteria:**
  - [ ] A pod in the cluster connects with TLS; nothing outside the VPC can reach it
  - [ ] No password appears in Terraform state or outputs; `terraform destroy` of the stack is refused while deletion protection is on
- **Depends on:** P2-05
- **Runs on:** AWS (~$30/month) — **needs your approval to apply**
- **Output:** `infra/modules/rds/`, `infra/live/prod/rds/`

### P2-09: Per-service database provisioning design
- **Why:** each service gets its own database and roles, created by something that runs *inside* the VPC.
- **Scope:**
  - Design and document a Kubernetes Job (an Argo CD PreSync hook in Phase 3) that, using the RDS master secret, idempotently creates database `wallet`, a **migration role** (DDL) and an **app role** (DML), both granted `rds_iam`, so no application password exists (ADR-0004 D11, D15)
  - In this phase: the Pod Identity roles with `rds-db:connect` scoped to each DB user, secret naming `ledgerpay/<svc>/*`, plus a manual one-off run to prove it
  - Secrets Manager **recovery window**: prod secrets keep the default (7–30 days); secrets created by drill clusters use `recovery_window_in_days = 0` so a rebuild doesn't collide with a "scheduled for deletion" name
- **Out of scope:** automation through Argo CD (Phase 3)
- **Acceptance criteria:**
  - [ ] Running the Job twice is a no-op the second time
  - [ ] The app role can't run DDL or access other databases; it logs in with a 15-minute IAM token
- **Depends on:** P2-08
- **Runs on:** AWS — **needs your approval to apply**
- **Output:** `docs/runbooks/db-provisioning.md`, `infra/live/prod/rds/`

## P2-M5 Operations and cost safety

### P2-10: `make up` / `make destroy` for drill clusters
- **Why:** the DR drill (Phase 7) and load tests need a short-lived copy of production built from the same code. Prod itself is never destroyed by this tooling.
- **Scope:**
  - `make up DRILL=<name>`: `terragrunt run-all apply` with the drill stack name and state key (P2-01), smaller sizes allowed, deletion protection off; print elapsed time
  - `make destroy DRILL=<name>`, in this order (refuses without `DRILL`, and refuses any stack tagged `ledgerpay/protected=true`):
    1. Delete the Argo CD root app (cascade) so self-heal stops recreating things
    2. Wait until NLBs and their SGs are gone
    3. Delete NodePools and wait for all NodeClaims to terminate
    4. `terragrunt run-all destroy`
    5. `cost-reaper report --drill <name>`
  - Both check the expected AWS account and SSO session
- **Acceptance criteria:**
  - [ ] A drill cluster comes up in < 30 minutes and down cleanly, three times in a row without manual fixes
  - [ ] Running `make destroy` without `DRILL`, or against prod state, does nothing
- **Depends on:** P2-07, P2-08, P2-12
- **Runs on:** local + AWS — **needs your approval for every run**
- **Output:** `Makefile`, `scripts/up.sh`, `scripts/destroy.sh`, `docs/runbooks/drill-cluster.md`

### P2-11: Scheduled drift detection
- **Why:** prod runs 24/7, so a console change or a failed apply must be noticed, not discovered at the next PR. (Replaces the nightly destroy from ADR-0002.)
- **Scope:**
  - Scheduled workflow (e.g. 02:00 IST) running `terragrunt run-all plan -detailed-exitcode` with the **plan role** (read-only)
  - Exit code 2 → opens or updates a `drift` GitHub issue with the masked summary, and alerts (email now, Slack once Alertmanager exists)
  - `workflow_dispatch` for manual runs
- **Acceptance criteria:**
  - [ ] A deliberate console change (e.g. a tag edit) is reported the next morning; reverting it closes the loop
- **Depends on:** P2-03
- **Runs on:** GitHub Actions + AWS (read-only)
- **Output:** `.github/workflows/drift-detection.yml`

### P2-12: cost-reaper: discovery and report
- **Why:** find orphaned or leaked resources: what a drill destroy missed, and what drifts loose in prod ([design](../../tools/cost-reaper/README.md)).
- **Scope:**
  - Python package with a Typer CLI (`report`, with `--drill <name>` or `--account-wide`)
  - Discovery through the tagging API and EC2/ELBv2/EBS APIs: unattached EBS volumes and EIPs, orphaned ENIs/NLBs/SGs, old snapshots, untagged resources
  - Cost estimate from a price table; table and JSON output; exit codes 0/1/2
  - pytest + moto tests; ruff, mypy; its own CI workflow with the service gates
  - Weekly scheduled `report` against the prod account (read-only role), results to a GitHub issue
- **Acceptance criteria:**
  - [ ] Moto tests plant one of each leak type, and all are reported with costs
  - [ ] Coverage ≥ 85%
- **Depends on:** P2-01
- **Runs on:** local + GitHub Actions
- **Output:** `tools/cost-reaper/`, `.github/workflows/cost-reaper.yml`

### P2-13: cost-reaper: apply and safety rules
- **Why:** safe cleanup of drill leftovers, with prod out of reach by design.
- **Scope:**
  - `apply` with dependency-ordered deletion, **only** for resources tagged `ledgerpay/drill=<name>`
  - **Never** touches `ledgerpay/protected=true` or anything without the drill tag; refuses while the drill cluster is `ACTIVE`
  - Structured audit log; summary to the drift/cost issue (Slack later)
  - Dedicated IAM role whose delete permissions are conditioned on the drill tag
- **Acceptance criteria:**
  - [ ] Tests prove that protected, prod and other-project resources are never deleted
  - [ ] Against real AWS: a deliberately leaked, drill-tagged EBS volume is found and deleted
- **Depends on:** P2-12
- **Runs on:** local + AWS — **needs your approval for the real-AWS test**
- **Output:** `tools/cost-reaper/`, `infra/bootstrap/`

### P2-14: Renovate
- **Why:** pinned versions stay current; for an always-on cluster, patching is routine work (ADR-0004 consequences).
- **Scope:**
  - `renovate.json` covering Terraform providers and modules, GitHub Actions (by SHA), Docker base-image digests, Helm charts and Maven
  - Grouped, weekly schedule; major versions and EKS/add-on versions need manual review
- **Acceptance criteria:**
  - [ ] The first Renovate PRs pass CI and are readable (grouped, with changelogs)
- **Depends on:** Phase 1 CI
- **Runs on:** GitHub (Renovate GitHub App, free)
- **Output:** `renovate.json`

## P2-M6 Wrap-up

### P2-15: Phase 2 wrap-up
- **Scope:**
  - Update diagram #1 from "target" to "built", fixing any differences
  - Record measured drill `up`/`destroy` times and the real prod $/month against the Infracost estimate
  - Runbooks: drill cluster, drift response, DB provisioning
  - README status; retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria ticked, with links to evidence
- **Depends on:** all of the above
- **Output:** `docs/architecture/`, `docs/runbooks/`, `docs/plan/phase-2.md`

---

## Cost of Phase 2

Always-on, ap-south-1 list prices, from ADR-0004; confirm with Infracost before each apply. No NLB, workload or platform nodes yet (those arrive in Phases 3–5).

| Item | ~USD/month |
|---|---|
| EKS control plane | 73 |
| NAT gateways ×3 (+ data) | ~100 |
| Interface endpoints (5 services × 3 AZs) | ~125 |
| System nodes 2× t4g.large | ~100 |
| RDS Multi-AZ `db.t4g.micro` + backups | ~30 |
| Karpenter test nodes, S3, EBS, CloudWatch (audit logs), Secrets Manager, public IPv4 | ~20 |
| **Phase 2 total** | **~$450** |
| Drill cluster (per run, a few hours) | ~$1–3 |

**Before the first prod apply:** raise the AWS Budget from the Phase 1 amount (~$10) to about **$500**, keep alerts at 50 / 80 / 100% actual and 100% forecast, and turn on Cost Anomaly Detection (P2-02). A Compute Savings Plan is deferred until usage is stable (ADR-0004).
