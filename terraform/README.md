# Terraform — Infrastructure as Code Hub

**Terraform** provisions and changes cloud/on-prem infrastructure safely and repeatedly from code.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**CLI:** Terraform (HashiCorp) · commercial: **HCP Terraform** / **Terraform Enterprise**  
**Docs:** https://developer.hashicorp.com/terraform

---

## Guides (2 files)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | Problem/why vs CFN/Bicep · multi-region · AWS→Azure · **folder structure (5 envs × 18 services × 5 accounts)** · commands · state/lock/import/recover · OSS vs HCP/Enterprise (setup, benefits, pricing, recommendation) · workspaces · CI · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Heavy **scenario-based** interview bank |

---

## Study order

1. Why Terraform + vs cloud-native IaC  
2. Commands + state mental model  
3. Modules + multi-account folder layout  
4. Region clone & Azure portability  
5. OSS vs Enterprise decision  
6. Interview scenarios out loud  

---

## Lab checklist

- [ ] `init` → `plan` → `apply` → `destroy` on a tiny AWS/Azure lab  
- [ ] Remote state + lock (S3+DynamoDB or Azure Blob)  
- [ ] Module for one microservice pattern  
- [ ] Explain 5-account / 5-env layout from the guide  
- [ ] `terraform import` one resource; explain state loss recovery  
