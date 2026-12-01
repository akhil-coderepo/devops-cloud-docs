# Linux Fundamentals

One file for this topic area — use your editor outline or search (Ctrl+F) to jump.

## Contents

- [History of Linux](#history-of-linux)
- [Boot Process](#boot-process)
- [Folder Structure (FHS)](#folder-structure-fhs)
- [Linux vs Windows vs macOS](#linux-vs-windows-vs-macos)
- [Install Linux on Windows with VMware](#install-linux-on-windows-with-vmware)


---

## History of Linux

---

### 1. Before Linux (short context)

| Era | What existed | Limitation |
|-----|--------------|------------|
| 1960s–70s | Proprietary mainframe OS | Expensive, closed |
| 1969+ | **UNIX** (Bell Labs) | Powerful ideas (processes, files-as-everything, pipes) but proprietary licensing later |
| 1980s | Commercial UNIX variants | Costly for students/hobbyists |
| 1983+ | **GNU Project** (Richard Stallman) | Free software tools (gcc, bash, …) but no complete free kernel yet |
| 1991 | **Linux kernel** (Linus Torvalds) | Free/open kernel that could combine with GNU userland |

**Interview line:**  
> Linux is the kernel. “Linux OS” people use is usually **GNU/Linux** (GNU tools + Linux kernel) packaged by a distribution.

---

### 2. When Linux started

- **1991:** Linus Torvalds announces a free kernel project (hobby, Intel 386).
- Early Linux was shared via FTP/newsgroups; versioning grew quickly.
- **License:** Linux kernel adopted the **GPL** — you can use/modify/share under GPL rules.
- Combined with GNU tools → usable free OS for PCs.

**Why it came up (problem statement it solved):**

1. Students/developers needed a UNIX-like OS on cheap PCs  
2. Proprietary UNIX was expensive  
3. GNU had tools but needed a kernel  
4. Open collaboration scaled faster than closed OS vendors for servers/cloud later  

---

### 3. Why distributions (“distros”) appeared

A **distribution** packages:

- Linux kernel  
- GNU userland + package manager  
- Init system, libraries, desktop/server defaults  
- Installer + update channels + security backports  

#### Problem without distros

Building an OS from raw kernel + random tarballs is painful (dependency hell, no updates).

#### What distros solved

| Need | Distro answer |
|------|----------------|
| Easy install | Anaconda, debian-installer, etc. |
| Install/remove software | `apt`, `dnf`, `yum`, `zypper`, `pacman` |
| Stable updates | Release trains / LTS |
| Different audiences | Server vs desktop vs minimal cloud images |
| Enterprise support | RHEL, SUSE with paid support |
| Philosophy | Debian purity, Ubuntu usability, Arch rolling, etc. |

---

### 4. Family tree (high level)

```text
Linux kernel
   │
   ├─ Red Hat family ── RHEL → CentOS Stream / Rocky / Alma → Amazon Linux (related ideas)
   ├─ Debian family ── Debian → Ubuntu → many Ubuntu clouds
   ├─ SUSE family ── SLES / openSUSE
   ├─ Arch family ── Arch / Manjaro (rolling)
   └─ Others ── Alpine (musl, containers), Fedora (upstream for RHEL), …
```

#### Distros you’ll hear in DevOps interviews

| Distro | Why it matters |
|--------|----------------|
| **Ubuntu LTS** | Extremely common on cloud VMs and labs |
| **RHEL / Rocky / Alma** | Enterprise servers, SELinux culture |
| **Amazon Linux** | AWS-optimized default images |
| **Debian** | Stable base for many appliances |
| **Alpine** | Tiny container base images |

---

### 5. Linux vs Windows vs UNIX (quick)

| | Linux | Windows Server | Classic UNIX |
|--|-------|----------------|--------------|
| Kernel | Linux | NT | Vendor UNIX kernels |
| Cost model | Free distros + optional support | License + support | Historically expensive |
| Cloud share | Dominant for cloud VMs/containers | Present, less universal | Niche/legacy |
| Package model | apt/dnf/… | MSI/Winget/… | vendor packages |

---

### 6. Timeline cheat sheet (memorize)

1. UNIX ideas → portable OS design  
2. GNU free tools without free kernel  
3. 1991 Linux kernel  
4. Distros make it installable/maintainable  
5. Internet/dot-com → Linux servers explode  
6. Virtualization + cloud → Linux becomes default compute  
7. Containers (Docker) → Linux kernel features (namespaces/cgroups) go mainstream  

---

### 7. Interview soundbite

> Linux began in 1991 as a free UNIX-like kernel. Distributions exist because people needed packaged, updatable systems—not a DIY kernel. Today Ubuntu/RHEL-family/Amazon Linux dominate DevOps work because they balance stability, packaging, and cloud support.


---

## Boot Process

When you power on a machine (or start a VM/cloud instance), Linux does **not** jump straight to your shell. It goes through firmware → bootloader → kernel → init → services → login.

---

### 1. Flow diagram (BIOS/UEFI + systemd)

```mermaid
flowchart TD
  A[Power On / Reset] --> B[Firmware: BIOS or UEFI]
  B --> C[POST + hardware init]
  C --> D{Boot mode}
  D -->|Legacy BIOS| E[Read MBR / boot disk]
  D -->|UEFI| F[UEFI boot entry / EFI System Partition]
  E --> G[Bootloader: GRUB]
  F --> G
  G --> H[Load kernel + initramfs]
  H --> I[Kernel starts]
  I --> J[Mount initramfs / find root]
  J --> K[Switch to real root filesystem]
  K --> L[Start PID 1: systemd]
  L --> M[Targets: local-fs, network, multi-user/graphical]
  M --> N[getty / display manager / cloud-init]
  N --> O[Login prompt or SSH ready]
```

Classic short form interviewers expect:

```text
BIOS/UEFI → Bootloader (GRUB) → Kernel + initramfs → systemd (PID 1) → runlevel/target → login
```

---

### 2. Step 1 — Power on & firmware (BIOS/UEFI)

**What happens**

- Power reaches motherboard CPU/chipset.
- Firmware runs **POST** (Power-On Self-Test): RAM, disks, basic devices.
- Firmware decides **boot order** (disk, CD, network PXE).

**BIOS vs UEFI**

| | BIOS (legacy) | UEFI (modern) |
|--|---------------|---------------|
| Partition style often | MBR | GPT |
| Boot UI | Simple | Richer, Secure Boot support |
| Size limits | Older MBR limits | Large disks fine |

**If it fails:** beep codes / firmware errors, wrong boot order, disk not detected.

**Commands later (from OS) related to firmware boot:**

```bash
# see boot mode hints
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS-or-no-EFI
```

---

### 3. Step 2 — Bootloader (usually GRUB)

**What happens**

- Firmware loads the **bootloader**.
- On Linux PCs/VMs this is commonly **GRUB2**.
- GRUB shows a menu (kernel versions), loads:
  - `vmlinuz` (kernel)
  - `initrd.img` / `initramfs` (temporary root with drivers/scripts)

**Why bootloader exists**

Firmware is too dumb to understand Linux filesystems deeply; bootloader bridges firmware → kernel.

**Useful commands (after OS is up)**

```bash
# Ubuntu
ls /boot
sudo grub-editenv list
# view installed kernels
uname -r
```

**If it fails:** GRUB rescue, wrong disk, corrupted `/boot`, bad UUID in grub config.

---

### 4. Step 3 — Kernel initialization

**What happens**

- Kernel decompresses and starts.
- Detects CPUs, memory, buses.
- Initializes drivers needed early.
- Sets up process management, scheduler, namespaces/cgroups scaffolding, etc.

**You can see kernel messages later**

```bash
dmesg | head
journalctl -k -b | less
uname -a
```

**Outcome:** Kernel is alive but user space is not fully up yet.

---

### 5. Step 4 — initramfs (initial RAM filesystem)

**What happens**

- Kernel mounts a temporary root in RAM (`initramfs`).
- Scripts inside load modules (disk, LVM, RAID, encrypt).
- Locates real root device (by UUID/LABEL).
- Then **pivots/switches** to the real `/` filesystem.

**Why needed**

Root may be on LVM, software RAID, encrypted disk — drivers/tools must load before mounting `/`.

```bash
lsinitramfs /boot/initrd.img-$(uname -r) 2>/dev/null | head
# or lsinitrd on RHEL-like
```

**If it fails:** “Waiting for root device”, UUID mismatch, missing disk driver in initramfs.

---

### 6. Step 5 — PID 1 (`systemd` on modern distros)

**What happens**

- Kernel starts **PID 1** → almost always `systemd` today (older: SysV `init`, some use OpenRC).
- `systemd` reads unit files and brings the system to a **target** (goal state).

Common targets:

| Target | Meaning |
|--------|---------|
| `multi-user.target` | Server text/multi-user (no full GUI required) |
| `graphical.target` | Desktop GUI |
| `rescue.target` | Rescue/maintenance |
| `emergency.target` | Minimal emergency shell |

```bash
ps -p 1 -o pid,cmd
systemctl get-default
systemctl list-units --type=target
systemctl status
```

**Outcome:** Services start (network, sshd, cron, cloud-init, …).

---

### 7. Step 6 — Local filesystems & network

**What happens (via systemd units)**

- Mounts filesystems from `/etc/fstab`
- Starts networking (`NetworkManager`, `systemd-networkd`, cloud networking)
- Starts time sync, logging (`journald`/`rsyslog`)

```bash
findmnt /
cat /etc/fstab
ip a
systemctl status ssh || systemctl status sshd
```

---

### 8. Step 7 — Login services (getty / GUI / cloud-init / SSH)

**Local VM/console**

- `getty` shows `login:` on tty
- Or display manager starts GUI session

**Cloud VM**

- **cloud-init** may run on first boot: set hostname, inject SSH keys, create users, grow disk, run userdata scripts
- `sshd` listens on **port 22** so you can SSH from laptop

```bash
# cloud instance hints
cloud-init status 2>/dev/null
who
ss -lptn | grep ':22'
```

**Outcome:** System is administrable.

---

### 9. End-to-end narrative (say this in interviews)

> Power-on runs firmware POST and picks a boot device. The bootloader (GRUB) loads the Linux kernel and initramfs. The kernel initializes hardware, initramfs finds and mounts the real root, then starts systemd as PID 1. Systemd reaches multi-user or graphical target, mounts disks, brings up network and services like sshd. On cloud images, cloud-init configures keys/users on first boot, then we log in via SSH.

---

### 10. Quick troubleshooting map

| Symptom | Likely stage |
|---------|--------------|
| No display / firmware error | Firmware/POST |
| GRUB rescue | Bootloader |
| Kernel panic | Kernel/initramfs/root |
| Emergency mode / fstab error | Filesystem mount |
| No SSH | Network/sshd/security group |
| Cloud key login fails | cloud-init / wrong key / wrong user |

```bash
journalctl -b -p err..alert
systemctl --failed
```


---

## Folder Structure (FHS)

Linux follows the **Filesystem Hierarchy Standard (FHS)**. Paths are predictable across distros — interview gold.

---

### 1. Top-level map

```text
/
├── bin, sbin          → essential commands (often merged into /usr on modern distros)
├── boot               → kernel, initramfs, GRUB data
├── dev                → device nodes (disks, tty, null)
├── etc                → system configuration (host-specific)
├── home               → user home directories (/home/alice)
├── lib, lib64         → shared libraries for /bin,/sbin
├── media, mnt         → removable / temporary mounts
├── opt                → optional / third-party software trees
├── proc               → virtual FS: processes & kernel (not on disk)
├── root               → root user’s home (/root)
├── run                → runtime data since boot (PIDs, sockets)
├── srv                → data for services this host serves
├── sys                → sysfs (devices, kernel objects)
├── tmp                → temporary files (often cleared on reboot)
├── usr                → userland programs, libs, share, local
└── var                → variable data: logs, caches, spools, DBs
```

---

### 2. Paths you must know (DevOps)

| Path | Purpose | Interview one-liner |
|------|---------|---------------------|
| `/` | Root of the tree | Everything hangs under here |
| `/etc` | Configs | `sshd_config`, `fstab`, `nginx/`, `passwd` |
| `/etc/passwd`, `/etc/shadow`, `/etc/group` | Users / passwords / groups | Identity source (local) |
| `/etc/fstab` | Mount table at boot | Persistent disks |
| `/etc/hosts`, `/etc/resolv.conf` | Name → IP, DNS | Connectivity debug |
| `/home/<user>` | User files, `.ssh`, `.bashrc` | Human homes |
| `/root` | root’s home | Not `/home/root` |
| `/var/log` | **Logs** | syslog, auth, app logs |
| `/var/log/journal` | systemd journal on disk | `journalctl` |
| `/var/tmp` | Temp that may survive reboot | Longer-lived temp |
| `/tmp` | **Temporary files** | Often `tmpfs` or cleaned at boot |
| `/var/cache` | Package/app caches | Safe to clear carefully |
| `/var/lib` | State for packages/services | DB files, docker state (often) |
| `/var/spool` | Mail, cron, print queues | Deferred work |
| `/usr/bin`, `/usr/sbin` | User & admin commands | Most CLIs live here |
| `/usr/local` | Locally installed software | Not from distro packages |
| `/usr/local/bin` | Local binaries on PATH | Custom tools |
| `/opt` | Vendor self-contained apps | e.g. `/opt/google` |
| `/boot` | Kernel + bootloader files | Don’t fill this FS |
| `/dev` | Devices | `/dev/sda`, `/dev/null` |
| `/proc` | Process & kernel info | `/proc/CPUINFO`, `/proc/<pid>` |
| `/sys` | Device/sysfs tree | Hardware topology |
| `/run` | Early-boot runtime | `*.pid`, `/run/systemd` |
| `/mnt` | Admin mount point | Manual mounts |
| `/media` | Hotplug mounts | USB auto-mount |
| `/srv` | Served site/data | Optional convention |
| `/bin`, `/sbin` | Essential binaries | Legacy layout; often symlinks to `/usr` |

---

### 3. Logging locations

| Location | What |
|----------|------|
| `/var/log/syslog` or `/var/log/messages` | General system log (rsyslog/syslog-ng) |
| `/var/log/auth.log` or `/var/log/secure` | Auth / sudo / SSH |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dmesg` | Boot/kernel ring buffer snapshot |
| `/var/log/nginx/`, `/var/log/httpd/` | Web server |
| `/var/log/apt/`, `/var/log/dnf.log` | Package managers |
| `/var/log/journal/` | Persistent systemd journal |
| Application dirs | Often `/var/log/<app>/` or under `/opt/<app>/logs` |

```bash
ls -la /var/log
sudo journalctl -xe
sudo tail -f /var/log/syslog          # Debian/Ubuntu
sudo tail -f /var/log/messages        # many RHEL-like
sudo tail -f /var/log/auth.log        # Ubuntu auth
sudo tail -f /var/log/secure          # RHEL auth
```

Deep dive: [logs-and-troubleshooting.md](./commands.md#logs-and-troubleshooting).

---

### 4. `/tmp` vs `/var/tmp` vs `/var/cache`

| Path | Cleared on reboot? | Use |
|------|--------------------|-----|
| `/tmp` | Often yes | Short-lived scratch, installers, pipes |
| `/var/tmp` | Usually no | Temp that should survive reboot |
| `/var/cache` | No (but regenerable) | Package caches, thumbnails |

```bash
df -h /tmp
mount | grep -E 'tmp|var'
```

---

### 5. Useful exploration commands

```bash
ls /
ls /var/log
du -sh /var/log/* 2>/dev/null | sort -h
readlink -f /bin/bash
find /etc -name '*ssh*' 2>/dev/null
```

---

### 6. Interview soundbite

> `/etc` is config, `/var/log` is logs, `/tmp` is temporary, `/home` is users, `/usr` is programs, `/var/lib` is service state. On systemd hosts I also use `journalctl` under `/var/log/journal`.


---

## Linux vs Windows vs macOS

For interviews and day-to-day DevOps context: what differs when you administer or automate each OS.

---

### 1. Big picture

| Topic | Linux | Windows | macOS |
|-------|-------|---------|-------|
| Kernel | Linux kernel | Windows NT | XNU (Mach + BSD) |
| Typical use in DevOps | Servers, containers, cloud VMs, CI agents | Enterprise desktops, AD, some servers (.NET) | Developer laptops |
| Package style | `apt` / `dnf` / … | MSI / winget / Chocolatey | Homebrew / App Store / `.pkg` |
| Default shell | `bash` / `zsh` (distro) | PowerShell / cmd | `zsh` (default), bash available |
| Path separator | `/` | `\` (also `/` in many tools) | `/` |
| Case-sensitive FS | Usually yes (ext4, xfs) | Usually no (NTFS default) | Often case-**in**sensitive APFS (configurable) |
| Dominant remote admin | SSH (22) | RDP (3389), WinRM | SSH, Screen Sharing |
| Init / services | **systemd** (`systemctl`) | Service Control Manager (`services.msc`, `sc`) | `launchd` (`launchctl`) |
| Main config style | Text under `/etc` | Registry + config files | plists + `/etc` (Unix layer) |
| Firewall tools | `ufw` / `firewalld` / nftables | Windows Defender Firewall | Application Firewall / `pf` |
| Containers | Native home of Docker/K8s nodes | Docker Desktop / WSL2 / Hyper-V | Docker Desktop (VM under the hood) |
| Line endings | LF | CRLF (historical pain in git) | LF |
| Privileges | `root` + `sudo` | Administrator / UAC | `admin` + `sudo` |
| Home dir | `/home/user` (`/root` for root) | `C:\Users\user` | `/Users/user` |
| Logs | `/var/log`, `journalctl` | Event Viewer | Console.app, `log show`, `/var/log` |
| Package format | `.deb` / `.rpm` / … | `.msi` / `.exe` | `.dmg` / `.pkg` / bottles |
| Licensing | Mostly FOSS distros | Commercial (editions) | Apple proprietary + Unix userland |
| Cloud images | AMI / Azure URN / GCP images everywhere | Windows Server AMIs common | Rare as cloud server OS |

---

### 2. Filesystem & important paths

| Concept | Linux | Windows | macOS |
|---------|-------|---------|-------|
| System configs | `/etc` | Registry, `C:\Windows\System32\...` | `/etc`, `/Library`, `~/Library` |
| Logs | `/var/log` | Event Logs | `/var/log`, unified logging |
| Temp | `/tmp`, `/var/tmp` | `%TEMP%`, `C:\Windows\Temp` | `/tmp`, `$TMPDIR` |
| User data | `/home/user` | `C:\Users\user` | `/Users/user` |
| Optional apps | `/opt`, `/usr/local` | `C:\Program Files` | `/Applications`, `/usr/local` (Brew) |
| Devices | `/dev/sda` | `\\.\PHYSICALDRIVE0`, `C:` | `/dev/disk0` |

---

### 3. Admin commands (same job, different tool)

| Job | Linux | Windows | macOS |
|-----|-------|---------|-------|
| List processes | `ps`, `top`, `htop` | Task Manager, `Get-Process` | Activity Monitor, `ps`, `top` |
| Services | `systemctl` | `Get-Service`, `services.msc` | `launchctl` |
| Install software | `apt`/`dnf` | `winget` / MSI | `brew` |
| Network | `ip`, `ss` | `Get-NetIPAddress`, `netstat` | `ifconfig`, `networksetup` |
| Disk usage | `df -h`, `du` | Explorer, `Get-PSDrive` | Finder, `df -h` |
| Remote shell | `ssh` | RDP / WinRM / SSH (newer) | `ssh` |
| Firewall allow port | `ufw allow 80` | Firewall rules MMC / PowerShell | `pfctl` / Security settings |
| Who am I | `whoami`, `id` | `whoami` | `whoami`, `id` |

---

### 4. DevOps angle — why Linux dominates servers

- Cloud marketplace images, Kubernetes nodes, and most CI runners are Linux.  
- SSH + text configs + package repos automate cleanly.  
- Windows still wins for AD-joined desktops and many .NET line-of-business apps.  
- macOS is the common **dev laptop** OS; production APIs still target Linux.

**Interview line:** I develop on macOS/Windows as needed, but I operate **Linux** for servers — same Unix ideas as macOS (`ssh`, paths, permissions), different from Windows service/RDP/registry model.

---

### 5. Permissions model (quick)

| | Linux / macOS (Unix) | Windows |
|--|----------------------|---------|
| Core model | User / group / other + bits (`rwx`) | ACLs (richer by default) |
| Elevate | `sudo` | UAC / Run as administrator |
| Execute bit | Required on scripts (`chmod +x`) | Association / PATHEXT |

---

### 6. Networking defaults

| | Linux | Windows | macOS |
|--|-------|---------|-------|
| SSH server | Often installed/enabled on servers | Optional feature | Remote Login optional |
| RDP | Via xrdp (uncommon on servers) | Built-in for Server/Pro | Not native RDP host |
| Port scan debug | `ss -tlnp`, `curl` | `netstat`, Resource Monitor | `lsof -i`, `netstat` |

---

### 7. Interview soundbite

> Linux is the server/automation OS (systemd, `/etc`, `/var/log`, apt/dnf). Windows is SCM + Event Viewer + RDP/WinRM. macOS is Unix-like for laptops (launchd, Homebrew) and shares SSH/path habits with Linux, but production fleets are almost always Linux.


---

## Install Linux on Windows with VMware

**Goal:** Run a full Linux OS (example: Ubuntu Server/Desktop LTS) as a VM on your Windows laptop using **VMware Workstation Player/Pro** (or VMware Workstation).

> Alternative hypervisors exist (VirtualBox, Hyper-V). This document focuses on **VMware** as requested.

---

### 1. Why use VMware for Linux labs?

| Benefit | Meaning |
|---------|---------|
| Isolated lab | Break Linux without breaking Windows |
| Snapshots (Pro) | Roll back after experiments |
| Networking modes | NAT/Bridged for SSH practice |
| Near-real server feel | systemd, disk, users, SSH like cloud VMs |

**Problem statement:** You need Linux practice on a Windows workstation without dual-boot complexity.

---

### 2. Prerequisites (Windows host)

| Item | Recommendation |
|------|----------------|
| CPU | 64-bit with virtualization (Intel VT-x / AMD-V) **enabled in BIOS/UEFI** |
| RAM | 16 GB host ideal; give VM 2–4 GB |
| Disk | 40+ GB free SSD |
| Rights | Admin to install VMware |
| ISO | Ubuntu LTS ISO from ubuntu.com (pin a version, don’t chase random builds blindly) |

Check virtualization in Task Manager → Performance → CPU → “Virtualization: Enabled”.

---

### 3. Install VMware on Windows

1. Download **VMware Workstation Player** (free for personal) or **Workstation Pro** (paid/snapshots).
2. Run installer → accept defaults → reboot if asked.
3. Open VMware → confirm it starts without Hyper-V conflicts.

**If VMware fails to start VMs:** Windows Hyper-V / Core isolation / WSL2 features can conflict. Adjust Windows features or use VMware’s documented Hyper-V compatibility mode for your version.

---

### 4. Download Linux ISO

Example: Ubuntu 24.04 LTS Server ISO (good for DevOps).

1. Download ISO to e.g. `C:\ISOs\ubuntu-24.04-live-server-amd64.iso`
2. Verify checksum if provided (good habit).

---

### 5. Create a new virtual machine

1. VMware → **Create a New Virtual Machine**
2. **Typical** install
3. Installer disc image → browse to your ISO
4. Guest OS: **Linux** → version **Ubuntu 64-bit** (or matching)
5. Name: `ubuntu-devops-lab`
6. Location: e.g. `D:\VMs\ubuntu-devops-lab`
7. Disk size: **40 GB** (store as single file)
8. Customize Hardware (important):
   - **Memory:** 4096 MB (or 2048 minimum)
   - **Processors:** 2 cores
   - **Network Adapter:** **NAT** (easy internet + host access) or **Bridged** (LAN IP)
   - CD/DVD: confirm ISO connected
9. Finish

---

### 6. Install Ubuntu inside the VM

1. Power on VM
2. Follow Ubuntu installer:
   - Language / keyboard
   - Network (DHCP usually works on NAT)
   - Disk: use entire virtual disk
   - Profile: set your **username + password**
   - Enable **OpenSSH server** if asked (recommended)
3. Reboot when done; remove ISO if installer asks
4. Login at console with your user

**Outcome:** You have a running Linux guest.

---

### 7. First login checklist (inside Linux)

```bash
hostnamectl
ip a
sudo apt update && sudo apt upgrade -y
sudo systemctl status ssh || sudo systemctl status sshd
```

Install SSH if missing:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

---

### 8. SSH from Windows into the VM

#### Find guest IP

```bash
ip -br a
```

On NAT, note the IP (often `192.168.x.x`).

#### From Windows PowerShell / Windows Terminal

```powershell
ssh youruser@192.168.x.x
```

**First connect:** accept host key fingerprint.

**Outcome:** Remote shell without using VMware console — same muscle memory as cloud SSH.

#### VMware port forwarding (if NAT IP hard to reach)

Player/Pro: VM Settings → Network → NAT → advanced/port forward host `2222` → guest `22`, then:

```powershell
ssh -p 2222 youruser@127.0.0.1
```

---

### 9. VMware Tools / open-vm-tools (recommended)

Better mouse/clock/performance:

```bash
sudo apt install -y open-vm-tools open-vm-tools-desktop
# server can skip desktop package
sudo apt install -y open-vm-tools
```

Reboot if needed.

---

### 10. Snapshots (Pro) / lab hygiene

- Take a snapshot after “clean SSH works”
- Before dangerous experiments (`iptables`, disk wipe labs), snapshot again
- Keep ISO and VM folders backed up if needed

Player users: export/copy VM folder as a cold backup.

---

### 11. Common problems & fixes

| Problem | Fix |
|---------|-----|
| VT-x disabled | Enable virtualization in BIOS |
| Black screen / stuck boot | Increase video memory; confirm UEFI/BIOS setting; retry install |
| No internet in guest | NAT adapter connected; Windows firewall/VPN interference |
| SSH connection refused | Install/enable `ssh`, check `ss -lptn \| grep 22` |
| Host Hyper-V conflict | Follow VMware guidance for Hyper-V coexistence |

---

### 12. Cloud parallel (why this lab matters)

| Local VMware VM | Cloud Linux VM |
|-----------------|----------------|
| You create disk/ISO | Provider image |
| NAT/bridged network | VPC + security groups |
| Local user/password or SSH key you configure | cloud-init injects keys |
| Console via VMware | Provider serial/console |

Practice the same commands in both.

---

### 13. Done criteria

- [ ] VMware installed on Windows  
- [ ] Ubuntu (or chosen distro) installed in VM  
- [ ] `open-vm-tools` installed  
- [ ] SSH from Windows works on port 22 (or forwarded port)  
- [ ] Snapshot/clean baseline saved
