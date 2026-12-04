# Phase 6: Security hardening

> **ID key:** **P** = Phase, **M** = Milestone. `P6-M2` = Phase 6, Milestone 2 · `P6-05` = Phase 6, task 05.

> **Status: draft.** Written ahead of time. Review and adjust it at the end of Phase 5, before starting. Follows [ADR-0004](../adr/0004-single-always-on-production-environment.md): one always-on `prod` environment, app namespace `ledgerpay`.

**Goal:** defense in depth, with every layer proven by a test that **tries to break it**. The cluster only admits signed, compliant images from our ECR. Pods can only reach what they're allowed to. Suspicious runtime behaviour alerts within a minute. Security posture is measured over time.

**Exit criteria:**

- [ ] An image from outside our ECR (including its pull-through cache) is rejected in every namespace; an **unsigned** `ledgerpay/*` image, or one signed by another service's workflow, is rejected
- [ ] A privileged pod, a pod without limits, a `latest`-tagged image and an app container running as uid 1337 are each rejected
- [ ] With Istio bypassed, NetworkPolicies limit each pod to its call-matrix peers, DNS, istiod, the data stores, the VPC endpoints and the Pod Identity agent; only JWT-verifying pods reach the internet, on 443
- [ ] At L7, Istio `REGISTRY_ONLY` blocks any host not in a `ServiceEntry` (e.g. `example.com`); Auth0 still works
- [ ] A shell started in a container fires a Falco alert in Slack in < 1 minute
- [ ] No application DB password exists anywhere (RDS IAM auth)
- [ ] A Kubescape baseline score is recorded and improved, with remaining findings justified
- [ ] A threat model is written and each threat is mapped to a control or a documented accepted risk

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P6-M1 Admission control](#p6-m1-admission-control) | Kyverno policies and signature verification | P6-01 – P6-03 |
| [P6-M2 Network isolation](#p6-m2-network-isolation) | Default-deny NetworkPolicies + egress control | P6-04 – P6-05 |
| [P6-M3 Runtime and posture](#p6-m3-runtime-and-posture) | Falco, Kubescape, IAM and secrets review | P6-06 – P6-09 |
| [P6-M4 Wrap-up](#p6-m4-wrap-up) | Threat model, diagram #5, ADR-0009 | P6-10 |

---

## P6-M1 Admission control

### P6-01: Kyverno + baseline policies
- **Scope:**
  - Kyverno via Argo CD, HA (3 admission replicas on system nodes); `failurePolicy: Fail` for `ledgerpay` and platform namespaces, with `kube-system` and `kyverno` excluded from the webhook so a Kyverno outage can't block recovery
  - Sync waves: Kyverno → policies → workloads, so nothing is admitted before its policies exist
  - Policies: disallow privileged / host namespaces / `hostPath`; require requests and limits; disallow the `latest` tag; require probes in `ledgerpay`; block `runAsUser: 1337` for app containers (Envoy's uid)
  - **Registry restriction: our ECR, including the pull-through cache (D8), in every namespace**, platform namespaces included; the only exception is EKS managed add-on images from AWS-owned ECR in `kube-system`, written down. The DB-provisioning Job image is checked too
  - Every policy starts in **Audit** and moves to **Enforce** once its policy reports are clean
- **Acceptance criteria:**
  - [ ] Policy reports are clean for all running workloads
  - [ ] In Enforce, each policy rejects a matching bad manifest (tests kept in `policy/kyverno-tests/` and run in CI with the Kyverno CLI)
- **Depends on:** Phase 3, Phase 2 (pull-through cache)
- **Output:** `gitops/platform/kyverno/`, `policy/kyverno-tests/`

### P6-02: Image signature verification
- **Why:** closes the supply chain. Only images signed by **that service's** CI on `main` can run.
- **Scope:**
  - Kyverno `verifyImages` scoped to `imageReferences: <account>.dkr.ecr.<region>.amazonaws.com/ledgerpay/*` (upstream images are covered by the registry rule, not signatures)
  - Cosign keyless: issuer `token.actions.githubusercontent.com`; identity pinned **per service** by certificate claims: Build Config URI = the service's caller workflow on `refs/heads/main`, trigger `push`, repository = this repo
  - Require the SBOM attestation, with the predicate type pinned to what Syft emits in CI
  - `mutateDigest: false`, `verifyDigest: true`: manifests already carry digests from the deploy PR, so Argo CD never fights a mutation
  - Kyverno reads ECR through Pod Identity
  - Autogen doesn't cover Argo `Rollout`: verification happens at Pod admission, so test that path explicitly
- **Acceptance criteria:**
  - [ ] An image pushed to ECR **without** a signature is rejected
  - [ ] An image signed by another service's workflow is rejected
  - [ ] An unsigned image shipped as a canary: canary pods are rejected, the Rollout aborts, stable keeps serving
  - [ ] A normal release passes
- **Depends on:** P6-01
- **Output:** `gitops/platform/kyverno/`

### P6-03: Pod Security Standards everywhere
- **Scope:** `restricted` enforced on `ledgerpay` (works because Istio CNI removed `NET_ADMIN` from pods, P4-08); `baseline` or `restricted` on platform namespaces wherever add-ons allow it; documented exceptions (Falco, Istio CNI node agent, Chaos Mesh daemon in Phase 7)
- **Acceptance criteria:**
  - [ ] Every namespace has an explicit PSS level, and every exception has a written reason
- **Depends on:** P6-01
- **Output:** `gitops/platform/namespaces/`, `docs/security/pss-exceptions.md`

## P6-M2 Network isolation

### P6-04: Default-deny NetworkPolicies
- **Why:** L3 enforcement that holds even if a sidecar is bypassed (D14).
- **Scope:**
  - Enforced by VPC CNI native network policies (enabled in Phase 2), so no extra CNI
  - Default deny for ingress and egress in `ledgerpay`
  - Allow rules generated by the library chart from the same call-matrix values that drive the AuthorizationPolicies (one source of truth)
  - Explicit allows: DNS to CoreDNS; istiod (15012); Prometheus from `monitoring` on the metrics port and 15020; RDS/Redis on the data-subnet CIDRs; **AWS APIs via interface endpoints on 443 to the VPC CIDRs**; **Pod Identity agent `169.254.170.23/32:80`**
  - Internet: only pods that verify JWTs get `0.0.0.0/0:443` minus RFC 1918; NetworkPolicies can't match domain names, so P6-05 narrows this to Auth0 at L7
- **Acceptance criteria:**
  - [ ] Test pods prove allowed and denied paths **at the network layer**, with Istio bypassed
  - [ ] A non-JWT pod can't open any internet connection
- **Depends on:** Phase 4 AuthZ
- **Output:** `charts/ledgerpay-lib/`, `gitops/apps/*/`

### P6-05: Egress control
- **Scope:**
  - Istio `outboundTrafficPolicy: REGISTRY_ONLY`
  - `ServiceEntry`s: Auth0 tenant domain (TLS 443); RDS endpoint (TCP 5432); ElastiCache primary and reader endpoints (TCP 6379); regional SQS, STS and Secrets Manager names (resolve to the interface endpoints)
  - Pod Identity agent `169.254.170.23` excluded from sidecar capture
  - istiod egress to Auth0 allowed (istiod fetches JWKS, not the gateway)
- **Acceptance criteria:**
  - [ ] `curl https://example.com` from a service pod fails
  - [ ] Auth0 JWKS fetch still works
  - [ ] A transfer, a top-up and an SQS publish still succeed end to end
- **Depends on:** P6-04
- **Output:** `gitops/platform/istio/`

## P6-M3 Runtime and posture

### P6-06: Falco + Falcosidekick
- **Scope:**
  - Falco (modern eBPF) via Argo CD; Falcosidekick → Slack
  - Custom rules: shell in a container, unexpected outbound connection from `ledgerpay`, writes below `/etc`, read of service-account tokens by unexpected processes
  - Distroless images have no shell: the shell rule is proven with an **ephemeral debug container** (`kubectl debug`, image from our ECR) or the **k8saudit-eks** plugin alerting on `pods/exec`
  - The egress rule accounts for Envoy (uid 1337): app traffic leaves through the sidecar, so the rule flags any non-1337 process connecting out directly and Envoy connections to non-allow-listed destinations
  - Noise tuning documented
- **Acceptance criteria:**
  - [ ] A shell in an ephemeral debug container produces a Slack alert in < 1 minute
  - [ ] No false positives over 24 hours of normal production traffic
- **Depends on:** Phase 5 (Slack routing)
- **Output:** `gitops/platform/falco/`

### P6-07: Kubescape posture tracking
- **Scope:**
  - Kubescape CIS/NSA scans: in GitOps CI (rendered manifests; results kept as CI artifacts) and as an in-cluster scheduled scan
  - Score exported as metrics to the persistent Prometheus, with a Grafana trend panel; longer history from the CI artifacts
- **Acceptance criteria:**
  - [ ] Baseline score recorded; the top findings either fixed or justified in `docs/security/`
- **Depends on:** Phase 5
- **Output:** `.github/workflows/gitops-ci.yml`, `gitops/platform/kubescape/`, `docs/security/`

### P6-08: IAM least-privilege review
- **Scope:**
  - Review every role (CI roles and their OIDC `sub` claims, Pod Identity roles, cost-reaper role)
  - Tighten wildcard actions/resources; Checkov IAM checks enforced
  - **IMDS check:** IMDSv2 required with hop limit 1 on the node group and every `EC2NodeClass`, so pods can't fall back to the node role
  - Document each role's purpose and trust in `docs/security/iam-roles.md`
- **Acceptance criteria:**
  - [ ] No `*:*`; every wildcard has a written justification
  - [ ] A pod can't read credentials from IMDS
- **Depends on:** —
- **Runs on:** AWS (IAM changes, $0) — **needs your approval to apply**
- **Output:** `infra/`, `docs/security/iam-roles.md`

### P6-09: Secrets lifecycle
- **Why:** the best secret to rotate is one that doesn't exist (D15).
- **Scope:**
  - Prove **RDS IAM auth** for service DB users: no application DB password in Secrets Manager, ESO or pods; 15-minute tokens via Pod Identity
  - RDS master password: AWS-managed in Secrets Manager with **automatic rotation** enabled; used only by DB provisioning
  - Runbooks: Redis AUTH token rotation (ElastiCache `ROTATE` then `SET`, with the ESO refresh), Auth0 client secret rotation (Terraform client and web-app BFF client)
  - No Lambda (outside the approved stack)
- **Acceptance criteria:**
  - [ ] No application DB password exists anywhere
  - [ ] Rotating the master password during synthetic traffic causes no failed requests
  - [ ] Both runbooks dry-run once
- **Depends on:** Phase 3 (ESO, IAM auth)
- **Runs on:** AWS — **needs your approval** to enable rotation
- **Output:** `infra/`, `docs/runbooks/secret-rotation.md`

## P6-M4 Wrap-up

### P6-10: Threat model + Phase 6 wrap-up
- **Scope:**
  - Lightweight **STRIDE threat model** for the payment path, with each threat mapped to its control and the test that proves it
  - Includes: AuthZ principals namespace-scoped (`cluster.local/ns/ledgerpay/sa/<svc>`); uid 1337 blocked
  - Documented accepted risks: **single environment** (no staging, D10 single approver), **no WAF** (D19: Istio rate limits + Shield Standard only), the lost-notification window (no outbox)
  - **Diagram #5, security layers**
  - ADR-0009 "Registry policy, pull-through cache and admission rollout"
  - README status; retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria ticked, each linked to its failing-then-blocked test evidence
- **Output:** `docs/security/threat-model.md`, `docs/architecture/`, `docs/adr/`

---

## Cost of Phase 6

Always-on monthly deltas, consistent with ADR-0004.

| Item | ~USD/month |
|---|---|
| Kyverno (HA) + Falco DaemonSet + Kubescape: extra node capacity | ~+10–20 |
| Secrets Manager rotation, CloudWatch for the k8saudit-eks plugin (audit logs already on) | ~+1 |
| **Phase 6 total** | **~+10–20** |
