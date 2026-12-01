# Docker Installation on Linux

**Target version:** Docker Engine **29.10.1+** (stable channel)  
**Primary OS covered:** Ubuntu 22.04 / 24.04 / 26.04 LTS  
**Also notes:** RHEL / Rocky / AlmaLinux package path

Official guide: https://docs.docker.com/engine/install/ubuntu/

---

## 1. Minimum configuration requirements

### Hardware (lab / interview practice)

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 2 GB | 4–8 GB |
| Disk | 20 GB free | 40+ GB SSD |
| Architecture | x86_64 (amd64) or arm64 | — |

### Software / OS

- 64-bit Linux kernel with:
  - cgroup v1 or v2 support
  - namespaces support
- Supported Ubuntu: 22.04, 24.04, 26.04 (and current non-LTS if Docker lists it)
- `iptables` / `iptables-nft` compatible firewall tooling
- Outbound HTTPS to `download.docker.com` (and registries you pull from)

### Ports / network (depending on workload)

Docker itself does not require fixed inbound ports. Containers you publish will bind host ports (example: `-p 8080:80`).  
Plan firewall rules for every published port.

### Disk layout tip

Default data root: `/var/lib/docker`  
Ensure this filesystem has enough space; images + layers grow quickly.

---

## 2. Permissions model (what you must set)

Docker has two common permission models on Linux:

### A) Rootful Docker + `docker` group (most common lab setup)

1. Daemon runs as **root** (`dockerd`).
2. Clients talk to Unix socket: `/var/run/docker.sock` (root-owned).
3. Users in group **`docker`** can access the socket **without sudo**.

```bash
sudo usermod -aG docker $USER
# re-login or:
newgrp docker
docker ps
```

**Security warning:** Membership in `docker` is effectively **root-equivalent** (you can mount host paths, privileged containers, etc.). Use only for trusted admin/lab users.

### B) Rootless Docker (harder, safer for shared machines)

- Daemon runs as the unprivileged user.
- Uses user namespaces; some features limited (certain ports <1024, some storage drivers).
- Prefer for multi-tenant developer laptops when policy requires non-root.

### Socket permissions (do not casually chmod 666)

Never do this in real environments:

```bash
# BAD — world-writable docker.sock
sudo chmod 666 /var/run/docker.sock
```

Correct approach: group membership or rootless mode.

### SELinux / AppArmor

- Ubuntu: AppArmor profiles usually ship with packages.
- RHEL family: SELinux enforcing may require `:z` / `:Z` volume labels for bind mounts.

---

## 3. Uninstall conflicting packages

Distro packages (`docker.io`, old compose) conflict with Docker CE.

```bash
sudo apt update
sudo apt remove -y docker.io docker-doc docker-compose docker-compose-v2 docker-buildx \
  podman-docker containerd runc 2>/dev/null || true
```

Images under `/var/lib/docker` are **not** removed by package uninstall.

---

## 4. Install Docker Engine on Ubuntu (recommended)

### Step 1 — Prerequisites

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
```

### Step 2 — Add Docker GPG key + apt repo

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### Step 3 — Install packages

```bash
sudo apt update
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Package roles:

| Package | Role |
|---------|------|
| `docker-ce` | Docker daemon (`dockerd`) |
| `docker-ce-cli` | `docker` CLI |
| `containerd.io` | Container runtime |
| `docker-buildx-plugin` | Advanced/multi-arch builds |
| `docker-compose-plugin` | `docker compose` subcommand |

### Step 4 — Enable and start

```bash
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
```

### Step 5 — Verify

```bash
sudo docker version
sudo docker info
sudo docker run --rm hello-world
```

Expect Client + Server versions in the **29.x** line on current stable.

### Step 6 — Non-root usage

```bash
sudo usermod -aG docker $USER
newgrp docker
docker run --rm hello-world
```

---

## 5. RHEL / Rocky / AlmaLinux (brief)

```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Use the exact repo URL from current Docker docs for your distro version.

---

## 6. Configure daemon (optional but important)

Create `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "live-restore": true
}
```

Apply:

```bash
sudo systemctl restart docker
docker info | grep -E "Storage Driver|Logging Driver"
```

Useful knobs:

| Key | Purpose |
|-----|---------|
| `data-root` | Move `/var/lib/docker` to another disk |
| `registry-mirrors` | Pull through a mirror |
| `insecure-registries` | HTTP registries (labs only) |
| `bip` / `default-address-pools` | Control bridge IP ranges |

---

## 7. Firewall notes (ufw / firewalld)

Published container ports can bypass some host firewall expectations depending on iptables integration.

Checklist:

1. Prefer explicit publish (`-p 127.0.0.1:8080:80`) for local-only services.
2. Add host firewall allow rules for intentionally public ports.
3. Review Docker docs on packet filtering / `DOCKER-USER` chain for production.

---

## 8. Post-install validation script

```bash
echo "== versions =="
docker version --format 'Client={{.Client.Version}} Server={{.Server.Version}}'

echo "== hello-world =="
docker run --rm hello-world

echo "== compose / buildx =="
docker compose version
docker buildx version

echo "== disk =="
df -h /var/lib/docker 2>/dev/null || df -h /
```

---

## 9. Uninstall / cleanup

```bash
sudo apt purge -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras
sudo rm -rf /var/lib/docker /var/lib/containerd
```

---

## 10. Interview-ready summary

- Engine on Linux servers; Desktop is for workstations.
- `docker` group ≈ root privileges via socket access.
- Prefer official Docker CE apt/dnf repos over distro `docker.io`.
- Always verify **Server** version, not only Client.
- Plan disk for `/var/lib/docker` before production use.
