# Maven Installation — Local Laptop (Test First)

Goal: install Maven locally, prove `mvn -v`, build a sample project, see the artifact in `target/`.

**Version:** Apache Maven **3.10.2**

---

## 1. Prerequisites

| Need | Notes |
|------|-------|
| JDK | 11/17/21 LTS recommended (Maven 3.10.2 needs JDK 8+) |
| `JAVA_HOME` | Must point to JDK, not only JRE |
| Network | First builds download plugins/deps from Maven Central |

### Check Java

```bash
java -version
javac -version
echo %JAVA_HOME%          # Windows CMD
echo $JAVA_HOME           # Linux/macOS/WSL
```

**Expected outcome:** Both `java` and `javac` work. If `javac` missing, you installed a JRE-only package — install a full JDK.

---

## 2. Windows install

### Option A — Manual (clear for learning)

1. Download: https://maven.apache.org/download.cgi  
   File: `apache-maven-3.10.2-bin.zip`
2. Extract to e.g. `C:\Tools\apache-maven-3.10.2`
3. Set user env vars:

```text
MAVEN_HOME=C:\Tools\apache-maven-3.10.2
Path=%Path%;%MAVEN_HOME%\bin
```

4. New PowerShell:

```powershell
mvn -v
```

**Example output:**

```text
Apache Maven 3.10.2 (...)
Maven home: C:\Tools\apache-maven-3.10.2
Java version: 21.0.x, vendor: ...
```

### Option B — Scoop / Chocolatey (fast)

```powershell
scoop install maven
# or
choco install maven
mvn -v
```

Pin/verify version after install — package managers may lag official latest.

---

## 3. macOS

```bash
brew install maven
mvn -v
```

Or manual tar.gz extract + `PATH` like Linux.

---

## 4. WSL / local Linux desktop

```bash
cd /opt
sudo tar -xzf apache-maven-3.10.2-bin.tar.gz
sudo ln -s /opt/apache-maven-3.10.2 /opt/maven
echo 'export MAVEN_HOME=/opt/maven' >> ~/.bashrc
echo 'export PATH=$MAVEN_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
mvn -v
```

---

## 5. Local smoke test (must do)

```bash
mkdir -p ~/maven-labs && cd ~/maven-labs
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=hello-maven \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5 \
  -DinteractiveMode=false

cd hello-maven
mvn clean package
```

**Expected outcome:**

```text
[INFO] BUILD SUCCESS
```

```bash
ls target
```

**Example outcome:**

```text
hello-maven-1.0-SNAPSHOT.jar
...
```

Run the jar (depending on packaging; quickstart may need exec plugin or `java -cp`):

```bash
java -cp target/hello-maven-1.0-SNAPSHOT.jar com.example.App
```

**Outcome:** Prints `Hello World!` (typical quickstart).

---

## 6. Where Maven stores things locally

| Path | Purpose |
|------|---------|
| `~/.m2/repository` | Local repository (downloaded deps + installed artifacts) |
| `~/.m2/settings.xml` | Your user settings (mirrors, credentials) |
| `project/target/` | Build output for this module |

```bash
ls ~/.m2/repository
```

---

## 7. Local checklist

- [ ] `mvn -v` shows 3.10.2 (or your pinned version) + correct JDK
- [ ] Sample project `BUILD SUCCESS`
- [ ] `target/*.jar` exists
- [ ] Understand `~/.m2` vs project `target/`
