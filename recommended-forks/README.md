# Top 10 GitHub Repos to Fork (AWS + Azure + DevOps)

Fork these into **akhil-coderepo** for interview prep, labs, and long-term reference.  
They cover IaC, CI/CD, containers, Kubernetes, and multi-cloud patterns used in real hiring loops.

---

## Fork status on `akhil-coderepo` (Dec 2026)

| # | Upstream | Your fork | Status |
|---|----------|-----------|--------|
| 1 | aws/aws-eks-best-practices | https://github.com/akhil-coderepo/aws-eks-best-practices | Forked |
| 2 | aws-samples/aws-workshop-for-kubernetes | https://github.com/akhil-coderepo/aws-workshop-for-kubernetes | Forked |
| 3 | hashicorp/terraform-provider-aws | https://github.com/akhil-coderepo/terraform-provider-aws | Forked |
| 4 | aws-ia/terraform-aws-eks-blueprints | https://github.com/akhil-coderepo/terraform-aws-eks-blueprints | Forked |
| 5 | Azure/azure-quickstart-templates | https://github.com/akhil-coderepo/azure-quickstart-templates | Forked |
| 6 | Azure/AKS | https://github.com/akhil-coderepo/AKS | Forked |
| 7 | Azure/azure-cli | https://github.com/akhil-coderepo/azure-cli | Forked |
| 8 | kubernetes/kubernetes | — | Click: https://github.com/kubernetes/kubernetes/fork |
| 9 | helm/helm | — | Click: https://github.com/helm/helm/fork |
| 10 | actions/runner-images | — | Click: https://github.com/actions/runner-images/fork |

> #8–#10 hit GitHub's temporary fork rate limit from the CLI. Use the one-click fork links above (wait ~10 minutes if it still blocks).

### CLI (after rate limit cools)

```bash
gh repo fork kubernetes/kubernetes --clone=false
gh repo fork helm/helm --clone=false
gh repo fork actions/runner-images --clone=false
```

---

## The Top 10

| # | Repo | Cloud / Domain | Why it helps (interviews + daily work) | URL |
|---|------|----------------|----------------------------------------|-----|
| 1 | **aws/aws-eks-best-practices** | AWS / Kubernetes | EKS security, networking, scaling—common senior DevOps questions | https://github.com/aws/aws-eks-best-practices |
| 2 | **aws-samples/aws-workshop-for-kubernetes** | AWS / K8s | Hands-on K8s on AWS patterns; great lab material | https://github.com/aws-samples/aws-workshop-for-kubernetes |
| 3 | **hashicorp/terraform-provider-aws** | AWS / IaC | How real AWS resources are modeled; provider docs + examples | https://github.com/hashicorp/terraform-provider-aws |
| 4 | **aws-ia/terraform-aws-eks-blueprints** | AWS / EKS / Terraform | Production-style EKS add-ons & blueprints used in enterprises | https://github.com/aws-ia/terraform-aws-eks-blueprints |
| 5 | **Azure/azure-quickstart-templates** | Azure / ARM / Bicep | Official Azure IaC samples; interview gold for Azure roles | https://github.com/Azure/azure-quickstart-templates |
| 6 | **Azure/AKS** | Azure / Kubernetes | AKS engine docs, samples, troubleshooting references | https://github.com/Azure/AKS |
| 7 | **Azure/azure-cli** | Azure / CLI | Understand how Azure APIs map to `az` commands | https://github.com/Azure/azure-cli |
| 8 | **kubernetes/kubernetes** | Cloud-native | Source of truth for K8s behavior; read KEPs & release notes | https://github.com/kubernetes/kubernetes |
| 9 | **helm/helm** | DevOps / Packaging | Chart structure, hooks, values—core CKA/CKAD + job skill | https://github.com/helm/helm |
| 10 | **actions/runner-images** | DevOps / CI | How GitHub-hosted runners & CI environments actually work | https://github.com/actions/runner-images |

> Alternate #10 if you want pure pipelines: [**actions/starter-workflows**](https://github.com/actions/starter-workflows)

---

## Bonus shortlist (fork next)

| Repo | Focus | URL |
|------|-------|-----|
| `antonbabenko/terraform-best-practices` | Terraform structure / modules | https://github.com/antonbabenko/terraform-best-practices |
| `terraform-aws-modules/terraform-aws-vpc` | Production VPC module patterns | https://github.com/terraform-aws-modules/terraform-aws-vpc |
| `prometheus-operator/kube-prometheus` | Observability stack on K8s | https://github.com/prometheus-operator/kube-prometheus |
| `argoproj/argo-cd` | GitOps interviews | https://github.com/argoproj/argo-cd |
| `aquasecurity/trivy` | Container & IaC scanning | https://github.com/aquasecurity/trivy |
| `microsoft/azure-pipelines-yaml` | Azure DevOps YAML pipelines | https://github.com/microsoft/azure-pipelines-yaml |
| `aws/aws-cdk` | App-centric IaC (TypeScript/Python) | https://github.com/aws/aws-cdk |

---

## Interview study map

| Topic | Primary forks |
|-------|----------------|
| EKS design & ops | aws-eks-best-practices, terraform-aws-eks-blueprints |
| Azure landing / AKS | azure-quickstart-templates, AKS |
| Terraform depth | terraform-provider-aws, terraform-best-practices, VPC module |
| Kubernetes internals | kubernetes/kubernetes, helm/helm |
| CI/CD | actions/runner-images, starter-workflows, azure-pipelines-yaml |
| Security / GitOps | trivy, argo-cd, kube-prometheus |

---

## Suggested local workflow

```bash
mkdir -p ~/forks && cd ~/forks
gh repo fork aws/aws-eks-best-practices --clone
# Read README + docs/ weekly; take notes in devops-cloud-docs
```

Keep this `recommended-forks` folder updated as you discover new star repos from interviews.
