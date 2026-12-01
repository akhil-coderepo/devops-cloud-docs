# Install Linux on Windows Using VMware (End-to-End)

**Goal:** Run a full Linux OS (example: Ubuntu Server/Desktop LTS) as a VM on your Windows laptop using **VMware Workstation Player/Pro** (or VMware Workstation).

> Alternative hypervisors exist (VirtualBox, Hyper-V). This document focuses on **VMware** as requested.

---

## 1. Why use VMware for Linux labs?

| Benefit | Meaning |
|---------|---------|
| Isolated lab | Break Linux without breaking Windows |
| Snapshots (Pro) | Roll back after experiments |
| Networking modes | NAT/Bridged for SSH practice |
| Near-real server feel | systemd, disk, users, SSH like cloud VMs |

**Problem statement:** You need Linux practice on a Windows workstation without dual-boot complexity.

---

## 2. Prerequisites (Windows host)

| Item | Recommendation |
|------|----------------|
| CPU | 64-bit with virtualization (Intel VT-x / AMD-V) **enabled in BIOS/UEFI** |
| RAM | 16 GB host ideal; give VM 2–4 GB |
| Disk | 40+ GB free SSD |
| Rights | Admin to install VMware |
| ISO | Ubuntu LTS ISO from ubuntu.com (pin a version, don’t chase random builds blindly) |

Check virtualization in Task Manager → Performance → CPU → “Virtualization: Enabled”.

---

## 3. Install VMware on Windows

1. Download **VMware Workstation Player** (free for personal) or **Workstation Pro** (paid/snapshots).
2. Run installer → accept defaults → reboot if asked.
3. Open VMware → confirm it starts without Hyper-V conflicts.

**If VMware fails to start VMs:** Windows Hyper-V / Core isolation / WSL2 features can conflict. Adjust Windows features or use VMware’s documented Hyper-V compatibility mode for your version.

---

## 4. Download Linux ISO

Example: Ubuntu 24.04 LTS Server ISO (good for DevOps).

1. Download ISO to e.g. `C:\ISOs\ubuntu-24.04-live-server-amd64.iso`
2. Verify checksum if provided (good habit).

---

## 5. Create a new virtual machine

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

## 6. Install Ubuntu inside the VM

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

## 7. First login checklist (inside Linux)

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

## 8. SSH from Windows into the VM

### Find guest IP

```bash
ip -br a
```

On NAT, note the IP (often `192.168.x.x`).

### From Windows PowerShell / Windows Terminal

```powershell
ssh youruser@192.168.x.x
```

**First connect:** accept host key fingerprint.

**Outcome:** Remote shell without using VMware console — same muscle memory as cloud SSH.

### VMware port forwarding (if NAT IP hard to reach)

Player/Pro: VM Settings → Network → NAT → advanced/port forward host `2222` → guest `22`, then:

```powershell
ssh -p 2222 youruser@127.0.0.1
```

---

## 9. VMware Tools / open-vm-tools (recommended)

Better mouse/clock/performance:

```bash
sudo apt install -y open-vm-tools open-vm-tools-desktop
# server can skip desktop package
sudo apt install -y open-vm-tools
```

Reboot if needed.

---

## 10. Snapshots (Pro) / lab hygiene

- Take a snapshot after “clean SSH works”
- Before dangerous experiments (`iptables`, disk wipe labs), snapshot again
- Keep ISO and VM folders backed up if needed

Player users: export/copy VM folder as a cold backup.

---

## 11. Common problems & fixes

| Problem | Fix |
|---------|-----|
| VT-x disabled | Enable virtualization in BIOS |
| Black screen / stuck boot | Increase video memory; confirm UEFI/BIOS setting; retry install |
| No internet in guest | NAT adapter connected; Windows firewall/VPN interference |
| SSH connection refused | Install/enable `ssh`, check `ss -lptn \| grep 22` |
| Host Hyper-V conflict | Follow VMware guidance for Hyper-V coexistence |

---

## 12. Cloud parallel (why this lab matters)

| Local VMware VM | Cloud Linux VM |
|-----------------|----------------|
| You create disk/ISO | Provider image |
| NAT/bridged network | VPC + security groups |
| Local user/password or SSH key you configure | cloud-init injects keys |
| Console via VMware | Provider serial/console |

Practice the same commands in both.

---

## 13. Done criteria

- [ ] VMware installed on Windows  
- [ ] Ubuntu (or chosen distro) installed in VM  
- [ ] `open-vm-tools` installed  
- [ ] SSH from Windows works on port 22 (or forwarded port)  
- [ ] Snapshot/clean baseline saved  
