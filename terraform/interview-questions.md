# Terraform Interview Questions (Scenario-Heavy)

Pair with [guide.md](./guide.md).

---

## A. Fundamentals

**Q1. What problem does Terraform solve?**  
**A:** Repeatable, reviewable infrastructure via code — reduces ClickOps drift and speeds rebuilds.

**Q2. Terraform vs CloudFormation / Bicep?**  
**A:** CFN/Bicep = deepest single-cloud native. Terraform = one workflow across AWS/Azure/GCP/SaaS; slight lag on brand-new SKUs possible.

**Q3. State file purpose?**  
**A:** Maps config addresses to real IDs so Terraform knows what to update/destroy.

**Q4. Why remote state + locking?**  
**A:** Team/CI sharing; locks prevent concurrent apply corruption.

**Q5. Plan vs apply?**  
**A:** Plan = dry-run; apply = execute (preferably the saved plan).

---

## B. Multi-region / multi-cloud scenarios

**S1. Same stack must run in `us-east-1` and `eu-west-1`.**  
**A:** New state key (or folder); set region var; replace hardcoded AZs/AMIs with data sources; unique global names (S3). Don’t reuse one state for two regions.

**S2. “Just change region in provider and re-apply on same state?”**  
**A:** Dangerous — Terraform will try destroy/recreate across regions incorrectly. Use a **new** stack/state.

**S3. AWS modules must move to Azure in 6 months.**  
**A:** Keep workflow; rewrite resources/providers/modules; new Azure backend/state; map VPC→VNet etc.; dual-run then cutover. No search-replace portability.

**S4. Hardcoded AMI `ami-0abc` breaks in new region.**  
**A:** `data "aws_ami"` filters (name/owner) per region.

---

## C. Folder / multi-account scenarios (5×18×5)

**S5. Design for 5 envs, 5 accounts, 18 microservices.**  
**A:** `modules/aws/...` + `live/<env>/shared` (VPC/EKS) + `live/<env>/services/<svc>` each with own backend key; env≈account; remote_state for shared outputs.

**S6. Why not one state for all 18 services in prod?**  
**A:** Lock contention, huge plans, blast radius, slow applies, risky destroys.

**S7. Where does the VPC live?**  
**A:** Once under `live/prod/shared`, not inside each microservice module instance.

**S8. How does payments-api get subnet IDs?**  
**A:** `data.terraform_remote_state.shared.outputs` or SSM/parameter outputs — not copy-paste.

**S9. Dev engineer nearly destroyed prod.**  
**A:** Separate accounts/roles; prod apply only via CI approvals; no shared local credentials; deny destroy in prod pipeline.

---

## D. State disaster scenarios

**S10. Someone deleted the state object in S3.**  
**A:** Halt applies; restore from **versioning**; if gone, `import` inventory or rebuild carefully.

**S11. Apply fails: state locked.**  
**A:** Check running pipeline/user; if crash left stale lock → `force-unlock` with ID after confirmation.

**S12. Need to rename `aws_s3_bucket.app` to `aws_s3_bucket.logs` without recreate.**  
**A:** `terraform state mv aws_s3_bucket.app aws_s3_bucket.logs` (+ config rename).

**S13. Bucket created manually; now manage with TF.**  
**A:** Write resource block → `terraform import ADDR ID` → plan until empty.

**S14. Want to keep cloud resource but stop managing it.**  
**A:** `terraform state rm ADDR` (not destroy).

**S15. Export state for audit.**  
**A:** `terraform state pull` / `terraform show -json` (redact secrets).

---

## E. Commands (programmatic)

**Q16. Day-0 sequence?**  

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

**Q17. Force recreate one instance?**  

```bash
terraform apply -replace=aws_instance.web
```

**Q18. Backend config changed?**  

```bash
terraform init -reconfigure
```

**Q19. List resources in state?**  

```bash
terraform state list
```

---

## F. OSS vs Enterprise / HCP scenarios

**S20. Startup, 3 engineers, AWS only.**  
**A:** Recommend **CLI + S3/DynamoDB + GitHub Actions**; revisit HCP when governance hurts.

**S21. Bank needs SAML, audit, self-hosted runners, no SaaS.**  
**A:** **Terraform Enterprise** (custom $$) or DIY with strong controls; HCP may be blocked by policy.

**S22. Leadership asks HCP vs free.**  
**A:** Free ≤ ~500 managed resources; then Essentials ~$0.10/resource/mo, Standard ~$0.47, Premium ~$0.99 — verify current pricing. Value = remote runs, VCS, policy, registry.

**S23. How do you “set up Enterprise”?**  
**A:** License → install TFE (vendor docs) with Postgres/object storage/TLS → SSO → workspaces/VCS → agent pools → backup/upgrade process.

**S24. OpenTofu?**  
**A:** Open fork; similar workflow — discuss if license/OSS is a hard requirement.

---

## G. Collaboration / CI scenarios

**S25. Two PRs plan the same workspace.**  
**A:** Locking serializes apply; speculative plans OK; avoid manual applies.

**S26. Plan in CI shows no change but drift exists.**  
**A:** Refresh issues, ignored changes, or wrong workspace/account — verify credentials and `terraform plan -refresh-only`.

**S27. Long-lived AKIA keys in TF_VAR.**  
**A:** Switch to OIDC assume role per account; rotate/disable static keys.

**S27b. Where do you install open-source Terraform for CircleCI deploys?**  
**A:** On the **CI job image/runner** (e.g. `hashicorp/terraform:x.y.z` or unzip binary into the job). Not on each EC2 you create. Laptop optional for local plans; state stays remote (S3).

**S27c. CircleCI apply flow?**  
**A:** Checkout → `working_directory` = root module → `init` → `plan -out=tfplan` → (approval) → `apply tfplan` with OIDC/role to the target account.

**S27d. lifecycle prevent_destroy?**  
**A:** Blocks destroy/recreate of that resource — guardrails for DBs/buckets; can block intentional teardown until removed.

---

## H. Module / design scenarios

**S28. Copy-paste VPC code into 18 services.**  
**A:** Wrong — shared module + one shared stack per env.

**S29. Module source without version.**  
**A:** Pin `?ref=v1.2.3` or registry version — reproducibility.

**S30. `count` vs `for_each` for subnets?**  
**A:** Prefer `for_each` with stable keys so removal doesn’t shift indexes.

---

## I. Rapid-fire

| Term | One-liner |
|------|-----------|
| Provider | API plugin |
| Backend | State storage |
| Workspace | Alternate state slot |
| Drift | Reality ≠ state/config |
| Sensitive | Redacted in CLI output |
| Terragrunt | DRY wrapper (optional) |
| Sentinel/OPA | Policy as code |
| Managed resource | Billable unit on HCP |

---

## J. Closing pitch (60–90 seconds)

> Terraform gives us multi-cloud IaC with plan/apply and state. For five accounts and eighteen services I’d use versioned modules, a shared layer per env, and per-service states under `live/<env>/services/...`. Multi-region is a new state plus region-aware data sources; Azure means new providers/modules. I’d start with open Terraform CLI and remote state; move to HCP or Enterprise when we need managed runs, policy, and SSO — priced per managed resource or custom for TFE. State is sacred: versioning, locks, import for adoption, restore before rebuild.
