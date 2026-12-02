# Observability — Prometheus, Grafana, Loki, Alertmanager (EKS)

End-to-end **metrics + logs + alerts** on Amazon EKS: many namespaces, many clusters, Helm installs, Grafana dashboards per env/namespace, Alertmanager for higher environments.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Typical stack:** **kube-prometheus-stack** (Prometheus + Alertmanager + Grafana) + **Loki** (+ Alloy/Promtail)  
**Note:** Logging here is **Grafana Loki** (not Trivy — Trivy is image/CVE scanning in [`../trivy/`](../trivy/)).

---

## Guides (2 files)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | Architecture for 12–13 clusters / 20–30 NS · Helm install per cluster · Prometheus / Grafana / Loki / Alertmanager · expose Grafana (Ingress vs NodePort) · env/namespace dashboards · alert routing · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Large **AWS DevOps scenario** bank (hard + multi-cluster) |

---

## Study order

1. Multi-cluster architecture decision  
2. Helm install `kube-prometheus-stack` + Loki  
3. ServiceMonitors, dashboards, folders  
4. Alertmanager for staging/prod  
5. Drill interview scenarios  

---

## Lab checklist

- [ ] Install stack via Helm in one EKS cluster  
- [ ] Expose Grafana via Ingress (ALB), not NodePort in “prod-like” lab  
- [ ] Import/folder dashboards per namespace/env  
- [ ] Query Loki logs in Grafana Explore  
- [ ] Fire a test alert through Alertmanager  
