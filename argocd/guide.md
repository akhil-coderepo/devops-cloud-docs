# Argo CD — Install, Configure, and Operate

GitOps on Kubernetes. This is the setup and configuration path. Scenario answers live in [interview-questions.md](./interview-questions.md).

Official install (stable channel): https://argo-cd.readthedocs.io/en/stable/getting_started/

---

## 1. What you are installing

| Piece | Job |
|-------|-----|
| `argocd-server` | API and UI |
| `argocd-repo-server` | `git clone`, Helm render, Kustomize build |
| `argocd-application-controller` | Compares Git to the cluster and syncs |
| `argocd-redis` | Cache for the repo server and controller |
| `argocd-dex-server` | SSO connector (optional until you attach an IdP) |
| `argocd-notifications-controller` | Optional alerts on sync and health |

An **Application** points at a Git path (or Helm chart, or OCI) and a destination cluster + namespace. Argo CD does not build container images and it does not replace Terraform.

**Argo CD vs Argo Rollouts:** CD syncs manifests. Rollouts does canary and blue-green analysis. They are different projects.

---

## 2. Prerequisites

- A cluster you can already `kubectl` (minikube, kubeadm, or EKS). Kubernetes install: [../kubernetes/README.md](../kubernetes/README.md).
- `kubectl` and a context aimed at that cluster.
- A Git repository you can push manifests to.
- For the UI on EKS: an internal or public ingress, or `kubectl port-forward` for a lab.

---

## 3. Install (lab)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

Wait until the server, repo-server, and application-controller are Ready.

Initial password (username `admin`):

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo
```

CLI (pin the release you install; the command below tracks the upstream stable install script):

```bash
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/
argocd version --client
```

Lab login through a port-forward:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd login localhost:8080 --username admin --password '<password>' --insecure
argocd account update-password
```

`--insecure` is only for the local port-forward with the self-signed cert. Do not leave the API on a public load balancer with `--insecure` and the default admin user.

### Helm install (when you want values in Git)

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace
```

Pin the chart version in the command you actually keep (`--version`). After the first install, the chart values themselves should be applied by Argo CD or by CI, not by laptops.

### EKS notes

- Run Argo CD in its own namespace. Do not give it `cluster-admin` longer than the install requires; production uses a project-scoped role.
- Put the UI on an **internal** ALB or behind SSO. The admin password secret is a bootstrap credential.
- Repo credentials and cluster secrets are Kubernetes Secrets. Enable EKS secret encryption if this cluster holds production repo keys.
- The application controller needs permission to create resources in destination namespaces. That is the reconciliation identity. App pods still use their own ServiceAccounts and IRSA.

---

## 4. Connect Git

HTTPS with a read-only deploy token:

```bash
argocd repo add https://github.com/ORG/gitops.git \
  --username git \
  --password "$GITHUB_PAT"
```

SSH:

```bash
argocd repo add git@github.com:ORG/gitops.git --ssh-private-key-path ~/.ssh/gitops_ed25519
```

List:

```bash
argocd repo list
```

Use a dedicated key that can read only the GitOps repo. Do not reuse a personal key that can push to every repository you own.

---

## 5. First Application

Manifest in Git at `apps/guestbook/`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ORG/gitops.git
    targetRevision: main
    path: apps/guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Apply it once (after this, Git changes to this file are also synced if the app-of-apps pattern in section 8 is in place):

```bash
kubectl apply -n argocd -f application.yaml
argocd app get guestbook
argocd app sync guestbook
argocd app wait guestbook --health
```

`automated` + `selfHeal` means a `kubectl edit` on the live Deployment is reverted to Git. `prune: true` means a manifest removed from Git is deleted from the cluster. Turn prune on only when Git is complete.

---

## 6. Configure sync the way production uses it

| Setting | Use it when |
|---------|-------------|
| Manual sync | You want a human or a pipeline to click Sync |
| `automated` | Every Git commit should roll out |
| `selfHeal: true` | Live edits must not stick |
| `prune: true` | Removal from Git must delete the object |
| `CreateNamespace=true` | The destination namespace does not exist yet |
| `ServerSideApply=true` | Large objects or fields owned by several controllers (HPA and replicas) |

If an HPA owns `spec.replicas`, do not also store replicas in Git without an ignore difference. Otherwise Argo CD and the HPA fight. In the Application:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

Refresh the app after a commit if the poll has not run:

```bash
argocd app get guestbook --refresh
argocd app diff guestbook
```

Hard refresh drops the repo cache when you know Git changed and the UI still shows the old commit:

```bash
argocd app get guestbook --hard-refresh
```

---

## 7. AppProject (the real permission boundary)

`default` allows any repo to any namespace. Replace that for real teams.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: payments
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/ORG/gitops.git
  destinations:
    - namespace: payments
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
  namespaceResourceBlacklist:
    - group: ""
      kind: ResourceQuota
```

A team Application that names `project: payments` cannot target `kube-system` and cannot point at a random repository. That is the control you show in an interview, not “we use the default project”.

---

## 8. App of apps

One root Application watches `apps/root` and that directory contains the other Application manifests. You do not `kubectl apply` each app by hand after the root exists.

```text
gitops/
  apps/root/          # Application objects only
  apps/payments/      # Helm or plain YAML for the service
  apps/edge/          # ingress
```

The root app should be manual or carefully automated. A bad prune on the root deletes every child Application and then, if those children prune, the workloads.

---

## 9. Helm and Kustomize from Argo CD

Helm chart in Git:

```yaml
source:
  repoURL: https://github.com/ORG/gitops.git
  path: charts/payments
  helm:
    valueFiles:
      - values.yaml
      - values-prod.yaml
```

Upstream chart:

```yaml
source:
  repoURL: https://kubernetes.github.io/ingress-nginx
  chart: ingress-nginx
  targetRevision: 4.12.0
  helm:
    releaseName: ingress-nginx
    valueFiles: []
```

Pin `targetRevision` to a chart version. `HEAD` on a Helm repo is how an unattended upgrade lands on a Monday.

Kustomize: set `source.path` to the overlay (`overlays/prod`). Do not point the Application at `base` in production.

---

## 10. Second cluster

```bash
argocd cluster add CONTEXT_NAME --name prod-eks
```

This stores credentials in a Secret in the `argocd` namespace. The destination in the Application becomes that cluster’s API URL, not `https://kubernetes.default.svc`.

On EKS, prefer a dedicated IAM role for Argo CD’s cluster secret over a long-lived admin kubeconfig copied from a laptop. Rotate it when people leave.

---

## 11. RBAC and SSO

Local users are fine for a lab. For a company, Dex or the Argo CD OIDC settings talk to Keycloak, Azure AD, or Okta. See [../keycloak/](../keycloak/).

Policy is CSV on the `argocd-rbac-cm` ConfigMap. Example shape: a group can sync apps in project `payments` and cannot delete the project. After SSO works, disable the local admin account or keep it break-glass and off the UI ingress.

```bash
argocd account get --account admin
```

---

## 12. Day-2 commands

```bash
argocd app list
argocd app history guestbook
argocd app rollback guestbook <HISTORY_ID>
argocd app sync guestbook --prune
argocd app terminate-op guestbook
argocd app manifests guestbook
argocd proj list
```

Rollback rolls the **Git revision Argo CD recorded**, and the next automated sync from `main` will move forward again unless you also revert Git. Revert the commit. Then sync.

Logs:

```bash
kubectl logs -n argocd deploy/argocd-repo-server --tail=100
kubectl logs -n argocd deploy/argocd-application-controller --tail=100
```

Repo-server errors are render errors (Helm, Kustomize, credentials). Controller errors are apply, health, or RBAC errors against the destination cluster.

---

## 13. ApplicationSet (many clusters, one pattern)

An ApplicationSet generates Applications. A Git generator creates one app per directory. A cluster generator creates one app per registered cluster. Use it when the same chart must exist on 12 EKS clusters. Do not copy 12 Application YAML files by hand.

Keep the set in Git. A bad generator is a bad deploy to every cluster at once, so start with one cluster in the generator and expand.

---

## 14. Break-glass and rebuild

- Incident-only cluster edit: scale or roll back, then commit the same change to Git before self-heal reverts you. Or pause auto-sync (`argocd app set guestbook --sync-policy none`) for the window, and turn it back on.
- Rebuild: install Argo CD, restore repo credentials and cluster secrets, apply the root Application, let it sync. Workload data (databases, EBS) is not inside Argo CD.

---

## 15. Verify

- [ ] `argocd app get` shows Synced and Healthy
- [ ] A commit in Git appears after refresh without a laptop `kubectl apply`
- [ ] A live edit is reverted when self-heal is on
- [ ] AppProject rejects a destination outside the allow list
- [ ] Admin password is not the initial secret
- [ ] UI is not anonymous on a public address
