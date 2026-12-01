# JFrog Artifactory Interview Questions (5–6+ YOE DevOps/Cloud)

Each question: **answer**, **what they expect**, **commands**, **outcome**.

---

## A. Foundations

### 1) What is Artifactory?

**Answer:**  
A binary repository manager — a governed store for build outputs (jars, wars, packages, sometimes containers) with versioning, auth, and promotion workflows.

**Expects:** Not “just a file server.”

```bash
curl -H "Authorization: Bearer $TOKEN" https://HOST/artifactory/api/system/ping
```

**Outcome:** `OK`

---

### 2) OSS vs Enterprise — what do you say?

**Answer:**  
OSS is fine for learning core repo concepts. Commercial editions add broader package support, HA, vendor support, and security products like Xray. Always check the feature matrix for the version in use.

**Expects:** Honest edition awareness.

---

### 3) Local vs remote vs virtual repo?

**Answer:**  
Local = we publish. Remote = proxy/cache upstream. Virtual = single endpoint aggregating others.

**Expects:** Diagram-level clarity.

---

### 4) Why not use Git for binaries?

**Answer:**  
Git is for source. Binaries are large, opaque, and need different retention/promotion/RBAC. Artifact repos are built for that.

---

## B. Versioning & storage

### 5) How should releases be versioned?

**Answer:**  
Immutable semver/release tags; never overwrite `1.4.2`. SNAPSHOTS only in snapshot repos.

**Expects:** Immutability + supply chain hygiene.

---

### 6) Why store Maven artifacts if we also push Docker images?

**Answer:**  
Shared libraries, non-container deploy paths, audit of the exact jar that went into an image, rebuild independence.

---

### 7) What metadata accompanies a Maven publish?

**Answer:**  
Jar/war + POM (+ checksums). Consumers need GAV metadata, not only a naked jar.

---

## C. Auth & security

### 8) How does CI authenticate?

**Answer:**  
Access token in CI secrets; least-privilege deploy user; no personal admin passwords.

```bash
curl -H "Authorization: Bearer $ARTIFACTORY_TOKEN" \
  https://HOST/artifactory/api/system/ping
```

---

### 9) Server id mismatch problem?

**Answer:**  
Maven maps credentials by `<server><id>`. If POM repo id ≠ settings server id, deploy gets 401.

**Expects:** You’ve been burned by this and can explain it.

---

### 10) How do you limit who can delete production artifacts?

**Answer:**  
Permission targets: developers read, CI deploy, only release managers delete/overwrite (ideally overwrite denied).

---

## D. Maven integration scenarios

### 11) Walk through first-time Maven → Artifactory setup.

1. Create local/remote/virtual repos  
2. Add `distributionManagement`  
3. Add `settings.xml` servers/mirror  
4. `mvn clean deploy`  
5. Verify in UI  

```bash
mvn -B clean deploy
```

**Outcome:** Artifact browsable under GAV path.

---

### 12) Scenario: builds suddenly hit Maven Central directly and get rate-limited.

**Answer:**  
Mirror config missing in CI settings; fix virtual mirror; cache via remote repo.

```bash
mvn help:effective-settings
```

---

### 13) Scenario: `deploy` works for SNAPSHOT but fails for release.

**Checks:** wrong repo URL, release policy deny redeploy, missing release permission, trying to publish existing version again.

---

## E. CI/CD & architecture scenarios

### 14) Design artifact flow for a bank-like regulated env.

**Talk track:**  
feature → snapshot repo → CI verify → release version to staging local → promote to prod virtual after CAB → prod clusters only pull prod virtual → retention + audit logs.

---

### 15) Artifactory vs container registry — overlap?

**Answer:**  
Different primary jobs. Artifactory (Maven/generic packages) vs ECR/GHCR/ACR (images). Some platforms unify; many companies run both.

---

### 16) How does promotion differ from rebuild?

**Answer:**  
Promotion moves/qualifies the **same bits**. Rebuild may produce different bits (new dependency resolution). Prefer promote for releases.

---

### 17) Disk filled up overnight — response?

Check largest repos, retention policies, failed uploads, Docker layer sprawl if hosted, expand volume, emergency cleanup with change control.

```bash
df -h
du -sh /data/artifactory
```

---

### 18) How do you backup Artifactory?

**Answer:**  
Backup data volumes + DB (if external), config export, periodically test restore. Don’t rely on only VM snapshots without app consistency.

---

### 19) Where does Xray/Trivy fit?

**Answer:**  
Xray integrates deeply with JFrog. Trivy often scans resulting Docker images/filesystems even if Xray isn’t licensed. See [`../trivy/`](../trivy/).

---

### 20) Scenario: Developer asks for anonymous write to speed up demos.

**Answer:**  
Reject for shared environments. Offer tokenized CI or personal sandbox repo with quotas.

---

## F. Ops / install

### 21) How do you install OSS quickly for a lab?

Docker Compose pinned image, persist volume, open 8082, change admin password, create generic repo, curl upload test.

```bash
docker compose up -d
```

---

### 22) Health check command?

```bash
curl -H "Authorization: Bearer $TOKEN" https://HOST/artifactory/api/system/ping
```

**Outcome:** `OK`

---

## G. Rapid-fire

| Term | Meaning |
|------|---------|
| Local repo | Internally published artifacts |
| Remote repo | Upstream proxy/cache |
| Virtual repo | Aggregated endpoint |
| Permission target | RBAC binding |
| Build-info | Optional CI metadata tracking builds |
| Promote | Move/qualify same artifact across stages |
| Immutable release | No overwrite of released version |

---

## H. UI configuration scenarios (often missed)

### 23) Walk through UI setup after a fresh install.

**Answer:**  
Change admin password → disable anonymous → set base URL → create CI user/group → generate token → create local snapshot/release → create Central remote → create virtual repos → permission targets (read vs deploy, no release overwrite) → cleanup policy → test browse after `mvn deploy`.

**Expects:** Not only Docker install — platform configuration.

Details: [ui-configuration.md](./ui-configuration.md)

---

### 24) Why virtual repos in the UI?

**Answer:**  
Clients get one URL. Artifactory routes to local first then remote cache. Simplifies `settings.xml` and governance.

---

### 25) How do you stop overwriting release 1.2.3?

**Answer:**  
In local release repo settings, forbid/prevent redeploy; RBAC without delete/overwrite; CI unique versions.

---

### 26) What is a permission target?

**Answer:**  
UI object binding users/groups + repos + actions (read/deploy/delete/annotate).

---

### 27) Scenario: developers can download but CI cannot deploy.

**Answer:**  
Check permission target missing Deploy for CI group; token user not in group; deploying to virtual instead of local; wrong repo key.

---

### 28) Scenario: anonymous pull works on lab and security flags it.

**Answer:**  
Disable anonymous access in Security settings; force authenticated virtual access.

---

### 29) What UI fields matter on a remote repo?

**Answer:**  
Upstream URL, store/cache locally, proxy, offline mode, includes/excludes, checksum policy.

---

### 30) Build-info — what is it?

**Answer:**  
Metadata linking a CI build to published modules/dependencies/env. Helps trace “what produced this jar?” (plugin/CI integration; stronger in JFrog tooling).

---

### 31) Replication — when asked?

**Answer:**  
Copy/cache artifacts between Artifactory sites (DR/multi-region). Mostly commercial/enterprise conversation; concept = geo distribution + availability.

---

### 32) AQL / search — why care?

**Answer:**  
Artifactory Query Language / search finds artifacts by name/properties for cleanup, promotion, audits.

---

### 33) LDAP/SSO in enterprise?

**Answer:**  
Wire corporate IdP so humans don’t use local passwords; CI still uses tokens/service accounts.

---

### 34) Properties on artifacts — example?

**Answer:**  
`git.sha`, `build.number`, `stage=qa` set via UI/REST for traceability and filtered promotion.

---

## I. Full coverage checklist (don’t skip)

- [ ] Install Compose/Linux + first login  
- [ ] UI: users/groups/tokens/anonymous/base URL  
- [ ] UI: local/remote/virtual repos  
- [ ] UI: permission targets + release immutability  
- [ ] UI: proxy + cleanup/retention  
- [ ] Maven settings + distributionManagement  
- [ ] CI deploy + Docker packaging from jar  
- [ ] Promotion vs rebuild  
- [ ] Backup/disk/incident response  
- [ ] OSS vs Pro/Xray honesty  

---

## J. Mock interview (35–40 min)

1. Local/remote/virtual + why virtual  
2. Full UI bootstrap story  
3. Maven settings server id  
4. Permission targets + no anonymous  
5. Why artifact repos exist beside Git & image registries  
6. Design CI publish + Docker packaging  
7. Incident: 401 deploy  
8. Incident: disk full  
9. Promotion vs rebuild  
10. OSS vs Enterprise + Xray/Trivy  

Related: [ui-configuration.md](./ui-configuration.md), [maven-integration.md](./maven-integration.md), [`../maven/artifacts.md`](../maven/artifacts.md)
