# Install Trivy (Linux, Windows, CI)

Simple goal: get the `trivy` command working, then scan Docker images on your machine or in CI.

Official install docs: https://trivy.dev/latest/getting-started/installation/

---

## 1. Where should you install it?

| Place | Why |
|-------|-----|
| **Your laptop** | Learn + debug scans locally |
| **CI pipeline** (GitHub Actions/Jenkins) | Block vulnerable images before deploy |
| **Build server / jump box** | Shared team scanning |
| **Not required inside every app image** | Scanner is a tool used *on* images, not usually baked into app runtime |

You need Docker installed if you scan local Docker images by name/tag.

---

## 2. Linux (Ubuntu/Debian) — recommended for labs

### Option A — Official apt repo (good for servers)

```bash
sudo apt-get update
sudo apt-get install -y wget apt-transport-https gnupg lsb-release

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | \
  gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | \
  sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt-get update
sudo apt-get install -y trivy
```

### Option B — Quick binary install script

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | \
  sudo sh -s -- -b /usr/local/bin
```

### Verify

```bash
trivy --version
```

**Example output:**

```text
Version: 0.58.0
...
```

*(Exact version number changes over time — that is fine.)*

---

## 3. Windows

### Option A — Winget

```powershell
winget install AquaSecurity.Trivy
```

Open a **new** PowerShell window:

```powershell
trivy --version
```

### Option B — Chocolatey

```powershell
choco install trivy
```

### Option C — Run Trivy as a container (no local binary)

If Docker works on Windows/WSL:

```powershell
docker run --rm aquasec/trivy:0.58.0 image nginx:1.27.3-alpine
```

Pin the Trivy image version too (don’t use `aquasec/trivy:latest` in automation).

### WSL tip

Best DevOps workflow on Windows: install Trivy **inside Ubuntu WSL**, scan images from the same environment where Docker CLI works.

---

## 4. macOS

```bash
brew install trivy
trivy --version
```

---

## 5. First-time DB download (what happens on first scan)

```bash
trivy image alpine:3.20.3
```

**What you will see the first time:**

```text
2026-12-01T10:00:00Z        INFO    Need to update DB
2026-12-01T10:00:01Z        INFO    Downloading DB...
...
alpine:3.20.3 (alpine 3.20.3)
==============================
Total: 0 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 0, CRITICAL: 0)
```

**Meaning:** Trivy downloads its vulnerability database, then scans. Later scans are faster.

Update DB manually anytime:

```bash
trivy image --download-db-only
```

---

## 6. Install in GitHub Actions (CI)

Example job step:

```yaml
- name: Install Trivy
  run: |
    curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | \
      sh -s -- -b /usr/local/bin

- name: Scan image
  run: |
    trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${{ github.sha }}
```

Or use the official Action (`aquasecurity/trivy-action`) when you wire a real workflow.

**Outcome interviewers want:** CI fails (non-zero exit) when HIGH/CRITICAL vulns exist.

---

## 7. Install in Jenkins (simple shell stage)

```groovy
stage('Trivy Scan') {
  steps {
    sh '''
      curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b ${WORKSPACE}/bin
      export PATH="${WORKSPACE}/bin:$PATH"
      trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${GIT_COMMIT}
    '''
  }
}
```

---

## 8. Permissions / connectivity notes

- Outbound HTTPS needed to download vulnerability DB and (sometimes) registry metadata.
- Corporate proxy: set `HTTP_PROXY` / `HTTPS_PROXY`.
- Scanning private images: `docker login` first, or provide registry credentials.

```bash
docker login ghcr.io
trivy image ghcr.io/akhil-coderepo/myapp:1.4.2
```

---

## 9. Sanity checklist

- [ ] `trivy --version` works
- [ ] First scan downloaded DB successfully
- [ ] Can scan a local image name from `docker images`
- [ ] Can run `--severity HIGH,CRITICAL`
- [ ] Understand `--exit-code 1` for CI gates
