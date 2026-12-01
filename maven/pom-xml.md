# `pom.xml` — Project Object Model (DevOps Guide)

`pom.xml` is the heart of a Maven project: coordinates, properties, dependencies, build plugins, and deploy targets.

---

## 1. Minimal mental model

```xml
<project>
  <modelVersion>4.0.0</modelVersion>

  <!-- coordinates: unique ID of THIS artifact -->
  <groupId>com.example</groupId>
  <artifactId>payments-api</artifactId>
  <version>1.4.2</version>
  <packaging>jar</packaging>

  <properties>...</properties>
  <dependencies>...</dependencies>
  <build>...</build>
  <distributionManagement>...</distributionManagement>
</project>
```

| Field | Meaning |
|-------|---------|
| `groupId` | Org/namespace (`com.company.team`) |
| `artifactId` | Project name |
| `version` | Version string (`1.4.2` or `1.4.2-SNAPSHOT`) |
| `packaging` | `jar` (default), `war`, `pom`, `ear`, ... |

GAV = **G**roupId + **A**rtifactId + **V**ersion

---

## 2. Properties (very common interview topic)

Properties avoid hardcoding versions everywhere.

```xml
<properties>
  <java.version>21</java.version>
  <maven.compiler.release>21</maven.compiler.release>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <spring-boot.version>3.3.5</spring-boot.version>
  <junit.version>5.11.3</junit.version>
</properties>
```

Use them:

```xml
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>${junit.version}</version>
  <scope>test</scope>
</dependency>
```

### Useful built-in / common properties

| Property | Use |
|----------|-----|
| `${project.version}` | Current module version |
| `${project.basedir}` | Module directory |
| `${project.build.directory}` | Usually `target` |
| `${project.build.finalName}` | Output file base name |
| `${maven.compiler.release}` | Bytecode target |

Override from CLI:

```bash
mvn clean package -DskipTests -Drevision=1.4.2
```

(For CI-friendly versions, many teams use `${revision}` pattern with flatten plugin.)

---

## 3. Dependencies & scopes

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
  <version>3.3.5</version>
</dependency>
```

| Scope | Meaning |
|-------|---------|
| `compile` (default) | Needed to compile & runtime |
| `provided` | Needed compile; provided by container/JDK at runtime |
| `runtime` | Not needed compile; needed run |
| `test` | Only tests |
| `system` | Avoid — brittle |

```bash
mvn dependency:tree
mvn dependency:analyze
```

**Outcome:** Shows resolved tree / unused declared deps — gold for debugging conflicts.

---

## 4. Build plugins

```xml
<build>
  <finalName>payments-api</finalName>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.13.0</version>
      <configuration>
        <release>${maven.compiler.release}</release>
      </configuration>
    </plugin>

    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
      <version>${spring-boot.version}</version>
      <executions>
        <execution>
          <goals><goal>repackage</goal></goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

Pin **plugin versions** too (reproducible builds).

---

## 5. Packaging types & expected artifacts

| packaging | Typical output |
|-----------|----------------|
| `jar` | `target/app-1.0.0.jar` |
| `war` | `target/app-1.0.0.war` |
| `pom` | parent/aggregator (no binary, manages modules) |
| `ear` | enterprise archive (less common in modern microservices) |
| `maven-plugin` | plugin jar |

Spring Boot fat/uber jar (after repackage): runnable jar with dependencies inside.

```bash
ls target/*.jar
java -jar target/payments-api.jar
```

---

## 6. Multi-module parent POM

```xml
<packaging>pom</packaging>
<modules>
  <module>common</module>
  <module>api</module>
  <module>worker</module>
</modules>
```

Children inherit properties/pluginManagement/dependencyManagement.

`dependencyManagement` = version catalog (children don’t repeat versions).  
`pluginManagement` = plugin version defaults.

---

## 7. Repositories inside POM (use carefully)

```xml
<repositories>
  <repository>
    <id>central</id>
    <url>https://repo.maven.apache.org/maven2</url>
  </repository>
</repositories>
```

Prefer company mirror via `settings.xml` / Artifactory virtual repo instead of scattering URLs in every POM.

---

## 8. distributionManagement (deploy target)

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

`id` must match `<server>` in `settings.xml` for credentials.

```bash
mvn clean deploy
```

---

## 9. SNAPSHOT vs release versions

| Version | Meaning |
|---------|---------|
| `1.4.2-SNAPSHOT` | Moving development build; can be overwritten in snapshot repos |
| `1.4.2` | Immutable release; should not be overwritten |

DevOps rule: prod promotes **release** versions (or git SHA), not random SNAPSHOTS.

---

## 10. Sample complete POM (library-style)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>demo-lib</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.11.3</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.13.0</version>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.5.2</version>
      </plugin>
    </plugins>
  </build>
</project>
```

---

## 11. Interview soundbite

> The POM defines GAV coordinates, properties, dependencies, and plugins. Properties centralize versions. Scopes control classpath. `package` creates artifacts; `deploy` publishes using `distributionManagement` plus credentials from `settings.xml`.
