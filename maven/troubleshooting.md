# Maven Troubleshooting & Debugging

---

## 1. Debug loop

1. Reproduce with the same command CI uses (`mvn -B clean verify`)
2. Check JDK + Maven versions (`java -version`, `mvn -v`)
3. Increase logs (`-X` / `-e`)
4. Inspect effective POM/settings
5. Check dependency tree / conflicts
6. Clear corrupted local cache for one artifact if needed

```bash
mvn -v
mvn -e clean package
mvn -X clean package | tee mvn-debug.log
```

---

## 2. Common failures

### JAVA_HOME / wrong JDK

```text
No compiler is provided in this environment
```

```bash
echo $JAVA_HOME
javac -version
```

Fix: install JDK, set `JAVA_HOME` to JDK path.

### Dependency download / TLS / proxy

```text
Could not transfer artifact ... from/to central ...
```

Check network, proxy in settings, Artifactory mirror, corporate SSL.

```bash
mvn help:effective-settings
curl -I https://repo.maven.apache.org/maven2/
```

### 401 Unauthorized on deploy

```text
Return code is: 401, ReasonPhrase: Unauthorized
```

- Bad token/password
- `<server><id>` ≠ repository id
- User lacks deploy permissions in Artifactory

### Version conflict / NoSuchMethodError at runtime

```bash
mvn dependency:tree -Dverbose
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core
```

Fix with `dependencyManagement` or exclusions.

### Tests failing only in CI

- Timezone/locale differences
- Missing env vars/secrets
- Parallel flaky tests
- Different JDK

```bash
mvn -B clean test
```

### Out of memory during build

```bash
export MAVEN_OPTS="-Xmx2048m"
mvn -B clean package
```

### Stale/corrupt local artifact

```bash
rm -rf ~/.m2/repository/com/example/broken-lib
mvn -U clean package
```

`-U` forces update snapshots/releases metadata checks.

---

## 3. Useful diagnostic commands

```bash
mvn help:effective-pom
mvn help:effective-settings
mvn dependency:tree
mvn dependency:resolve
mvn dependency:purge-local-repository -DmanualInclude=com.example:broken-lib
mvn -q -DforceStdout help:evaluate -Dexpression=project.version
```

**Outcome examples:**

```bash
mvn -q -DforceStdout help:evaluate -Dexpression=project.version
# 1.4.2-SNAPSHOT
```

---

## 4. Docker-related Maven issues

| Issue | Fix |
|-------|-----|
| Docker build can’t find jar | Wrong path/`finalName`; run package first |
| Multi-stage deps always redownload | Copy pom first + dependency:go-offline; use BuildKit cache |
| Fat jar won’t start in container | Wrong main class; missing Spring repackage; check `java -jar` locally first |

```bash
java -jar target/app.jar
docker build -t app:dev .
```

---

## 5. Interview soundbite

> I verify JDK/Maven, rerun with `-e/-X`, inspect effective POM/settings, resolve dependency trees, and only delete specific corrupted `~/.m2` paths—not the whole cache blindly.
