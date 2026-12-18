# Keycloak — Identity & Access Management Hub

**Keycloak** is open-source **IAM**: single sign-on (SSO), user federation, identity brokering, and fine-grained authorization for apps and APIs — OIDC / OAuth 2.0 / SAML.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Pinned:** **26.8.2** · `quay.io/keycloak/keycloak:26.8.2`  
**Admin UI:** http://localhost:8080 (lab)  
**Official:** https://www.keycloak.org/

---

## Guides (2 files)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | What/why · vs **AWS Cognito** + cost · realms/clients (one KC vs many) · JWT · Docker/Compose · expose/UI · **EKS** · app integration · users/roles · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Basic → detailed → scenario |

---

## Study order

1. guide.md sections 1–8 (what it is, Cognito, tokens)  
2. Section 19 in order (empty server → token with a role)  
3. Sections 20–21 (EKS, then API, then Kong)  
4. interview-questions.md from section 1 through section 5 — do not skip ahead  

---

## Lab checklist

- [ ] Explain Keycloak vs Cognito (ops + cost)  
- [ ] Run Docker `start-dev`; open Admin UI  
- [ ] Create realm + client + user; get a token  
- [ ] Answer: one Keycloak / many realms vs many installs  
- [ ] Sketch EKS Ingress + TLS for Keycloak  
