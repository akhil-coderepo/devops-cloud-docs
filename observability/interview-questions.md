# Observability Interview Questions — AWS DevOps (Scenario-Heavy)

Prometheus · Grafana · Loki · Alertmanager · multi-cluster EKS. Pair with [guide.md](./guide.md).  
Read [guide.md](./guide.md) from section 1 through 14, then this file from section A through section O. A is vocabulary. J and after are incidents.

---

## A. Fundamentals (warm-up)

**Q1. Prometheus pull vs push?**  
**A:** Prometheus primarily **scrapes** (pull). Pushgateway exists for short batch jobs — not a replacement for scrapes.

**Q2. Metric types?**  
**A:** Counter, Gauge, Histogram, Summary.

**Q3. What is a time series?**  
**A:** Metric name + labels → samples over time.

**Q4. Grafana’s role vs Prometheus?**  
**A:** Prometheus stores/evaluates; Grafana visualizes and explores (and can alert).

**Q5. Loki vs Elasticsearch for logs?**  
**A:** Loki indexes **labels** cheaply; ES indexes full text (costly). Loki pairs naturally with Grafana.

**Q6. Alertmanager vs Grafana alerting?**  
**A:** AM is Prometheus-native routing/dedup/silence. Grafana alerting can query many datasources — pick one ownership model.

**Q7. Trivy vs Loki?**  
**A:** Trivy = vuln/misconfig scan. Loki = log aggregation. Different problems.

---

## B. EKS multi-cluster / multi-namespace design

**S1. 13 EKS clusters, 30 namespaces each — one global Prometheus?**  
**A:** Usually **no**. Per-cluster Prometheus (Helm); optional central Grafana/Thanos. Cross-VPC scrape of everything doesn’t scale and increases blast radius.

**S2. Should each namespace run its own Prometheus + Grafana?**  
**A:** No — platform `monitoring` namespace once per cluster; NS isolation via labels, dashboards, RBAC — not 30 stacks.

**S3. Prod and dev on same cluster monitoring stack — risk?**  
**A:** Alert noise, shared cardinality, noisy-neighbor on Prometheus. Prefer separate clusters/accounts; if shared, separate Alertmanager routes and retention, careful scrape limits.

**S4. How do you identify which cluster fired an alert?**  
**A:** `externalLabels: { cluster: prod-eus1, env: prod }` on Prometheus; group_by includes `cluster`.

**S5. Team wants NodePort Grafana in every app namespace.**  
**A:** Reject. One Grafana; Ingress/ALB; folders per NS. NodePort multiplies attack surface and ops cost.

**S6. Multi-account AWS: where does central Grafana live?**  
**A:** Shared-services account/cluster; PrivateLink/peering to each Prometheus; IAM carefully; or Grafana Cloud / AMP.

**S6b. 5 accounts × 12 clusters — Grafana on every cluster and expose all?**  
**A:** No. Prometheus (and log shippers) on every cluster; **one Grafana per env/account** (or one global with RBAC). Expose Grafana via internal ALB/VPN — not 60 NodePorts. Dashboards use `$cluster` datasource/variable or global Mimir/AMP with `cluster` label.

**S6c. Can one dashboard show all clusters in an env?**  
**A:** Yes — datasource variable across 12 Prometheuses, or remote_write to one TSDB and filter `cluster=~"$cluster"`.

**S7. Amazon Managed Prometheus (AMP) vs self-hosted?**  
**A:** AMP reduces ops for storage/query; still need collectors (ADOT/Grafana Agent); Alertmanager/Grafana wiring differs. Trade cost vs control.

**S8. Cardinality explosion from `pod_template_hash` or user IDs in labels?**  
**A:** Drop high-cardinality labels at scrape/relabel; fix app metrics; monitor Prometheus memory/TSDB head.

---

## C. Helm install / day-2

**S9. How do you install the stack on each cluster?**  
**A:** `helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack -n monitoring -f clusters/$CLUSTER/values.yaml` with pinned chart version.

**S10. Chart upgrade broke custom Alertmanager config.**  
**A:** Own config via values / secret; pin chart; diff values on upgrade; CRD upgrades need care (kube-prometheus-stack notes).

**S11. ServiceMonitor exists but targets empty.**  
**A:** Label selectors vs Prometheus `serviceMonitorSelector`; wrong namespace; Endpoints empty; `/metrics` failing; TLS scrape misconfig; NetworkPolicy.

**S12. After Helm uninstall, CRDs remain.**  
**A:** Expected for some charts — CRDs often kept; delete manually if intentional teardown.

---

## D. Grafana exposure & AWS networking

**S13. Service type for Grafana on EKS prod?**  
**A:** **ClusterIP + Ingress (ALB)** with HTTPS/ACM. LoadBalancer acceptable for one service. NodePort = lab/break-glass only.

**S14. Internal vs internet-facing ALB for Grafana?**  
**A:** Prefer **internal** + VPN/SSM tunnel for admin UIs; public only with SSO/WAF/IP allowlists.

**S15. Grafana login security?**  
**A:** Change default admin; SSO (OIDC/SAML via Cognito/Okta); disable anonymous; short sessions.

**S16. Port-forward vs NodePort for emergencies?**  
**A:** `kubectl port-forward` via SSO kube access — audited, no extra SG holes.

---

## E. Dashboards per namespace / environment

**S17. How to get namespace-specific dashboards?**  
**A:** Template variables `$namespace`, `$cluster`; folders per env; provision JSON via ConfigMap sidecar; default vars per folder link.

**S18. Dashboard works in prod folder but empty in staging.**  
**A:** Wrong datasource; label names differ; namespace name mismatch; metrics not scraped in staging.

**S19. Prevent teams editing each other’s dashboards?**  
**A:** Grafana RBAC/folders permissions; provision from Git (read-only UI); or separate orgs.

**S20. “As code” dashboards?**  
**A:** JSON in Git → CI applies ConfigMaps; or Grafana Terraform provider; or Grizzly/GCOM workflows.

---

## F. Loki / logging scenarios

**S21. App logs needed during incident — steps?**  
**A:** Grafana Explore → Loki → `{namespace="X", pod=~".+"} |= "ERROR"`; correlate pod from metrics panel; check deploy time.

**S22. Loki vs CloudWatch Logs?**  
**A:** CloudWatch native AWS, pay per ingest/storage; Loki often cheaper label model on S3; multi-cluster UX better in Grafana if standardized.

**S23. Logs missing for one namespace.**  
**A:** Alloy/Promtail DaemonSet; namespace allow/deny lists; pod security blocking volumes; stale config.

**S24. PII in logs — risk?**  
**A:** Pipeline drop/redact stages; retention limits; access RBAC on Grafana; don’t log secrets.

**S25. High Loki ingest cost/volume.**  
**A:** Drop debug logs; sample; smaller retention; structured logging; limit noisy NS.

---

## G. Alertmanager / on-call (harder)

**S26. Design alert routing for staging vs prod.**  
**A:** Same rules possible with `env` label; routes: prod critical→PD, staging→Slack only; dev→null.

**S27. Alert storms after cluster upgrade.**  
**A:** Silences; inhibit node alerts when cluster down; tune `for:`; fix scrape failures; check kube-state-metrics.

**S28. Flapping alert.**  
**A:** Increase `for:`; use `avg_over_time`; fix threshold; check scrape gaps.

**S29. Who owns Alertmanager HA?**  
**A:** Run replicas with gossip; sticky external notifications; declare ownership in platform team runbook.

**S30. Duplicate pages from 13 clusters for “CertExpiring”.**  
**A:** externalLabels; group_by cluster; or centralize cert checks; inhibition; route summary alerts.

**S31. SNS + Chatbot vs Slack webhook?**  
**A:** SNS fits AWS-native fanout; webhooks simple; prefer secrets in AWS Secrets Manager; IAM least privilege.

**S32. Test Alertmanager without waiting for real failure.**  
**A:** `amtool`; temporary low-threshold rule in non-prod; Alertmanager UI “send test” patterns; synthetic metrics.

**S33. Blackbox / synthetic probes?**  
**A:** Blackbox exporter Ingress/HTTPS checks; alert on probe_success — catches DNS/TLS/ALB issues metrics miss.

---

## H. Prometheus performance & SRE

**S34. Prometheus OOM on a busy cluster.**  
**A:** Cardinality; retention; resources; remote_write to AMP/Mimir; reduce scrape frequency; drop metrics.

**S35. What is an SLO burn-rate alert?**  
**A:** Multi-window multi-burn alerts on error budget — pages early on fast burns, not on every 5xx blip.

**S36. Recording rules — why?**  
**A:** Precompute expensive queries for dashboards/alerts; lower query load.

**S37. Federation use case?**  
**A:** Hierarchical scrape of aggregated metrics — not full raw series replication.

**S38. Long-term retention 1 year?**  
**A:** Don’t keep everything on local PVC Prometheus — remote_write Thanos/Mimir/AMP + object storage.

---

## I. Security & compliance

**S39. Metrics endpoint exposes sensitive data.**  
**A:** Auth on /metrics; NetworkPolicy; avoid label values with secrets; separate admin metrics.

**S40. Multi-tenant Grafana in one cluster.**  
**A:** Orgs/folders; datasource permissions; maybe enterprise Grafana auth; careful Loki tenant headers.

**S41. IRSA for Grafana S3 screenshot / Loki S3 backend?**  
**A:** ServiceAccount annotated with IAM role; no static keys on pods.

**S42. Audit who viewed prod logs.**  
**A:** Grafana enterprise audit / proxy auth logs / IdP; CloudTrail won’t show Loki query detail alone.

---

## J. Failure scenarios (senior)

**S43. Entire monitoring namespace deleted.**  
**A:** Reinstall Helm from Git values; PVC data may be gone — remote storage matters; recreate dashboards from Git; silence alert spam during rebuild.

**S44. etcd / API server down — what still works?**  
**A:** Existing Prometheus may still scrape node endpoints briefly; Alertmanager may page “TargetDown”; kubectl/Grafana K8s APIs fail — use node-level / external synthetics.

**S45. Cross-AZ Prometheus PVC — ReadWriteOnce.**  
**A:** Pod stuck if AZ failover — use proper topology; consider remote storage; anti-affinity understanding.

**S46. Blue/green cluster migration — keep history?**  
**A:** Remote_write continuity; Thanos shipper; don’t expect old PVC to move cleanly across clusters.

**S47. App team says “Prometheus is broken” but only their NS.**  
**A:** Their ServiceMonitor/labels; NetworkPolicy; their high cardinality causing scrape failures selectively.

**S48. Cert-manager alert vs Ingress user impact.**  
**A:** Alert before expiry; dashboard for near-expiry; probe blackbox for user path.

---

## K. Comparisons & architecture picks

**S49. CloudWatch Container Insights vs Prometheus?**  
**A:** Container Insights quick AWS-native; Prometheus better multi-cloud/K8s ecosystem/PromQL. Many use both (CW for AWS services, Prom for apps).

**S50. OpenTelemetry collector in the mix?**  
**A:** ADOT/OTel can remote_write metrics to AMP/Prometheus and export logs — converges instrumentation.

**S51. When add Thanos?**  
**A:** Need global query, HA dedupe, cheap long retention across many Prometheuses — after per-cluster basics work.

**S52. Grafana OnCall vs PagerDuty?**  
**A:** Product choice; Alertmanager integrates with both; consistency of routing matters more than brand.

---

## L. Commands / programmatic

**Q53. Port-forward Grafana / AM / Prometheus?**  

```bash
kubectl -n monitoring port-forward svc/kube-prom-grafana 3000:80
kubectl -n monitoring port-forward svc/kube-prom-prometheus 9090:9090
kubectl -n monitoring port-forward svc/kube-prom-alertmanager 9093:9093
```

**Q54. Helm install one-liner shape?**  

```bash
helm upgrade --install kube-prom prometheus-community/kube-prometheus-stack -n monitoring -f values.yaml
```

**Q55. PromQL: CPU by pod in a namespace?**  

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="payments",container!=""}[5m])) by (pod)
```

**Q56. LogQL errors in namespace?**  

```logql
{namespace="payments"} |= "ERROR"
```

**Q57. List ServiceMonitors?**  

```bash
kubectl get servicemonitor -A
```

---

## M. Behavioral / process (DevOps)

**S58. Developers want unlimited custom metrics.**  
**A:** Platform standards + cardinality budgets + review; recording rules; reject unbounded labels.

**S59. On-call fatigue — how do you change the system?**  
**A:** Measure MTTA/page volume; raise quality of alerts (symptom-based); inhibit; SLO-based; fix flappers; env-specific routes.

**S60. Prove monitoring before prod go-live.**  
**A:** Checklist: RED/USE dashboards, log pipeline, synthetic probe, test page to PD in staging, runbook links in annotations.

---

## N. Rapid-fire definitions

| Term | One-liner |
|------|-----------|
| Scrape | Prometheus HTTP pull of /metrics |
| Exporter | Translates system metrics to Prom format |
| Relabel | Rewrite/drop labels before ingest |
| TSDB | Prometheus time-series storage |
| Silence | Temporary mute in Alertmanager |
| Inhibition | Suppress alert when another fires |
| ServiceMonitor | CRD declaring scrape targets (operator) |
| LogQL | Loki query language |
| Explore | Grafana ad-hoc query UI |
| externalLabels | Extra labels on all alerts/series from a Prometheus |

---

## O. Closing pitch (90 seconds)

> For ~13 EKS clusters I’d install **kube-prometheus-stack and Loki with Helm once per cluster**, scrape all namespaces via ServiceMonitors, and expose Grafana on **ClusterIP + internal ALB**, not NodePort sprawl. Dashboards are folderized with `$cluster`/`$namespace` variables provisioned from Git. Prod Alertmanager routes critical alerts to PagerDuty with `externalLabels.cluster`; staging stays Slack-heavy. Logs are Loki/LogQL beside PromQL in Grafana. Scale next step is AMP/Thanos — after the per-cluster basics are solid.
