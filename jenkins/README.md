# Jenkins Installation Guide

After install, follow [guide.md](./guide.md) in order. Questions: [interview-questions.md](./interview-questions.md).

**Version:** 2.580.3 LTS (released 25 Nov 2026)  
**Official docs:** https://www.jenkins.io/doc/book/installing/  
**LTS changelog:** https://www.jenkins.io/changelog-stable/

---

## Prerequisites

- Ubuntu 22.04 / 24.04 / 26.04 LTS (or any Linux with Docker)
- Minimum 2 CPU, 4 GB RAM
- OpenJDK 21 or 25 (Jenkins 2.580.x tested with JDK 21 & 25)
- Ports: `8080` (UI), `50000` (agents)

---

## Option A — Docker (recommended for labs)

### 1. Create persistent volumes

```bash
docker volume create jenkins_home
```

### 2. Run Jenkins LTS

```bash
docker run -d \
  --name jenkins \
  --restart=unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:2.580.3-lts-jdk21
```

> Image tag `lts` also tracks the current LTS line. Pin `2.580.3-lts-jdk21` for reproducibility.

### 3. Get initial admin password

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 4. Open UI

Browse to `http://<host>:8080` → paste password → **Install suggested plugins** → create admin user.

### 5. Verify

```bash
curl -sI http://localhost:8080 | head -n1
docker exec jenkins java -version
```

---

## Option B — Ubuntu apt (native)

### 1. Install Java

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version
```

### 2. Add Jenkins LTS repository

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
```

### 3. Start & enable

```bash
sudo systemctl enable --now jenkins
sudo systemctl status jenkins --no-pager
```

### 4. Unlock

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open `http://<host>:8080`.

### 5. Pin / confirm version

```bash
jenkins --version
# expect: 2.580.3
```

---

## Docker Compose (CI-friendly)

Save as `docker-compose.yml`:

```yaml
services:
  jenkins:
    image: jenkins/jenkins:2.580.3-lts-jdk21
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - JAVA_OPTS=-Djenkins.install.runSetupWizard=true

volumes:
  jenkins_home:
```

```bash
docker compose up -d
```

---

## Post-install checklist

- [ ] Admin user created
- [ ] Suggested plugins installed (Git, Pipeline, Credentials Binding)
- [ ] Create a freestyle or Pipeline job that echoes `Hello Jenkins`
- [ ] Configure agent port / cloud (Docker or Kubernetes) if needed
- [ ] Enable HTTPS reverse proxy (Nginx/Traefik) for non-lab use

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Port 8080 in use | `-p 8081:8080` or stop conflicting service |
| Permission denied on docker.sock | Add `jenkins` user to `docker` group (native) or use rootless carefully |
| Slow first boot | Wait for plugin download; check outbound HTTPS |
| Java version mismatch | Use JDK 21+; avoid JDK 11 |

---

## Interview talking points

- **LTS vs weekly:** LTS every ~12 weeks with backports; weekly for early features.
- **Controller vs agents:** Keep controller lean; run builds on agents.
- **Pipeline as Code:** `Jenkinsfile` in Git (Declarative preferred for readability).
- **Shared libraries:** Reuse Groovy steps across repos.
- **Security:** CSRF, matrix/RBAC auth, credentials store, least privilege agents.
- **Cloud agents:** Kubernetes plugin / Docker cloud for ephemeral agents.
