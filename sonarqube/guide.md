# SonarQube — Complete End-to-End Guide

One continuous guide: why SonarQube exists, install, UI, Java / Node / Python analysis, local testing, and CI/CD. Interview bank is in [interview-questions.md](./interview-questions.md).

**Lab version:** Community Build **26.11.0.134175** · Docker tag `sonarqube:26.11.0.134175-community`

---

## Contents

- [1. Use case & problem statements](#1-use-case--problem-statements)
- [2. What SonarQube is (and is not)](#2-what-sonarqube-is-and-is-not)
- [3. Architecture & key terms](#3-architecture--key-terms)
- [4. Install SonarQube (Docker local lab)](#4-install-sonarqube-docker-local-lab)
- [5. First login & UI setup](#5-first-login--ui-setup)
- [6. Projects, keys, duplicates](#6-projects-keys-duplicates)
- [7. Tokens & how analysis reaches the server](#7-tokens--how-analysis-reaches-the-server)
- [8. Local analysis — Java (Maven)](#8-local-analysis--java-maven)
- [9. Local analysis — Node.js](#9-local-analysis--nodejs)
- [10. Local analysis — Python](#10-local-analysis--python)
- [11. Reading the UI (issues, duplication, vulnerabilities)](#11-reading-the-ui-issues-duplication-vulnerabilities)
- [12. Quality Gates & Quality Profiles](#12-quality-gates--quality-profiles)
- [13. CI/CD integration](#13-cicd-integration)
- [14. Reports / API / CSV-style export](#14-reports--api--csv-style-export)
- [15. Troubleshooting](#15-troubleshooting)
- [16. Interview soundbites](#16-interview-soundbites)

---

## 1. Use case & problem statements

### Use case

> **Static code analysis** of application source (and sometimes bytecode) on every change, with a **Quality Gate** that can fail the pipeline before bad code reaches main or production.

### Problems SonarQube solves

| Problem | Without SonarQube | With SonarQube |
|---------|-------------------|----------------|
| Bugs slip to prod | Reviewers miss null checks, resource leaks | Rules flag reliable bug patterns |
| Security holes in source | Manual spot-checks | Vulnerability / hotspot findings |
| Inconsistent style & complexity | Tribal knowledge | Code smells + maintainability ratings |
| Copy-paste rot | Duplicated logic across modules | **Duplication %** and duplicated blocks |
| “It works on my machine” quality | No shared bar | Shared **Quality Gate** in CI |
| No visibility for managers | Spreadsheets | Dashboards, trends, project portfolio |

### Problem statements you can say in interviews

1. **P1 — Broken window code:** Teams ship fast; debt and smells accumulate until velocity collapses.  
2. **P2 — Security in source:** Injection, hardcoded secrets, weak crypto patterns need automated detection.  
3. **P3 — Gate before merge:** PR should fail if new code introduces critical issues or coverage drops.  
4. **P4 — Multi-language monorepo:** Java services + Node UI + Python jobs need one platform.  
5. **P5 — Audit / compliance:** Need evidence of continuous inspection and gate status.

SonarQube is **not** a substitute for unit tests, DAST, or image CVE scanners (pair it with tests + Trivy/etc.).

---

## 2. What SonarQube is (and is not)

| It is | It is not |
|-------|-----------|
| Static analysis **server** + UI + DB | A runtime application firewall |
| Rule engine + issue tracker for code quality | A full SAST replacement for every commercial tool (edition-dependent depth) |
| Quality Gate enforcer in CI | A package vulnerability scanner for OS layers (use Trivy for images) |

**Product line (awareness):**

| Offering | Notes |
|----------|--------|
| **SonarQube Community Build** | Free self-managed; monthly releases; core languages & rules |
| **SonarQube Server** (Developer / Enterprise / Data Center) | Commercial; PR decoration, branch features, deeper security, scale |
| **SonarCloud** | SaaS; GitHub/GitLab/Azure DevOps native |

This hub focuses on **self-hosted Community Build** for local + CI labs.

---

## 3. Architecture & key terms

```text
Developer laptop / CI agent
        │
        │  sonar-scanner  OR  Maven/Gradle plugin  OR  CLI
        │  (+ optional coverage reports)
        ▼
┌───────────────────┐     ┌─────────────┐
│  SonarQube Server │────▶│  Database   │  (Embedded H2 for demo ONLY;
│  (UI + Compute)   │     │  Postgres   │   use Postgres for real use)
└───────────────────┘     └─────────────┘
        ▲
        │  Browser :9000
     Humans / dashboards
```

| Term | Meaning |
|------|---------|
| **Project** | Analyzed codebase identity in SonarQube |
| **Project key** | Unique ID (immutable identity for analysis). **Must be unique.** |
| **Project name** | Display name (can look similar across projects) |
| **Token** | Auth for scanner to upload analysis |
| **Quality Profile** | Which rules run for a language |
| **Quality Gate** | Pass/fail conditions (e.g. zero new bugs) |
| **Bug** | Reliability issue |
| **Vulnerability** | Security issue in code |
| **Code smell** | Maintainability issue |
| **Security hotspot** | Needs human review (sensitive code) |
| **Duplication** | Duplicated line/block density |
| **Coverage** | From external reports (JaCoCo, lcov, coverage.py) — Sonar doesn’t invent tests |
| **New Code** | Issues/metrics on recent changes (gate usually focuses here) |

---

## 4. Install SonarQube (Docker local lab)

### Prerequisites

- Docker Desktop / Docker Engine  
- **At least 2 GB RAM** for the container (4 GB+ comfortable)  
- Ports: **9000** free  

### Option A — Quick start (embedded DB — demo only)

```bash
docker pull sonarqube:26.11.0.134175-community

docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:26.11.0.134175-community
```

Wait until healthy:

```bash
docker logs -f sonarqube
# look for: SonarQube is operational
```

Open: http://localhost:9000

> Embedded H2 is for evaluation. **Do not use H2 for team/production.**

### Option B — Docker Compose + PostgreSQL (recommended lab)

Create `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonarqube
    volumes:
      - sonarqube_db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar -d sonarqube"]
      interval: 10s
      timeout: 5s
      retries: 10

  sonarqube:
    image: sonarqube:26.11.0.134175-community
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "9000:9000"
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://db:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
      SONAR_ES_BOOTSTRAP_CHECKS_DISABLE: "true"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

volumes:
  sonarqube_db:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

```bash
docker compose up -d
docker compose logs -f sonarqube
```

### Linux host notes (if not using Docker)

- Official ZIP needs a supported **Java** runtime for the server (follow current Sonar docs; Java 21 path is the modern requirement).  
- Production needs Postgres + proper `vm.max_map_count` for Elasticsearch (Sonar embeds search).  
- For interviews, Docker Compose is the clean story.

### Verify

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9000
# 200 when up
docker ps --filter name=sonarqube
```

---

## 5. First login & UI setup

1. Browse to http://localhost:9000  
2. Login: **admin** / **admin**  
3. Forced **password change** — set a strong lab password  
4. Optional: create non-admin users later under **Administration → Security → Users**

### UI map (where to click)

| Area | Path / place | Purpose |
|------|----------------|---------|
| Projects | Top **Projects** | List analyzed projects |
| Project overview | Open a project | Ratings, gate, metrics |
| Issues | Project → **Issues** | Bugs, vulns, smells; filter by severity/type |
| Security Hotspots | Project → **Security Hotspots** | Review workflow |
| Measures | Project → **Measures** | Duplication %, complexity, coverage, size |
| Code | Project → **Code** | File tree + duplicated blocks highlights |
| Project Settings | Project → **Project Settings** | Key info, new code definition, permissions |
| Administration | Top **Administration** (admin) | Global config, Quality Gates/Profiles, marketplace |
| Quality Gates | Administration → **Quality Gates** | Define pass/fail |
| Quality Profiles | Administration → **Quality Profiles** | Rules per language |
| My Account → Security | User menu | **Generate tokens** |

### First-time recommended UI setup

1. **Administration → Configuration → General** — set Server base URL if behind proxy (`http://localhost:9000` for lab).  
2. **Administration → Quality Gates** — inspect **Sonar way** (default). Clone if you need a custom gate.  
3. **Administration → Quality Profiles** — ensure Java / JS / Python profiles exist (bundled).  
4. Create a project (see next section) and a **user token**.

---

## 6. Projects, keys, duplicates

### Create a project (UI)

1. **Projects → Create Project → Local project** (wording varies slightly by version)  
2. Set:
   - **Display name:** e.g. `payments-api`  
   - **Project key:** e.g. `com.example:payments-api` (unique)  
3. Choose your main branch name if asked (`main` / `master`)  
4. Follow the wizard for analysis method (Maven / Gradle / .NET / Other → CLI)

### Are duplicate projects allowed?

| Question | Answer |
|----------|--------|
| Two projects with the **same project key**? | **No.** Project key must be unique. Second analysis with same key **updates** the same project. |
| Two projects with the **same display name**? | Display names can be confusingly similar; keys still must differ. |
| Same Git repo analyzed twice under different keys? | Yes — treated as two Sonar projects (usually a mistake unless intentional split). |
| Re-running scanner on same key? | Expected — new analysis version / new measures on that project. |

**Interview line:** Identity is the **project key**, not the Git URL. CI must pass a stable `sonar.projectKey`.

### Project settings worth knowing

- **New Code** definition: previous version / number of days / reference branch (edition features vary).  
- **Permissions:** who can browse / administer / execute analysis.  
- **Background tasks:** Administration → Projects → Background Tasks (failed analysis diagnostics).

---

## 7. Tokens & how analysis reaches the server

### Create a token

1. Click avatar → **My Account → Security**  
2. Generate token (type: **User Token** / global analysis — follow UI labels)  
3. Copy once — store as `SONAR_TOKEN`  

```bash
export SONAR_HOST_URL=http://localhost:9000
export SONAR_TOKEN=squ_xxxxxxxx   # your token
```

Never commit tokens. In CI, use secret variables.

### Analysis flow

1. Checkout code on agent/laptop  
2. Build / test (optional but needed for coverage)  
3. Run scanner with `sonar.projectKey`, host URL, token  
4. Server computes issues → UI updates → Quality Gate status  
5. CI can wait for gate via `sonar.qualitygate.wait=true` (scanner) or web API

---

## 8. Local analysis — Java (Maven)

### Prerequisites

- JDK 17+ (or as required by your app)  
- Maven 3.9+  
- SonarQube running  

### Minimal Maven project properties

In `pom.xml` (or pass `-D` flags):

```xml
<properties>
  <sonar.projectKey>com.example:demo-java</sonar.projectKey>
  <sonar.projectName>demo-java</sonar.projectName>
  <sonar.host.url>http://localhost:9000</sonar.host.url>
</properties>
```

### Run with Sonar Maven plugin

```bash
cd /path/to/java-project

# Optional: tests + JaCoCo for coverage (plugin config assumed in pom)
mvn clean verify

mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.token="$SONAR_TOKEN"
```

Older docs used `sonar.login`; prefer **`sonar.token`**.

### Important Java properties

| Property | Purpose |
|----------|---------|
| `sonar.projectKey` | Unique key |
| `sonar.sources` | Usually inferred from Maven |
| `sonar.java.binaries` | Compiled classes (Maven plugin sets this) |
| `sonar.coverage.jacoco.xmlReportPaths` | JaCoCo XML path for coverage |

### Sample outcome

- Open project in UI → **Issues** show Java rule hits  
- **Measures → Duplication** shows duplicated blocks  
- **Quality Gate** green/red on overview  

### Gradle (awareness)

```bash
./gradlew sonar -Dsonar.token=$SONAR_TOKEN
```

(Apply official Sonar Gradle plugin in `build.gradle`.)

---

## 9. Local analysis — Node.js

### Prerequisites

- Node.js LTS  
- SonarScanner CLI **or** `sonarqube-scanner` npm package  

### Install SonarScanner CLI (example)

Download from Sonar docs / use Docker scanner / package manager. On analysis machine:

```bash
# Example if scanner zip extracted to /opt/sonar-scanner
export PATH="/opt/sonar-scanner/bin:$PATH"
sonar-scanner -h
```

### `sonar-project.properties` at repo root

```properties
sonar.projectKey=com.example:demo-node
sonar.projectName=demo-node
sonar.sources=src
sonar.tests=test
sonar.exclusions=**/node_modules/**,**/coverage/**,**/dist/**
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.sourceEncoding=UTF-8
```

### Run analysis

```bash
cd /path/to/node-project
npm ci
npm test -- --coverage   # produce lcov if using Jest
sonar-scanner \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN"
```

### npm package alternative

```bash
npm install -D sonarqube-scanner
npx sonarqube-scanner \
  -Dsonar.projectKey=com.example:demo-node \
  -Dsonar.sources=src \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN"
```

### TypeScript

Include `sonar.sources` pointing at `src`; exclusions for `dist`. Coverage still via lcov.

---

## 10. Local analysis — Python

### `sonar-project.properties`

```properties
sonar.projectKey=com.example:demo-python
sonar.projectName=demo-python
sonar.sources=src
sonar.tests=tests
sonar.exclusions=**/venv/**,**/.venv/**,**/__pycache__/**
sonar.python.version=3.12
sonar.python.coverage.reportPaths=coverage.xml
sonar.sourceEncoding=UTF-8
```

### Generate coverage (optional but common)

```bash
cd /path/to/python-project
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt pytest pytest-cov
pytest --cov=src --cov-report=xml
```

### Run scanner

```bash
sonar-scanner \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN"
```

Python rules ship in Sonar’s Python analyzer; no separate “pylint-only” requirement, though you can still run pylint in CI for style.

---

## 11. Reading the UI (issues, duplication, vulnerabilities)

### Issues page

Filter by:

| Filter | Use |
|--------|-----|
| Type | Bug / Vulnerability / Code Smell |
| Severity | Blocker → Info (labels evolve by version; learn current UI names) |
| Status | Open / Confirmed / Resolved / False Positive |
| File / tag / rule | Narrow hotspots |

**Workflow:** Open issue → understand rule → fix in IDE → re-analyze → issue closes on **new analysis** (resolved as fixed).

### Vulnerabilities vs Security Hotspots

- **Vulnerability:** Analyzer believes this is a security defect (fix or accept risk with process).  
- **Security Hotspot:** Sensitive code path — reviewer marks **Safe** / **Fixed** after inspection.

### Duplicated lines

- **Measures → Duplication** → density % and duplicated blocks  
- **Code** tab highlights duplicated regions  
- Goal: extract shared functions/modules; watch “new code” duplication in gates  

### Coverage

Only appears if you import reports (JaCoCo / lcov / coverage.xml). No report → coverage empty (not “100%”).

### Activity / history

Project **Activity** shows analysis history and metric trends — useful in interviews (“continuous inspection”).

---

## 12. Quality Gates & Quality Profiles

### Quality Gate (pass/fail)

Default **Sonar way** typically fails on new bugs/vulns and thresholds on new coverage/duplication (exact conditions depend on version).

**Customize (admin):**

1. Administration → **Quality Gates → Create**  
2. Add conditions, e.g.:
   - New Bugs = 0  
   - New Vulnerabilities = 0  
   - New Duplicated Lines Density < 3%  
   - Coverage on new code > 80%  
3. Set as default or assign per project (**Project Settings → Quality Gate**)

### Quality Profile (which rules)

1. Administration → **Quality Profiles**  
2. Copy **Sonar way** for Java/JS/Python  
3. Activate/deactivate rules; assign profile to project  

### Fail the pipeline on gate

```bash
sonar-scanner -Dsonar.qualitygate.wait=true ...
# or Maven:
mvn sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.token=$SONAR_TOKEN
```

Non-zero exit if gate fails → CI stage red.

---

## 13. CI/CD integration

(“Interlink with CI/CD” — Jenkins, GitHub Actions, GitLab CI. Same idea everywhere: build → test/coverage → sonar → fail on gate.)

### Shared CI secrets

| Variable | Example |
|----------|---------|
| `SONAR_HOST_URL` | `https://sonar.company.com` or `http://sonarqube:9000` |
| `SONAR_TOKEN` | user/project token |

Network: CI agent must reach SonarQube URL.

### GitHub Actions (Node example)

```yaml
name: sonar
on:
  push:
    branches: [main]
  pull_request:

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: npm ci
      - run: npm test -- --coverage
      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

(Pin action versions in real pipelines; add `sonar-project.properties` in repo.)

### GitHub Actions (Java / Maven)

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: "21"
    cache: maven
- run: mvn -B verify
- run: mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.token=${{ secrets.SONAR_TOKEN }} -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} -Dsonar.qualitygate.wait=true
```

### Jenkins (declarative sketch)

```groovy
pipeline {
  agent any
  environment {
    SONAR_TOKEN = credentials('sonar-token')
  }
  stages {
    stage('Build') { steps { sh 'mvn -B verify' } }
    stage('SonarQube') {
      steps {
        withSonarQubeEnv('SonarQube') {  // name configured in Jenkins Manage Jenkins → System
          sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.qualitygate.wait=true'
        }
      }
    }
  }
}
```

Install **SonarQube Scanner for Jenkins** plugin; configure server URL + token in Jenkins.

### GitLab CI (Python sketch)

```yaml
sonarqube:
  image: python:3.12
  variables:
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - pip install -r requirements.txt pytest pytest-cov
    - pytest --cov=src --cov-report=xml
    - apt-get update && apt-get install -y unzip
    # install sonar-scanner or use community image approach
    - sonar-scanner -Dsonar.qualitygate.wait=true
  only:
    - merge_requests
    - main
```

### CI checklist

- [ ] Stable `sonar.projectKey`  
- [ ] Token in secrets  
- [ ] `fetch-depth: 0` when blame/new code needs full history  
- [ ] Coverage reports generated **before** scan  
- [ ] `sonar.qualitygate.wait=true` on protected branches  
- [ ] Sonar reachable from runners (DNS, firewall, SG)

---

## 14. Reports / API / CSV-style export

SonarQube’s primary UX is the **web UI** + **web API**, not a classic “download CSV” button for everything. For audits:

| Need | Approach |
|------|----------|
| Issue list for a project | Web API `api/issues/search` → transform to CSV with script |
| Measures | `api/measures/component` |
| Quality gate status | `api/qualitygates/project_status` |
| Portfolio reporting | Enterprise features / BI on API |

Example — gate status:

```bash
curl -s -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=com.example:demo-java"
```

Example — issues (then convert JSON → CSV with `jq` or Python):

```bash
curl -s -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/issues/search?componentKeys=com.example:demo-java&ps=100"
```

**Interview line:** Integration is API + scanners in CI; CSV is derived from API when stakeholders demand spreadsheets.

---

## 15. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Container exits / boot loop | Low memory / ES checks | Raise Docker RAM; `SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true` for lab only |
| UI never loads | Still starting | `docker logs -f`; wait 1–2 min |
| `Not authorized` from scanner | Bad/missing token | Regenerate token; use `sonar.token` |
| Empty project / 0 files | Wrong `sonar.sources` / ran from wrong dir | Check paths; exclusions too aggressive |
| No coverage | Report missing / wrong path | Generate JaCoCo/lcov/coverage.xml; set report property |
| Gate always fails | Conditions too strict / real issues | Fix code or tune gate on **new code** carefully |
| Java analysis weak | Missing binaries | Use Maven/Gradle plugin so `sonar.java.binaries` set |
| CI can’t reach Sonar | Network / wrong URL | Use internal URL; open SG; not `localhost` from cloud runners |
| Duplicate key error on create | Key exists | Choose new key or reopen existing project |
| Analysis queued forever | Compute engine stuck | Check Background Tasks; free disk/RAM |

```bash
docker logs sonarqube --tail 200
docker exec -it sonarqube bash   # if image allows
# Background Tasks in UI for stack traces
```

---

## 16. Interview soundbites

> SonarQube is continuous static analysis with a **Quality Gate** in CI. I run Community Build in Docker with Postgres, create a unique **project key**, analyze with Maven plugin or SonarScanner for Node/Python, import coverage, and fail the pipeline with `sonar.qualitygate.wait=true`. Duplicate **keys** aren’t allowed — re-scan updates the same project. UI separates bugs, vulnerabilities, smells, hotspots, and duplication measures.

---

## Quick reference commands

```bash
# Server
docker compose up -d
curl -I http://localhost:9000

# Env
export SONAR_HOST_URL=http://localhost:9000
export SONAR_TOKEN=squ_xxx

# Java
mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.token=$SONAR_TOKEN -Dsonar.qualitygate.wait=true

# Node / Python
sonar-scanner -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_TOKEN -Dsonar.qualitygate.wait=true

# Gate API
curl -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=YOUR_KEY"
```
