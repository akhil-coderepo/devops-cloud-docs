# Prometheus, Grafana, Loki & Alertmanager — EKS End-to-End

Monitoring and logging for **large EKS estates**: ~**12–13 clusters**, ~**20–30 namespaces** each. Install with **Helm**, dashboards per **environment/namespace**, alerts for higher envs via **Alertmanager**.

**Logging tool in this guide = Grafana Loki** (log aggregation). **Trivy** is unrelated (CVE/image scan) — see [`../trivy/`](../trivy/).

---

## Contents

- [1. Problem statement](#1-problem-statement)
- [2. Architecture for many clusters & namespaces](#2-architecture-for-many-clusters--namespaces)
- [3. Component roles](#3-component-roles)
- [4. Helm installation (per cluster)](#4-helm-installation-per-cluster)
- [5. Exposing Grafana — service types](#5-exposing-grafana--service-types)
- [6. Namespace / environment-specific dashboards](#6-namespace--environment-specific-dashboards)
- [7. Loki — logs in Grafana](#7-loki--logs-in-grafana)
- [8. Alertmanager — alerts for higher environments](#8-alertmanager--alerts-for-higher-environments)
- [9. Prometheus scrape model (ServiceMonitor)](#9-prometheus-scrape-model-servicemonitor)
- [10. Multi-cluster Grafana view](#10-multi-cluster-grafana-view)
- [10b. Huge setup: 5 accounts × ~12 clusters — one Grafana or many?](#10b-huge-setup-5-accounts--12-clusters--one-grafana-or-many)
- [11. Values layout in Git](#11-values-layout-in-git)
- [12. Operations checklist](#12-operations-checklist)
- [13. Troubleshooting](#13-troubleshooting)
- [14. Interview soundbite](#14-interview-soundbite)

---

## 1. Problem statement

| Without a stack | With Prometheus + Grafana + Loki + Alertmanager |
|-----------------|--------------------------------------------------|
| SSH/`kubectl logs` per pod | Central metrics + log search |
| No SLO/error burn visibility | Dashboards per NS/env |
| Outages discovered by users | Alerts to Slack/PagerDuty in prod/staging |
| 13 clusters × 30 NS = chaos | Repeatable **Helm** install + Git values per cluster |

**Goal:** Same observability pattern on every EKS cluster; **richer alerting** on higher environments; Grafana shows **env/namespace-specific** dashboards; logs via **Loki**.

---

## 2. Architecture for many clusters & namespaces

### Recommended pattern (practical AWS DevOps)

```text
Per EKS cluster (×12–13):
  ┌─ kube-prometheus-stack (Helm)
  │    Prometheus  (scrapes that cluster)
  │    Alertmanager (routes alerts; stricter in prod)
  │    Grafana     (local UI + datasources)  OR  Grafana Agent only
  └─ Loki (+ Alloy/Promtail)  (logs for that cluster)

Optional central:
  Grafana (central) ── datasources ──▶ each cluster Prometheus / Loki
  or Thanos / Mimir / Cortex for long-term metrics
```

| Approach | Pros | Cons |
|----------|------|------|
| **Prometheus per cluster** (recommended start) | Blast radius, tenancy, simpler network | Many Grafana datasources or federation needed |
| Single global Prometheus | One place | Cross-VPC scrape hell, blast radius, scale limits |
| Thanos/Mimir sidecar | Global query + long retention | More ops |

**Namespaces (20–30):** Prometheus scrapes **cluster-wide** (or filtered by `ServiceMonitor` namespaces). You do **not** install a full Prometheus in every namespace. You **label** workloads and build **Grafana dashboards/folders** per NS/env.

---

## 3. Component roles

| Component | Job |
|-----------|-----|
| **Prometheus** | Pulls metrics (HTTP scrape); stores time series; evaluates **alert rules** |
| **Alertmanager** | Dedupes/groups/silences; sends to Slack, PagerDuty, email, SNS |
| **Grafana** | Dashboards + Explore (metrics & logs); alerting UI optional |
| **Loki** | Log aggregation (labels, not full-text index like ELK by default) |
| **Alloy / Promtail** | Ships pod/node logs → Loki |
| **node-exporter / kube-state-metrics** | Node + Kubernetes object metrics (bundled in kube-prometheus-stack) |

---

## 4. Helm installation (per cluster)

Install **once per cluster** (platform namespace), not once per app namespace.

### 4.1 Add repos

```bash
helm repo add prometheus-community https://prometheus-community.github.io/charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

kubectl create namespace monitoring
```

### 4.2 kube-prometheus-stack (Prometheus + Alertmanager + Grafana)

Create `values-monitoring-prod.yaml` (example — tune retention, storage, ingress):

```yaml
grafana:
  enabled: true
  adminPassword: "CHANGE_ME"   # use Secret / ExternalSecrets in real life
  service:
    type: ClusterIP            # prefer Ingress; see §5
  ingress:
    enabled: true
    ingressClassName: alb
    hosts:
      - grafana.prod.example.com
    annotations:
      kubernetes.io/ingress.class: alb
      alb.ingress.kubernetes.io/scheme: internal   # or internet-facing
      alb.ingress.kubernetes.io/target-type: ip
      alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS":443}]'
      alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...

prometheus:
  prometheusSpec:
    retention: 15d
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 100Gi

alertmanager:
  enabled: true
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: default
      group_by: ["alertname", "namespace", "cluster"]
      routes:
        - matchers:
            - severity="critical"
          receiver: pagerduty-prod
        - matchers:
            - severity="warning"
          receiver: slack-prod
    receivers:
      - name: default
        slack_configs:
          - api_url: https://hooks.slack.com/services/XXX
            channel: "#alerts-prod"
      - name: slack-prod
        slack_configs:
          - api_url: https://hooks.slack.com/services/XXX
            channel: "#alerts-prod"
      - name: pagerduty-prod
        pagerduty_configs:
          - routing_key: "YOUR_PD_KEY"

prometheus-node-exporter:
  enabled: true
kube-state-metrics:
  enabled: true
```

```bash
helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f values-monitoring-prod.yaml \
  --version 65.0.0   # pin a real chart version in your repo
```

Repeat per cluster with **cluster-specific** values (`cluster: prod-eus1`, ingress host, alert channels).

### 4.3 Loki (logging)

```bash
helm upgrade --install loki grafana/loki-stack \
  -n monitoring \
  -f values-loki.yaml
# Or modern: grafana/loki + grafana/alloy charts separately
```

Example Promtail/Alloy scrapes all namespaces’ pod logs and labels `namespace`, `pod`, `app`.

Add Loki datasource in Grafana (kube-prometheus-stack can auto-add; or configure):

```yaml
# grafana additional datasources via sidecar / values
```

### 4.4 Lower vs higher environments

| Env | Metrics stack | Alertmanager |
|-----|---------------|--------------|
| dev | Smaller retention, fewer replicas, Slack only optional | Quiet / disabled / low severity only |
| staging | Full scrape | Slack + optional page for critical |
| prod | HA Prometheus/Alertmanager if needed, longer retention | Slack + **PagerDuty/Opsgenie** + strict routes |

Same Helm chart; **different values files** per cluster/env.

---

## 5. Exposing Grafana — service types

You asked about **NodePort**. Use it only for **labs**. For real EKS:

| Service type | When |
|--------------|------|
| **ClusterIP** (default) | Best with **Ingress / AWS ALB Ingress Controller** — recommended |
| **LoadBalancer** | NLB/ELB per service — costly if many; OK for single Grafana |
| **NodePort** | Quick demo / bastion access; **not** ideal for 13 prod clusters (ports, security groups, no pretty DNS/TLS) |

**Recommended production expose:**

```text
User → (VPN or private) → ALB Ingress → Service ClusterIP → Grafana pods
```

```bash
# Lab only — NodePort
# in values:
# grafana.service.type: NodePort
# then: kubectl get svc -n monitoring
# open http://NODE_IP:NODE_PORT

# Prefer port-forward for break-glass:
kubectl -n monitoring port-forward svc/kube-prom-grafana 3000:80
```

**Do not** deploy a separate Grafana **NodePort in every namespace**. One Grafana per cluster (or one central Grafana) is enough; dashboards filter by namespace.

---

## 6. Namespace / environment-specific dashboards

**Target:** env- and namespace-specific views without installing Grafana 30 times.

### Pattern A — Grafana folders + variables (recommended)

1. Create folders: `Prod`, `Staging`, `Dev` or per-team.  
2. Dashboard variables: `cluster`, `namespace`, `workload`.  
3. PromQL uses variables:

```promql
sum(rate(http_requests_total{namespace="$namespace"}[5m])) by (pod)
```

4. Save dashboard under folder **Prod / payments**; default variable `namespace=payments`.

### Pattern B — provision dashboards via ConfigMap sidecar

kube-prometheus-stack Grafana can load dashboards from ConfigMaps labeled for the sidecar:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dash-payments-prod
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
data:
  payments.json: |
    { ... exported dashboard JSON with namespace variable ... }
```

Repeat ConfigMaps per critical namespace/env — still **one** Grafana.

### Pattern C — separate Grafana only if hard tenancy

Rare: dedicated Grafana for a regulated NS. Usually folders + RBAC in Grafana (Viewer per team) are enough.

### Environment-specific

- **Datasources** named `Prometheus-prod-eus1`, `Loki-prod-eus1`  
- Or one Grafana with many datasources (multi-cluster §10)  
- Folder **Prod-EUS1 / checkout-service** vs **Dev / checkout-service**

---

## 7. Loki — logs in Grafana

```text
Pods → Alloy/Promtail → Loki → Grafana Explore (LogQL)
```

**LogQL examples:**

```logql
{namespace="payments", app="payments-api"} |= "ERROR"
{namespace="payments"} | json | level="error"
```

Correlate: from a Prometheus panel → Explore logs with same `namespace`/`pod` labels.

**Retention:** configure Loki limits + object storage (S3) for production.

**Trivia/Trivy?** If someone said “Trivia” for logs, they mean **Loki**. Trivy does not replace Loki.

---

## 8. Alertmanager — alerts for higher environments

### Flow

```text
Prometheus rule fires → Alertmanager → group/dedup → receiver (Slack/PD)
                              ↓
                         silences / inhibition
```

### Example PrometheusRule (app alert)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payments-alerts
  namespace: payments
  labels:
    release: kube-prom    # must match Prometheus ruleSelector
spec:
  groups:
    - name: payments
      rules:
        - alert: PaymentsHighErrorRate
          expr: |
            sum(rate(http_requests_total{namespace="payments",status=~"5.."}[5m]))
              /
            sum(rate(http_requests_total{namespace="payments"}[5m])) > 0.05
          for: 10m
          labels:
            severity: critical
            env: prod
          annotations:
            summary: "High 5xx rate in payments"
```

### Higher-env strategy

| Env | Receivers |
|-----|-----------|
| dev | null / Slack `#alerts-dev` low urgency |
| staging | Slack + sample pages |
| prod | Slack `#alerts-prod` + **PagerDuty**; inhibit warnings when critical fires |

Use **matchers** on `severity`, `env`, `cluster` labels (inject `cluster` via external labels on Prometheus):

```yaml
prometheus:
  prometheusSpec:
    externalLabels:
      cluster: prod-eus1
      env: prod
```

Test:

```bash
# Force alert / use Alertmanager UI / amtool
kubectl -n monitoring port-forward svc/kube-prom-alertmanager 9093:9093
```

---

## 9. Prometheus scrape model (ServiceMonitor)

App in any of 30 namespaces exposes `/metrics`. Create:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payments-api
  namespace: payments
  labels:
    release: kube-prom
spec:
  selector:
    matchLabels:
      app: payments-api
  endpoints:
    - port: http
      path: /metrics
      interval: 30s
```

With `serviceMonitorSelectorNilUsesHelmValues: false`, Prometheus picks monitors across namespaces (ensure label selectors match your chart).

---

## 10. Multi-cluster Grafana view

**Option 1 — Grafana per cluster** (simplest ops): bookmark many URLs; same dashboards as code.

**Option 2 — Central Grafana** in a shared services account/cluster:

- Datasource HTTP URLs to each in-cluster Prometheus (via internal NLB / VPC peering / PrivateLink)  
- Or Grafana Agent remote_write → central Mimir/Prometheus  

**Option 3 — Thanos / Mimir** for global PromQL across clusters.

---

## 10b. Huge setup: 5 accounts × ~12 clusters — one Grafana or many?

Your scale (example):

| Dimension | Count |
|-----------|-------|
| AWS accounts / environments | **5** (dev, qa, staging, uat, prod) |
| EKS clusters per environment | **~12** |
| **Total clusters** | **~60** |
| Namespaces per cluster | **20–30** |

### Do you install and expose Grafana on every cluster?

| Piece | Install on **every** cluster? | Expose publicly? |
|-------|-------------------------------|------------------|
| **Prometheus** | **Yes** (one per cluster) | No — ClusterIP / internal only |
| **Alertmanager** | **Yes** (per cluster, or later centralize) | No — internal; receivers push out to Slack/PD |
| **Loki** (or log shipper → central Loki) | Shipper **yes**; Loki DB often per env or central | No |
| **Grafana** | **Not required on every cluster** for humans | Prefer **1 Grafana per environment (account)** or **1 global** — see below |

**You do not need 60 public Grafana URLs.** That is painful (60 ALBs, 60 passwords/SSO apps, 60 bookmarks).

---

### Three patterns (pick clearly)

```text
Pattern A — Grafana per cluster (60 UIs)
  Cluster1 Grafana → only that cluster’s Prometheus
  Cluster2 Grafana → …
  ❌ Ops nightmare at 60 clusters; OK only for tiny estates or break-glass

Pattern B — Grafana per environment / AWS account (5 UIs)   ← recommended start
  Account prod has 12 clusters, each with Prometheus (+ Loki)
  ONE Grafana in prod account with 12 Prometheus datasources (+ 12 Loki or 1 Loki)
  Same for dev/qa/staging/uat → 5 Grafana entry points

Pattern C — One global Grafana (1 UI)
  Shared-services account Grafana → datasources to all envs/clusters
  or all clusters remote_write → Mimir/AMP → one Grafana
  ✅ Best UX; needs strong network (PrivateLink), SSO, RBAC so devs can’t see prod freely
```

---

### Recommended end-to-end for YOUR setup

**Phase 1 (what most AWS DevOps teams do first)**

```text
AWS Account DEV
  EKS ×12 ── each: Prometheus + Alloy→Loki (or log to env Loki)
  1× Grafana (internal ALB) ── datasources ──▶ Prom-1 … Prom-12, Loki

AWS Account QA      → same pattern (1 Grafana)
AWS Account STAGING → same pattern
AWS Account UAT     → same pattern
AWS Account PROD    → same pattern + stricter Alertmanager → PagerDuty
```

**Per cluster (Helm, every time):**

1. `kube-prometheus-stack` with **Grafana disabled** (`grafana.enabled: false`) **or** leave Grafana enabled but don’t publish Ingress (only for emergency).  
2. Prometheus `service: ClusterIP` + optional **internal NLB** for cross-VPC Grafana scrape.  
3. `externalLabels: { cluster: prod-eus1-a, env: prod, account: "999..." }`.  
4. Alloy/Promtail → env-level or cluster Loki.

**Per account (once):**

1. One Grafana (Helm `grafana` chart or stack with only Grafana).  
2. SSO (Cognito/Okta).  
3. **Datasource per cluster Prometheus** (`Prometheus-prod-eus1-a`, …).  
4. Optional **Grafana datasource provisioning** as code (YAML/Terraform).  
5. Dashboards with variables: `$datasource` / `$cluster` / `$namespace`.  
6. Folders: `Cluster eus1-a / payments`, or one dashboard with cluster dropdown.

**Expose:** 5× internal ALB (`grafana.prod.example.com`, …) on VPN — **not** NodePort ×60.

---

### Can one dashboard show all clusters?

**Yes.**

1. **Multi-datasource dashboard** — template variable “cluster” switches Prometheus datasource (Grafana supports datasource variables).  
2. **Or** remote_write all cluster metrics into **one** store (AMP / Mimir / Thanos) with `cluster` label — then **one** datasource and:

```promql
sum(rate(http_requests_total{cluster=~"$cluster", namespace="$namespace"}[5m])) by (cluster)
```

Option 2 is cleaner at 60 clusters; option 1 works until query fan-out gets slow.

---

### Individual cluster Grafana vs combined — direct answer

| Question | Answer |
|----------|--------|
| Must every cluster have Grafana installed and exposed? | **No.** Every cluster needs **Prometheus** (and log shipping). Grafana is the **UI**. |
| Can we combine all cluster dashboards into one Grafana? | **Yes** — that’s the point of central/per-env Grafana + many datasources or global TSDB. |
| Cluster-specific Grafana? | Optional **break-glass** only; not the primary operator path at this scale. |
| 5 accounts? | Prefer **at least isolation of prod Grafana/RBAC** from dev (per-env Grafana or one Grafana with strict SSO groups). |

---

### Network sketch (per env account)

```text
[ Engineer on VPN ]
        │
        ▼
[ Internal ALB: grafana.prod.example.com ]
        │
        ▼
[ Grafana (prod account) ]
   ├── DS → Prometheus Cluster A (PrivateLink / internal NLB)
   ├── DS → Prometheus Cluster B
   ├── …
   └── DS → Loki (prod)
```

Prometheus never needs to be internet-facing. Grafana stays **internal**.

---

### Alerting at this scale

- Keep **Alertmanager per cluster** (simple) with `externalLabels.cluster`, all posting to the **same** PagerDuty/Slack with cluster in the message.  
- Or **central Alertmanager** per env — more moving parts.  
- Prod account: critical → PagerDuty; non-prod: Slack only.

---

### End-to-end flow (day in the life)

1. Platform Git repo: `clusters/prod-eus1-a/kube-prom-values.yaml` ×60.  
2. CI/CD or Argo CD installs Prometheus+Loki shipper on each cluster.  
3. Provision Grafana in each of 5 accounts with SSO + datasource list.  
4. App teams add ServiceMonitors in their namespaces.  
5. On-call opens **one** prod Grafana → picks cluster + namespace → metrics + Loki logs.  
6. Alerts arrive tagged with `cluster=...` env=prod.

---

### What NOT to do

- 60 internet-facing Grafana NodePorts/LoadBalancers  
- One Prometheus scraping all 60 clusters across accounts without a designed global backend  
- Mixing prod and dev on one Grafana **without** SSO group separation  
- Installing full monitoring stack in each of 30 namespaces  

---

## 11. Values layout in Git

```text
observability/
├── charts/                 # optional vendored
└── clusters/
    ├── prod-eus1/
    │   ├── kube-prom-values.yaml
    │   ├── loki-values.yaml
    │   └── alertmanager-routes.yaml
    ├── prod-wus2/
    ├── staging-eus1/
    └── dev-eus1/
```

CI: `helm upgrade --install` with that cluster’s kubecontext + values (same pattern as Helm hub).

---

## 12. Operations checklist

- [ ] Helm install monitoring NS on each of 12–13 clusters  
- [ ] Grafana on ClusterIP + **Ingress/ALB** (HTTPS)  
- [ ] Loki shipping logs with `namespace` labels  
- [ ] Folders/variables for NS/env dashboards  
- [ ] ServiceMonitors for critical apps  
- [ ] Alertmanager → Slack; prod → PagerDuty  
- [ ] `externalLabels.cluster` set  
- [ ] PVC/gp3 sizing + retention reviewed  
- [ ] Backup Grafana dashboards as JSON/ConfigMaps in Git  

---

## 13. Troubleshooting

| Issue | Check |
|-------|--------|
| No metrics for a NS | ServiceMonitor labels; `/metrics` path; NetworkPolicy; selector |
| Grafana 404 Ingress | ALB annotations, target-type IP, cert ARN |
| Alert noise in prod | Routes, inhibition, `for:` duration, severity labels |
| Loki empty | Alloy/Promtail DaemonSet; permissions; tenant config |
| Prometheus OOM | Retention, cardinality, scrape interval, resources |
| Duplicate alerts ×13 | Label by `cluster`; silences; central AM only if designed |

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get prometheus,alertmanager
kubectl get servicemonitor -A | head
helm list -n monitoring
```

---

## 14. Interview soundbite

> On EKS we run **kube-prometheus-stack + Loki via Helm once per cluster**, scrape all namespaces with ServiceMonitors, and expose Grafana through **ALB Ingress** (ClusterIP — not NodePort in prod). Dashboards use folders and `$namespace`/`$cluster` variables for env-specific views. Higher environments route Alertmanager to Slack and PagerDuty with `externalLabels`. Logs are **Loki + LogQL** in Grafana Explore — separate from Trivy scanning.
