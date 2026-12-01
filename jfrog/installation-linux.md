# Artifactory OSS — Linux Server Installation

Use for a dedicated VM/lab server. Prefer Docker Compose for consistency with JFrog docs.

**Pin:** `7.161.26` (example)

---

## 1. Minimum requirements (practical)

| Resource | Small lab | Team lab |
|----------|-----------|----------|
| CPU | 4 | 8 |
| RAM | 8 GB | 16 GB |
| Disk | 50 GB SSD | 200 GB+ SSD |
| OS | Ubuntu 22.04/24.04 | Same |
| Docker | 20.10.10+ | Same |

Put artifact storage on a dedicated disk mount if possible.

---

## 2. Prepare host

```bash
sudo apt update
# Docker Engine should already be installed (see ../docker/installation-linux.md)
docker version
docker compose version

sudo mkdir -p /data/artifactory
sudo chown -R 1030:1030 /data/artifactory   # Artifactory container user often UID 1030
```

> UID may vary by image; confirm in current JFrog Docker docs if permission errors occur.

---

## 3. Install with official OSS Compose tarball

```bash
VER=7.161.26
cd /opt
sudo curl -g -L -o jfrog-artifactory-oss-${VER}-compose.tar.gz \
  "https://releases.jfrog.io/artifactory/bintray-artifactory/org/artifactory/oss/docker/jfrog-artifactory-oss/${VER}/jfrog-artifactory-oss-${VER}-compose.tar.gz"

sudo tar -xvf jfrog-artifactory-oss-${VER}-compose.tar.gz
cd artifactory-oss-${VER}
sudo bash ./config.sh
sudo docker compose up -d
sudo docker compose ps
```

**Expected outcome:** Services up; UI on server IP port `8082`.

Open firewall:

```bash
sudo ufw allow 8082/tcp
sudo ufw allow 8081/tcp
sudo ufw status
```

---

## 4. Post-install hardening (Linux server)

1. Change admin password immediately  
2. Create `ci-deployer` user + token (not shared admin)  
3. Enable HTTPS via reverse proxy (Nginx/Traefik) in real environments  
4. Snapshot / backup `$JFROG_HOME` data directories / Docker volumes  
5. Monitor disk used by binaries  

```bash
df -h /data
docker system df
```

---

## 5. systemd-friendly ops

Keep compose project under `/opt/artifactory` and document:

```bash
cd /opt/artifactory-oss-7.161.26
sudo docker compose pull
sudo docker compose up -d
sudo docker compose logs -f
```

Backup reminder: stop or quiesce before consistent FS snapshot if DB is embedded/local.

---

## 6. Server smoke test

From another machine:

```bash
curl -I http://SERVER_IP:8082/
curl -u ci-deployer:"$TOKEN" http://SERVER_IP:8082/artifactory/api/system/ping
```

**Outcome:** UI responds; ping returns `OK`.

---

## 7. Linux checklist

- [ ] Pinned image/compose version
- [ ] Persistent data directory / volume
- [ ] Admin secured
- [ ] CI user/token created
- [ ] Firewall limited to trusted networks
- [ ] Backup plan documented
