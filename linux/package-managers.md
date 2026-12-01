# Package Installers Across Linux Distributions

How software gets onto a machine: **distro package managers**, **updates with low downtime**, and **install from a browser download** (`.deb` / `.rpm` / `.tar.gz`).

---

## 1. Distro → package manager cheat sheet

| Family | Examples | Installer / tool | Package format | Repos config |
|--------|----------|------------------|----------------|--------------|
| Debian/Ubuntu | Ubuntu, Debian, Mint | **`apt`** (`apt-get`, `dpkg`) | `.deb` | `/etc/apt/sources.list`, `sources.list.d/` |
| RHEL-like | RHEL, Rocky, Alma, Fedora, Amazon Linux 2023 | **`dnf`** (or **`yum`** on older) | `.rpm` | `/etc/yum.repos.d/` |
| SUSE | openSUSE, SLES | **`zypper`** | `.rpm` | `/etc/zypp/` |
| Arch | Arch, Manjaro | **`pacman`** | `.pkg.tar.zst` | `/etc/pacman.conf` |
| Alpine (containers) | Alpine | **`apk`** | `.apk` | `/etc/apk/repositories` |
| Gentoo | Gentoo | **`emerge`** | source ebuilds | `/etc/portage/` |

**Interview line:** Same goal (install/update/remove); different CLI and package format per family.

---

## 2. Core commands by family

### Debian / Ubuntu (`apt`)

```bash
sudo apt update                          # refresh package index (not upgrade yet)
sudo apt upgrade -y                      # upgrade installed packages
sudo apt full-upgrade -y                 # may remove conflicting pkgs (careful on prod)
sudo apt install -y nginx                # install
sudo apt remove -y nginx                 # remove (keep configs)
sudo apt purge -y nginx                  # remove + configs
sudo apt autoremove -y                   # drop unused deps
apt list --upgradable                    # what would update
apt show nginx                           # package metadata
apt-cache search nginx                   # search
dpkg -l | grep nginx                     # is it installed?
dpkg -L nginx                            # files owned by package
```

### RHEL-like (`dnf` / `yum`)

```bash
sudo dnf check-update                    # list available updates
sudo dnf upgrade -y                      # update packages
sudo dnf install -y nginx
sudo dnf remove -y nginx
sudo dnf search nginx
sudo dnf info nginx
rpm -qa | grep nginx
rpm -ql nginx
# Older Amazon Linux 2 / CentOS 7:
sudo yum update -y
sudo yum install -y nginx
```

### SUSE (`zypper`)

```bash
sudo zypper refresh
sudo zypper update
sudo zypper install nginx
sudo zypper remove nginx
sudo zypper search nginx
```

### Arch (`pacman`)

```bash
sudo pacman -Syu                         # sync + full system upgrade
sudo pacman -S nginx
sudo pacman -Rns nginx
pacman -Ss nginx
```

### Alpine (`apk`)

```bash
sudo apk update
sudo apk upgrade
sudo apk add nginx
sudo apk del nginx
apk search nginx
```

---

## 3. Update with **minimum downtime**

Package updates are not zero-downtime by default — binaries/services restart. Pattern for production:

### A. Prefer rolling / blue-green at the fleet level (best)

1. Take one node out of the load balancer  
2. Update + restart that node  
3. Health-check  
4. Put back in LB  
5. Repeat  

```bash
# Example single-node window (Ubuntu)
sudo apt update
sudo apt install --only-upgrade -y nginx   # or: sudo apt upgrade -y nginx
sudo systemctl reload nginx                # reload if supported (less downtime than restart)
# verify
curl -I http://127.0.0.1/
sudo systemctl status nginx
```

**`reload` vs `restart`:**  
- `systemctl reload` — re-read config, keep workers where possible (nginx, some DBs).  
- `systemctl restart` — full stop/start (brief outage on that node).

```bash
sudo systemctl reload nginx
sudo systemctl restart nginx
```

### B. Update only what you need

```bash
# Ubuntu — one package
sudo apt install --only-upgrade -y openssl

# dnf — one package
sudo dnf upgrade -y openssl
```

Avoid surprise kernel upgrades in the same window unless you planned a reboot.

### C. Hold / lock packages you must not change mid-change

```bash
# Debian/Ubuntu — prevent accidental upgrade
sudo apt-mark hold nginx
apt-mark showhold
sudo apt-mark unhold nginx

# dnf versionlock plugin (if installed)
sudo dnf install -y 'dnf-command(versionlock)'
sudo dnf versionlock add nginx
```

### D. Kernel / reboot-required updates

```bash
# Ubuntu hint file
cat /var/run/reboot-required 2>/dev/null
# Live patch options (vendor): Canonical Livepatch, kpatch — reduce reboot need
```

Schedule reboot with LB drain for kernel CVE fixes.

### E. Download first, apply in a short window

```bash
# Ubuntu — fetch packages without installing
sudo apt update
sudo apt upgrade --download-only -y

# Later (short maintenance):
sudo apt upgrade -y
sudo systemctl reload <service>
```

```bash
# dnf — download only
sudo dnf upgrade --downloadonly -y
```

### F. Config-safe upgrades

When apt asks about modified configs: keep local (`N`) unless you intend vendor defaults. Prefer config management (Ansible) over interactive prompts — use noninteractive:

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade
```

---

## 4. Install from the **browser** (download → install)

Browser saves a file; Linux still installs via CLI (or software GUI). Typical artifacts:

| Download | Distro | Install command |
|----------|--------|-----------------|
| `pkg_1.2.3_amd64.deb` | Debian/Ubuntu | `sudo apt install ./pkg_1.2.3_amd64.deb` or `sudo dpkg -i ...` |
| `pkg-1.2.3.x86_64.rpm` | RHEL-like | `sudo dnf install ./pkg-1.2.3.x86_64.rpm` or `sudo rpm -ivh ...` |
| `app.tar.gz` / `.zip` | Any | extract + run binary or follow README |
| `.AppImage` | Any (desktop) | `chmod +x` + run |
| Vendor install script | Any | review script, then `bash install.sh` |

### Step-by-step (recommended)

```bash
# 1) Download with browser to ~/Downloads  OR use CLI:
cd ~/Downloads
curl -LO https://example.com/releases/myapp_1.2.3_amd64.deb
# wget https://example.com/releases/myapp_1.2.3_amd64.deb

# 2) Verify checksum when vendor publishes one
sha256sum myapp_1.2.3_amd64.deb
# compare to website SHA256

# 3a) Debian/Ubuntu — apt resolves dependencies better than raw dpkg
sudo apt update
sudo apt install -y ./myapp_1.2.3_amd64.deb

# If you used dpkg and hit missing deps:
sudo dpkg -i myapp_1.2.3_amd64.deb
sudo apt-get install -f -y

# 3b) RHEL-like
sudo dnf install -y ./myapp-1.2.3.x86_64.rpm
# or
sudo rpm -ivh myapp-1.2.3.x86_64.rpm
sudo dnf install -y ./myapp-1.2.3.x86_64.rpm   # preferred for deps

# 3c) tarball
tar -xzf myapp-1.2.3-linux-amd64.tar.gz
cd myapp-1.2.3
./myapp --version
# optional: sudo mv myapp /usr/local/bin/
```

### Browser + GUI (Ubuntu Desktop)

- **Ubuntu Software** / **App Center** — search and install from repos  
- Double-click `.deb` may open installer GUI — still the same `dpkg`/`apt` underneath  

Servers (cloud VMs) usually have **no browser** — use `curl`/`wget` from a release URL, or `scp` the file from your laptop:

```bash
scp ~/Downloads/myapp.deb ubuntu@SERVER_IP:~/
ssh ubuntu@SERVER_IP
sudo apt install -y ./myapp.deb
```

### Add vendor apt/yum repo (better than one-off browser debs)

Many products document:

```bash
# Conceptual — follow vendor page exactly
curl -fsSL https://vendor.example/gpg | sudo gpg --dearmor -o /usr/share/keyrings/vendor.gpg
echo "deb [signed-by=/usr/share/keyrings/vendor.gpg] https://vendor.example/apt stable main" | sudo tee /etc/apt/sources.list.d/vendor.list
sudo apt update
sudo apt install -y vendor-app
```

Then updates become normal `apt upgrade` with less downtime drama.

---

## 5. Snap / Flatpak (optional awareness)

```bash
sudo snap install code --classic
flatpak install flathub org.example.App
```

Common on desktops; many servers stick to `apt`/`dnf`.

---

## 6. Problem → resolve

| Problem | Resolve |
|---------|---------|
| `Unable to locate package` | Wrong distro name; run `apt update` / enable universe/EPEL |
| `dpkg: dependency problems` | `sudo apt-get install -f -y` |
| Held packages block upgrade | `apt-mark showhold` → unhold if intentional |
| Update broke service | `systemctl status` + `journalctl -u`; roll back package version or restore from LB node |
| Browser `.deb` for wrong arch | Check `uname -m` vs `amd64`/`arm64` |
| GPG / NO_PUBKEY | Import vendor key per docs |

```bash
uname -m
dpkg --print-architecture
```

---

## 7. Interview soundbite

> I match the package manager to the family — `apt`/`dpkg` on Debian, `dnf`/`rpm` on RHEL. For low downtime I download first, upgrade one node behind the LB, prefer `reload` over `restart`, and pin critical packages. Browser downloads become `apt install ./file.deb` or `dnf install ./file.rpm` after checksum verify — on servers I `curl`/`scp` instead of a GUI browser.
