# JFrog Artifactory Interview Questions (5–6+ YOE DevOps/Cloud)

Each question: **simple answer**, **what they expect**, **commands**, **outcome**.

---

## A. Foundations

### 1) What is Artifactory?

**Simple answer:**  
A binary repository manager — a governed store for build outputs (jars, wars, packages, sometimes containers) with versioning, auth, and promotion workflows.

**Expects:** Not “just a file server.”

```bash
curl -H "Authorization: Bearer $TOKEN" https://HOST/artifactory/api/system/ping
```

**Outcome:** `OK`

---

### 2) OSS vs Enterprise — what do you say?

**Simple answer:**  
OSS is fine for learning core repo concepts. Commercial editions add broader package support, HA, vendor support, and security products like Xray. Always check the feature matrix for the version in use.

**Expects:** Honest edition awareness.

---

### 3) Local vs remote vs virtual repo?

**Simple answer:**  
Local = we publish. Remote = proxy/cache upstream. Virtual = single endpoint aggregating others.

**Expects:** Diagram-level clarity.

---

### 4) Why not use Git for binaries?

**Simple answer:**  
Git is for source. Binaries are large, opaque, and need different retention/promotion/RBAC. Artifact repos are built for that.

---

## B. Versioning & storage

### 5) How should releases be versioned?

**Simple answer:**  
Immutable semver/release tags; never overwrite `1.4.2`. SNAPSHOTS only in snapshot repos.

**Expects:** Immutability + supply chain hygiene.

---

### 6) Why store Maven artifacts if we also push Docker images?

**Simple answer:**  
Shared libraries, non-container deploy paths, audit of the exact jar that went into an image, rebuild independence.

---

### 7) What metadata accompanies a Maven publish?

**Simple answer:**  
Jar/war + POM (+ checksums). Consumers need GAV metadata, not only a naked jar.

---

## C. Auth & security

### 8) How does CI authenticate?

**Simple answer:**  
Access token in CI secrets; least-privilege deploy user; no personal admin passwords.

```bash
curl -H "Authorization: Bearer $ARTIFACTORY_TOKEN" \
  https://HOST/artifactory/api/system/ping
```

---

### 9) Server id mismatch problem?

**Simple answer:**  
Maven maps credentials by `<server><id>`. If POM repo id ≠ settings server id, deploy gets 401.

**Expects:** You’ve been burned by this and can explain it.

---

### 10) How do you limit who can delete production artifacts?

**Simple answer:**  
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

**Simple answer:**  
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

**Simple answer:**  
Different primary jobs. Artifactory (Maven/generic packages) vs ECR/GHCR/ACR (images). Some platforms unify; many companies run both.

---

### 16) How does promotion differ from rebuild?

**Simple answer:**  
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

**Simple answer:**  
Backup data volumes + DB (if external), config export, periodically test restore. Don’t rely on only VM snapshots without app consistency.

---

### 19) Where does Xray/Trivy fit?

**Simple answer:**  
Xray integrates deeply with JFrog. Trivy often scans resulting Docker images/filesystems even if Xray isn’t licensed. See [`../trivy/`](../trivy/).

---

### 20) Scenario: Developer asks for anonymous write to speed up demos.

**Simple answer:**  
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

## H. Mock interview (25–30 min)

1. Local/remote/virtual  
2. Maven settings server id  
3. Why artifact repos exist beside Git & image registries  
4. Design CI publish + Docker packaging  
5. Incident: 401 deploy  
6. Incident: disk full  
7. OSS vs Enterprise honesty  

Related: [maven-integration.md](./maven-integration.md), [`../maven/artifacts.md`](../maven/artifacts.md)
