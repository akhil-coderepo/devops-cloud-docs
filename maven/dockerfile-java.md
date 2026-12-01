# Dockerfile for Java/Maven Applications

Two production-grade patterns:

1. **CI builds the jar, Docker only packages runtime**  
2. **Multi-stage Dockerfile runs Maven inside builder stage**

Both are valid. Pick deliberately.

---

## 1. Pattern A — COPY pre-built jar (common in Jenkins)

### When to use

- CI already ran `mvn verify`
- You want the same jar uploaded to Artifactory and into the image
- Faster image builds (no Maven download inside Docker)

### Dockerfile

```dockerfile
# Pin versions — never :latest
FROM eclipse-temurin:21.0.5_11-jre-jammy

WORKDIR /app

# Non-root
RUN useradd -r -u 10001 appuser
USER appuser

# Artifact produced by Maven on CI agent / previous stage
COPY target/payments-api-1.4.2.jar /app/app.jar

ENV JAVA_OPTS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar /app/app.jar"]
```

### Commands & outcomes

```bash
mvn -q clean package
docker build -t payments-api:1.4.2 .
docker run --rm -p 8080:8080 payments-api:1.4.2
curl -I http://127.0.0.1:8080/actuator/health
```

**Expected outcome:** Container starts; health endpoint responds (if app has one).

`.dockerignore`:

```gitignore
.git
.idea
src
target/classes
target/test-classes
**/target/*-sources.jar
!target/payments-api-1.4.2.jar
```

Better: copy a stable name via `finalName`:

```xml
<finalName>app</finalName>
```

```dockerfile
COPY target/app.jar /app/app.jar
```

---

## 2. Pattern B — Multi-stage Maven build inside Docker

### When to use

- Developers can build image with only Docker installed
- CI wants hermetic builds in containers
- You still pin Maven/JDK versions in the builder image

### Dockerfile

```dockerfile
# ===== build stage =====
FROM maven:3.10.2-eclipse-temurin-21 AS builder
WORKDIR /src
COPY pom.xml .
COPY src ./src
RUN mvn -B -DskipTests clean package

# ===== runtime stage =====
FROM eclipse-temurin:21.0.5_11-jre-jammy
WORKDIR /app
RUN useradd -r -u 10001 appuser
COPY --from=builder /src/target/*.jar /app/app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### Commands & outcomes

```bash
docker build -t payments-api:1.4.2 .
docker image history payments-api:1.4.2
```

**Outcome:** Final image has JRE + jar only — not Maven, not source (if staged correctly).

Optimize dependency cache:

```dockerfile
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -DskipTests package
```

---

## 3. WAR + Tomcat example

```dockerfile
FROM tomcat:10.1.33-jdk21-temurin
RUN rm -rf /usr/local/tomcat/webapps/*
COPY target/myapp.war /usr/local/tomcat/webapps/ROOT.war
EXPOSE 8080
```

```bash
mvn -q clean package
docker build -t myapp-war:1.4.2 .
```

**Outcome:** App served by Tomcat on 8080.

---

## 4. How the image layers relate to Maven artifacts

```text
Runtime image layers:
1) OS + Temurin JRE          (base)
2) COPY app.jar              (Maven artifact)
3) USER / ENV / ENTRYPOINT   (config metadata)
```

Why this is better than copying whole `target/`:

- Smaller
- Fewer secrets/tooling leftovers
- Clear CVE surface (scan with Trivy)

```bash
trivy image --severity HIGH,CRITICAL payments-api:1.4.2
```

---

## 5. Passing Artifactory-hosted artifacts into Docker

If jar is in JFrog, CI can:

```bash
curl -u "$USER:$TOKEN" \
  -o app.jar \
  "https://artifactory.example.com/artifactory/libs-release/com/example/payments-api/1.4.2/payments-api-1.4.2.jar"

docker build -t payments-api:1.4.2 .
```

Dockerfile:

```dockerfile
COPY app.jar /app/app.jar
```

Or use a BuildKit secret/download step carefully authenticated.

---

## 6. Version pinning checklist

- [ ] Base image tag pinned (`21.0.5_11-jre-jammy`) not `jre`
- [ ] Maven image pinned (`maven:3.10.2-eclipse-temurin-21`) if multi-stage
- [ ] App version tag matches Maven version / git tag
- [ ] Prefer digest for prod deploys

---

## 7. Interview soundbite

> We build a versioned jar with Maven, then package it on a pinned JRE base image. Multi-stage can run Maven in builder and copy only the jar into runtime. We never bake the entire workspace into the image—only the artifact needed to run.
