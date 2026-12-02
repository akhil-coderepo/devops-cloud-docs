# Helm Interview Questions (Scenario-Based)

Pair with [guide.md](./guide.md).

---

## A. Basics

**Q1. What is Helm?**  
**A:** Kubernetes package manager — charts + values → releases on a cluster.

**Q2. Problem it solves?**  
**A:** Versioned, configurable deploys without copy-pasting YAML per environment.

**Q3. Chart vs release?**  
**A:** Chart = package/definition. Release = installed named instance in a namespace.

**Q4. What is `values.yaml`?**  
**A:** Default configuration; overridden by `-f` and `--set`.

**Q5. Helm 3 architecture change?**  
**A:** No Tiller — Helm talks to API server with user kubeconfig; release data in-cluster.

---

## B. Structure & files

**Q6. Files from `helm create`?**  
**A:** `Chart.yaml`, `values.yaml`, `templates/`, `_helpers.tpl`, `NOTES.txt`, `charts/`, …

**Q7. What do you edit most for a new microservice?**  
**A:** `values.yaml` (image, ports, resources) and lightly adjust templates/helpers; bump `Chart.yaml` version.

**Q8. `version` vs `appVersion`?**  
**A:** `version` = chart SemVer; `appVersion` = app/image version (informational, often drives default tag).

**Q9. What is `_helpers.tpl`?**  
**A:** Named templates for shared labels/names to keep manifests DRY.

---

## C. Repos / packages

**Q10. Is Helm like a source/package repo?**  
**A:** Charts live in Git; **repos/OCI** distribute versioned packages (`helm repo add`, `helm install bitnami/...`).

**Q11. Install ingress-nginx from the internet?**  

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace
```

**Q12. Chart dependencies?**  
**A:** Declare in `Chart.yaml` → `helm dependency update` → subcharts in `charts/`.

---

## D. Multi-env / cluster scenarios

**S1. Dev and prod on the SAME cluster.**  
**A:** Different namespaces + different values files + distinct releases (or same release name per ns).

**S2. Dev and prod on DIFFERENT EKS clusters.**  
**A:** Switch `kubectl`/`--kube-context`; same chart; `values-dev.yaml` vs `values-prod.yaml`.

**S3. Team copied the whole chart three times for three envs.**  
**A:** Bad — one chart, three values overlays in Git; CI picks `-f` + context + `-n`.

**S4. Accidentally deployed prod values to dev context.**  
**A:** Guardrails: CI env→context map, kubeconfig OIDC per env, naming checks, Argo CD apps per env.

**S5. 18 microservices — 18 charts or one?**  
**A:** Often one chart each **or** a shared generic chart with per-service values; platform add-ons separate.

---

## E. Day-2 scenarios

**S6. Bad upgrade — restore previous.**  

```bash
helm history payments -n payments
helm rollback payments 2 -n payments
```

**S6b. Biggest Helm pain in real teams?**  
**A:** Wrong values/context/namespace and messy upgrades — not “Helm can’t deploy.” Fix with env values in Git, `upgrade --install`, history/rollback, avoid kubectl-edit drift.

**S6c. install vs upgrade?**  
**A:** `install` creates release once; `upgrade` revises it. CI uses `helm upgrade --install`. List with `helm list -A`; rollback with `helm rollback RELEASE REVISION`.

**S7. Upgrade should auto-undo on failure.**  
**A:** `helm upgrade ... --atomic` (and usually `--wait`).

**S8. Values on cluster don’t match Git.**  
**A:** `helm get values RELEASE -a`; reconcile GitOps/CI; someone may have used `--set` ad hoc.

**S9. Need to see YAML before apply.**  
**A:** `helm template` / `helm upgrade --dry-run`.

**S10. Subchart missing after clone.**  
**A:** Run `helm dependency update` (charts often gitignored as `.tgz`).

---

## F. Commands rapid-fire

| Need | Command |
|------|---------|
| Scaffold | `helm create` |
| Lint | `helm lint` |
| Install/upgrade | `helm upgrade --install` |
| List all NS | `helm list -A` |
| History | `helm history` |
| Package | `helm package` |
| Search | `helm search repo` |

---

## G. Security / ops scenarios

**S11. Chart requests cluster-admin.**  
**A:** Review thoroughly; prefer least privilege; separate platform vs app charts.

**S12. DB password in values.yaml committed.**  
**A:** Rotate secret; move to sealed/external secrets; scrub Git history if needed.

**S13. Where is Helm installed for CI deploys?**  
**A:** On the **CI runner/image** (or GitOps controller) — not inside every app pod.

---

## H. Architecture soundbites

**Q14. How does Helm apply resources?**  
**A:** Renders templates client-side → sends manifests to Kubernetes API → tracks release revision.

**Q15. Helm vs Kustomize?**  
**A:** Helm = templating + packaging + release mgmt + repos. Kustomize = overlay patches without template language. Often used together (Helm inflate + Kustomize, or Argo supports both).

**Q16. Helm vs Terraform?**  
**A:** Terraform = cloud/account infra (often creates EKS). Helm = apps **inside** the cluster.

---

## I. Closing pitch (60 seconds)

> Helm turns Kubernetes YAML into versioned charts configured by values and installed as releases. I maintain one chart, overlay env values, and target the right cluster context and namespace. Third-party software comes from chart repos like packages. Upgrades are `helm upgrade`; mistakes use `helm rollback` or `--atomic`. CI lints and templates before deploy.
