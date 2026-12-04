# Phase 5: Observability

> **ID key:** **P** = Phase, **M** = Milestone. `P5-M2` = Phase 5, Milestone 2 · `P5-07` = Phase 5, task 07.

> **Status: draft.** Written ahead of time. Review and adjust it at the end of Phase 4, before starting. Follows [ADR-0004](../adr/0004-single-always-on-production-environment.md): one always-on `prod` environment, app namespace `ledgerpay`.

**Goal:** metrics, logs and traces are all connected. From a spike on a Grafana panel you click into the exact failing trace in Tempo, and from that span into its log lines in Loki. SLOs are code, and their burn-rate alerts reach Slack with a runbook link. Because production persists, 30-day SLOs and error budgets are real numbers, not a demo.

**Exit criteria:**

- [ ] Click path works: error spike (exemplar) → Tempo trace → Loki logs for that `trace_id`
- [ ] A global fault on top-ups fires a **burn-rate** alert in Slack, with a working runbook link
- [ ] Every dashboard, alert and SLO is in Git; nothing is created by hand in the Grafana UI
- [ ] Retention is enforced: metrics 15 days on a gp3 PVC, logs and traces 30 days in S3; the stack's memory and CPU footprint is measured and documented
- [ ] A trace crosses the gateway and every service in the payment path with no gaps
- [ ] No email addresses or tokens in logs **or** traces (proven by a test)

## Milestones

| Milestone | Outcome | Tasks |
|---|---|---|
| [P5-M1 Metrics and dashboards](#p5-m1-metrics-and-dashboards) | Persistent Prometheus, Alertmanager, Grafana, dashboards as code | P5-01 – P5-03 |
| [P5-M2 Logs](#p5-m2-logs) | Fluent Bit → Loki, structured and PII-safe | P5-04 – P5-05 |
| [P5-M3 Traces and correlation](#p5-m3-traces-and-correlation) | OTel → Tempo, linked to metrics and logs | P5-06 – P5-08 |
| [P5-M4 SLOs, alerts and runbooks](#p5-m4-slos-alerts-and-runbooks) | Sloth SLOs, burn-rate alerts, runbooks, Kiali | P5-09 – P5-11 |
| [P5-M5 Wrap-up](#p5-m5-wrap-up) | Diagram #6, ADR-0008 | P5-12 |

---

## P5-M1 Metrics and dashboards

### P5-01: Full kube-prometheus-stack
- **Why:** the base for everything else in this phase, and for the canary analysis already running since Phase 4.
- **Scope:**
  - Expand the Phase 4 install with Alertmanager (Slack receiver; webhook via ESO) and Grafana (HTTPS behind the Istio gateway, anonymous access off, GitHub OAuth restricted with `allowed_organizations` or a user allow-list)
  - Prometheus on a **gp3 PVC**, **15-day retention** plus a size cap; runs on the `platform` NodePool
  - **Exemplar storage** and the **remote-write receiver** enabled (Tempo span metrics land here, P5-06)
  - **Istio metric merging disabled** (`enablePrometheusMerge: false`): merging drops app exemplars, so apps are scraped directly
  - Scraping under STRICT mTLS: Envoy stats via `PodMonitor` on 15020; app metrics on their own metrics port with a **port-level PERMISSIVE** `PeerAuthentication`; NetworkPolicy allows `monitoring` → those ports
  - `ServiceMonitor`/`PodMonitor` for every service, Istio, Argo CD, Argo Rollouts and Karpenter
- **Acceptance criteria:**
  - [ ] All targets are `UP`; app metrics expose exemplars (`curl -H 'Accept: application/openmetrics-text'`)
  - [ ] A test alert reaches Slack
  - [ ] A GitHub user outside the allow-list can't log in to Grafana
  - [ ] Deleting the Prometheus pod keeps its data (PVC reattached)
- **Depends on:** Phase 4
- **Runs on:** prod cluster (EBS volume, ~$5/month)
- **Output:** `gitops/platform/monitoring/`

### P5-02: Dashboards as code
- **Scope:**
  - Provisioned through the Grafana sidecar from ConfigMaps under `gitops/platform/monitoring/dashboards/`
  - Dashboards: service RED (one template for all services), payment path overview (transfers and top-ups), Istio golden signals, cluster/Karpenter capacity (on-demand vs Spot), Argo Rollouts
- **Acceptance criteria:**
  - [ ] Deleting Grafana's storage and resyncing brings back every dashboard
- **Depends on:** P5-01
- **Output:** `gitops/platform/monitoring/dashboards/`

### P5-03: Business metrics
- **Why:** platform metrics alone don't tell you whether payments work.
- **Scope:**
  - Counters/histograms such as `ledgerpay_transfers_total{outcome}`, `ledgerpay_topups_total{outcome}`, `ledgerpay_fraud_decisions_total{decision}`, `ledgerpay_ledger_entries_total`, plus a business panel
  - **Synthetic k6 traffic in prod is excluded from business metrics:** the synthetic user is flagged and recorded with `synthetic="true"`; business panels filter it out. SLIs still count it (it exercises the real path)
- **Acceptance criteria:**
  - [ ] The panels match a set of manual transfers; a synthetic smoke run doesn't move them
- **Depends on:** P5-02
- **Output:** `services/*`, dashboards

## P5-M2 Logs

### P5-04: Loki + Fluent Bit
- **Scope:**
  - Loki **SingleBinary** on S3 (Pod Identity role); chart caches, canary and minio **off** (defaults ask for ~8 GiB)
  - S3 bucket with a **30-day lifecycle rule**, matching Loki's compactor retention
  - Fluent Bit DaemonSet parsing the JSON logs (tolerates system-node taints)
  - Low-cardinality labels (`namespace`, `service`, `level`); `trace_id` kept as structured metadata, not a label
- **Acceptance criteria:**
  - [ ] `{service="transfer-service"} | json | level="error"` works in Grafana
  - [ ] Loki's memory stays within its documented limit for a week
- **Depends on:** P5-01
- **Runs on:** AWS (S3 bucket, cents) — **needs your approval to apply**
- **Output:** `gitops/platform/logging/`, `infra/live/prod/observability-buckets/`

### P5-05: Log and trace hygiene
- **Scope:**
  - Never log tokens, passwords or full emails (masked); log levels configurable by env
  - Semgrep rule + Fluent Bit filter as a second line of defence for logs
  - **Traces too:** OTel Collector redaction/transform processor drops or masks `email`, `authorization`, token-like attributes and query strings; no email in URLs (lookups go in a POST body)
- **Acceptance criteria:**
  - [ ] A test that logs a JWT is caught by the Semgrep rule in CI
  - [ ] A span carrying an email attribute arrives in Tempo masked
- **Depends on:** P5-04, P5-06
- **Output:** `.semgrep/`, `gitops/platform/logging/`, `gitops/platform/tracing/`

## P5-M3 Traces and correlation

### P5-06: OTel Collector + Tempo
- **Scope:**
  - Istio `Telemetry` resource sends gateway and sidecar spans to the Collector (Istio's default is 1%; the mesh samples 100% and the Collector decides)
  - Collector (Deployment): OTLP in, redaction (P5-05), **tail sampling**: keep errors, keep slow requests (> 800 ms), 10% baseline; export to Tempo. Tail sampling needs all spans of a trace on one instance: a single replica, or the load-balancing exporter by `trace_id` if scaled
  - While traffic is tiny, keeping 100% is an option; documented with the switch point
  - Tempo monolithic on S3, **30-day retention** (compactor + bucket lifecycle)
  - Tempo **metrics-generator** (span metrics, service graph) remote-writes to Prometheus with exemplars
- **Acceptance criteria:**
  - [ ] Traces from all services and the ingress gateway appear in Tempo
  - [ ] An error trace is always kept; a fast success is kept about 10% of the time
- **Depends on:** P5-01
- **Runs on:** AWS (S3 bucket, cents) — **needs your approval to apply**
- **Output:** `gitops/platform/tracing/`, `infra/live/prod/observability-buckets/`

### P5-07: Instrumentation and exemplars across all services
- **Scope:**
  - Java: Spring Boot Micrometer Tracing + OTel exporter (D5, from Phase 1); exemplars on histograms natively
  - Go, Python, Node.js: OTel SDKs; **manual exemplars** on latency histograms, attached only for sampled spans
  - W3C `traceparent` propagated on every outbound call; spans for DB and Redis calls
  - Known limit: tail sampling can drop a baseline trace an exemplar points to; error and slow exemplars always resolve
- **Acceptance criteria:**
  - [ ] One transfer produces **one** trace: gateway → transfer → fraud → wallet
  - [ ] One top-up produces one trace that includes `bank-gateway-mock`
- **Depends on:** P5-06
- **Output:** `services/*`

### P5-08: Correlation wiring
- **Why:** the headline feature of the observability stack.
- **Scope:** Grafana datasources:
  - Prometheus exemplars → Tempo (app histograms and Tempo span metrics)
  - Tempo trace-to-logs → Loki (by `trace_id`)
  - Loki derived field `trace_id` → Tempo
  - Tempo service graph / trace-to-metrics
- **Acceptance criteria:**
  - [ ] A screen recording of the click path, metric → trace → logs, saved for the README
- **Depends on:** P5-04, P5-07
- **Output:** `gitops/platform/monitoring/`

## P5-M4 SLOs, alerts and runbooks

### P5-09: SLOs with Sloth
- **Why:** prod persists, so a 30-day error budget is meaningful and drives decisions.
- **Scope:**
  - SLIs from **app metrics** (route label; histogram has an **800 ms bucket**), not Istio metrics, which lack path labels
  - SLOs (D13): transfer availability 99.5% / 30 days, transfer latency 95% < 800 ms, **top-up** availability 99.5% / 30 days
  - Sloth specs → generated `PrometheusRule`s with multi-window, multi-burn-rate alerts; every spec carries a `runbook_url` annotation
  - SLO dashboard with remaining error budget
- **Acceptance criteria:**
  - [ ] A global top-up fault at ~30% errors fires the fast-burn alert within ~15 minutes (bounded by the 1-hour window)
- **Depends on:** P5-01, P5-07
- **Output:** `gitops/platform/slos/`

### P5-10: Alert rules + runbooks
- **Scope:**
  - Platform alerts: pod crash-looping, node pressure, Karpenter errors, Argo CD out of sync, cert expiry, PVC filling
  - **Every alert carries a `runbook_url` annotation**, with one runbook per alert in `docs/runbooks/`
  - The SQS DLQ alert is **not** a Prometheus rule: it stays CloudWatch → SNS with the runbook URL in the alarm description (P7-01)
- **Acceptance criteria:**
  - [ ] A CI check fails if any `PrometheusRule` or Sloth spec lacks a `runbook_url` or its runbook file is missing
- **Depends on:** P5-09
- **Output:** `gitops/platform/monitoring/rules/`, `docs/runbooks/`

### P5-11: Kiali
- **Scope:** Kiali via Argo CD, using Prometheus; view-only; **not exposed on the gateway**: reached with `kubectl port-forward`, or through Argo CD's Dex as the OIDC provider
- **Acceptance criteria:**
  - [ ] The service graph shows the payment path, with mTLS padlocks
  - [ ] Kiali has no public route
- **Depends on:** P5-01
- **Output:** `gitops/platform/kiali/`

## P5-M5 Wrap-up

### P5-12: Phase 5 wrap-up
- **Scope:**
  - **Diagram #6, observability and correlation** (including exemplar sources and tail sampling)
  - ADR-0008 "Observability stack instead of ELK / Datadog; exemplar sources"
  - Footprint and monthly cost table; README GIF of the click path; retrospective
- **Acceptance criteria:**
  - [ ] All exit criteria ticked, with evidence
- **Output:** `docs/architecture/`, `docs/adr/`, `README.md`

---

## Cost of Phase 5

Always-on monthly deltas, inside ADR-0004's "workload + platform nodes" and "S3, EBS" lines.

| Item | ~USD/month |
|---|---|
| `platform` NodePool capacity for the stack (~4–6 GiB, Spot) | ~+20–30 |
| gp3 PVC for Prometheus (~50 GiB) | ~+5 |
| S3 for Loki/Tempo (30-day expiry) | ~+1–3 |
| **Phase 5 total** | **~+25–40** |
