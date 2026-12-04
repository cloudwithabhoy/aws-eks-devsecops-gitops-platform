# Phase 3: GitOps

> **ID key:** **P** = Phase, **M** = Milestone. `P3-M2` = Phase 3, Milestone 2 · `P3-06` = Phase 3, task 06.

> **Status: draft.** Written ahead of time and revised for [ADR-0004](../adr/0004-single-always-on-production-environment.md) (one always-on `prod` environment). Review and adjust it at the end of Phase 2, before starting.

**Goal:** Git is the only way to change what runs in production. A merge to a service makes CI open a deploy PR that bumps the **image digest** in `gitops/apps/<svc>/values.yaml`; the owner approves it as a code owner (the release gate, [D10](../adr/0004-single-always-on-production-environment.md)); Argo CD syncs it. Rollback is a bot-authored revert PR. Nobody runs `kubectl apply`, and CI never touches the cluster.

There is one environment and one application namespace, `ledgerpay`. There is no staging and no promotion between environments: testing happens before the deploy PR (CI, and the pre-prod gate added in Phase 4) and in production as a canary (Phase 4). Until Phase 4, a release is a plain rolling update.

**Exit criteria:**

- [ ] From an empty cluster, `make cluster-bootstrap` is the only manual step: Argo CD installs itself, Karpenter and every add-on, and all apps reach Synced/Healthy
- [ ] A merge to `wallet-service` produces a bot PR with the new digest; after the owner's approval it runs in `ledgerpay` with **no `kubectl`**
- [ ] A deploy PR can't merge without code-owner approval and a green `gitops-ci` result; nothing under `gitops/apps/` can be pushed directly
- [ ] A bot-authored revert PR rolls a release back to the previous digest
- [ ] Argo CD login is GitHub SSO for the allow-listed owner only; the local admin is disabled; any other GitHub user sees nothing
- [ ] Nothing secret is in Git; `wallet-service` reaches RDS with **IAM authentication** (no application DB password exists)
- [ ] GitOps CI rejects a manifest that breaks policy (no limits, tag without digest, root user)

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P3-M1 Charts and local loop](#p3-m1-charts-and-local-loop) | Library chart, versioned in ECR, testable on kind for free | P3-01 – P3-04 |
| [P3-M2 Argo CD](#p3-m2-argo-cd) | `make cluster-bootstrap`, self-managed Argo CD installing every add-on, ApplicationSet, hardening | P3-05 – P3-07 |
| [P3-M3 First real deployment](#p3-m3-first-real-deployment) | wallet-service in production with ESO, IAM DB auth and migrations | P3-08 – P3-11 |
| [P3-M4 Release flow](#p3-m4-release-flow) | Bot deploy PRs, code-owner release gate, GitOps CI | P3-12 – P3-14 |
| [P3-M5 Wrap-up](#p3-m5-wrap-up) | Diagram #3, runbooks, ADR-0005 | P3-15 |

---

## P3-M1 Charts and local loop

### P3-01: kind cluster for local GitOps
- **Why:** develop charts, Argo CD config and policies for free before touching production.
- **Scope:**
  - `kind` config (1 control plane + 1 worker) and `make kind-up` / `make kind-down`
  - Images built locally and loaded with `kind load`
- **Acceptance criteria:**
  - [ ] `make kind-up` gives a working cluster in < 2 minutes
- **Depends on:** —
- **Runs on:** local ($0)
- **Output:** `local/kind.yaml`, `Makefile`

### P3-02: Helm library chart `ledgerpay-lib`
- **Why:** every service gets the same hardened deployment from one place.
- **Scope:** named templates for:
  - Deployment with a restricted security context: non-root, read-only root filesystem, all capabilities dropped, seccomp `RuntimeDefault`
  - Liveness, readiness and startup probes on `/healthz` / `/readyz`
  - **Required** resources; image rendered as `repository@digest` (the tag is kept only as a label for humans)
  - Service (public port, plus a separate internal port when the service has `/internal/*` routes), ServiceAccount, PodDisruptionBudget, HPA
  - Scheduling for production: at least 2 replicas, topology spread across AZs, node selector for the `ledgerpay` NodePool (on-demand, [D18](../adr/0004-single-always-on-production-environment.md))
  - `ExternalSecret` and PreSync hook Job templates (used by P3-09 and P3-10)
  - Prometheus scrape annotations (ServiceMonitor arrives in Phase 5)
  - `values.schema.json` that **fails rendering** if limits, probes or the image digest are missing
- **Acceptance criteria:**
  - [ ] `helm template` for a minimal values file produces manifests that pass `trivy config` with no HIGH findings
  - [ ] Missing `resources` or `image.digest` fails the render
- **Depends on:** —
- **Runs on:** local
- **Output:** `charts/ledgerpay-lib/`

### P3-03: Publish the chart to ECR (OCI), with pull paths
- **Why:** services depend on a **versioned** chart, not copied templates. The ECR repository is private, so every consumer needs a way to pull it.
- **Scope:**
  - ECR repository `charts/ledgerpay-lib` (added in `infra/bootstrap`)
  - Workflow that runs on tag `charts/ledgerpay-lib/vX.Y.Z`, then lints, packages and pushes via OIDC (its own role, trusted only for that workflow on tags)
  - Pull paths:
    - **gitops-ci:** a read-only role `ledgerpay-ci-chart-read` (OIDC, trusted only for `gitops-ci.yml`), `ecr:GetAuthorizationToken` + pull on the chart repository only
    - **kind / laptop:** `make chart-login` runs `helm registry login` with the owner's SSO session (token valid 12 hours)
    - **Argo CD:** an ESO-refreshed repository secret (P3-09)
  - Chart CHANGELOG
- **Acceptance criteria:**
  - [ ] `helm pull oci://<ecr>/charts/ledgerpay-lib --version 0.1.0` works locally and from `gitops-ci`
  - [ ] The read role can't push (proven)
- **Depends on:** P3-02
- **Runs on:** GitHub Actions + AWS (cents). **AWS apply needs your approval**
- **Output:** `.github/workflows/chart-release.yml`, `infra/bootstrap/`

### P3-04: wallet-service deployment config
- **Why:** the first application expressed as GitOps config.
- **Scope:**
  - `gitops/apps/wallet-service/` with a thin chart depending on a pinned `ledgerpay-lib` version
  - One `values.yaml` (no environment folders): replicas, resources, `image.tag` (git SHA) and `image.digest`, Auth0 issuer and audience, DB endpoint
  - A kind override file under `local/` for laptop testing (never read by Argo CD)
- **Acceptance criteria:**
  - [ ] Deploys on kind via `helm install` and reports Ready
- **Depends on:** P3-01, P3-03
- **Runs on:** local
- **Output:** `gitops/apps/wallet-service/`

## P3-M2 Argo CD

### P3-05: `make cluster-bootstrap`: Argo CD manages itself and installs every add-on
- **Why:** one manual step turns an empty cluster into a running platform, and CI never needs the Kubernetes API ([D6](../adr/0004-single-always-on-production-environment.md)). The same step rebuilds the cluster in a DR drill.
- **Scope:**
  - `make cluster-bootstrap` (one-time, run locally by the owner with SSO cluster access): `helm install` of a pinned Argo CD chart using `gitops/platform/argocd/values.yaml`, then applies the root `Application`. Terraform does not install Argo CD or Karpenter
  - **Argo CD manages itself:** a child `Application` for Argo CD points at the same values file, so upgrades are Git PRs. No repo credentials for Git (the repo is public)
  - Root `Application` (app-of-apps) over `gitops/platform/`; child apps for **Karpenter** (chart, NodePools and EC2NodeClass; its IAM role and SQS queue stay in Terraform), ESO, Metrics Server, namespaces and the rest
  - **Sync waves that really wait:** the `Application` health customisation in `argocd-cm`, so a wave waits for its child apps to be Healthy; the ApplicationSet (P3-06) is in the **last** wave
  - Child apps get sync `retry` with backoff; custom resources whose CRDs come from another app use `SkipDryRunOnMissingResource=true`; large CRDs use `ServerSideApply=true`
  - Argo CD and Karpenter run on the system nodes (tolerations, [D7](../adr/0004-single-always-on-production-environment.md)); 2 replicas of server and repo-server
- **Out of scope:** teardown order for drill clusters (Phase 2 `make destroy` deletes the root app first)
- **Acceptance criteria:**
  - [ ] After `make cluster-bootstrap`, the root app and its children are Synced/Healthy with no further manual step
  - [ ] A Git PR that bumps the Argo CD chart version is applied by Argo CD itself
  - [ ] Karpenter, installed by Argo CD, launches a node for a pending test pod
- **Depends on:** Phase 2 (EKS, Karpenter IAM + SQS, system nodes)
- **Runs on:** AWS (and kind for development). **Karpenter nodes cost money: needs your approval before the first sync on EKS**
- **Output:** `Makefile`, `gitops/platform/`

### P3-06: AppProjects + ApplicationSet
- **Why:** service apps are generated from folders, and permissions are scoped.
- **Scope:**
  - `AppProject`s: `platform` (platform namespaces) and `ledgerpay` (only the `ledgerpay` namespace, only this repo and our ECR chart repository, no cluster-scoped resources)
  - `ApplicationSet` with a git directory generator over `gitops/apps/*`, one app per service, named from `path.basename`
  - Automated sync with self-heal and prune; changes happen only through approved PRs (P3-13)
- **Acceptance criteria:**
  - [ ] Adding a `gitops/apps/x/` directory creates an app with no other changes
  - [ ] An app in the `ledgerpay` project can't deploy into `kube-system` or create a ClusterRole
- **Depends on:** P3-05, P3-09 (chart pull credentials)
- **Runs on:** AWS / kind
- **Output:** `gitops/platform/argocd/`

### P3-07: Argo CD hardening
- **Why:** the deployment tool is a high-value target in an always-on production cluster.
- **Scope:**
  - GitHub SSO through the built-in Dex (GitHub OAuth app; client secret via ESO from `platform/argocd/*`)
  - Local `admin` disabled
  - RBAC: `policy.default` **empty**; only the owner's GitHub login is mapped to `role:admin`; every other authenticated GitHub user gets nothing
  - Notifications to Slack on sync failure, health degraded and successful release (the release record)
  - Argo CD server reachable only by port-forward or SSO (no public route until Phase 4 decides otherwise)
- **Acceptance criteria:**
  - [ ] Admin login is impossible; the owner's SSO login works; another GitHub account sees no apps
  - [ ] A failed sync posts to Slack
- **Depends on:** P3-06, P3-09
- **Runs on:** AWS
- **Output:** `gitops/platform/argocd/`

## P3-M3 First real deployment

### P3-08: Application namespace and guardrails
- **Why:** the `ledgerpay` namespace is locked down and its footprint is capped.
- **Scope:**
  - Namespace `ledgerpay` with Pod Security Standards labels (`enforce: restricted`). Istio CNI (Phase 4) keeps injected pods compatible with `restricted`
  - `ResourceQuota` sized for 2 replicas per service, canary surge pods, hook Jobs and (from Phase 4) sidecar proxies
  - `LimitRange` with defaults and maximums
- **Acceptance criteria:**
  - [ ] A privileged pod is rejected by PSS
  - [ ] Exceeding the quota fails clearly
- **Depends on:** P3-06
- **Runs on:** AWS / kind
- **Output:** `gitops/platform/namespaces/`

### P3-09: External Secrets Operator + ECR chart credentials
- **Why:** secrets come from Secrets Manager and Git holds only references. ESO also keeps Argo CD's ECR credentials fresh (tokens expire after 12 hours).
- **Scope:**
  - ESO via Argo CD, on the system nodes, with a Pod Identity role
  - **No `ClusterSecretStore` for app secrets.** A `SecretStore` in `ledgerpay` assumes a role that reads only `ledgerpay/<svc>/*`; a `SecretStore` in `argocd` reads only `platform/argocd/*`
  - The Auth0 Terraform credentials live outside both prefixes (e.g. `ci/auth0-terraform`), so no store can read them
  - **ECR for Argo CD:** an `ECRAuthorizationToken` generator (role limited to `ecr:GetAuthorizationToken` + pull on `charts/*`) feeds an `ExternalSecret` that writes an Argo CD OCI repository secret (`argocd.argoproj.io/secret-type: repository`, `enableOCI: "true"`), refreshed every 6 hours
  - `ExternalSecret` templates in the library chart
- **Acceptance criteria:**
  - [ ] Rotating a secret value in Secrets Manager updates the Kubernetes Secret within the refresh interval
  - [ ] An `ExternalSecret` in `ledgerpay` for `ci/auth0-terraform` fails with access denied (proven)
  - [ ] Argo CD still pulls the chart 13 hours after bootstrap
  - [ ] `git grep` finds no secret values
- **Depends on:** P3-05
- **Runs on:** AWS (IAM roles, Pod Identity associations, secrets ~$0.40/secret/month). **AWS apply needs your approval**
- **Output:** `gitops/platform/external-secrets/`, `infra/live/prod/`, `charts/ledgerpay-lib/`

### P3-10: DB provisioning, IAM auth and migrations as PreSync hooks
- **Why:** schema changes go out *before* the new code, automatically, and no application DB password exists ([D11](../adr/0004-single-always-on-production-environment.md), [D15](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - **Provisioning Job** (PreSync, hook wave `-2`): idempotently creates the `wallet` database, a **migrator** role (DDL, owns the schema) and an **app** role (DML only via default privileges), both `LOGIN` and granted `rds_iam`. It reads the RDS-managed master secret through its own Pod Identity role (that secret only), so the master password never becomes a Kubernetes Secret
  - **ExternalSecret** for any remaining non-DB config (PreSync, hook wave `-1`), only if the service needs one
  - **Flyway Job** (PreSync, hook wave `0`): the service image in migrate-only mode, connecting as the migrator role with an IAM token
  - Pod Identity associations: migrator service account → `rds-db:connect` for the migrator user; app service account → the app user. The service uses the AWS Advanced JDBC Wrapper (15-minute tokens)
  - Jobs: deadline, backoff limit, `BeforeHookCreation` delete policy, and `sidecar.istio.io/inject: "false"` until Phase 4's native sidecars make injection safe for Jobs
  - **ADR-0010** expand/contract (N-1 compatible) migrations; **ADR-0011** RDS IAM authentication for services
- **Acceptance criteria:**
  - [ ] Fresh database: database, both roles and the schema are created on first sync
  - [ ] The app role can't run DDL (proven)
  - [ ] A failing migration blocks the rollout (proven)
- **Depends on:** P3-09, Phase 2 (RDS with IAM auth enabled)
- **Runs on:** AWS (IAM only). **AWS apply needs your approval**
- **Output:** `charts/ledgerpay-lib/`, `gitops/apps/wallet-service/`, `infra/live/prod/`, `docs/adr/0010-expand-contract-migrations.md`, `docs/adr/0011-rds-iam-auth-for-services.md`

### P3-11: wallet-service live in production
- **Why:** the first end-to-end deployment on EKS.
- **Scope:**
  - Synced through the ApplicationSet into `ledgerpay`; 2 replicas on on-demand Graviton nodes from the `ledgerpay` NodePool
  - Auth0 issuer and audience of the `ledgerpay-prod` tenant from values
  - Metrics Server installed (for HPA)
- **Acceptance criteria:**
  - [ ] Via port-forward, with an owner test token from the prod tenant (no password grant there): check the balance and post a ledger entry, as in the Phase 1 local test
  - [ ] Killing a pod is self-healed; draining a node keeps one replica serving (PDB)
- **Depends on:** P3-04, P3-10
- **Runs on:** AWS (one small on-demand node, see cost). **Needs your approval**
- **Output:** `gitops/`

## P3-M4 Release flow

### P3-12: CI bot deploy PR (golden pipeline stage 11)
- **Why:** CI never deploys; it proposes a change to Git and a human approves it ([D10](../adr/0004-single-always-on-production-environment.md)).
- **Scope:**
  - GitHub App `ledgerpay-bot` with contents + pull-request permissions on this repo only: short-lived installation tokens, no personal token
  - The App private key is a secret of a `gitops-release` **Environment** whose deployment branches are `main` only, so no branch workflow can mint a bot token. The thin caller passes its inputs and secrets **explicitly** to `service-ci.yml` (no `secrets: inherit`); the bot job declares the environment
  - After scan, sign and push on `main`, the bot opens a PR setting `image.tag` (git SHA) and `image.digest` in `gitops/apps/<svc>/values.yaml`. The PR body has the commit, scan summary, signature and SBOM references, and any migration files in the release
  - One open deploy PR per service: a newer one closes the older
  - **No auto-merge.** Bot PRs to `gitops/` don't retrigger service CI (path filters)
- **Acceptance criteria:**
  - [ ] Merge to the service → bot PR with the new digest, and `gitops-ci` runs on it
  - [ ] A workflow on a non-`main` branch can't read the App key (proven)
- **Depends on:** P3-06, P3-14
- **Runs on:** GitHub Actions
- **Output:** `.github/workflows/service-ci.yml`, `.github/workflows/wallet-service.yml`

### P3-13: Release approval gate
- **Why:** the approved deploy PR is the release gate and the change record. GitHub enforces code-owner review at merge time; Environments can't gate a merge.
- **Scope:**
  - `CODEOWNERS`: `/gitops/apps/` owned by the owner
  - Ruleset on `main`: **require code-owner review** (1 approval, stale approvals dismissed), required check `gitops-ci / result`, branch must be **up to date** (strict)
  - Deploy PRs are bot-authored, so the owner can approve them (GitHub forbids approving your own PR)
  - `bot-pr-update.yml` on push to `main`: runs `gh pr update-branch` on open bot PRs, so the strict rule doesn't leave them stale
  - **Rollback = bot-authored revert PR:** `revert.yml` (`workflow_dispatch`: service) opens a PR restoring the previous digest; it goes through the same approval
  - Owner-authored config changes under `gitops/apps/` (replicas, resources): ruleset bypass in "pull requests only" mode, visible on the PR. The missing second approver (two-person rule) is a documented gap
- **Acceptance criteria:**
  - [ ] A deploy PR can't merge without the owner's approval and a green check
  - [ ] After merge, production runs the exact digest from the PR
  - [ ] A revert PR restores the previous digest
- **Depends on:** P3-12
- **Runs on:** GitHub
- **Output:** `.github/CODEOWNERS`, `.github/workflows/bot-pr-update.yml`, `.github/workflows/revert.yml`, `docs/runbooks/github-repo-settings.md`

### P3-14: GitOps CI
- **Why:** catch bad manifests before Argo CD ever sees them.
- **Scope:** `gitops-ci.yml` on every PR, with **no trigger-level path filter** so the required check never stays pending:
  - `changes` job (paths `gitops/**`, `charts/**`, `policy/**`) → `ci` job (skipped when nothing changed) → `result` job (always runs; the single required check)
  - Pulls the chart with the read-only role (P3-03)
  - `helm lint`; render every app in `gitops/apps/*`
  - **Trivy config** on the rendered output
  - **Conftest** policies (`policy/`): image by digest from our ECR, resources set, probes present, non-root, no `hostPath`, hook Jobs have a deadline and no plain sidecar injection
- **Acceptance criteria:**
  - [ ] Each policy is proven to fail once on a bad example
  - [ ] A docs-only PR is mergeable (`result` passes with `ci` skipped)
  - [ ] Runs in < 3 minutes
- **Depends on:** P3-03, P3-04
- **Runs on:** GitHub Actions
- **Output:** `.github/workflows/gitops-ci.yml`, `policy/`

## P3-M5 Wrap-up

### P3-15: Phase 3 wrap-up
- **Scope:**
  - **Diagram #3, CD/GitOps and release flow** (Mermaid): bootstrap, sync waves, ESO token refresh, bot PR, approval, sync
  - Runbooks: "release a service", "roll back", "Argo CD app out of sync", "rebuild with `make cluster-bootstrap`"
  - **ADR-0005** release flow: signature gate, approved deploy PR, canary in production (canary part completed in Phase 4)
  - README status; retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria ticked, with evidence
- **Output:** `docs/architecture/`, `docs/runbooks/`, `docs/adr/0005-release-flow.md`

---

## Cost of Phase 3

Always-on, ap-south-1 list prices, estimates; confirm with Infracost. Argo CD, ESO and Metrics Server fit on the existing system nodes; kind work is free.

| Item | ~USD/month |
|---|---|
| Phase 2 baseline (EKS, 3 NAT, interface endpoints, 2 system nodes, RDS Multi-AZ, S3/CloudWatch) | ~430–460 |
| Added: `ledgerpay` NodePool, one on-demand Graviton node for wallet-service | ~20–30 |
| Added: Secrets Manager entries, ECR chart storage | ~2–5 |
| **Running total after Phase 3** | **~455–495** |
