# SonarQube — Complete End-to-End Guide

One continuous guide: why SonarQube exists, install, UI, Java / Node / Python analysis, local testing, and CI/CD. Interview bank is in [interview-questions.md](./interview-questions.md).

**Lab version:** Community Build **26.11.0.134175** · Docker tag `sonarqube:26.11.0.134175-community`

---

## Contents

- [1. Use case & problem statements](#1-use-case--problem-statements)
- [2. What SonarQube is (and is not)](#2-what-sonarqube-is-and-is-not)
- [3. Architecture & key terms](#3-architecture--key-terms)
- [4. Install SonarQube — requirements, ZIP, Docker, cloud](#4-install-sonarqube--requirements-zip-docker-cloud)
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
- [15. SonarScanner CLI install (all OS)](#15-sonarscanner-cli-install-all-os)
- [16. Analysis parameters cheat sheet](#16-analysis-parameters-cheat-sheet)
- [17. Ratings, metrics & Clean as You Code](#17-ratings-metrics--clean-as-you-code)
- [18. Issue lifecycle & UI workflows](#18-issue-lifecycle--ui-workflows)
- [19. Branches, PRs & edition limits](#19-branches-prs--edition-limits)
- [20. Webhooks, background tasks & gate wait](#20-webhooks-background-tasks--gate-wait)
- [21. Users, groups, permissions & SSO](#21-users-groups-permissions--sso)
- [22. Plugins / Marketplace](#22-plugins--marketplace)
- [23. SonarLint (IDE)](#23-sonarlint-ide)
- [24. Other languages (.NET, Go, IaC) & monorepo](#24-other-languages-net-go-iac--monorepo)
- [25. Reverse proxy, HTTPS, monitoring](#25-reverse-proxy-https-monitoring)
- [26. Backup, restore & upgrade](#26-backup-restore--upgrade)
- [27. SonarQube vs ESLint/Checkstyle/Pylint/Trivy](#27-sonarqube-vs-eslintcheckstylepylinttrivy)
- [28. Azure DevOps pipeline](#28-azure-devops-pipeline)
- [29. End-to-end lab (local → cloud → CI)](#29-end-to-end-lab-local--cloud--ci)
- [30. Troubleshooting (expanded)](#30-troubleshooting-expanded)
- [31. Interview soundbites](#31-interview-soundbites)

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

## 4. Install SonarQube — requirements, ZIP, Docker, cloud

### 4.0 Clear this first (local vs cloud vs UI)

**You do NOT need cloud only to use the UI.**

| Where SonarQube runs | UI works? | Who can open it |
|----------------------|-----------|-----------------|
| **Laptop / local Docker / local ZIP** | Yes — `http://localhost:9000` | Only you (unless you port-forward) |
| **Cloud VM** (AWS EC2 / Azure VM / GCP) | Yes — `http://PUBLIC_OR_PRIVATE_IP:9000` or HTTPS via LB | Team + CI (if SG/NSG allows) |
| **SonarCloud (SaaS)** | Yes — sonarcloud.io | Org in the cloud product |

- **Local install** = learn UI, run scanners from your machine, interview demos.  
- **Cloud install** = shared server for the team, CI runners, always-on URL. Same SonarQube, different host.  
- **UI is always the SonarQube web app** on port **9000** (or behind reverse proxy 443). Cloud is optional for sharing, not a special “UI mode.”

```text
Same product:
  [ZIP or Docker on laptop] ──UI──▶ browser localhost:9000
  [ZIP or Docker on cloud VM] ──UI──▶ browser http://vm-ip:9000
  [CI scanners] ──analyze──▶ whichever server URL you configured
```

---

### 4.1 System requirements

Official baseline for **SonarQube Community Build** server host (start here; monitor and grow):

| Item | Small scale (about ≤ 1M LOC) | Larger (toward tens of M LOC) |
|------|------------------------------|-------------------------------|
| **OS** | Linux x64/ARM64, Windows x64, macOS x64/ARM64 | Same |
| **CPU** | **2 cores** (64-bit) | **4 cores** |
| **RAM** | **4 GB** minimum to start; **8 GB** recommended for real use | **16 GB** |
| **Disk** | **~30 GB**+ for data/indexes | More as history grows |
| **Free disk** | Keep **≥ 10% free** (Elasticsearch watermark) | Same |
| **Java (ZIP install)** | **JDK 21** (or newer supported, e.g. 25 per current Sonar docs) | Same |
| **Database** | Embedded **H2 = demo only** | External **PostgreSQL 15–18** (preferred), or supported MSSQL/Oracle |
| **DB host (separate, suggested)** | — | ~**2 vCPU, 8 GB RAM, 30 GB** tablespace (RDS/`db.t3.large`-class is fine to start) |
| **Network port** | **9000/tcp** (web); DB port to Postgres (5432) | Same + HTTPS 443 if proxied |
| **Linux kernel (important)** | `vm.max_map_count` ≥ **262144** for Elasticsearch | Same |

```bash
# Check / set on Linux host (ZIP or Docker host)
sysctl vm.max_map_count
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf
```

**Not supported / avoid for production Sonar:** platforms where ES Linux prerequisites can’t be met (e.g. some serverless app hosts like App Runner / Fargate-style limits — use a normal VM or K8s with proper settings).

**Scanner machine** (laptop/CI): needs network to Sonar URL + language toolchain (JDK/Maven, Node, Python). Scanner Java is separate from server Java.

---

### 4.2 Install choices — ZIP/binary vs Docker vs Helm

| Method | What it is | Use when |
|--------|------------|----------|
| **ZIP / “binary” distribution** | Official zip → extract → `bin/.../sonar.sh` | Traditional Linux VM, no Docker, full control of files |
| **Docker / Compose** | Official image `sonarqube:…-community` | Fastest lab; common on cloud VMs too; Sonar **recommends** Docker/Helm over ZIP for many setups |
| **Helm (Kubernetes)** | Official chart | Cluster already exists; production K8s |
| **SonarCloud** | SaaS — you don’t install the server | No server ops; GitHub/GitLab/Azure DevOps org |

**Do you need Docker?**  
**No.** ZIP works. Docker is optional but usually easier (Java + process wiring bundled). For interviews: know **both** ZIP and Docker paths.

**Pinned lab version:** `26.11.0.134175` · image `sonarqube:26.11.0.134175-community`  
Download ZIP from Sonar’s distribution site when doing binary install (same version).

---

### 4.3 Path A — ZIP / binary install on Linux (local or cloud VM)

Works on a **local Linux machine** or a **cloud VM**. Steps are the same; only the IP you browse changes.

#### A1. Prepare OS packages

```bash
# Ubuntu/Debian example
sudo apt update
sudo apt install -y openjdk-21-jdk unzip curl wget
java -version    # must show 21+

# Create service user
sudo useradd -r -s /bin/false sonarqube || true
```

#### A2. Elasticsearch / kernel prerequisites

```bash
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.conf

# Optional but common
echo 'fs.file-max=65536' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

#### A3. Install PostgreSQL (team / cloud — skip only for throwaway H2 demo)

```bash
sudo apt install -y postgresql postgresql-contrib
sudo -u postgres psql <<'SQL'
CREATE USER sonar WITH ENCRYPTED PASSWORD 'sonar';
CREATE DATABASE sonarqube OWNER sonar;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
SQL
```

(On cloud, prefer managed Postgres: RDS / Azure Database / Cloud SQL — then only set JDBC URL.)

#### A4. Download and extract SonarQube ZIP

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-26.11.0.134175.zip
sudo unzip sonarqube-26.11.0.134175.zip
sudo mv sonarqube-26.11.0.134175 sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

#### A5. Configure database (edit properties)

File: `/opt/sonarqube/conf/sonar.properties`

```properties
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
# If UI will be reached by DNS name later:
# sonar.web.host=0.0.0.0
# sonar.web.port=9000
```

Uncomment/set JDBC lines per your Sonar version’s property names (same intent: user, password, URL).

#### A6. Start SonarQube

```bash
# Linux-x86-64 example
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh start
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh status

# Logs
tail -f /opt/sonarqube/logs/sonar.log
# Wait until you see SonarQube is operational (wording may vary)
```

Stop / restart:

```bash
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh stop
sudo -u sonarqube /opt/sonarqube/bin/linux-x86-64/sonar.sh restart
```

#### A7. Open the UI

- Local: http://localhost:9000  
- Cloud VM: http://`<public-ip>`:9000 (after opening SG/NSG — see 4.5)

Default login: **admin** / **admin** → change password.

#### A8. Optional systemd unit (cloud VM stays up after reboot)

```bash
sudo tee /etc/systemd/system/sonarqube.service <<'EOF'
[Unit]
Description=SonarQube
After=network.target postgresql.service

[Service]
Type=forking
User=sonarqube
Group=sonarqube
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
LimitNOFILE=65536
LimitNPROC=4096
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now sonarqube
sudo systemctl status sonarqube
```

---

### 4.4 Path B — Docker install (local or cloud VM)

Sonar’s common recommendation for many installs. **Same image** on laptop or cloud.

#### B1. Prerequisites

- Docker Engine (Linux cloud VM) or Docker Desktop (Windows/macOS laptop)  
- Host RAM ideally **8 GB+** for comfortable use; **4 GB** absolute floor for tiny demos  
- Port **9000** free  
- On Linux: set `vm.max_map_count=262144` (see 4.1)

#### B2. Demo only — single container + embedded DB

```bash
docker pull sonarqube:26.11.0.134175-community

docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:26.11.0.134175-community

docker logs -f sonarqube
# wait for operational
```

UI: http://localhost:9000 (or cloud VM IP:9000).  
**H2 inside = evaluation only.**

#### B3. Recommended — Docker Compose + PostgreSQL

`docker-compose.yml`:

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
curl -I http://localhost:9000
```

On a **cloud VM**, after Compose is up, open http://`<vm-ip>`:9000 (firewall rules in 4.5).

---

### 4.5 Path C — Install on cloud so the team uses the UI

Goal: SonarQube on a VM; browsers and CI use `http(s)://sonar.company...`.

#### C1. Create the VM

| Cloud | Suggested start |
|-------|-----------------|
| **AWS** | EC2 Ubuntu 22.04/24.04, **t3.large** (2 vCPU / 8 GB) or larger, 30+ GB disk |
| **Azure** | Ubuntu VM, **Standard_B2ms** or **D2s_v5**-class, 30+ GB OS disk |
| **GCP** | e2-standard-2 (2 vCPU / 8 GB), 30+ GB disk |

Attach or use managed Postgres when possible (RDS / Azure DB / Cloud SQL).

#### C2. Network / firewall (required for UI)

| Rule | Purpose |
|------|---------|
| Inbound **22** from your IP / bastion | SSH admin |
| Inbound **9000** from office VPN / CI subnet (not whole internet if avoidable) | Sonar UI + scanner API |
| Or **443** only + reverse proxy | Production-style HTTPS |
| DB **5432** only from Sonar VM SG | Postgres |

```bash
# Example on the VM if using ufw
sudo ufw allow 22/tcp
sudo ufw allow 9000/tcp
sudo ufw enable
```

Cloud console: add the same ports on **Security Group / NSG**.

#### C3. Pick install method on the VM

1. SSH into VM  
2. Set `vm.max_map_count`  
3. Either:
   - **Docker Compose + Postgres** (section 4.4 B3), or  
   - **ZIP + Postgres** (section 4.3)  
4. Open UI at `http://<public-ip>:9000` → admin password change  
5. **Administration → Configuration → General → Server base URL** = `http://<public-ip>:9000` or your DNS name  

#### C4. DNS + HTTPS (team production shape)

```text
DNS: sonar.example.com → VM or Load Balancer
TLS: nginx/Caddy/ALB terminates HTTPS → proxy_pass http://127.0.0.1:9000
```

Then scanners use:

```bash
export SONAR_HOST_URL=https://sonar.example.com
```

#### C5. Verify from your laptop

```bash
curl -I http://<vm-ip>:9000
# Browser: login UI
# From CI: same URL + token
```

#### C6. Cloud checklist

- [ ] VM sized ≥ 2 vCPU / 8 GB RAM  
- [ ] `vm.max_map_count=262144`  
- [ ] Postgres (managed or on VM) — not H2  
- [ ] SG/NSG allows 9000/443 from trusted sources  
- [ ] Server base URL set in UI  
- [ ] Token created; CI secrets store `SONAR_HOST_URL` + `SONAR_TOKEN`  
- [ ] Snapshots / backups for data volumes + DB  

---

### 4.6 Which path should you use?

| Goal | Path |
|------|------|
| Learn UI today on laptop | Docker Compose (4.4) or ZIP (4.3) **locally** |
| Interview “how do you install?” | Mention **requirements** + **ZIP and Docker** + **Postgres** |
| Team shared UI + CI | **Cloud VM** (4.5) with Docker or ZIP |
| No server to manage | SonarCloud SaaS |

---

### 4.7 Verify install (any path)

```bash
curl -s -o /NUL -w "%{http_code}\n" http://localhost:9000        # Windows-friendly
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9000  # Linux/macOS
# Expect 200 when up

docker ps --filter name=sonarqube    # if Docker
sudo systemctl status sonarqube      # if systemd ZIP
```

---

## 5. First login & UI setup

Works the same on **local** or **cloud** — only the URL host changes (`localhost` vs VM IP / DNS).

1. Browse to http://localhost:9000 **or** http://`<cloud-vm-ip>`:9000  
2. Login: **admin** / **admin**  
3. Forced **password change** — set a strong lab password  
4. Optional: create non-admin users later under **Administration → Security → Users**  
5. Cloud/team: set **Server base URL** under Administration → Configuration → General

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

## 15. SonarScanner CLI install (all OS)

Server ≠ scanner. The **server** hosts UI/DB; the **scanner** runs on laptop/CI and uploads the report.

### Linux

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.0.2.4839-linux-x64.zip
# use current scanner version from Sonar docs if this build number ages
sudo unzip sonar-scanner-cli-*-linux-x64.zip
sudo ln -s /opt/sonar-scanner-*/bin/sonar-scanner /usr/local/bin/sonar-scanner
sonar-scanner -h
```

### macOS

```bash
brew install sonar-scanner
# or unzip the macOS scanner zip from Sonar binaries and add bin/ to PATH
sonar-scanner -h
```

### Windows

1. Download Windows scanner zip from Sonar binaries.  
2. Extract e.g. `C:\sonar-scanner`.  
3. Add `C:\sonar-scanner\bin` to **PATH**.  
4. New PowerShell:

```powershell
sonar-scanner -h
```

### Docker scanner (no local install)

```bash
docker run --rm -v ${PWD}:/usr/src -w /usr/src \
  sonarsource/sonar-scanner-cli \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN" \
  -Dsonar.projectKey=com.example:demo
```

(On Linux use `$(pwd)`; ensure container can reach Sonar host — not `localhost` unless host network.)

### `sonar-scanner.properties` (global defaults)

Often under `sonar-scanner/conf/sonar-scanner.properties`:

```properties
sonar.host.url=http://localhost:9000
# prefer token via CLI/env, not file in git
```

---

## 16. Analysis parameters cheat sheet

| Parameter | Purpose |
|-----------|---------|
| `sonar.projectKey` | Unique project id (**required**) |
| `sonar.projectName` | Display name |
| `sonar.projectVersion` | Version label for “since version” new code |
| `sonar.sources` | Source dirs (comma-separated) |
| `sonar.tests` | Test dirs |
| `sonar.exclusions` | Skip paths (`**/generated/**`) |
| `sonar.inclusions` | Only these paths |
| `sonar.test.exclusions` | Skip from test side |
| `sonar.coverage.exclusions` | Files that shouldn’t need coverage |
| `sonar.host.url` | Server URL |
| `sonar.token` | Auth (replaces deprecated `sonar.login` password use) |
| `sonar.sourceEncoding` | e.g. `UTF-8` |
| `sonar.scm.provider` | `git` (auto often) |
| `sonar.scm.disabled` | `true` only if needed |
| `sonar.branch.name` | Branch name (**Developer+** for full branch features) |
| `sonar.pullrequest.key` / `.branch` / `.base` | PR analysis (**Developer+**) |
| `sonar.qualitygate.wait` | Block until gate computed |
| `sonar.qualitygate.timeout` | Seconds to wait |
| `sonar.java.binaries` | Compiled classes (Maven plugin sets) |
| `sonar.coverage.jacoco.xmlReportPaths` | JaCoCo XML |
| `sonar.javascript.lcov.reportPaths` | JS/TS lcov |
| `sonar.python.coverage.reportPaths` | coverage.xml |
| `sonar.python.version` | e.g. `3.11,3.12` |
| `sonar.cs.opencover.reportsPaths` | .NET coverage |
| `sonar.working.directory` | `.scannerwork` default |

**Rule:** Prefer `sonar-project.properties` in repo for Node/Python; prefer Maven/Gradle plugin for JVM.

---

## 17. Ratings, metrics & Clean as You Code

### Ratings (A–E)

| Domain | What “A” roughly means |
|--------|-------------------------|
| Reliability | Few/no bugs relative to size |
| Security | Few/no vulnerabilities |
| Maintainability | Low technical debt / smells |
| Coverage | High test coverage (when imported) |
| Duplication | Low duplicated density |

Exact thresholds are in Sonar docs / measures; interviews care that **A is best, E is worst**.

### Key metrics to name

- **Bugs / Vulnerabilities / Code Smells** counts  
- **Security Hotspots Reviewed**  
- **Coverage** / **Line Coverage** / **Branch Coverage**  
- **Duplicated Lines (%)**  
- **Technical Debt** (time estimate)  
- **Cognitive Complexity**  
- **Lines of Code (LOC)**  

### Clean as You Code

Focus the Quality Gate on **New Code**, not “fix entire legacy tomorrow.”

1. Define New Code (previous version / number of days / reference branch — UI: Project Settings → New Code).  
2. Gate: zero new bugs/vulns; coverage & duplication thresholds on new code.  
3. Legacy debt shrinks as files are touched.  

---

## 18. Issue lifecycle & UI workflows

| Status | Meaning |
|--------|---------|
| Open | Not handled |
| Confirmed | Accepted as real |
| Resolved (Fixed) | Believed fixed — closes when analysis no longer sees it |
| Resolved (False Positive) | Rule wrong here |
| Resolved (Won’t Fix) / Accepted | Accepted risk (process!) |

**UI path:** Project → Issues → open issue → Change status / Assign / Comment → fix code → re-analyze.

**Security Hotspots:** review → **Safe** or **Fixed** (different workflow from Issues).

**Don’t** mass-close issues to greenwash a gate — auditors and interviews will ask.

---

## 19. Branches, PRs & edition limits

| Capability | Community Build | Developer / Enterprise (Server) |
|------------|-----------------|----------------------------------|
| Main branch analysis | Yes | Yes |
| Long-lived **branch** analysis UI | Limited / not full commercial branch model | Yes (`sonar.branch.name`) |
| **Pull Request** analysis + decoration | No (use SonarCloud or commercial) | Yes |
| Portfolio / Applications | No / limited | Enterprise-oriented |

**Interview honesty:** “On Community Build I analyze the main (and CI) branch and enforce gates there; full PR decoration needs Developer+ or SonarCloud.”

When you have branch analysis:

```bash
sonar-scanner -Dsonar.branch.name=feature/login ...
```

Align Sonar **main branch** name with Git default (`main` vs `master` vs `develop`) in project settings.

---

## 20. Webhooks, background tasks & gate wait

### Why scanner “SUCCESS” ≠ gate done

```text
Scanner exit 0  → report uploaded
      ↓
Background Task (Compute Engine)  → may still be PENDING/FAILED
      ↓
Quality Gate computed
      ↓
Webhook / API / qualitygate.wait sees final status
```

**UI:** Administration → Projects → **Background Tasks** (or project Administration). Failed task = dashboard stale.

### Three ways CI learns the gate

| Method | How |
|--------|-----|
| `sonar.qualitygate.wait=true` | Scanner polls until gate ready |
| **Webhook** | Sonar POSTs to Jenkins `/sonarqube-webhook/` (or custom) |
| **API poll** | `api/qualitygates/project_status` |

### Configure webhook

Administration → Configuration → **Webhooks** → Create → URL e.g. `https://jenkins/sonarqube-webhook/`  
Secret optional; protect with network allowlists.

---

## 21. Users, groups, permissions & SSO

### Local users (UI)

Administration → Security → **Users** → Create User  
Administration → Security → **Groups** → add users  
Project → Project Settings → **Permissions** → Browse / See Source / Administer / **Execute Analysis**

| Permission | Who needs it |
|------------|--------------|
| Browse | Developers viewing dashboards |
| Execute Analysis | CI token user / bot |
| Administer | Project admins |

### Tokens again

- User token for CI service account (least privilege group).  
- Rotate on leak; never log tokens.

### SSO / DevOps platform auth (awareness)

Commercial / SonarCloud: GitHub, SAML, LDAP/AD common. Community labs often use local users + tokens. Mention in interviews: “Production often SAML/OIDC via supported edition.”

---

## 22. Plugins / Marketplace

Administration → **Marketplace** (availability depends on edition/build).

| Plugin type | Examples of intent |
|-------------|-------------------|
| Language analyzers | Extra languages / rules |
| Integration | Auth, ALM |
| Localization | UI language |

**Rules:**

- Install only what you need; restart may be required.  
- Version must match SonarQube version.  
- Backup before plugin upgrades.  
- Custom plugins = support/risk surface.

Community Build ships core language analyzers; some advanced analyzers may be optional/manual per release notes.

---

## 23. SonarLint (IDE)

**SonarLint** (SonarQube for IDE) runs rules in IntelliJ / VS Code / Eclipse / Visual Studio.

| Mode | Behavior |
|------|----------|
| Standalone | Local ruleset |
| Connected | Syncs Quality Profile from SonarQube/SonarCloud |

**Use case:** Fix issues before CI. Does **not** replace server analysis or gate.

---

## 24. Other languages (.NET, Go, IaC) & monorepo

### .NET (short)

```bash
# Begin / build / end pattern with SonarScanner for .NET
dotnet tool install --global dotnet-sonarscanner
dotnet sonarscanner begin /k:"com.example:demo-dotnet" /d:sonar.token="$SONAR_TOKEN" /d:sonar.host.url="$SONAR_HOST_URL"
dotnet build
dotnet sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```

### Go

```properties
sonar.sources=.
sonar.exclusions=**/*_test.go,**/vendor/**
```

### IaC / Docker / Terraform

Modern Sonar builds include IaC/secrets rules — include those files in `sonar.sources` or rely on auto; exclude huge binary dirs.

### Multi-module Maven

Parent `pom` + modules: one `sonar.projectKey` on aggregator usually; modules analyzed together. Or separate keys per deployable service (clearer gates).

### Monorepo pattern

| Approach | When |
|----------|------|
| One Sonar project | Small repo, one gate |
| One project per service (`payments-api`, `web-ui`) | Independent gates/owners |
| Path exclusions | Ignore other teams’ folders in each scan |

---

## 25. Reverse proxy, HTTPS, monitoring

### nginx sketch

```nginx
server {
  listen 443 ssl;
  server_name sonar.example.com;
  # ssl_certificate ...;
  location / {
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

Set **Server base URL** to `https://sonar.example.com`.

### Monitoring

| Check | How |
|-------|-----|
| Liveness | `GET /api/system/status` → `UP` |
| Disk | ≥10% free on data paths |
| CE queue | Background Tasks not backing up |
| JVM/host | CPU, RAM, DB connections |
| Logs | `/opt/sonarqube/logs` or Docker volume: `web.log`, `ce.log`, `es.log` |

```bash
curl -s "$SONAR_HOST_URL/api/system/status"
```

---

## 26. Backup, restore & upgrade

### What to back up

1. **PostgreSQL database** (primary)  
2. `$SONARQUBE_HOME/data` and `extensions` (plugins)  
3. `conf/sonar.properties`  

```bash
pg_dump -U sonar sonarqube > sonarqube-$(date +%F).sql
# Docker volume backup for data/extensions
```

### Restore sketch

1. Stop SonarQube  
2. Restore DB  
3. Restore data/extensions/conf  
4. Start SonarQube  
5. Verify UI + last analysis  

### Upgrade procedure

1. Read **Release / Upgrade notes** for target version  
2. Backup DB + data  
3. Stop server  
4. Install new ZIP or pull new Docker image  
5. Point at **same DB** (Sonar migrates schema on start)  
6. Start; watch `web.log` / `ce.log` for migration  
7. Re-check Marketplace plugins compatibility  
8. Run a smoke analysis  

**Never** skip LTA/upgrade path guidance on large version jumps — follow Sonar’s supported path.

---

## 27. SonarQube vs ESLint/Checkstyle/Pylint/Trivy

| Tool | Scope |
|------|--------|
| **ESLint / Checkstyle / Pylint / SpotBugs** | Language-specific linters in build |
| **SonarQube** | Central server, multi-language, history, gates, duplication, security rules, dashboards |
| **Trivy / Grype** | Image/OS/library **CVEs**, IaC misconfig |
| **OWASP ZAP / DAST** | Running app dynamic tests |

Use linters **and** Sonar (fast local + central gate). Use Trivy for containers. They stack; they don’t replace each other.

---

## 28. Azure DevOps pipeline

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

variables:
  SONAR_HOST_URL: $(SONAR_HOST_URL)
  SONAR_TOKEN: $(SONAR_TOKEN)

steps:
  - task: JavaToolInstaller@0
    inputs:
      versionSpec: "21"
      jdkArchitectureOption: x64
      jdkSourceOption: PreInstalled
  - script: mvn -B verify
    displayName: Build and test
  - script: |
      mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
        -Dsonar.host.url=$(SONAR_HOST_URL) \
        -Dsonar.token=$(SONAR_TOKEN) \
        -Dsonar.qualitygate.wait=true
    displayName: SonarQube analyze
```

(Or use official **SonarQubePrepare / Analyze / Publish** tasks from the Marketplace extension when using Azure DevOps + supported edition.)

---

## 29. End-to-end lab (local → cloud → CI)

1. **Local:** Docker Compose + Postgres → UI `localhost:9000` → change admin password.  
2. **Project + token** in UI.  
3. **Analyze** sample Java (Maven) locally; confirm Issues + Measures.  
4. **Repeat** Node and Python with scanner + coverage.  
5. **Gate:** break gate on purpose (empty coverage condition or known smell) → fix → green.  
6. **Cloud:** create VM → same Compose/ZIP → open SG 9000 → set Server base URL → re-point `SONAR_HOST_URL`.  
7. **CI:** GitHub Actions/Jenkins with secrets → `qualitygate.wait=true`.  
8. **Ops:** `api/system/status`, Background Tasks, `pg_dump` backup once.  

---

## 30. Troubleshooting (expanded)

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Container exits / boot loop | Low memory / ES checks | Raise Docker RAM; lab-only disable bootstrap checks; set `vm.max_map_count` |
| UI never loads | Still starting | `docker logs -f` / `sonar.log`; wait |
| `Not authorized` | Bad token | Regenerate; `sonar.token`; Execute Analysis permission |
| 0 files indexed | Wrong sources/exclusions/cwd | Fix paths; drop bad exclusions |
| No coverage | Report missing/path wrong | Generate before scan; set report property |
| Scanner SUCCESS, UI unchanged | CE task failed/pending | Background Tasks → open error |
| Gate green on old data | Wait not used; webhook missed | `qualitygate.wait` or webhook; don’t trust scanner exit alone |
| Gate always fails | Strict conditions / real issues | Fix new code; tune gate carefully |
| Java weak rules | No binaries | Maven/Gradle sonar plugin |
| CI `localhost` fails | Wrong host | Use cloud/internal DNS URL |
| Duplicate key on create | Key exists | Reuse project or new key |
| ES / `max virtual memory` | `vm.max_map_count` | Set 262144 persistently |
| Disk watermark errors | Disk &gt; ~90% | Free space; expand volume |
| Plugin broke upgrade | Incompatible plugin | Remove from `extensions/plugins`, restart |
| PR decoration missing | Edition / ALM config | Developer+ or SonarCloud; configure ALM |
| Hotfix blocked by smell | Process | Temporary gate exception with approval; or Won’t Fix with ticket; never silent |

```bash
docker logs sonarqube --tail 200
curl -s "$SONAR_HOST_URL/api/system/status"
# UI → Background Tasks for CE stack traces
ls /opt/sonarqube/logs   # ZIP: web.log ce.log es.log
```

---

## 31. Interview soundbites

> SonarQube is continuous static analysis with a **Quality Gate** in CI. UI is port **9000** on local or cloud — cloud is for sharing, not a different product. Install with **ZIP (JDK 21+)** or **Docker**, Postgres for real use, `vm.max_map_count` on Linux. Scanners (Maven / CLI) upload; **Compute Engine** finishes the gate — I wait with `qualitygate.wait` or webhooks. I cover Java/Node/Python, exclusions, coverage import, Clean as You Code, backups/upgrades, and I don’t confuse Sonar with Trivy or ESLint.

---

## Quick reference commands

```bash
# Server
docker compose up -d
curl -s "$SONAR_HOST_URL/api/system/status"

# Env
export SONAR_HOST_URL=http://localhost:9000   # or https://sonar.example.com
export SONAR_TOKEN=squ_xxx

# Java
mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.token=$SONAR_TOKEN -Dsonar.qualitygate.wait=true

# Node / Python
sonar-scanner -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_TOKEN -Dsonar.qualitygate.wait=true

# Gate API
curl -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=YOUR_KEY"

# Issues → for CSV tooling
curl -u "$SONAR_TOKEN:" \
  "$SONAR_HOST_URL/api/issues/search?componentKeys=YOUR_KEY&types=VULNERABILITY&ps=100"
```