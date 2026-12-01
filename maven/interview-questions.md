# Maven Interview Questions (DevOps / Cloud, 5–6+ YOE)

Format for each item:

- **Simple answer**
- **What interviewer expects**
- **Commands / example**
- **Outcome**

---

## A. Basics → solid foundations

### 1) What is Maven in one minute?

**Simple answer:**  
Maven is a Java build tool that compiles code, runs tests, packages jars/wars, manages dependencies, and can deploy artifacts to a repository using a POM.

**Expects:** Build + dependency + lifecycle awareness.

```bash
mvn -v
mvn clean package
```

**Outcome:** `BUILD SUCCESS` and files under `target/`.

---

### 2) Explain GAV coordinates.

**Simple answer:**  
GroupId + ArtifactId + Version uniquely identify an artifact in repositories.

**Expects:** How repos are addressed.

```text
com.example:payments-api:1.4.2
```

---

### 3) Default lifecycle phases you use in CI?

**Simple answer:**  
`validate → compile → test → package → verify → install → deploy`. CI usually `clean verify` or `package`, then `deploy` for publishing.

```bash
mvn clean verify
```

**Outcome:** Tests ran; artifact packaged; verification plugins executed.

---

### 4) `install` vs `deploy`?

**Simple answer:**  
`install` → local `~/.m2`. `deploy` → remote Artifactory/Nexus.

**Expects:** Local vs remote distinction (very common filter question).

---

### 5) SNAPSHOT vs release?

**Simple answer:**  
SNAPSHOT is mutable during development. Release versions should be immutable.

**Expects:** Prod doesn’t depend on floating SNAPSHOTS.

---

### 6) What is `settings.xml` for?

**Simple answer:**  
Environment config: mirrors, proxies, credentials (`servers`), localRepository. Not project source of truth.

```bash
mvn help:effective-settings
```

---

### 7) Why pin plugin and dependency versions?

**Simple answer:**  
Reproducibility. Unpinned plugins can change builds months later.

---

## B. Artifacts & Docker (high value)

### 8) What artifacts does Maven produce?

**Simple answer:**  
Primarily jar/war/ear + pom metadata (+ optional sources/javadoc).

```bash
ls target/*.jar
```

---

### 9) Why store artifacts in Artifactory instead of only Jenkins workspace?

**Simple answer:**  
Promotion, reuse, audit, rollback, sharing libraries, ephemeral agents.

**Expects:** Systems thinking beyond “build server disk”.

---

### 10) Why not copy the whole project into a Docker image?

**Simple answer:**  
Image should be runtime-only. Copying workspace bloats size and leaks tooling/tests/secrets. Copy the built jar onto a JRE base.

```dockerfile
COPY target/app.jar /app/app.jar
```

---

### 11) How does Docker use the Maven artifact?

**Simple answer:**  
Base JRE layers + new layer with jar + entrypoint `java -jar`.

```bash
docker build -t app:1.4.2 .
docker image history app:1.4.2
```

---

### 12) Multi-stage Maven Dockerfile vs CI-built jar?

**Simple answer:**  
Multi-stage builds inside Docker; CI-built jar separates concerns and reuses the same binary for Artifactory + image. Both valid.

**Expects:** Tradeoff discussion, not dogma.

---

## C. Dependencies & conflicts

### 13) How do you debug dependency hell?

```bash
mvn dependency:tree -Dverbose
```

**Outcome:** Shows who pulled conflicting versions. Fix via BOM/`dependencyManagement`/exclusions.

---

### 14) What is `dependencyManagement`?

**Simple answer:**  
Parent-managed versions for children without forcing the dependency itself until declared.

---

### 15) Scope `provided` vs `compile`?

**Simple answer:**  
`provided` needed at compile, supplied by platform at runtime (e.g., servlet API on Tomcat).

---

## D. Senior scenarios

### 16) Scenario: `mvn deploy` returns 401.

**Simple answer:**  
Credentials wrong or `<server><id>` doesn’t match repository id; or RBAC denies deploy.

```bash
mvn help:effective-settings
# verify server id == distributionManagement id
```

---

### 17) Scenario: Build works on laptop, fails in CI on dependency download.

**Checks:** proxy, mirror URL, firewall, settings.xml not mounted in CI, different Maven version, corrupted cache.

```bash
mvn -X clean package
```

---

### 18) Scenario: App dies in container with `NoSuchMethodError`.

**Simple answer:**  
Likely dependency version conflict packaged into fat jar / classpath. Compare `dependency:tree` and runtime classpath.

---

### 19) Scenario: You must support both VM jar deploy and Kubernetes image deploy.

**Simple answer:**  
Publish jar to Artifactory; build image from same jar/commit; promote both with same version; deploy path differs by runtime.

---

### 20) Scenario: Leadership asks “can we delete Artifactory if we have ECR/GHCR?”

**Simple answer:**  
If only containerized apps and no shared Maven libs, maybe. If internal libraries / non-container consumers / compliance on binaries exist, keep a Maven repo. Many orgs keep both.

---

### 21) Scenario: Multi-module pipeline takes 40 minutes. Speed up?

`-T 1C`, module `-pl/-am`, remote cache (Artifactory), CI dependency cache, avoid clean wipe every job carefully, split slow integration tests.

```bash
mvn -T 1C -pl api -am clean verify
```

---

### 22) Scenario: Release jar overwritten in repo.

**Simple answer:**  
Repository should deny re-deploy of same release version. Enforce immutability in Artifactory; use unique versions.

---

### 23) How do you integrate quality gates?

Surefire/Failsafe + SpotBugs/Checkstyle + Sonar on `verify`; fail pipeline on gate breach before deploy.

```bash
mvn clean verify sonar:sonar
```

---

### 24) How do Maven + Trivy fit together?

Build jar → image → `trivy image` gate → push. Optionally scan filesystem/lockfiles earlier.

```bash
mvn -B clean package
docker build -t app:1.4.2 .
trivy image --exit-code 1 --severity HIGH,CRITICAL app:1.4.2
```

---

### 25) Explain effective POM.

**Simple answer:**  
POM after inheritance + profiles + defaults merged.

```bash
mvn help:effective-pom
```

---

## E. Rapid-fire definitions

| Term | Say |
|------|-----|
| POM | Project metadata/build definition |
| Lifecycle | Ordered phases |
| Phase | Step like `package` |
| Goal | Plugin action bound to phase |
| Local repo | `~/.m2/repository` |
| Remote repo | Artifactory/Central |
| Mirror | Redirect dependency traffic |
| Fat/uber jar | Jar with deps shaded/repackaged |
| Reactor | Multi-module build order |

---

## F. Mock interview script (30 min)

1. Lifecycle + install vs deploy  
2. settings.xml credentials matching  
3. Why artifact repos exist  
4. Dockerfile for Spring Boot jar  
5. Dependency conflict debug  
6. CI flow with Artifactory + Docker + Trivy  
7. SNAPSHOT vs release policy  
8. Multi-module performance  

Related: [`../jfrog/`](../jfrog/), [dockerfile-java.md](./dockerfile-java.md), [artifacts.md](./artifacts.md)
