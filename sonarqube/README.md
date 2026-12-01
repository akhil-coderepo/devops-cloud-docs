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
| 1 | [guide.md](./guide.md) | Use cases · **system requirements** · **ZIP/binary + Docker + cloud VM** installs (UI works local *and* cloud) · UI · Java/Node/Python · CI/CD · troubleshooting |
| 2 | [interview-questions.md](./interview-questions.md) | Basic → detailed → programmatic interview bank |

---

## Suggested study order

1. Requirements + install paths in `guide.md` §4 (ZIP **and** Docker; local **and** cloud)  
2. Bring UI up → first login  
3. Analyze Java, then Node, then Python  
4. Wire CI quality gate  
5. Drill `interview-questions.md` out loud  

---

## Quick lab checklist

- [ ] Can state CPU/RAM/disk/Java/Postgres requirements  
- [ ] Installed via **Docker** *or* **ZIP** at least once  
- [ ] Know UI works on localhost **without** cloud; cloud VM = shared access  
- [ ] Cloud: SG/NSG for 9000/443 + Server base URL set  
- [ ] SonarQube up on `:9000`; password changed  
- [ ] Created project + token; scanned one language  
- [ ] Quality Gate + CI wait  
- [ ] Duplicate **project keys** not allowed  
