# Maven Build Lifecycle (DevOps Must-Know)

Maven builds are driven by **lifecycles** and **phases**. Plugins bind goals to phases.

Official: https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html

---

## 1. Three lifecycles

| Lifecycle | Purpose |
|-----------|---------|
| **default** | Build and deploy your project |
| **clean** | Remove previous outputs (`target/`) |
| **site** | Generate project documentation site |

DevOps CI mostly uses **clean** + **default**.

---

## 2. Default lifecycle phases (in order)

When you run a phase, Maven runs **all previous phases** too.

| Phase | What it does (simple) |
|-------|------------------------|
| `validate` | Check project structure is correct |
| `compile` | Compile main source code |
| `test` | Run unit tests (won't package if tests fail, by default) |
| `package` | Create artifact (`jar`/`war`/...) in `target/` |
| `verify` | Extra checks (integration tests, quality gates) |
| `install` | Copy artifact into **local** `~/.m2/repository` |
| `deploy` | Upload artifact to **remote** repo (Artifactory/Nexus) |

Also commonly used:

| Phase | Meaning |
|-------|---------|
| `clean` | Delete `target/` |
| `integration-test` | Tests against packaged artifact / environment |
| `site` | Docs |

---

## 3. Commands you will use daily

```bash
mvn clean                 # remove target/
mvn compile               # compile only
mvn test                  # compile + unit tests
mvn package               # produce jar/war in target/
mvn clean package         # most common CI build command
mvn clean verify          # package + verification checks
mvn clean install         # also install to local .m2
mvn clean deploy          # publish to remote repository (needs distributionManagement + creds)
```

### Skip tests (use carefully)

```bash
mvn clean package -DskipTests          # compile tests but don't run
mvn clean package -Dmaven.test.skip=true  # skip compiling/running tests
```

**Interview note:** Skipping tests in prod pipelines is a smell unless there is a deliberate separate test stage.

---

## 4. Expected outcomes

### After `mvn clean package`

```bash
ls target/
```

**Example:**

```text
classes/
maven-archiver/
surefire-reports/
my-service-1.2.3.jar
my-service-1.2.3.jar.original
```

Console ends with:

```text
[INFO] BUILD SUCCESS
```

### After `mvn clean install`

Artifact also appears under:

```text
~/.m2/repository/<groupIdPath>/<artifactId>/<version>/
```

### After `mvn clean deploy`

Artifact uploaded to configured remote repo (see JFrog docs). CI logs show upload URLs.

---

## 5. Plugins & goals (how phases actually work)

Phases don’t compile by themselves — **plugins** do.

Example bindings:

- `maven-compiler-plugin` → `compile`
- `maven-surefire-plugin` → `test`
- `maven-jar-plugin` / `maven-war-plugin` → `package`
- `maven-deploy-plugin` → `deploy`

Run a goal directly:

```bash
mvn surefire:test
mvn dependency:tree
mvn versions:display-dependency-updates
```

---

## 6. Multi-module reactor

Parent POM with modules:

```bash
mvn -pl services/api -am clean package
```

| Flag | Meaning |
|------|---------|
| `-pl` | Project list (which module) |
| `-am` | Also make dependencies |
| `-amd` | Also make dependents |
| `-T 1C` | Parallel threads per CPU core |

---

## 7. Profiles

```bash
mvn clean package -Pprod
mvn clean package -Pintegration-tests
```

Profiles toggle plugins/deps for env-specific builds.

---

## 8. DevOps lifecycle mapping

| Maven | Typical CI stage |
|-------|------------------|
| `clean package` / `verify` | Build + unit test |
| quality plugins on `verify` | Sonar/Checkstyle/SpotBugs |
| `deploy` | Publish to Artifactory |
| Docker build using `target/*.jar` | Image build stage |
| Trivy scan image | Security stage |

---

## 9. Interview soundbite

> Maven lifecycle phases run in order. `package` creates the artifact; `install` is local; `deploy` is remote. CI usually runs `mvn clean verify` or `package`, then publishes artifacts/images with explicit versions.
