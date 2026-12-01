# Maven Advanced Topics (Interview + Real CI)

Covers topics often missed in basic Maven notes but asked at 5–6+ YOE.

---

## 1. Maven Wrapper (`mvnw`)

**Why:** Every clone uses the same Maven version without global install drift.

```bash
# generate wrapper (needs Maven once)
mvn -N wrapper:wrapper -Dmaven=3.10.2
./mvnw -v
./mvnw clean package
```

**Outcome:** `mvnw` / `mvnw.cmd` + `.mvn/wrapper` committed to Git. CI can run `./mvnw -B clean verify`.

**Interview point:** Prefer wrapper in repos so agents don’t depend on whatever `mvn` is on PATH.

---

## 2. Toolchains (compile with JDK X, run Maven on JDK Y)

```xml
<!-- ~/.m2/toolchains.xml -->
<toolchains>
  <toolchain>
    <type>jdk</type>
    <provides><version>17</version></provides>
    <configuration>
      <jdkHome>/usr/lib/jvm/temurin-17-jdk</jdkHome>
    </configuration>
  </toolchain>
</toolchains>
```

```xml
<plugin>
  <artifactId>maven-toolchains-plugin</artifactId>
  <version>3.2.0</version>
  <executions>
    <execution>
      <goals><goal>toolchain</goal></goals>
    </execution>
  </executions>
  <configuration>
    <toolchains>
      <jdk><version>17</version></jdk>
    </toolchains>
  </configuration>
</plugin>
```

**Use case:** CI agent has JDK 21 for Maven runtime, but product still targets 17.

---

## 3. BOM / `import` scope (`dependencyManagement`)

Bill of Materials imports many aligned versions (Spring Boot BOM, Jackson BOM).

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.3.5</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Then declare deps **without versions**.

**Interview point:** BOM ≠ automatically adding dependencies; it only manages versions until you declare them.

---

## 4. Surefire vs Failsafe

| Plugin | Phase | Tests |
|--------|-------|-------|
| Surefire | `test` | Unit tests |
| Failsafe | `integration-test` / `verify` | Integration tests |

```bash
mvn clean test                 # unit
mvn clean verify               # unit + integration (if failsafe configured)
```

Naming conventions often: `*Test.java` (surefire), `*IT.java` (failsafe).

---

## 5. Profiles (environment toggles)

```xml
<profiles>
  <profile>
    <id>prod</id>
    <properties>
      <env>prod</env>
    </properties>
  </profile>
  <profile>
    <id>integration</id>
    <build>
      <plugins>
        <!-- enable failsafe -->
      </plugins>
    </build>
  </profile>
</profiles>
```

```bash
mvn clean verify -Pintegration
mvn clean package -Pprod
```

Activate by JDK, OS, file presence, or property as well.

---

## 6. Enforcer plugin (guardrails)

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <version>3.5.1</version>
  <executions>
    <execution>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <requireJavaVersion><version>[21,)</version></requireJavaVersion>
          <requireMavenVersion><version>[3.9.0,)</version></requireMavenVersion>
          <banDuplicatePomDependencyVersions/>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

**Outcome:** Build fails early if JDK/Maven/policy wrong.

---

## 7. Shade / Assembly (fat jars beyond Spring Boot)

- `maven-shade-plugin`: uber jar with relocation
- `maven-assembly-plugin`: custom archives
- Spring Boot `repackage`: preferred for Boot apps

```bash
mvn -q package
jar tf target/app.jar | head
```

---

## 8. Offline mode & CI reliability

```bash
mvn -o clean package   # offline, use local .m2 only
mvn -U clean package   # force update checks
```

Warm the cache on agents or use Artifactory remote cache so offline/partial-network builds survive.

---

## 9. Parallel reactor builds

```bash
mvn -T 1C clean verify
mvn -pl api -am clean package
```

Watch for non-thread-safe plugins.

---

## 10. Flatten POM / CI-friendly `${revision}`

```xml
<version>${revision}</version>
<properties>
  <revision>1.4.2-SNAPSHOT</revision>
</properties>
```

```bash
mvn -Drevision=1.4.2 clean deploy
```

Use `flatten-maven-plugin` so published POMs don’t contain unresolved placeholders.

---

## 11. Optional checkstyle / SpotBugs / JaCoCo (quality)

Bind to `verify`:

```bash
mvn clean verify
```

**Outcome:** Quality failures fail the pipeline before Artifactory deploy.

---

## 12. Interview soundbite

> Beyond lifecycle basics I use the Maven Wrapper for version pinning, BOMs for dependency alignment, Surefire/Failsafe split, Enforcer for guardrails, profiles for optional suites, and Artifactory deploy of immutable releases—then Docker packages the jar.
