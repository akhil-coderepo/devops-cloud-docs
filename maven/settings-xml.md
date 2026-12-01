# `settings.xml` — User & Global Maven Settings

`pom.xml` describes the **project**.  
`settings.xml` describes the **environment** (mirrors, servers/credentials, proxies, local repo path, active profiles).

Official: https://maven.apache.org/settings.html

---

## 1. Where settings live

| File | Scope |
|------|-------|
| `~/.m2/settings.xml` | Per-user (most common for credentials) |
| `$MAVEN_HOME/conf/settings.xml` | Global defaults for that Maven install |
| `-s /path/to/settings.xml` | CI override |

```bash
mvn -X help:effective-settings | less
```

**Outcome:** Shows the merged settings Maven actually uses.

---

## 2. Why DevOps cares

Without good settings:

- Every build hits Maven Central directly (slow, flaky, uncontrolled)
- Credentials get pasted into POMs (security incident)
- Proxy/corporate TLS breaks dependency downloads

With Artifactory:

- `settings.xml` mirrors Central through Artifactory
- `servers` hold tokens for deploy/pull
- Builds become faster and auditable

---

## 3. Core sections

### localRepository

```xml
<localRepository>/var/cache/maven/repository</localRepository>
```

### servers (credentials)

```xml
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
```

**Critical:** `<id>` must match `distributionManagement` repository `<id>` and mirror/server ids.

### mirrors (pull through Artifactory)

```xml
<mirrors>
  <mirror>
    <id>artifactory-mirror</id>
    <name>Artifactory Virtual</name>
    <url>https://artifactory.example.com/artifactory/libs-release</url>
    <mirrorOf>*</mirrorOf>
  </mirror>
</mirrors>
```

`mirrorOf=*`: all repos go through this mirror (common enterprise pattern).

### proxies

```xml
<proxies>
  <proxy>
    <id>corp-proxy</id>
    <active>true</active>
    <protocol>https</protocol>
    <host>proxy.corp.com</host>
    <port>8080</port>
    <nonProxyHosts>localhost|*.corp.com</nonProxyHosts>
  </proxy>
</proxies>
```

### profiles in settings

```xml
<profiles>
  <profile>
    <id>corp</id>
    <repositories>
      <repository>
        <id>central-via-jfrog</id>
        <url>https://artifactory.example.com/artifactory/libs-release</url>
      </repository>
    </repositories>
  </profile>
</profiles>

<activeProfiles>
  <activeProfile>corp</activeProfile>
</activeProfiles>
```

---

## 4. Example complete `~/.m2/settings.xml` (lab)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 https://maven.apache.org/xsd/settings-1.2.0.xsd">

  <servers>
    <server>
      <id>jfrog-releases</id>
      <username>${env.ARTIFACTORY_USER}</username>
      <password>${env.ARTIFACTORY_TOKEN}</password>
    </server>
  </servers>

  <mirrors>
    <mirror>
      <id>jfrog-releases</id>
      <url>http://localhost:8082/artifactory/libs-release</url>
      <mirrorOf>*</mirrorOf>
    </mirror>
  </mirrors>
</settings>
```

Use HTTPS in real environments.

---

## 5. CI usage pattern

```bash
export ARTIFACTORY_USER=ci-user
export ARTIFACTORY_TOKEN=****
mvn -s ci-settings.xml clean deploy
```

Or write settings from secret at job start (never commit tokens).

---

## 6. Debug settings problems

```bash
mvn help:effective-settings
mvn help:effective-pom
mvn -X clean package | tee mvn-debug.log
```

Symptoms:

| Symptom | Check |
|---------|-------|
| 401/403 on deploy | server id mismatch / bad token |
| Dependencies fail download | mirror URL, proxy, TLS |
| Still hitting Central | mirrorOf not applied |

---

## 7. Interview soundbite

> `settings.xml` configures mirrors, proxies, and credentials. Never put passwords in `pom.xml`. Repository `<id>` in POM/distributionManagement must match `<server><id>` in settings for authenticated deploy.
