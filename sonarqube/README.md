# SonarQube — Static Code Analysis Hub

**SonarQube** continuously inspects source code for **bugs**, **vulnerabilities**, **code smells**, **duplication**, and **coverage** (when tests report it). Teams use it as a quality gate before merge/deploy.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Pinned for labs:** SonarQube Community Build **26.11.0.134175** (`sonarqube:26.11.0.134175-community`)  
**UI default:** http://localhost:9000 (`admin` / `admin` → forced password change)  
**Official docs:** https://docs.sonarsource.com/

---

## Guides (2 files — keep the flow together)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [guide.md](./guide.md) | Use cases & problem statements · architecture · Docker/local install · UI setup (projects, duplication, vulnerabilities, quality gates) · Java / Node.js / Python analysis · local testing · **CI/CD** (Jenkins, GitHub Actions, GitLab) · tokens · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Basic → detailed → programmatic interview bank |

---

## Suggested study order

1. Problem statement + architecture (start of `guide.md`)  
2. Run SonarQube locally (Docker) + first login / UI tour  
3. Analyze a sample Java, then Node, then Python project  
4. Wire CI quality gate  
5. Drill `interview-questions.md` out loud  

---

## Quick lab checklist

- [ ] SonarQube up on `:9000`; password changed  
- [ ] Created project + token  
- [ ] Ran scanner for at least one language (Java / Node / Python)  
- [ ] Explained Bugs vs Vulnerabilities vs Code Smells vs Duplications  
- [ ] Quality Gate failed intentionally then fixed  
- [ ] CI job posts analysis and waits for gate  
- [ ] Answered: can two projects share the same **project key**? (**No**)  
