# Maven Installation — Linux Build Servers

Use this on Jenkins agents, GitHub self-hosted runners, and shared build VMs.

**Version:** Apache Maven **3.10.2**

---

## 1. Minimum server requirements

| Resource | Lab | Busy CI agent |
|----------|-----|---------------|
| CPU | 2 | 4+ |
| RAM | 2 GB | 8 GB+ (multiple Maven/JDK builds) |
| Disk | 20 GB | 50 GB+ under `~/.m2` + workspace |
| JDK | 17 or 21 LTS | Same, managed via SDKMAN/temurin packages |

---

## 2. Install Temurin JDK 21 (example Ubuntu)

```bash
sudo apt update
sudo apt install -y wget apt-transport-https gnupg
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo gpg --dearmor -o /usr/share/keyrings/adoptium.gpg
echo "deb [signed-by=/usr/share/keyrings/adoptium.gpg] https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | \
  sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update
sudo apt install -y temurin-21-jdk
sudo update-alternatives --config java
java -version
```

Set `JAVA_HOME` (path may vary):

```bash
echo 'export JAVA_HOME=/usr/lib/jvm/temurin-21-jdk-amd64' | sudo tee /etc/profile.d/java.sh
echo 'export PATH=$JAVA_HOME/bin:$PATH' | sudo tee -a /etc/profile.d/java.sh
source /etc/profile.d/java.sh
```

---

## 3. Install Maven 3.10.2 from Apache archive (recommended pin)

```bash
cd /tmp
curl -fL -O https://downloads.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.tar.gz
sudo mkdir -p /opt
sudo tar -xzf apache-maven-3.10.2-bin.tar.gz -C /opt
sudo ln -sfn /opt/apache-maven-3.10.2 /opt/maven

echo 'export MAVEN_HOME=/opt/maven' | sudo tee /etc/profile.d/maven.sh
echo 'export PATH=$MAVEN_HOME/bin:$PATH' | sudo tee -a /etc/profile.d/maven.sh
source /etc/profile.d/maven.sh
mvn -v
```

**Expected outcome:**

```text
Apache Maven 3.10.2
Maven home: /opt/maven
Java version: 21.x ...
```

Avoid relying only on distro `apt install maven` for production CI — versions drift.

---

## 4. Shared agent hygiene

### Dedicated build user

```bash
sudo useradd -m -s /bin/bash jenkins
sudo mkdir -p /var/lib/jenkins/.m2
sudo chown -R jenkins:jenkins /var/lib/jenkins
```

### Optional: shared local repo cache (speed)

Mount or sync `~/.m2/repository` carefully (file locking can hurt parallel builds). Many teams use:

- per-agent local cache, or
- remote Artifactory/Nexus as cache/proxy for Maven Central

See [`../jfrog/`](../jfrog/).

### settings.xml on server

Place non-secret mirrors in `/opt/maven/conf/settings.xml` or per-user `~/.m2/settings.xml`.  
Store Artifactory passwords/tokens in CI secrets, not world-readable files.

---

## 5. Server smoke test as build user

```bash
sudo -u jenkins -i
mvn -v
mkdir -p /tmp/mvn-smoke && cd /tmp/mvn-smoke
mvn -q archetype:generate -DgroupId=com.example -DartifactId=smoke -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
cd smoke && mvn -q -DskipTests package
ls target/*.jar
```

**Outcome:** `BUILD SUCCESS` and a jar under `target/`.

---

## 6. Firewall / proxy notes

Corporate builds need proxy in `settings.xml` or env:

```bash
export MAVEN_OPTS="-Dhttps.proxyHost=proxy.corp -Dhttps.proxyPort=8080"
```

Or configure `<proxies>` in `settings.xml` (see [settings-xml.md](./settings-xml.md)).

---

## 7. Linux checklist

- [ ] JDK + `JAVA_HOME` set system-wide
- [ ] Maven 3.10.2 on `PATH` for service account
- [ ] Smoke jar build works offline-from-cache after first download
- [ ] Disk monitoring on `~/.m2` and workspace
- [ ] Credentials not committed; use CI secret store
