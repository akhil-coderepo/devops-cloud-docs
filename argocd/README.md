# Argo CD — GitOps Hub

**Role:** Continuous delivery for Kubernetes. Git is the source of truth; the cluster is reconciled to it.

| Doc | What it is |
|-----|------------|
| [guide.md](./guide.md) | Install, CLI, repo credentials, Application, AppProject, ApplicationSet, sync, RBAC, day-2 |
| [interview-questions.md](./interview-questions.md) | Senior scenario bank (8–10 years, AWS/EKS) |

Pair with [Kubernetes](../kubernetes/), [Helm](../helm/), and [Terraform](../terraform/). Terraform builds the cluster. Helm packages apps. Argo CD applies them.

## Study order

1. guide.md sections 1–6 (install and first app)
2. guide.md sections 7–12 (projects, Helm, multi-cluster, failure)
3. interview-questions.md out loud, without looking at the answer first

## Lab checklist

- [ ] Argo CD pods Ready in `argocd`
- [ ] Admin password rotated; CLI login works
- [ ] Private Git repo connected
- [ ] One Application Healthy and Synced
- [ ] A deliberate drift is committed back or reverted by self-heal
- [ ] AppProject blocks a deploy to the wrong namespace
