# Terraform — Complete End-to-End Guide

IaC with Terraform: why it exists, vs cloud-specific tools, multi-region & multi-cloud moves, **enterprise-scale folder layout**, commands, state recovery, OSS vs HCP Terraform / Enterprise. Interviews: [interview-questions.md](./interview-questions.md).

---

## Contents

- [1. What Terraform is & problem statement](#1-what-terraform-is--problem-statement)
- [2. Why Terraform vs cloud-specific IaC](#2-why-terraform-vs-cloud-specific-iac)
- [3. Core concepts](#3-core-concepts)
- [4. Install & first commands](#4-install--first-commands)
- [5. Full command reference](#5-full-command-reference)
- [6. Providers, resources, variables, outputs](#6-providers-resources-variables-outputs)
- [7. Redeploy same code to another AWS region](#7-redeploy-same-code-to-another-aws-region)
- [8. Migrate AWS-coded infra to Azure — what changes](#8-migrate-aws-coded-infra-to-azure--what-changes)
- [9. Modules](#9-modules)
- [10. Folder structure — 5 envs × 18 microservices × 5 AWS accounts](#10-folder-structure--5-envs--18-microservices--5-aws-accounts)
- [11. State, lock files, backends](#11-state-lock-files-backends)
- [12. State deleted — recover; import & export](#12-state-deleted--recover-import--export)
- [13. Workspaces vs directories](#13-workspaces-vs-directories)
- [14. OSS Terraform vs HCP Terraform vs Terraform Enterprise](#14-oss-terraform-vs-hcp-terraform-vs-terraform-enterprise)
- [15. Enterprise / HCP setup outline](#15-enterprise--hcp-setup-outline)
- [16. Pricing, recommendation](#16-pricing-recommendation)
- [17. Where to install Terraform + CI/CD (CircleCI, GitHub Actions, GitLab)](#17-where-to-install-terraform--cicd-circleci-github-actions-gitlab)
- [18. Extra language concepts often asked in interviews](#18-extra-language-concepts-often-asked-in-interviews)
- [19. Security & best practices](#19-security--best-practices)
- [20. Troubleshooting](#20-troubleshooting)
- [21. Interview soundbite](#21-interview-soundbite)

---

## 1. What Terraform is & problem statement

**Terraform** is an **Infrastructure as Code (IaC)** tool: you declare desired infrastructure in **HCL** (`.tf` files); Terraform plans and applies changes via cloud APIs (**providers**).

### Problems it solves

| Problem | Without IaC | With Terraform |
|---------|-------------|----------------|
| ClickOps drift | Consoles differ per engineer | Code + review = same every time |
| Slow, error-prone rebuilds | Manual recreate on disaster | `terraform apply` from Git |
| No review trail | “Who opened port 22?” | PR on `.tf` + plan in CI |
| Multi-env inconsistency | Dev ≠ prod by accident | Modules + env tfvars |
| Multi-cloud / multi-account sprawl | Different tools/scripts | One workflow, many providers |

**Interview line:** Terraform makes infra **reviewable, repeatable, and recoverable**.

---

## 2. Why Terraform vs cloud-specific IaC

| Tool | Cloud | Language | Notes |
|------|-------|----------|-------|
| **AWS CloudFormation** / CDK | AWS | JSON/YAML / CDK | Deep AWS; AWS-only |
| **Azure Bicep** / ARM | Azure | Bicep/JSON | Best Azure native |
| **Google Deployment Manager** | GCP | YAML/Python | GCP-centric |
| **Pulumi** | Multi | General languages | Code-first alternative |
| **Terraform / OpenTofu** | Multi | HCL | One skill across clouds + SaaS |

### Why teams pick Terraform

1. **Multi-cloud / hybrid** — same `plan`/`apply` for AWS + Azure + GCP + Datadog + Kubernetes.  
2. **Huge module ecosystem** (registry).  
3. **State** tracks real IDs → precise updates/destroys.  
4. **Hiring** — common DevOps interview skill.  
5. Cloud-native tools win when you are **100% one cloud** and want deepest service coverage day-1 — Terraform providers lag occasionally on brand-new SKUs.

**Use both sometimes:** org standard = Terraform; break-glass / AWS-only org service = CFN.

---

## 3. Core concepts

| Concept | Meaning |
|---------|---------|
| **Configuration** | `.tf` / `.tf.json` files |
| **Provider** | Plugin talking to an API (`aws`, `azurerm`, …) |
| **Resource** | One object managed (`aws_instance`, `azurerm_resource_group`) |
| **Data source** | Read-only lookup |
| **Module** | Reusable package of config |
| **State** | Mapping config ↔ real-world IDs |
| **Plan** | Dry-run diff |
| **Apply** | Execute plan |
| **Backend** | Where state is stored (local, S3, HCP, …) |

```text
*.tf  →  terraform plan  →  execution plan  →  terraform apply  →  cloud APIs
                              ↑
                         terraform.tfstate
```

---

## 4. Install & first commands

```bash
# Windows: winget install Hashicorp.Terraform
# macOS: brew install terraform
# Linux: apt/yum from HashiCorp repo OR unzip binary
terraform version

terraform init      # download providers/modules, configure backend
terraform validate
terraform fmt -recursive
terraform plan -out=tfplan
terraform apply tfplan
terraform destroy
```

---

## 5. Full command reference

| Command | Use |
|---------|-----|
| `terraform init` | Init backend, providers, modules |
| `terraform init -upgrade` | Upgrade providers/modules |
| `terraform init -reconfigure` | Backend settings changed |
| `terraform fmt` / `fmt -check` | Format / CI check |
| `terraform validate` | Syntax + internal consistency |
| `terraform plan` | Show changes |
| `terraform plan -var-file=env/prod.tfvars` | Env-specific vars |
| `terraform plan -target=...` | Surgical (use sparingly) |
| `terraform apply` | Apply (prompts) |
| `terraform apply -auto-approve` | CI |
| `terraform apply tfplan` | Apply saved plan |
| `terraform destroy` | Destroy managed resources |
| `terraform refresh` / `apply -refresh-only` | Sync state from real world |
| `terraform output` / `output -json` | Read outputs |
| `terraform state list` | List resources in state |
| `terraform state show ADDR` | Detail one address |
| `terraform state mv A B` | Rename address in state |
| `terraform state rm ADDR` | Drop from state (keep cloud object) |
| `terraform state pull` | Download state JSON to stdout |
| `terraform state push` | Upload state (dangerous; rare) |
| `terraform import ADDR ID` | Bring existing object under management |
| `terraform graph` | DOT dependency graph |
| `terraform providers` | Provider requirements |
| `terraform workspace list/new/select` | Workspaces |
| `terraform force-unlock LOCK_ID` | Clear stale lock (careful!) |
| `terraform taint` / `untaint` | Deprecated → use `apply -replace=ADDR` |
| `terraform apply -replace=ADDR` | Force recreate one resource |
| `terraform console` | Eval expressions |
| `terraform login` | HCP Terraform credentials |
| `terraform test` | Native tests (modern versions) |

---

## 6. Providers, resources, variables, outputs

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket         = "acme-tfstate-prod"
    key            = "payments/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "acme-tf-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
  assume_role {
    role_arn = var.assume_role_arn
  }
}

variable "aws_region" { type = string }
variable "env" { type = string }

resource "aws_s3_bucket" "logs" {
  bucket = "${var.env}-acme-logs"
  tags   = { Environment = var.env }
}

output "logs_bucket" { value = aws_s3_bucket.logs.id }
```

---

## 7. Redeploy same code to another AWS region

Same account (or any account), **new region** — you do **not** rewrite all resources from scratch if modules are clean.

### What to change

| Item | Action |
|------|--------|
| `provider.region` / `var.aws_region` | Set to `eu-west-1` (example) |
| **State key / workspace** | **New state** — never share one state across two live stacks |
| Region-specific AZs | `us-east-1a` → `eu-west-1a` via data sources, not hardcode |
| AMI IDs | Lookup via `data "aws_ami"` — **don’t hardcode** AMI from us-east-1 |
| Regional services | Some services/endpoints differ; check provider docs |
| Route53 / global resources | May stay global; don’t duplicate carelessly |
| S3 bucket names | Globally unique — rename per region/env |

### Pattern A — separate env folder (recommended)

```bash
cd live/prod/us-east-1/payments-api
terraform apply
# new stack:
cd live/prod/eu-west-1/payments-api
# tfvars: aws_region=eu-west-1, unique names
terraform init && terraform apply
```

### Pattern B — same module, different backend key

```hcl
# backend key = "prod/eu-west-1/payments-api/terraform.tfstate"
```

### Pattern C — for_each regions (advanced)

One config creating parallel regional stacks — harder blast radius; prefer separate states for prod.

**Interview line:** Change region variable + AZ/AMI data sources + **new state key**; treat it as a **new deployment**, not an in-place region migrate (migrating *data* is a separate project).

---

## 8. Migrate AWS-coded infra to Azure — what changes

Terraform **workflow stays** (`init/plan/apply`). **Resources do not port 1:1.**

| Keep | Rewrite |
|------|---------|
| Module layout, env folders, CI plan/apply | `provider "aws"` → `provider "azurerm"` (+ `azurerm` features block) |
| Variable *names* for env/app | Resource types: `aws_vpc` → `azurerm_virtual_network`, etc. |
| Remote state idea | Backend: S3 → Azure Storage; Dynamo lock → blob lease / HCP |
| Outputs concept | IDs/names Azure-shaped |

### Practical migration steps

1. Map AWS building blocks → Azure equivalents (VNet, NSG, AKS vs EKS, ACR vs ECR).  
2. New modules under `modules/azure/...` (keep `modules/aws/...` until cutover).  
3. New `live/` stack for Azure subscription + new state.  
4. Dual-run period; migrate data; decommission AWS stack with `destroy` when safe.  

**You cannot** only search-replace `aws_` with `azurerm_`.

---

## 9. Modules

```text
modules/
  aws/
    network/          # VPC, subnets
    eks/
    rds/
    microservice/     # pattern: IAM + ECR + ECS/EKS deploy scaffolding
```

```hcl
module "payments_api" {
  source = "../../../modules/aws/microservice"
  name   = "payments-api"
  env    = var.env
  # ...
}
```

Version modules with Git tags: `source = "git::https://...//modules/aws/microservice?ref=v1.4.0"`.

---

## 10. Folder structure — 5 envs × 18 microservices × 5 AWS accounts

### Requirements (your scenario)

- **5 environments** — e.g. `dev`, `qa`, `staging`, `uat`, `prod`  
- **5 AWS accounts** — typically **1:1 with env** (recommended)  
- **18 microservices** — each needs repeatable infra (or shared platform + per-service slice)  
- Everything **module-based**

### Recommended layout (directory-per-env, not one giant state)

**One state per env per service (or per env per “layer”)** — avoids locking the world and limits blast radius.

```text
terraform-live/                         # root repo (or monorepo /infra)
├── modules/                            # reusable building blocks (no env secrets)
│   ├── aws/
│   │   ├── network/
│   │   ├── eks-cluster/
│   │   ├── rds-postgres/
│   │   ├── redis/
│   │   ├── s3-bucket/
│   │   ├── iam-irsa-role/
│   │   └── microservice/               # standard service footprint
│   │       ├── main.tf
│   │       ├── variables.tf
│   │       ├── outputs.tf
│   │       └── versions.tf
│   └── azure/                          # later multi-cloud
│       └── ...
│
├── live/                               # instantiated stacks (root modules)
│   ├── dev/                            # Account A (111111111111)
│   │   ├── account.hcl                 # optional terragrunt; or account.tfvars
│   │   ├── global/                     # optional: IAM OIDC, Route53 hub
│   │   │   └── main.tf
│   │   ├── shared/                     # VPC, EKS, shared RDS once per env
│   │   │   ├── backend.tf
│   │   │   ├── main.tf                 # module.network, module.eks
│   │   │   └── terraform.tfvars
│   │   └── services/
│   │       ├── payments-api/
│   │       │   ├── backend.tf          # key = dev/services/payments-api/terraform.tfstate
│   │       │   ├── main.tf             # module.microservice
│   │       │   ├── variables.tf
│   │       │   └── terraform.tfvars
│   │       ├── orders-api/
│   │       ├── ...                     # 18 services
│   │       └── notify-worker/
│   │
│   ├── qa/                             # Account B
│   │   ├── shared/
│   │   └── services/ ... (18)
│   ├── staging/                        # Account C
│   ├── uat/                            # Account D
│   └── prod/                           # Account E
│       ├── shared/
│       └── services/
│           ├── payments-api/
│           └── ...
│
├── policy/                             # optional OPA/Sentinel/Checkov
└── README.md
```

### Why this shape

| Choice | Rationale |
|--------|-----------|
| `modules/` separate from `live/` | Reuse; version; no copy-paste of VPC code × 5 × 18 |
| `live/<env>/shared` | One VPC/EKS per account — **don’t** create 18 VPCs |
| `live/<env>/services/<svc>` | Independent plan/apply & state per service |
| Env = account | Blast radius + billing + IAM isolation |
| Backend key includes env+service | Unique state objects |

### State key examples (S3)

```text
s3://acme-tfstate-dev/shared/terraform.tfstate
s3://acme-tfstate-dev/services/payments-api/terraform.tfstate
s3://acme-tfstate-prod/services/payments-api/terraform.tfstate
```

Use **per-account state buckets** (dev bucket in dev account, prod bucket in prod).

### Provider auth per account

```hcl
provider "aws" {
  region = var.aws_region
  assume_role {
    role_arn = "arn:aws:iam::${var.account_id}:role/TerraformApply"
  }
}
```

Or AWS SSO profiles: `AWS_PROFILE=acme-prod terraform apply`.

### Optional: Terragrunt

DRY backends/providers with `terragrunt.hcl` hierarchy — same folder idea, less duplicated `backend.tf`. Pure Terraform above is enough for interviews if you explain **why** states are split.

### 18 services — what each `main.tf` calls

```hcl
module "svc" {
  source = "../../../../modules/aws/microservice"
  name   = "payments-api"
  env    = "prod"
  # shared remote state data sources for VPC/EKS outputs:
  # data.terraform_remote_state.shared.outputs.private_subnet_ids
}
```

Shared stack outputs consumed via `terraform_remote_state` or a thin parameter store — **don’t** duplicate VPC in each service.

---

## 11. State, lock files, backends

### What state contains

- Resource addresses → cloud IDs  
- Dependencies, some attribute caches  
- **Secrets can appear** — treat state as **confidential**

### Local vs remote

| Local `terraform.tfstate` | Remote (S3/Azure/GCS/HCP) |
|---------------------------|---------------------------|
| Solo labs | Team + CI **required** |

### Locking

Concurrent applies corrupt state. Backends provide locks:

| Backend | Lock mechanism |
|---------|----------------|
| S3 | DynamoDB table (legacy) / S3 native lock (newer) |
| Azure Blob | Blob lease |
| GCS | Object lock / metadata |
| HCP Terraform | Built-in |

**Lock file** (conceptually): a lock entry (e.g. DynamoDB item) holding `LockID`, who, operation. Not always a file on disk for remote backends. Local might use `.terraform.tfstate.lock.info`.

```bash
terraform force-unlock LOCK_ID   # only if process died and lock is stale
```

### Example S3 backend

```hcl
terraform {
  backend "s3" {
    bucket         = "acme-tfstate-prod"
    key            = "services/payments-api/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "acme-tf-locks"
    encrypt        = true
  }
}
```

Enable bucket versioning + MFA delete where possible — **critical for recovery**.

---

## 12. State deleted — recover; import & export

### If state object deleted

1. **Stop applies** immediately.  
2. Restore from **S3 versioning** / blob soft-delete / HCP state history.  

```bash
# S3 previous version restore (AWS CLI sketch)
aws s3api list-object-versions --bucket acme-tfstate-prod --prefix services/payments-api/
aws s3api get-object --bucket ... --key ... --version-id VERSION terraform.tfstate
# then terraform state push  (careful) OR replace object and init
```

3. If **no backup**: rebuild state with **`terraform import`** for each resource (painful) or recreate infra in empty state (may fail on name conflicts — import is safer).

### Import

Bring existing cloud object under Terraform:

```bash
terraform import aws_s3_bucket.logs prod-acme-logs
# modern: import blocks in config (Terraform 1.5+)
```

```hcl
import {
  to = aws_s3_bucket.logs
  id = "prod-acme-logs"
}
```

Then `plan` until clean; commit config that matches reality.

### Export / read state

```bash
terraform state pull > backup.tfstate.json
terraform show -json > show.json
terraform state list
```

There is no single magical `terraform export` for all clouds; **`state pull`** + provider-specific tools / `terraformer` (third-party) for discovery.

### `state rm` vs destroy

- `state rm` — forget resource in state; **leave** cloud object  
- `destroy` — delete cloud object  

---

## 13. Workspaces vs directories

| Workspaces (`terraform workspace`) | Separate directories (`live/dev`, `live/prod`) |
|------------------------------------|-----------------------------------------------|
| Same config, different state keys | Clearer for different accounts/backends |
| Easy to mistake workspace | Explicit paths in Git |
| OK for light isolation | **Preferred** for multi-account prod |

**Recommendation for 5 accounts:** directories (or Terragrunt), not only workspaces.

---

## 14. OSS Terraform vs HCP Terraform vs Terraform Enterprise

| | **Terraform CLI (Community / local)** | **HCP Terraform** (SaaS; ex-Terraform Cloud) | **Terraform Enterprise (TFE)** |
|--|--------------------------------------|-----------------------------------------------|--------------------------------|
| Run location | Your laptop / your CI | HashiCorp-hosted runners / agents | **Self-hosted** platform |
| State | You manage backend | Built-in remote state + history | Same app, in your network |
| Collaboration | DIY PR plans | VCS-driven runs, UI, teams | Same + air-gap options |
| Policy | Checkov/OPA in CI | Policy as Code (Sentinel/OPA features by plan) | Strong governance |
| Cost estimation | Infracost DIY | Built-in on higher plans | Yes |
| SSO / audit | DIY | SSO; audit on higher plans | SAML, audit logging |
| Private module registry | Git modules / DIY | Built-in | Built-in |
| Best for | Individuals, small teams, full control of runners | Orgs wanting SaaS governance | Regulated / must self-host |

**OpenTofu** — open fork of Terraform; same day-to-day CLI skills; mention if license/OSS purity matters.

---

## 15. Enterprise / HCP setup outline

### HCP Terraform (SaaS) — quick path

1. Create org at Terraform Cloud / HCP Terraform.  
2. `terraform login` → generate token.  
3. Create **Organization → Workspace** per stack (e.g. `prod-payments-api`).  
4. Connect **VCS** (GitHub/GitLab) → working directory `live/prod/services/payments-api`.  
5. Set variables / variable sets (AWS creds via OIDC dynamic creds preferred).  
6. Enable **remote execution**; PR → speculative plan; merge → apply.  
7. Optional: Teams, branch controls, policy sets (Standard+).  

```hcl
terraform {
  cloud {
    organization = "acme"
    workspaces {
      name = "prod-payments-api"
    }
  }
}
```

### Terraform Enterprise (self-hosted) — outline

1. License from HashiCorp/IBM sales.  
2. Install per [TFE docs](https://developer.hashicorp.com/terraform/enterprise) (mounted disk / external services mode).  
3. Postgres + object storage + TLS certificates.  
4. Configure admin SSO (SAML).  
5. Same workspace/VCS model as HCP Terraform, inside your VPC.  
6. Backup TFE data; plan upgrades with vendor guidance.  

Exact installers change — treat this as architecture steps; follow current vendor runbooks for your version.

---

## 16. Pricing, recommendation

### Pricing (verify on [HashiCorp pricing](https://www.hashicorp.com/pricing) — changes)

| Offering | How you’re charged (typical) |
|----------|------------------------------|
| Terraform CLI | Free to download/use (license terms apply; BSL history — check current) |
| **HCP Terraform Free** | Limited (~**500 managed resources**) |
| **HCP Essentials** | From ~**$0.10 / resource / month** (PAYG) |
| **HCP Standard** | From ~**$0.47 / resource / month** — policy, cost estimation, etc. |
| **HCP Premium** | From ~**$0.99 / resource / month** — higher concurrency, enterprise features |
| **Terraform Enterprise** | **Custom** quote (self-managed) |

“Managed resource” ≈ resource instance in state — large estates add up; design modules so you’re not exploding resource counts needlessly.

### What should you recommend?

| Situation | Recommendation |
|-----------|----------------|
| Learning / small team / strong CI already (Atlantis, GitHub Actions + S3 state) | **CLI + remote state + CI** |
| Need UI, VCS runs, private registry, SSO quickly | **HCP Terraform** (start Free → Essentials) |
| Policy-as-code + cost + audit at scale | HCP **Standard/Premium** |
| Data residency / no SaaS | **Terraform Enterprise** (budget for ops) |
| Strict open-source requirement | Evaluate **OpenTofu** + DIY platforms |

**Default recommendation for most mid-size AWS shops:** start with **open CLI + S3 state + GitHub Actions**; adopt **HCP** when collaboration/governance pain appears — don’t buy Enterprise on day one without compliance driver.

---

## 17. Where to install Terraform + CI/CD (CircleCI, GitHub Actions, GitLab)

### Crystal clear: where does Terraform get installed?

| Place | Role |
|-------|------|
| **CI/CD runner / job container** | **Primary for team deploys** — install Terraform **here** (or use an image that already has it). Pipeline runs `init/plan/apply`. |
| **Developer laptop** | Optional — local `plan`/`validate` / debugging. Not required for prod apply if CI owns applies. |
| **HCP Terraform / TFE agents** | Alternative — runs happen on HashiCorp (or your agent), not your CircleCI VM. |
| **EC2 / EKS “jumphost”** | Optional bastion with TF + creds — works but worse than CI+OIDC (audit, drift, shared keys). |
| **Inside the VPC resources you create** | **No** — you don’t install Terraform on every EC2/Lambda you provision. TF is the **tool that calls cloud APIs** from outside (CI/laptop). |

```text
[Git repo: *.tf]
       │
       ▼
[CircleCI / GHA / GitLab runner]  ←── terraform binary installed on THIS machine/image
       │  init → plan → apply
       │  credentials: OIDC / env roles
       ▼
[AWS / Azure / GCP APIs]
       │
       ▼
[Remote state: S3 / Azure Blob / GCS]
```

**Open-source path:** install **Terraform CLI** (or OpenTofu) on the runner → use **your** remote state (S3+lock) → no HCP required.

---

### Install Terraform on a CI image (generic)

```bash
# Linux amd64 example — pin a version
TF_VERSION=1.9.8
curl -fsSL "https://releases.hashicorp.com/terraform/${TF_VERSION}/terraform_${TF_VERSION}_linux_amd64.zip" -o /tmp/tf.zip
sudo unzip -o /tmp/tf.zip -d /usr/local/bin
terraform version
```

Or use a maintained image: `hashicorp/terraform:1.9.8` as the job container (CircleCI `docker:` / GHA `container:`).

---

### Recommended pipeline shape (any CI)

```text
1) checkout
2) terraform fmt -check / validate
3) terraform init -input=false
4) terraform plan -input=false -out=tfplan
5) (PR) publish plan artifact / comment
6) (main/prod) terraform apply -input=false tfplan   # after approval
```

Auth: prefer **OIDC → cloud role** (AWS IAM role, Azure federated identity). Avoid long-lived access keys in CI when possible.

---

### CircleCI example (open-source Terraform → AWS)

`.circleci/config.yml` sketch:

```yaml
version: 2.1

orbs:
  aws-cli: circleci/aws-cli@4.1.3   # optional helpers

jobs:
  terraform-plan:
    docker:
      - image: hashicorp/terraform:1.9.8
    working_directory: /tmp/project/live/dev/services/payments-api
    steps:
      - checkout:
          path: /tmp/project
      - run:
          name: Terraform init & plan
          command: |
            terraform init -input=false
            terraform fmt -check -recursive /tmp/project
            terraform validate
            terraform plan -input=false -out=tfplan
      - persist_to_workspace:
          root: /tmp/project/live/dev/services/payments-api
          paths: [tfplan, .terraform, .terraform.lock.hcl]

  terraform-apply:
    docker:
      - image: hashicorp/terraform:1.9.8
    working_directory: /tmp/project/live/dev/services/payments-api
    steps:
      - checkout:
          path: /tmp/project
      - attach_workspace:
          at: /tmp/project/live/dev/services/payments-api
      - run:
          name: Terraform apply saved plan
          command: terraform apply -input=false tfplan

workflows:
  deploy:
    jobs:
      - terraform-plan
      - terraform-apply:
          requires: [terraform-plan]
          filters:
            branches:
              only: main
          # add manual approval job in front for prod
```

**CircleCI project settings:** store nothing sensitive in Git. Use OIDC (CircleCI ↔ AWS IAM) or context env vars for roles. Backend bucket/key must be reachable from the job.

Working directory = the **root module** path (`live/<env>/services/<svc>`), not the monorepo root (unless that’s intentional).

---

### GitHub Actions (same idea)

```yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    defaults:
      run:
        working-directory: live/dev/services/payments-api
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.8
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::ACCOUNT:role/TerraformPlan
          aws-region: us-east-1
      - run: terraform init -input=false
      - run: terraform plan -input=false -out=tfplan
```

### GitLab CI

```yaml
default:
  image:
    name: hashicorp/terraform:1.9.8
    entrypoint: [""]

plan:
  script:
    - cd live/dev/services/payments-api
    - terraform init -input=false
    - terraform plan -input=false -out=tfplan
  artifacts:
    paths: [live/dev/services/payments-api/tfplan]
```

### Atlantis (PR automation alternative)

Bot on PRs runs plan/apply via comments — still needs Terraform on the Atlantis server/pod, remote state, and cloud credentials.

---

## 18. Extra language concepts often asked in interviews

| Concept | What to know |
|---------|----------------|
| **Data sources** | Read existing objects (`data "aws_ami"`); don’t create |
| **`depends_on`** | Explicit dependency when reference doesn’t express it |
| **`lifecycle`** | `ignore_changes`, `prevent_destroy`, `create_before_destroy` |
| **`count` / `for_each`** | Prefer `for_each` with stable keys |
| **Dynamic blocks** | Generate nested blocks (e.g. SG rules) from collections |
| **Locals** | Named expressions for DRY |
| **Provisioners** | `local-exec` / `remote-exec` — **last resort**; prefer cloud-init/user_data/CM |
| **`moved` block** | Refactor addresses without destroy/recreate |
| **`import` block** | Declarative import (TF 1.5+) |
| **Sensitive vars** | Redacted in logs; still may sit in state |
| **`.terraform.lock.hcl`** | Provider checksum lock — **commit it** |
| **Partial backend config** | Pass `-backend-config=` in CI for bucket/key |
| **`terraform test`** | Native tests for modules |
| **Override files** | `*_override.tf` — rare; know they exist |
| **Null resource / replace_triggered_by** | Force side effects carefully |
| **Check blocks** | Assertions on values (modern TF) |

```hcl
lifecycle {
  prevent_destroy = true
  ignore_changes  = [tags["LastTouched"]]
}

moved {
  from = aws_s3_bucket.old
  to   = aws_s3_bucket.logs
}
```

---

## 19. Security & best practices

- Remote state + encryption + versioning + tight IAM  
- No secrets in Git — use Vault/SSM/CI secrets / sensitive vars  
- Pin provider and module versions; commit `.terraform.lock.hcl`  
- `terraform plan` before every apply; apply the **saved plan** in CI  
- Least-privilege apply roles; OIDC not static keys  
- Prevent casual `force-unlock` / `destroy` in prod  
- Tag all resources with `env`, `owner`, `service`  
- Drift: scheduled `plan` in CI  

---

## 20. Troubleshooting

| Issue | Fix |
|-------|-----|
| State lock | Wait; or `force-unlock` if sure stale |
| Backend changed | `init -reconfigure` |
| Provider auth | SSO profile / assume role / OIDC in CI |
| 18 services locked | Split states — don’t one mega-state |
| Orphan cloud resource | `import` or delete manually |
| Accidental destroy | State version restore; deny `destroy` in prod CI |
| Region AMI errors | Data source AMI filter |
| CI can’t see modules | Correct `working_directory` / checkout path |
| Plan/apply mismatch | Apply the **exact** `tfplan` artifact from plan job |

---

## 21. Interview soundbite

> Terraform is multi-cloud IaC with plan/apply and state. For deploys I install the **CLI on the CI runner** (CircleCI/GitHub image), not on each server — OIDC to the account, remote state in S3, plan on PR, apply on main. Multi-region means new state + region-aware data; Azure means new modules. Five accounts and eighteen services → modules + shared stack + per-service states. HCP/Enterprise are optional governance layers on top of the same open CLI workflow.
