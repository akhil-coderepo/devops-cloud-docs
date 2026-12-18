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

## I. Harder — release failures

**S14. `helm upgrade` failed halfway. Pods are mixed versions.**  
**A:** The release is `failed` or `pending-upgrade`. `helm history` shows the last good revision. `helm rollback` returns to it. Next time use `--atomic` so Helm rolls back when the wait times out. Do not `helm install` a second copy to “fix” the name.

**S15. `another operation is in progress`.**  
**A:** A previous upgrade is `pending-install` or `pending-upgrade` because the process died. Inspect history. Roll back or delete the pending release only if you know nothing else is writing it. Two CI jobs on one release name are the usual cause. One pipeline, one lock.

**S16. Rollback brought the chart back and the app still crashes.**  
**A:** Rollback restores the release’s manifests, not a database migration and not a Secret you deleted by hand. Read the chart diff for that revision before you roll back.

**S17. `helm upgrade` says the release is not found. `helm list` is empty.**  
**A:** Wrong namespace or wrong kube context. `helm list -n <ns> -a` includes failed releases. Installing again in the right namespace creates a second release only if the name differs; the same name in another namespace is a different release.

**S18. Subchart values did not apply.**  
**A:** Keys are under the subchart name (`postgresql.auth.password`), not at the parent root, unless you used a global or an alias. `helm template` shows the rendered Secret. `helm get values -a` shows what was actually sent.

**S19. CRDs updated in the chart and the cluster still has the old CRD.**  
**A:** Helm does not upgrade CRDs in `crds/` the same way it upgrades templates. Plan a CRD upgrade on purpose. Deleting the CRD to “refresh” it deletes the custom resources.

**S20. CI runs `helm install` on every commit.**  
**A:** The second run fails because the release exists. CI uses `helm upgrade --install` with a pinned chart version and an explicit namespace and kube context.

---

## J. Hardest — ownership

**S21. Argo CD and `helm upgrade` from a laptop both manage the release.**  
**A:** Pick one. If Argo CD renders the chart, stop the laptop. Two owners show up as constant drift. See [../argocd/guide.md](../argocd/guide.md).

**S22. The chart’s Deployment sets `replicas`, and an HPA is also in the chart.**  
**A:** They fight. Let the HPA own replicas. Remove `replicas` from the Deployment template or teach the GitOps tool to ignore that field.

**S23. A library chart change shipped every service.**  
**A:** The library is a dependency with a version. Bump it in one service, template, diff, then roll the others. An unversioned local path updates everyone the moment you sync.

**S24. You need a secret in values and the repo is shared.**  
**A:** Values in Git are not a secret store. Use External Secrets or a sealed secret. `--set` on a laptop is how the secret lands in shell history and in `helm get values`.

**S25. Close it.**  
**A:** One chart, values per environment, `upgrade --install` from CI or Argo CD, pinned dependency versions, `--atomic` on risky upgrades, rollback of the release and a revert in Git. Helm does not create the cluster. Terraform does. Helm does not keep a laptop edit if GitOps is on.

---

## K. Closing pitch (60 seconds)

> Helm turns Kubernetes YAML into versioned charts configured by values and installed as releases. I maintain one chart, overlay env values, and target the right cluster context and namespace. Third-party software comes from chart repos like packages. Upgrades are `helm upgrade`; mistakes use `helm rollback` or `--atomic`. CI lints and templates before deploy.
