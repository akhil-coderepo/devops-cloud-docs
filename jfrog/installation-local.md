# Artifactory OSS — Local Install & Test (Docker)

Goal: run Artifactory locally, open UI, create a repo, upload/download a test file.

**Pin a version** (example): `7.161.26`  
Image: `releases-docker.jfrog.io/jfrog/artifactory-oss:<version>`

Official Docker install docs: https://docs.jfrog.com/installation/docs/docker

---

## 1. Prerequisites

| Need | Notes |
|------|-------|
| Docker + Compose | Engine 20.10.10+ recommended by JFrog docs |
| RAM | Prefer **6–8 GB** available for Artifactory containers |
| Ports | `8081` (legacy Artifactory), `8082` (router/UI entry in modern installs) |
| Disk | Persistent Docker volumes |

```bash
docker version
docker compose version
```

---

## 2. Quick Compose lab (learning)

Create `docker-compose.yml`:

```yaml
services:
  artifactory:
    image: releases-docker.jfrog.io/jfrog/artifactory-oss:7.161.26
    container_name: artifactory-oss
    restart: unless-stopped
    ports:
      - "8081:8081"
      - "8082:8082"
    volumes:
      - artifactory_data:/var/opt/jfrog/artifactory
    environment:
      # Extra JVM opts only if needed; keep simple for lab
      EXTRA_JAVA_OPTIONS: -Xms512m -Xmx2g

volumes:
  artifactory_data:
```

Start:

```bash
docker compose up -d
docker compose ps
docker compose logs -f artifactory
```

**Expected outcome:** Container healthy/running; UI reachable.

Wait 1–3 minutes on first boot.

---

## 3. Official Compose package method (closer to real installs)

```bash
# Replace version as needed
VER=7.161.26
curl -g -L -O -J \
  "https://releases.jfrog.io/artifactory/bintray-artifactory/org/artifactory/oss/docker/jfrog-artifactory-oss/${VER}/jfrog-artifactory-oss-${VER}-compose.tar.gz"

tar -xvf jfrog-artifactory-oss-${VER}-compose.tar.gz
cd artifactory-oss-${VER}
sudo bash ./config.sh
docker compose up -d
```

**Outcome:** Configured data dirs + compose stack started per JFrog script.

---

## 4. First login (local test)

1. Open `http://localhost:8082/` (or `8081` depending on edition/UI routing)
2. Default first-time admin setup may prompt to set password  
   Classic default often referenced in older docs: `admin` / `password` — **change immediately**
3. Complete onboarding wizard if shown

**Outcome:** You are in Admin UI.

---

## 5. Local functional test (must do)

### Create a Generic local repo

Admin → Repositories → Add → Local → Package type **Generic** → Repo key `lab-generic-local`

### Upload a file (UI or curl)

```bash
echo "hello-artifactory" > demo.txt

curl -u admin:'YOUR_PASSWORD' \
  -X PUT \
  "http://localhost:8082/artifactory/lab-generic-local/demo/1.0.0/demo.txt" \
  -T demo.txt
```

**Expected outcome:** HTTP 201/200; file visible in UI under `lab-generic-local/demo/1.0.0/`.

### Download

```bash
curl -u admin:'YOUR_PASSWORD' \
  -O \
  "http://localhost:8082/artifactory/lab-generic-local/demo/1.0.0/demo.txt"
cat demo.txt
```

**Outcome:** `hello-artifactory`

---

## 6. Create access token (better than password in CI)

Admin → User Management / Identity → generate **Access Token** for `admin` or `ci-user`.

```bash
export ARTIFACTORY_TOKEN=****
curl -H "Authorization: Bearer $ARTIFACTORY_TOKEN" \
  http://localhost:8082/artifactory/api/system/ping
```

**Expected outcome:** `OK`

---

## 7. Stop / cleanup

```bash
docker compose down
# destructive wipe:
docker compose down -v
```

---

## 8. Local checklist

- [ ] UI opens
- [ ] Admin password changed
- [ ] Generic repo created
- [ ] curl upload/download works
- [ ] Token auth works
- [ ] Data persists after `compose restart`
