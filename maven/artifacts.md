# Maven Build Artifacts — Types, Why Store, How Docker Uses Them

This is the DevOps core: **what Maven produces**, **why you store it**, and **how it becomes a container image**.

---

## 1. What is a build artifact?

After `mvn package`, Maven writes binary outputs under `target/`.  
Those binaries are **artifacts** — versioned build products other systems consume.

```bash
mvn clean package
ls -lh target/*.jar target/*.war 2>/dev/null
```

**Example outcome:**

```text
-rw-r--r-- 1 builder builder 28M Dec 1 15:00 target/payments-api-1.4.2.jar
```

---

## 2. Common artifact types

| Type | Extension | Typical use |
|------|-----------|-------------|
| **JAR** | `.jar` | Libraries or runnable Java apps (esp. Spring Boot fat JAR) |
| **WAR** | `.war` | Web app for Tomcat/JBoss-style servlet containers |
| **EAR** | `.ear` | Multi-module Java EE enterprise archive (less common now) |
| **POM** | `.pom` | Metadata always published with the binary |
| **Sources JAR** | `*-sources.jar` | Optional, for IDE/debugging |
| **Javadoc JAR** | `*-javadoc.jar` | Optional docs |
| **Checksums** | `.sha1` `.md5` `.asc` | Integrity / signing in repositories |

Also related (not Maven-native but DevOps siblings):

- Docker image (OCI) built **from** the jar/war
- SBOM / scan reports produced in CI

---

## 3. Local artifact locations

| Location | Command that fills it | Purpose |
|----------|------------------------|---------|
| `project/target/` | `mvn package` | Workspace output for this build |
| `~/.m2/repository/...` | `mvn install` or dependency download | Local cache + locally installed modules |
| Remote repo (Artifactory) | `mvn deploy` / CI upload | Shared team/company storage |

Coordinates example:

```text
com.example:payments-api:1.4.2
→ ~/.m2/repository/com/example/payments-api/1.4.2/payments-api-1.4.2.jar
```

---

## 4. Why do we store artifacts? (interview gold)

### Why not only keep them on the Jenkins workspace disk?

1. **Provenance** — know exactly which bytes were tested  
2. **Reuse** — downstream jobs/deployments don’t rebuild unnecessarily  
3. **Promotion** — same jar goes through Dev → QA → Prod  
4. **Rollback** — re-deploy previous version without rebuilding from old commits under changed plugins  
5. **Sharing** — many services depend on internal libraries  
6. **Audit/compliance** — who published what, when  
7. **Speed** — agents come and go; artifact repos persist  

### SNAPSHOT vs release storage

- SNAPSHOT: mutable during development  
- Release (`1.4.2`): treat as immutable once published  

---

## 5. Why not “always copy source into Docker and build inside only”?

You *can* build inside Docker (multi-stage). That’s valid.  
But teams still often store Maven artifacts because:

| Approach | Pros | Cons |
|----------|------|------|
| Build jar in CI, `COPY` jar into runtime image | Clear separation; reuse jar for non-container deploys; scan jar independently | Two artifacts to manage (jar + image) |
| Multi-stage Dockerfile runs `mvn package` then copies jar | Single pipeline definition; reproducible in container | Heavier image builds; needs deps download each cold build unless cache |
| Only workspace jar, never publish | Fast demo | No promotion/rollback story; fragile |

**Best practice for many enterprises:**

1. `mvn clean verify` in CI  
2. `mvn deploy` jar to Artifactory (versioned)  
3. Docker build either:
   - downloads that jar, or  
   - uses the jar from CI workspace produced in the same pipeline job  
4. Push image digest to registry  
5. Optionally also keep the jar for VM/legacy deploys and audit

---

## 6. Why not pass the workspace folder “directly” as the Docker image?

Because a Docker image should be a **runtime package**, not your entire build machine state.

Problems if you blindly copy everything:

- Includes `.git`, test classes, Maven cache junk, secrets from agent  
- Huge image  
- Non-reproducible host-dependent files  
- Security scanners explode with noise  

Correct pattern: copy **only the artifact + required runtime config**.

```dockerfile
COPY target/payments-api-1.4.2.jar /app/app.jar
```

---

## 7. How Docker builds on top of a base image with the artifact

Simple story:

1. Start `FROM eclipse-temurin:21-jre` (JVM runtime base layers)  
2. Add your jar as a new layer (`COPY`)  
3. Set `ENTRYPOINT` to run `java -jar`  
4. Result = base layers + application layer  

```text
[ ENTRYPOINT java -jar /app/app.jar ]
[ COPY app.jar ]                 <-- your Maven artifact layer
[ Temurin JRE layers ]
```

```bash
docker build -t payments-api:1.4.2 .
docker image history payments-api:1.4.2
```

**Outcome:** History shows JRE layers plus a small layer for the jar.

---

## 8. Artifact → Docker flow (commands)

```bash
# 1) produce artifact
mvn -q clean package -DskipTests
ls target/payments-api-*.jar

# 2) build image using Dockerfile that COPYs the jar
docker build -t ghcr.io/akhil-coderepo/payments-api:1.4.2 .

# 3) run
docker run --rm -p 8080:8080 ghcr.io/akhil-coderepo/payments-api:1.4.2

# 4) publish image
docker push ghcr.io/akhil-coderepo/payments-api:1.4.2

# 5) optionally publish jar to Artifactory
mvn -q clean deploy -DskipTests
```

---

## 9. “Can we skip Artifactory if we only deploy containers?”

Sometimes yes (image registry becomes the system of record).  
Still useful to keep jars when:

- libraries are consumed by other Maven projects  
- you support non-container runtimes  
- security wants binary SBOM on jar before image build  
- you need to rehydrate old releases without Docker  

Many mature orgs store **both**: Maven repo + container registry.

---

## 10. Interview soundbite

> Maven `package` creates versioned binaries (jar/war). We store them in Artifactory for promotion, reuse, and audit. Docker images usually start from a JRE base and `COPY` the built artifact into a thin layer. We don’t copy the whole workspace into the image—only the runtime artifact.
