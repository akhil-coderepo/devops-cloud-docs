# Helm — Kubernetes Package Manager Hub

**Helm** packages Kubernetes manifests into versioned **charts**, configures them with **values**, and installs/upgrades **releases** on clusters.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Pinned CLI:** **Helm 4.3.2** (Helm 3 is end-of-life for new minors — chart concepts below still apply)  
**Docs:** https://helm.sh/docs/

---

## Guides (2 files)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | What/why · architecture · chart structure & files to edit · repos/packages · multi-cluster / namespace / env patterns · commands · maintainability · CI · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Scenario-based interview bank |

---

## Study order

1. Architecture + chart layout  
2. `helm create` → edit `values.yaml` / templates  
3. Install from repo (Bitnami etc.)  
4. Env overlays (`values-dev.yaml` / `-n` / kubecontext)  
5. Interview scenarios  

---

## Lab checklist

- [ ] Install Helm; `helm version`  
- [ ] `helm create demo` and explain each file  
- [ ] Add a chart repo; `helm install` with `-f values`  
- [ ] Upgrade / rollback a release  
- [ ] Same chart → two namespaces (dev/prod) with different values  
