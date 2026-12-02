# Helm — Complete End-to-End Guide

Kubernetes packaging with Helm: charts, values, releases, repos, multi-env/cluster strategies, commands. Interviews: [interview-questions.md](./interview-questions.md).

**CLI lab version:** **4.3.2** · Chart concepts shared with Helm 3-era knowledge still asked in interviews.

---

## Contents

- [1. What is Helm & why use it](#1-what-is-helm--why-use-it)
- [2. Architecture](#2-architecture)
- [3. Chart structure (default files)](#3-chart-structure-default-files)
- [4. Which files you usually update](#4-which-files-you-usually-update)
- [5. Helm as a package / chart repository](#5-helm-as-a-package--chart-repository)
- [6. Releases, values override order](#6-releases-values-override-order)
- [7. Environments, namespaces, clusters](#7-environments-namespaces-clusters)
- [8. Making charts easy to maintain](#8-making-charts-easy-to-maintain)
- [9. Install Helm CLI](#9-install-helm-cli)
- [10. Command reference](#10-command-reference)
- [11. Day-2 ops (upgrade, rollback, hooks, tests)](#11-day-2-ops-upgrade-rollback-hooks-tests)
- [11b. Biggest pain points · install vs upgrade · list · rollback · with vs without Helm](#11b-biggest-pain-points--install-vs-upgrade--list--rollback--with-vs-without-helm)
- [12. CI/CD pattern](#12-cicd-pattern)
- [13. Security & best practices](#13-security--best-practices)
- [14. Troubleshooting](#14-troubleshooting)
- [15. Interview soundbite](#15-interview-soundbite)

---

## 1. What is Helm & why use it

**Helm** is the package manager for **Kubernetes**.

| Without Helm | With Helm |
|--------------|-----------|
| Dozens of raw YAML files per app | One **chart** + **values** |
| Copy-paste YAML per env | Same chart, different `-f values-*.yaml` |
| Painful upgrades / rollbacks | `helm upgrade` / `helm rollback` |
| No shared “apt install” for K8s apps | Chart **repos** (Bitnami, ingress-nginx, …) |

### Problem statement

> Teams need a **repeatable, versioned, configurable** way to deploy apps and third-party components to Kubernetes across environments — without maintaining forks of YAML for every cluster.

**Useful for:** your microservices, databases/operators packaged as charts, platform add-ons (ingress, cert-manager, metrics).

Helm is **not** a replacement for Kubernetes itself, Terraform (cloud IAM/VPC), or GitOps controllers — it often **feeds** Argo CD/Flux with charts.

---

## 2. Architecture

```text
┌─────────────┐     render templates      ┌──────────────────┐
│ Helm Client │ ───────────────────────▶  │ Kubernetes API   │
│  (CLI/CI)   │     create/update         │  (cluster)       │
└──────┬──────┘     Release objects       └────────▲─────────┘
       │                                           │
       │ pull charts                               │ apply manifests
       ▼                                           │
┌─────────────┐                              ┌─────┴──────┐
│ Chart repos │  (HTTP/OCI)                  │ Resources  │
│ / OCI regs  │                              │ Deploy,Svc │
└─────────────┘                              └────────────┘
```

| Piece | Role |
|-------|------|
| **Chart** | Package: templates + default values + metadata (`Chart.yaml`) |
| **Values** | Config knobs (image tag, replicas, env) |
| **Templates** | Go templates → Kubernetes YAML |
| **Release** | Named install of a chart on a cluster/namespace (history kept) |
| **Repository / OCI** | Store published charts (like a package registry) |
| **kubeconfig / context** | Which cluster Helm talks to |

**Helm 3+:** no Tiller. Helm uses your kubeconfig credentials and stores release secrets/configmaps in the **release namespace** (by default).

---

## 3. Chart structure (default files)

```bash
helm create my-app
```

Typical layout:

```text
my-app/
├── Chart.yaml              # name, version, appVersion, deps
├── values.yaml             # DEFAULT configuration
├── values.schema.json      # optional JSON Schema for values
├── .helmignore             # pack exclusions
├── charts/                 # packaged subcharts / dependencies
├── crds/                   # optional CRDs
├── LICENSE / README.md
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl        # named templates (labels, names)
    ├── NOTES.txt           # post-install tips
    └── tests/
        └── test-connection.yaml
```

| Path | Purpose |
|------|---------|
| `Chart.yaml` | Chart identity + SemVer **chart** version + `appVersion` |
| `values.yaml` | Defaults users override |
| `templates/*` | Manifest blueprints using `{{ .Values... }}` |
| `_helpers.tpl` | Shared snippets (`{{ include "my-app.fullname" . }}`) |
| `charts/` | Dependencies after `helm dependency update` |
| `crds/` | CustomResourceDefinitions (install timing rules apply) |

---

## 4. Which files you usually update

| File | When you edit it |
|------|------------------|
| **`values.yaml`** | Defaults for image, replicas, resources, ingress, env — **most common** |
| **`values-<env>.yaml`** (your overlay) | Per-env overrides in Git — **don’t** fork the whole chart |
| **`templates/*.yaml`** | New resources, probes, volume mounts, conditionals |
| **`_helpers.tpl`** | Labels, fullname, naming conventions |
| **`Chart.yaml`** | Bump `version` on chart change; set `appVersion`; declare `dependencies` |
| **`NOTES.txt`** | How to reach the app after install |
| **`.helmignore`** | Keep tests/docs out of the `.tgz` if needed |

**Day-to-day deployers** mostly change **values files** and image tags — not templates — if the chart is well designed.

Example `values.yaml` knobs:

```yaml
replicaCount: 2
image:
  repository: registry.example.com/payments-api
  tag: "1.4.2"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
ingress:
  enabled: false
resources: {}
env: []
```

---

## 5. Helm as a package / chart repository

Yes — think **apt/yum/npm for Kubernetes**.

```text
Chart repo / OCI registry  →  helm pull / helm install  →  Release on cluster
```

### Add repos & search

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm search repo bitnami/nginx
helm search hub ingress-nginx    # Artifact Hub (if configured/available)
```

### Install a package (third-party)

```bash
helm install my-nginx bitnami/nginx \
  --namespace demo --create-namespace \
  --set service.type=ClusterIP
```

### OCI registries (modern)

```bash
helm registry login ghcr.io
helm push my-app-0.1.0.tgz oci://ghcr.io/ORG/charts
helm install my-app oci://ghcr.io/ORG/charts/my-app --version 0.1.0
```

### Dependency charts

In `Chart.yaml`:

```yaml
dependencies:
  - name: postgresql
    version: "15.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
```

```bash
helm dependency update   # downloads into charts/
```

**Source control:** your chart lives in **Git**; published `.tgz` / OCI tags are the **packages** CI installs.

---

## 6. Releases, values override order

**Release** = instance name (`helm install PAYMENTS ...`).

Override precedence (later wins):

1. `values.yaml` in the chart  
2. Parent chart values (if subchart)  
3. `-f myvalues.yaml` (can repeat; last file wins for conflicts)  
4. `--set` / `--set-string` / `--set-file`

```bash
helm install payments ./charts/payments-api \
  -n payments-dev --create-namespace \
  -f env/values-dev.yaml \
  --set image.tag=1.4.2
```

Inspect rendered YAML without install:

```bash
helm template payments ./charts/payments-api -f env/values-dev.yaml
helm lint ./charts/payments-api
```

---

## 7. Environments, namespaces, clusters

### Same cluster — different environments (namespaces)

```bash
# kubecontext = one cluster
helm upgrade --install payments-dev  ./charts/payments-api -n team-dev  -f values-dev.yaml  --create-namespace
helm upgrade --install payments-prod ./charts/payments-api -n team-prod -f values-prod.yaml --create-namespace
```

| Lever | Use |
|-------|-----|
| **`-n` / `--namespace`** | Isolate releases & resources |
| **`-f values-dev.yaml`** | Different replicas, URLs, resources |
| **Release name** | Unique per namespace (can reuse name across namespaces) |

### Different clusters (dev EKS vs prod EKS)

```bash
kubectl config get-contexts
kubectl config use-context arn:aws:eks:us-east-1:111:cluster/dev
helm upgrade --install payments ./charts/payments-api -n payments -f values-dev.yaml

kubectl config use-context arn:aws:eks:us-east-1:222:cluster/prod
helm upgrade --install payments ./charts/payments-api -n payments -f values-prod.yaml
```

Or pass kubeconfig explicitly:

```bash
helm upgrade --install payments ./charts/payments-api \
  --kube-context prod-eks \
  -n payments -f values-prod.yaml
```

### Recommended Git layout for multi-env

```text
helm/
├── charts/
│   └── payments-api/          # ONE chart (templates)
└── environments/
    ├── dev/
    │   └── values.yaml
    ├── staging/
    │   └── values.yaml
    └── prod/
        └── values.yaml
```

CI selects **context + namespace + values file**. Don’t fork three copies of templates.

### One cluster, many teams

- Namespace per team/env + ResourceQuotas  
- Optional separate release names (`payments-api`, `payments-api-canary`)  

---

## 8. Making charts easy to maintain

1. **One chart per app** (or generic “web-service” chart parameterized by values).  
2. **All env differences in values** — avoid `if eq .Values.env "prod"` sprawl when a values file can set flags.  
3. **Helpers for labels** — consistent selectors.  
4. **SemVer chart version** on every template change; `appVersion` tracks app.  
5. **`helm lint` + `helm template` in CI**.  
6. **Pin dependency versions**.  
7. Prefer **library charts** for shared snippets.  
8. Document required values in README / `values.schema.json`.  
9. Don’t put secrets in values committed to Git — use Sealed Secrets / External Secrets / SOPS.  
10. GitOps (Argo CD) tracks Helm releases declaratively for auditability.

---

## 9. Install Helm CLI

```bash
# macOS
brew install helm

# Windows
winget install Helm.Helm
# or Chocolatey: choco install kubernetes-helm

# Linux (script)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4 | bash
# or install pinned binary from GitHub releases (v4.3.2)

helm version
```

Needs working `kubectl` access to the target cluster.

---

## 10. Command reference

| Command | Purpose |
|---------|---------|
| `helm version` | Client (and server connection) info |
| `helm create NAME` | Scaffold chart |
| `helm lint PATH` | Static checks |
| `helm template RELEASE CHART` | Render YAML locally |
| `helm install RELEASE CHART` | New release |
| `helm upgrade RELEASE CHART` | Upgrade / change values |
| `helm upgrade --install` | Idempotent install-or-upgrade |
| `helm list -A` | List releases |
| `helm status RELEASE` | Status / notes |
| `helm history RELEASE` | Revision history |
| `helm rollback RELEASE REV` | Roll back |
| `helm uninstall RELEASE` | Delete release (hooks may remain) |
| `helm get values RELEASE` | Values used |
| `helm get manifest RELEASE` | Live rendered manifests |
| `helm get notes RELEASE` | NOTES.txt output |
| `helm repo add/list/update/remove` | Chart repositories |
| `helm search repo KEYWORD` | Search repos |
| `helm pull CHART --untar` | Download chart |
| `helm package PATH` | Build `.tgz` |
| `helm dependency update` | Fetch subcharts |
| `helm test RELEASE` | Run chart tests |
| `helm env` | Helm environment |
| `helm show chart/values/readme CHART` | Inspect package |
| `helm registry login/push/pull` | OCI charts |

Common flags: `-n`, `--create-namespace`, `-f`, `--set`, `--version`, `--wait`, `--timeout`, `--atomic`, `--dry-run`.

---

## 11. Day-2 ops (upgrade, rollback, hooks, tests)

```bash
helm upgrade payments ./charts/payments-api -n payments -f values-prod.yaml --wait

helm history payments -n payments
helm rollback payments 3 -n payments

helm upgrade payments ./charts/payments-api -n payments -f values-prod.yaml --atomic
# --atomic rolls back automatically if upgrade fails
```

**Hooks:** annotations like `pre-install`, `post-upgrade` Jobs (migrations). Know they can block upgrades if they fail.

**Tests:** `templates/tests/*.yaml` → `helm test RELEASE`.

---

## 11b. Biggest pain points · install vs upgrade · list · rollback · with vs without Helm

### Biggest problems teams hit with Helm

| Pain | Why it happens | What to do |
|------|----------------|------------|
| **Values / env drift** | Wrong `-f` file, ad-hoc `--set`, or “works on my cluster” | One chart + checked-in `values-<env>.yaml`; GitOps; avoid random `--set` in prod |
| **Failed upgrades / stuck hooks** | Job hooks fail; immutable fields (selectors); partial apply | `helm history`; fix chart; `--atomic`; read hook logs |
| **Subchart / dependency chaos** | Forgot `helm dependency update`; version pins wrong | Pin deps; CI runs `dependency update` / vendors charts |
| **Release vs “what’s on cluster” confusion** | Manual `kubectl edit` after Helm deploy | Treat Helm (or GitOps) as source of truth; avoid click-ops |
| **Complex templates** | Too much logic in Go templates | Prefer values flags; keep templates dumb |

The **#1 day-to-day** issue in interviews/practice: **misconfigured values or wrong namespace/context** on upgrade — not Helm “being broken.”

---

### `helm install` vs `helm upgrade`

| | **`helm install`** | **`helm upgrade`** |
|--|--------------------|--------------------|
| Purpose | Create a **new** release name | Change an **existing** release |
| First time? | Yes | No — release must already exist |
| If name exists | **Errors** (already exists) | Updates resources to new chart/values |
| History | Creates revision **1** | Bumps revision 2, 3, … |
| Typical CI | Rare alone | Prefer **`helm upgrade --install`** |

```bash
# First deploy (fails if release already there)
helm install payments ./charts/payments-api -n payments --create-namespace -f values-prod.yaml

# Later deploys / image bump / values change
helm upgrade payments ./charts/payments-api -n payments -f values-prod.yaml --set image.tag=1.5.0

# Idempotent (install OR upgrade) — what most pipelines use
helm upgrade --install payments ./charts/payments-api -n payments --create-namespace -f values-prod.yaml
```

**Mental model:** install = birth of a release; upgrade = new revision of that same release (same name + namespace).

---

### List deploys (releases)

```bash
# Current namespace (from kube context / -n)
helm list
helm list -n payments

# All namespaces
helm list -A
helm list --all-namespaces

# Include failed/uninstalled (see flags)
helm list -a -n payments

# Filter
helm list -n payments --filter 'payments'
```

Output shows **NAME** (release), **NAMESPACE**, **REVISION**, **STATUS**, **CHART**, **APP VERSION**.

```bash
# Detail one deploy
helm status payments -n payments
helm history payments -n payments
```

---

### Rollback to a specific revision

Every successful/failed upgrade can leave a **revision** number.

```bash
# 1) See revisions
helm history payments -n payments
# REVISION  STATUS      CHART              DESCRIPTION
# 1         superseded  payments-api-0.1.0  Install
# 2         superseded  payments-api-0.1.1  Upgrade
# 3         deployed    payments-api-0.2.0  Upgrade  ← current (bad)

# 2) Roll back TO revision 2
helm rollback payments 2 -n payments

# Optional: wait for rollout
helm rollback payments 2 -n payments --wait
```

`helm rollback RELEASE [REVISION]` — if you omit revision, Helm rolls back to the **previous** revision.

Rollback creates a **new** revision that restores the old manifest/values snapshot Helm stored — you don’t manually re-apply old YAML.

---

### With Helm vs without Helm (same app)

| Task | **Without Helm** (plain kubectl) | **With Helm** |
|------|----------------------------------|---------------|
| First deploy | `kubectl apply -f` many YAML files | `helm install` / `upgrade --install` one chart |
| Change image tag | Edit YAML or `kubectl set image` (easy to forget files) | `--set image.tag=` or values file + `upgrade` |
| Know what was deployed | Hope Git matches cluster; no built-in revision list | `helm list` + `helm history` |
| Undo last change | Re-apply old Git commit / restore backups manually | `helm rollback payments 2` |
| Env variants | Copy folders of YAML | Same chart + `values-dev.yaml` / `values-prod.yaml` |
| Third-party app (e.g. ingress) | Vendor raw manifests yourself | `helm repo add` + `helm install ingress-nginx/...` |

**Without Helm it still “works”** — Kubernetes only needs manifests. Helm makes **package + config + release history + rollback** the default workflow so you aren’t hand-managing revision trails.

---

## 12. CI/CD pattern

```text
PR: helm lint + helm template -f values-dev.yaml
main: helm upgrade --install (or Argo CD sync chart+values)
```

Install Helm on the **CI runner** (same idea as Terraform):

```yaml
# GitHub Actions sketch
- uses: azure/setup-helm@v4
  with:
    version: v4.3.2
- run: helm upgrade --install payments ./charts/payments-api -n payments -f env/prod.yaml --wait
```

Authenticate to cluster via kubeconfig / cloud OIDC (EKS/AKS/GKE).

---

## 13. Security & best practices

- Pin chart **versions** (no floating `latest` in prod)  
- Scan images + charts (Trivy, etc.)  
- Least-privilege kube ServiceAccount for the release  
- Secrets out of Git values  
- `--wait` / `--atomic` in prod pipelines  
- Separate prod kubecontext credentials  
- Review `cluster-admin` charts carefully (operators)  

---

## 14. Troubleshooting

| Issue | Fix |
|-------|-----|
| `UPGRADE FAILED` | `helm history`; rollback; check hooks/Jobs |
| Resources not updating | Wrong values file/context/namespace; immutability (e.g. selectors) |
| Subchart not present | `helm dependency update` |
| CRD issues | CRDs in `crds/` have special upgrade rules — read chart notes |
| Diff unknown | `helm get manifest` vs `helm template` |
| RBAC denied | Kube identity missing permissions |
| Name too long | Shorten release name / helper fullname override |

```bash
helm status payments -n payments
kubectl get all -n payments -l app.kubernetes.io/instance=payments
helm get values payments -n payments -a
```

---

## 15. Interview soundbite

> Helm packages Kubernetes YAML into charts configured by values and tracked as releases. I keep one chart in Git, overlay env values, and target cluster via kubecontext and namespace. Third-party apps come from chart repos/OCI like packages. Day-2 is upgrade, history, rollback — with lint/template in CI.
