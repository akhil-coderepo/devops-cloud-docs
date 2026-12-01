# Connect Maven ↔ Artifactory

This wires [`../maven/`](../maven/) projects to Artifactory for **resolve** (dependencies) and **deploy** (publish).

---

## 1. Create Maven repos in Artifactory

Suggested set:

- Local: `libs-release-local`, `libs-snapshot-local`
- Remote: `maven-central-remote` → `https://repo.maven.apache.org/maven2/`
- Virtual: `libs-release` (release-local + central-remote)
- Virtual: `libs-snapshot` (snapshot-local [+ optional remotes])

Note edition limitations if Maven package type isn’t available — use Generic + documented layout only for labs, or Pro for full Maven.

---

## 2. POM `distributionManagement`

```xml
<distributionManagement>
  <repository>
    <id>jfrog-releases</id>
    <url>https://artifactory.example.com/artifactory/libs-release-local</url>
  </repository>
  <snapshotRepository>
    <id>jfrog-snapshots</id>
    <url>https://artifactory.example.com/artifactory/libs-snapshot-local</url>
  </snapshotRepository>
</distributionManagement>
```

---

## 3. `settings.xml` servers + mirror

```xml
<settings>
  <servers>
    <server>
      <id>jfrog-releases</id>
      <username>${env.ARTIFACTORY_USER}</username>
      <password>${env.ARTIFACTORY_TOKEN}</password>
    </server>
    <server>
      <id>jfrog-snapshots</id>
      <username>${env.ARTIFACTORY_USER}</username>
      <password>${env.ARTIFACTORY_TOKEN}</password>
    </server>
  </servers>

  <mirrors>
    <mirror>
      <id>jfrog-releases</id>
      <url>https://artifactory.example.com/artifactory/libs-release</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>
</settings>
```

Local lab URLs often use `http://localhost:8082/artifactory/...`.

---

## 4. Commands

```bash
export ARTIFACTORY_USER=ci-deployer
export ARTIFACTORY_TOKEN=****

# resolve deps via mirror + build
mvn -s ~/.m2/settings.xml clean package

# publish
mvn -s ~/.m2/settings.xml clean deploy
```

**Expected outcome:**

```text
[INFO] Uploaded to jfrog-releases: https://.../payments-api-1.4.2.jar
[INFO] BUILD SUCCESS
```

Verify in UI: artifact tree shows GAV path.

---

## 5. Consume a published internal library

In another project POM:

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>payments-api</artifactId>
  <version>1.4.2</version>
</dependency>
```

```bash
mvn -U dependency:get -Dartifact=com.example:payments-api:1.4.2
```

**Outcome:** Jar lands in `~/.m2/repository/com/example/payments-api/1.4.2/`.

---

## 6. Docker image using jar from Artifactory

```bash
curl -u "$ARTIFACTORY_USER:$ARTIFACTORY_TOKEN" \
  -o app.jar \
  "https://artifactory.example.com/artifactory/libs-release-local/com/example/payments-api/1.4.2/payments-api-1.4.2.jar"

docker build -t payments-api:1.4.2 .
```

See [`../maven/dockerfile-java.md`](../maven/dockerfile-java.md).

---

## 7. Interview soundbite

> Maven deploys to Artifactory using matching server IDs and tokens. Virtual repos give one resolve URL. The published jar can be reused by other Maven modules and by Docker image builds.
