# SonarQube — Static Code Analysis Hub

**SonarQube** continuously inspects source code for **bugs**, **vulnerabilities**, **code smells**, **duplication**, and **coverage** (when tests report it), with a **Quality Gate** in CI.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Pinned for labs:** Community Build **26.11.0.134175** (`sonarqube:26.11.0.134175-community`)  
**UI:** http://localhost:9000 or cloud VM / DNS on **:9000** (or HTTPS proxy)  
**Official docs:** https://docs.sonarsource.com/

---

## Guides (2 files)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | **Full end-to-end** — problems, architecture, **requirements**, **ZIP + Docker + cloud VM**, UI, projects/keys, tokens, Java/Node/Python, scanner install, analysis params, ratings/Clean as You Code, issue workflow, branches/PR edition limits, webhooks/CE, users/SSO, plugins, SonarLint, .NET/Go/monorepo, HTTPS/monitoring, backup/upgrade, vs ESLint/Trivy, Azure DevOps, E2E lab, troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Basic → detailed → programmatic → ops scenarios |

Use the **Contents** list at the top of `guide.md` (sections 1–31).

---

## Study order

1. §1–3 problems & architecture  
2. §4 install (requirements → ZIP → Docker → cloud)  
3. §5–12 UI, projects, languages, gates  
4. §13–14 CI/CD & API/CSV  
5. §15–29 scanner, params, CE/webhooks, ops, lab  
6. Interview bank  

---

## Checklist

- [ ] Requirements + ZIP **and** Docker explained  
- [ ] UI local **and** cloud (SG, base URL)  
- [ ] Java / Node / Python scans + coverage  
- [ ] Quality Gate + `qualitygate.wait` / webhook  
- [ ] Background Tasks / CE vs scanner exit  
- [ ] Duplicate **project keys** not allowed  
- [ ] Backup + upgrade outline  
- [ ] Sonar vs linters vs Trivy  
