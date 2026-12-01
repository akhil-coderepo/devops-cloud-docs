# Docker Installation on Windows

**Recommended path:** Docker Desktop with **WSL2** backend  
**Alternative:** Docker Engine inside a Linux VM / remote Linux host (CI/production style)

Official Desktop docs: https://docs.docker.com/desktop/setup/install/windows-install/

---

## 1. Minimum configuration requirements

### Hardware

| Resource | Minimum (Desktop docs baseline) | Practical for DevOps labs |
|----------|----------------------------------|---------------------------|
| CPU | 64-bit with virtualization | 4+ cores |
| RAM | 4 GB | 8–16 GB |
| Disk | ~1 GB for installer + images space | 40+ GB free SSD |
| Virtualization | Hardware virtualization enabled in BIOS/UEFI | Required |

### Software

- Windows 10 64-bit: Pro, Enterprise, or Education (build 19045+) **or** Windows 11 64-bit
- For WSL2 backend: WSL 2 feature enabled
- Hyper-V / Virtual Machine Platform as required by your Windows edition + Desktop version
- Admin rights for install

### What Windows Home users should know

Docker Desktop on modern Windows uses WSL2. Ensure WSL2 works before blaming Docker.

```powershell
wsl --status
wsl --update
wsl --set-default-version 2
```

---

## 2. Permissions and security model on Windows

| Concept | Meaning |
|---------|---------|
| Elevated install | Desktop installer typically needs Administrator |
| WSL integration | Docker CLI inside selected WSL distros talks to Desktop engine |
| File sharing | Desktop controls which Windows drives containers can mount |
| UI settings | Resources (CPU/RAM), proxies, Kubernetes toggle are Desktop-managed |

**Important:** Containers still run Linux (default) unless you switch to Windows containers. For DevOps interviews and cloud work, stay on **Linux containers**.

### Running CLI without constant elevation

After install:

1. Log out/in (or reboot) so group/PATH changes apply.
2. Open a new PowerShell / Windows Terminal.
3. Confirm:

```powershell
docker version
docker compose version
```

If Server section is missing, Desktop engine is not running — start Docker Desktop.

---

## 3. Install Docker Desktop (step-by-step)

### Step 1 — Enable WSL2 prerequisites

In elevated PowerShell:

```powershell
wsl --install
# reboot if prompted
wsl --update
wsl --set-default-version 2
```

Optional: install Ubuntu from Microsoft Store, then:

```powershell
wsl -l -v
```

Ensure VERSION = 2 for your distro.

### Step 2 — Download and install Desktop

1. Download installer from Docker Desktop for Windows page.
2. Run installer.
3. Choose **WSL 2** backend when prompted.
4. Finish and reboot if asked.
5. Launch **Docker Desktop** and complete first-run.

### Step 3 — Verify from PowerShell

```powershell
docker version
docker info
docker run --rm hello-world
```

### Step 4 — Verify from WSL Ubuntu (recommended for Linux-parity labs)

```bash
docker version
docker run --rm hello-world
```

If `docker` is not found in WSL: Docker Desktop → Settings → Resources → WSL Integration → enable your distro.

---

## 4. Essential Desktop settings for DevOps practice

| Setting | Recommendation |
|---------|----------------|
| Use WSL 2 based engine | On |
| WSL integration for Ubuntu | On |
| Start Docker Desktop when you sign in | Optional |
| Resource limits (CPU/Memory) | Raise Memory to 4–8 GB for Compose labs |
| File sharing / mark drives | Enable drives you bind-mount |
| Kubernetes (Desktop) | Optional learning only; prefer minikube/kind for depth |

Proxy / corporate network:

- Configure Desktop proxies if pulls fail behind company proxy.
- SSL inspection can break registry auth — ask IT for exceptions.

---

## 5. Windows containers vs Linux containers

```powershell
# Switch (requires Desktop support / Windows SKU features)
& 'C:\Program Files\Docker\Docker\DockerCli.exe' -SwitchLinuxEngine
# or use tray menu: Switch to Linux containers...
```

For AWS/Azure/DevOps interviews: **Linux containers** are the default expectation.

---

## 6. Common Windows-only failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Docker Desktop stuck at "Starting" | WSL/virt disabled | Enable Virtual Machine Platform + WSL2; BIOS virt on |
| `docker` works in PowerShell but not WSL | Integration off | Enable distro under WSL Integration |
| Volume mounts empty / permission weirdness | Path translation (`C:\` ↔ `/mnt/c`) | Prefer project files inside WSL filesystem (`~/projects`) |
| Pull timeouts | Proxy / DNS / AV | Configure proxy; try another network |
| Hyper-V conflicts with other hypervisors | Nested virt / other VM tools | Align with Docker’s supported matrix |

---

## 7. Production note (resume / real jobs)

Windows Docker Desktop is a **developer workstation** product.  
Production Linux workloads run on **Docker Engine / containerd on Linux**, or orchestrators (ECS, EKS, AKS, Kubernetes).

On a resume, phrase it as:

> Built and documented Docker labs on Windows (Desktop + WSL2) and Linux Engine; containerized apps with Dockerfile/Compose; practiced networking, image hygiene, and troubleshooting.

---

## 8. Uninstall

Settings → Apps → Docker Desktop → Uninstall  
Optionally remove WSL distro data if no longer needed (`wsl --unregister <distro>` — destructive).

---

## 9. Validation checklist

- [ ] `wsl -l -v` shows version 2
- [ ] Docker Desktop running (green / Engine running)
- [ ] `docker version` shows Server
- [ ] `hello-world` succeeds from PowerShell and WSL
- [ ] Can bind-mount a project folder and see files inside container
