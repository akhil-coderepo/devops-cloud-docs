# SonarQube Interview Questions

Progression: **Basic → Detailed → Programmatic / scenario**. Pair with [guide.md](./guide.md).

---

## A. Basic

**Q1. What is SonarQube?**  
**A:** A platform for continuous **static code analysis** — bugs, vulnerabilities, code smells, duplication, and (with reports) coverage — with dashboards and Quality Gates.

**Q2. What problem does it solve?**  
**A:** Catches quality and security issues in source before merge/deploy; gives a shared pass/fail bar instead of only human review.

**Q3. Static vs dynamic analysis?**  
**A:** Static = without executing the program (SonarQube). Dynamic = while running (tests, DAST, runtime profilers).

**Q4. Default local URL and login?**  
**A:** `http://localhost:9000`, initially `admin`/`admin`, then forced password change.

**Q5. Bug vs Vulnerability vs Code Smell?**  
**A:** Bug = reliability; Vulnerability = security defect; Code smell = maintainability / design debt.

**Q6. What is a Quality Gate?**  
**A:** Set of conditions that mark a project analysis **Passed** or **Failed** (e.g. no new bugs).

**Q7. What is a project key?**  
**A:** Unique identifier for a Sonar project. Scanners must send the same key to update that project.

**Q8. Can two projects have the same project key?**  
**A:** **No.** Keys are unique. Same key = same project (new analysis overwrites metrics/history continuum on that project).

**Q9. Does SonarQube run your unit tests?**  
**A:** No. CI/tests produce coverage reports; Sonar **imports** them.

**Q10. Community Build vs commercial SonarQube Server?**  
**A:** Community Build is free self-managed core. Commercial adds deeper branch/PR features, scale, advanced security, support — depending on edition.

**Q10b. Do I need cloud to use the SonarQube UI?**  
**A:** **No.** UI is the web app on port 9000. Local Docker/ZIP → `http://localhost:9000`. Cloud VM → same UI on the VM IP/DNS for the team/CI.

**Q10c. ZIP/binary vs Docker — which is required?**  
**A:** Neither is mandatory. Both are official. ZIP needs JDK 21+ on the host; Docker bundles the runtime. Sonar often recommends Docker/Helm; interviews expect you to know both.

**Q10d. Typical small-install hardware?**  
**A:** ~2 CPU, 4 GB RAM min / 8 GB recommended, ~30 GB disk, ≥10% free, Postgres for non-demo, Linux `vm.max_map_count=262144`.

---

## B. Detailed

**Q11. Sketch architecture.**  
**A:** Scanner on laptop/CI → SonarQube server (web + compute) → database (Postgres in real setups). Browser reads UI. Search/index embedded for issues/code.

**Q12. Why not H2 in production?**  
**A:** Embedded DB is for eval; team use needs external **PostgreSQL** for durability and size.

**Q13. Quality Profile vs Quality Gate?**  
**A:** Profile = **which rules** analyze the code. Gate = **pass/fail thresholds** after analysis.

**Q14. What is “New Code”?**  
**A:** Metrics/issues on recent changes (days / since version / reference). Gates usually enforce quality on new code so legacy doesn’t forever fail the gate.

**Q15. Security Hotspot vs Vulnerability?**  
**A:** Vulnerability = treated as security issue to fix. Hotspot = sensitive pattern needing **human review** (mark safe/fixed).

**Q16. How does duplication show up?**  
**A:** Duplicated line density and blocks under **Measures** / **Code**; gates can fail on new duplication %.

**Q17. Java analysis — what must exist?**  
**A:** Sources + compiled **binaries** for proper Java rules. Maven/Gradle Sonar plugins set `sonar.java.binaries`. Prefer `mvn sonar:sonar` over blind CLI for Java.

**Q18. Node analysis essentials?**  
**A:** `sonar-project.properties` with `sonar.sources`, exclude `node_modules`, run tests for `lcov.info`, point `sonar.javascript.lcov.reportPaths`.

**Q19. Python analysis essentials?**  
**A:** `sonar.sources`, `sonar.python.version`, optional `coverage.xml` via `sonar.python.coverage.reportPaths`, exclude venvs.

**Q20. How do you fail CI on quality?**  
**A:** `-Dsonar.qualitygate.wait=true` (scanner/Maven) so the job waits for server-side gate and exits non-zero on failure.

**Q21. Token types / security?**  
**A:** User tokens for analysis; store in CI secrets; revoke if leaked; don’t commit to Git.

**Q22. Same Git repo, two Sonar projects?**  
**A:** Possible with two keys (e.g. wrong CI config). Prefer one key per deliverable unless intentional (multi-module strategies).

**Q23. SonarQube vs SonarCloud vs SonarLint?**  
**A:** SonarQube = self-hosted server; SonarCloud = SaaS; SonarLint = IDE extension that can connect to server/cloud for early feedback.

**Q24. SonarQube vs Trivy?**  
**A:** Sonar → source quality/security patterns. Trivy → container/OS/lib CVEs & misconfig. Complementary in DevSecOps.

**Q25. How do you handle false positives?**  
**A:** Mark False Positive / Won’t Fix with comment; narrow rule in profile; `# NOSONAR` sparingly with justification; fix legitimate issues.

---

## C. Programmatic / hands-on

**Q26. Docker one-liner to run Community Build?**  

```bash
docker run -d --name sonarqube -p 9000:9000 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:26.11.0.134175-community
```

**Q26b. ZIP start command (Linux)?**  

```bash
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
```

**Q26c. Cloud UI not opening — first checks?**  
**A:** VM running; Sonar process/container up; SG/NSG/ufw allows 9000; browsing correct public IP; Server base URL; `curl -I http://IP:9000` from laptop.

**Q27. Maven analyze with gate wait?**  

```bash
export SONAR_TOKEN=squ_xxx
mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=$SONAR_TOKEN \
  -Dsonar.qualitygate.wait=true
```

**Q28. Minimal `sonar-project.properties` for Node?**  

```properties
sonar.projectKey=com.example:demo-node
sonar.sources=src
sonar.exclusions=**/node_modules/**
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

**Q29. Python coverage + scan?**  

```bash
pytest --cov=src --cov-report=xml
sonar-scanner -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_TOKEN
# with sonar.python.coverage.reportPaths=coverage.xml in properties
```

**Q30. Check gate via API?**  

```bash
curl -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=com.example:demo-java"
```

**Q31. Jenkins integration points?**  
**A:** SonarQube plugin; configure server; `withSonarQubeEnv`; Maven/scanner step; optional quality gate webhook / wait.

**Q32. GitHub Actions critical settings?**  
**A:** `SONAR_TOKEN` + `SONAR_HOST_URL` secrets; `fetch-depth: 0`; build/test before scan; pin actions; PR vs main triggers.

**Q33. Write a gate condition set you’d use for a payments service.**  
**A:** New bugs = 0; new vulns = 0; coverage on new code ≥ 80%; new duplication ≤ 3%; keep legacy on “overall” gradual cleanup.

**Q34. Analysis shows 0 lines — debug steps?**  
**A:** Wrong working directory; `sonar.sources` empty; everything excluded; not committed empty repo; for Java, wrong modules.

**Q35. CI runner uses `localhost:9000` and fails — why?**  
**A:** `localhost` is the runner itself, not your laptop Sonar. Use reachable URL (Docker network DNS, internal LB, tunnel).

---

## D. Scenario round

**S1. Gate red after clean build**  
Open project overview → failed conditions → Issues on new code → fix or adjust unjustified gate → re-run.

**S2. Manager wants CSV of all vulnerabilities**  
Use `api/issues/search` filtered by type/severity → script JSON to CSV; or dashboard export process your org standardizes.

**S3. Monorepo Java + Node**  
Two project keys (or monorepo pattern with modules); two scan steps; shared Sonar server; gates per project.

**S4. Developers ignore Sonar**  
Enforce `qualitygate.wait` on protected branches; PR decoration where licensed; SonarLint in IDE; don’t make gate noisy with thousands of legacy issues — use New Code.

**S5. Duplicate project created by mistake**  
Delete/obsolete wrong project (admin); fix CI `sonar.projectKey`; re-run against correct key.

**S6. Need local test without CI**  
Docker Compose Sonar + Postgres → create project/token → run Maven/scanner locally → verify UI → then copy commands into pipeline.

---

## E. Rapid-fire definitions

| Term | One-liner |
|------|-----------|
| Scanner | Client that sends code metrics/issues payload to server |
| Compute engine | Server-side processing of analysis report |
| Background task | Server job for an analysis; check if failed |
| Soft delete / delete project | Remove project from UI (admin) |
| LOC | Lines of code measure |
| Cognitive complexity | Rule metric for hard-to-maintain control flow |
| NOSONAR | Inline suppress one line — use rarely |
| Branch analysis | Analyze non-main branches (feature depth depends on edition) |

---

## F. More topics (scanner, CE, branches, ops)

**Q36. Scanner vs server?**  
**A:** Scanner runs on CI/laptop and uploads; server stores, Compute Engine processes, UI shows results.

**Q37. Scanner SUCCESS but dashboard old?**  
**A:** Background task failed/pending. Check Background Tasks; don’t trust scanner exit alone for gate.

**Q38. qualitygate.wait vs webhook?**  
**A:** Wait = scanner polls. Webhook = Sonar calls Jenkins/CI when CE finishes. Both valid; wait is simplest in many pipelines.

**Q39. Clean as You Code?**  
**A:** Enforce Quality Gate on **New Code** so teams don’t drown in legacy debt while still blocking new bad code.

**Q40. Branch/PR analysis on Community Build?**  
**A:** Full PR decoration / branch features need **Developer+** or **SonarCloud**. Community focuses on main/CI analysis + gates.

**Q41. SonarLint?**  
**A:** IDE extension; connected mode syncs profile. Early feedback — not a replacement for server gate.

**Q42. Backup what?**  
**A:** Postgres dump + `data`/`extensions`/`conf`. Upgrade = backup → new bits → same DB migrates → smoke scan.

**Q43. Sonar vs ESLint vs Trivy?**  
**A:** Linters = language tooling; Sonar = central multi-lang + history + gate; Trivy = container/CVE. Use together.

**Q44. `api/system/status`?**  
**A:** Health check — expect `UP` for monitoring/LB probes.

**Q45. Monorepo strategy?**  
**A:** One key per deployable service for clear ownership/gates, or one key with path exclusions for small repos.

---

## G. Closing pitch (60 seconds)

> I install SonarQube with ZIP or Docker (Postgres, sized VM, cloud SG when shared), open the UI on 9000, create unique project keys and tokens, and analyze Java/Node/Python with coverage. CI waits on the Quality Gate after Compute Engine finishes. I know Clean as You Code, Background Tasks, webhooks, backups/upgrades, SonarLint, and edition limits on PR analysis. Sonar complements linters and Trivy — it doesn’t replace them.
