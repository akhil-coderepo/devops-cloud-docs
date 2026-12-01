# Maven — Complete DevOps Learning Hub

End-to-end Apache Maven for DevOps / Cloud engineers: install, lifecycle, `pom.xml`, `settings.xml`, artifacts, Docker packaging, CI/CD, debugging, interviews.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Verified version:** Apache Maven **3.10.2** (Nov 2026)  
**Requires:** JDK 8+ to run Maven (use a modern LTS JDK in real teams: 17 or 21)  
**Official:** https://maven.apache.org/

---

## Documents

| # | File | Purpose |
|---|------|---------|
| 1 | [installation-local.md](./installation-local.md) | Install & test on laptop (Windows/macOS/WSL) |
| 2 | [installation-linux.md](./installation-linux.md) | Install on Linux build servers |
| 3 | [lifecycle.md](./lifecycle.md) | Clean → validate → compile → test → package → verify → install → deploy |
| 4 | [pom-xml.md](./pom-xml.md) | `pom.xml` structure, properties, dependencies, plugins |
| 5 | [settings-xml.md](./settings-xml.md) | User/global `settings.xml`, mirrors, servers, profiles |
| 6 | [artifacts.md](./artifacts.md) | Artifact types, why store them, local vs remote repos |
| 7 | [dockerfile-java.md](./dockerfile-java.md) | Build JAR/WAR → copy into image → multi-stage Dockerfile |
| 8 | [cicd-integration.md](./cicd-integration.md) | Jenkins / GitHub Actions patterns |
| 9 | [advanced-topics.md](./advanced-topics.md) | Wrapper, BOM, Surefire/Failsafe, Enforcer, toolchains, profiles |
| 10 | [troubleshooting.md](./troubleshooting.md) | Debug Maven failures |
| 11 | [interview-questions.md](./interview-questions.md) | Foundations → advanced → senior scenarios (5–6+ YOE) |

Related: artifact storage with **JFrog Artifactory** → [`../jfrog/`](../jfrog/)

---

## DevOps mental model

```text
Source (Git)
   |
   v
mvn clean package   ----->  Artifact (.jar / .war / .ear ...)
   |                              |
   |                              +--> store in Artifactory/Nexus (versioned)
   |                              |
   +--> docker build (COPY artifact onto JRE/JDK base)
                  |
                  v
            Container image --> registry --> deploy
```

**Key idea:** Maven produces **build artifacts**. Docker packages a **runtime image** that usually contains that artifact plus a JVM base. CI should version and store artifacts (and/or images) — not rebuild from “whatever is on the agent disk” with no provenance.

---

## Quick verify

```bash
mvn -v
java -version
mvn archetype:generate -DgroupId=com.example -DartifactId=demo -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
cd demo && mvn -q clean package
ls target/*.jar
```
