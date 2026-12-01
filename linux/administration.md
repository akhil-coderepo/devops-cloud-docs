# Linux Administration

One file for this topic area — use your editor outline or search (Ctrl+F) to jump.

## Contents

- [Users and Permissions](#users-and-permissions)
- [SSH and SFTP](#ssh-and-sftp)
- [NFS](#nfs)
- [Samba Overview](#samba-overview)
- [Cloud vs Local Linux](#cloud-vs-local-linux)
- [SELinux and AppArmor](#selinux-and-apparmor)
- [Hardening Checklist](#hardening-checklist)


---

## Users and Permissions

---

### 1. Why this matters in DevOps

Cloud images often give you one default admin user. Real systems need:

- Named humans with least privilege  
- Service accounts for apps  
- Sudo for admin tasks  
- Correct file ownership for nginx/jenkins/etc.  

---

### 2. Default users (local vs cloud)

| Environment | Typical default admin user |
|-------------|----------------------------|
| Ubuntu cloud image | `ubuntu` |
| Debian cloud | `debian` / `admin` (varies) |
| Amazon Linux 2/2023 | `ec2-user` |
| RHEL/Rocky/Alma on cloud | `ec2-user` / `cloud-user` / distro-specific |
| Azure Ubuntu | `azureuser` (or the name you chose) |
| Local Ubuntu install | whatever you created at install |

Root may be disabled for SSH password login; you use `sudo`.

```bash
whoami
id
grep -E '^(ubuntu|ec2-user|azureuser)' /etc/passwd
```

---

### 3. Create a new user

#### Ubuntu/Debian friendly

```bash
sudo adduser alice
```

Creates home, asks password, sets bash shell interactively.

#### Lower-level portable

```bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
```

**Flags:** `-m` create home, `-s` shell.

**Outcome:**

```bash
id alice
ls -la /home/alice
```

---

### 4. Give admin (sudo) control

```bash
# Debian/Ubuntu
sudo usermod -aG sudo alice

# RHEL-like
sudo usermod -aG wheel alice
```

Alice logs out/in, then:

```bash
sudo whoami    # should print root
```

Edit sudoers safely:

```bash
sudo visudo
```

Example least-privilege sudoers drop-in (`/etc/sudoers.d/alice`):

```text
alice ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx
```

---

### 5. Groups

```bash
sudo groupadd developers
sudo usermod -aG developers alice
groups alice
getent group developers
```

**Use case:** Shared project directory writable by group.

```bash
sudo mkdir -p /opt/project
sudo chown root:developers /opt/project
sudo chmod 2775 /opt/project   # setgid bit so new files inherit group
```

---

### 6. File permissions (read / write / execute)

```text
-rwxr-xr--  1 alice developers  120 Dec 1 10:00 script.sh
```

| Triplet | Meaning |
|---------|---------|
| owner `rwx` | user alice |
| group `r-x` | group developers |
| other `r--` | everyone else |

Numeric: `7=rwx`, `6=rw-`, `5=r-x`, `4=r--`, `0=---`

```bash
chmod 644 file.txt      # rw-r--r--
chmod 755 script.sh     # rwxr-xr-x
chmod 600 ~/.ssh/id_rsa # owner only
chmod 700 ~/.ssh
```

#### “Read-only user” pattern

1. Create user `readonly`
2. Do **not** add to sudo  
3. Give membership only to groups that need read  
4. Directories `755` or `750`, files `644`/`640`  
5. For shared read data: group `readers` with `r-x` on dirs / `r--` on files  

```bash
sudo adduser --disabled-password --gecos "" readonly
sudo groupadd readers
sudo usermod -aG readers readonly
sudo chown root:readers /data/reports
sudo chmod 750 /data/reports
sudo chmod 640 /data/reports/*
```

#### “Write user” / deploy user pattern

```bash
sudo adduser deploy
sudo mkdir -p /var/www/app
sudo chown deploy:deploy /var/www/app
sudo chmod 755 /var/www/app
# optional: allow deploy to restart service only via sudoers
```

---

### 7. Ownership commands

```bash
sudo chown alice:alice file.txt
sudo chown -R alice:developers /opt/project
sudo chgrp developers /opt/project
```

---

### 8. Lock / delete users

```bash
sudo passwd -l alice      # lock
sudo usermod -L alice
sudo deluser --remove-home alice   # Debian/Ubuntu
# or
sudo userdel -r alice
```

---

### 9. SSH key access for a user (cloud style)

```bash
sudo mkdir -p /home/alice/.ssh
sudo nano /home/alice/.ssh/authorized_keys   # paste public key
sudo chown -R alice:alice /home/alice/.ssh
sudo chmod 700 /home/alice/.ssh
sudo chmod 600 /home/alice/.ssh/authorized_keys
```

From laptop:

```bash
ssh -i ~/.ssh/alice_key alice@SERVER_IP
```

---

### 10. Interview soundbite

> Default cloud users differ by image (`ubuntu`, `ec2-user`, `azureuser`). I create named users, grant sudo only when needed, use groups for shared dirs, and set `chmod/chown` so service accounts own app paths. Read-only users get no sudo and group-based read access.


---

## SSH and SFTP

---

### 1. Ports and protocols

| Protocol | Default port | Purpose |
|----------|--------------|---------|
| **SSH** | **22/tcp** | Remote shell, tunnels, SCP |
| **SFTP** | **22/tcp** (same as SSH) | Secure file transfer over SSH subsystem |
| SCP | 22/tcp | Simple file copy over SSH |
| FTP | 21/tcp | Insecure; avoid on modern systems |
| FTPS | 990/tcp | FTP over TLS (different from SFTP) |

**Interview line:** SFTP is not FTP with SSL — it rides on SSH (port 22).

---

### 2. Client commands

#### Login

```bash
ssh user@SERVER_IP
ssh -i ~/.ssh/mykey.pem ubuntu@ec2-xx.compute.amazonaws.com
ssh -p 2222 alice@host   # non-default port
```

#### First connect

```text
The authenticity of host '...' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Host key stored in `~/.ssh/known_hosts`.

#### Copy files (SCP)

```bash
scp file.txt alice@host:/home/alice/
scp -r ./app alice@host:/opt/app
scp alice@host:/var/log/app.log .
```

#### SFTP interactive

```bash
sftp alice@host
sftp -i ~/.ssh/key ubuntu@host
```

Inside SFTP:

```text
ls
pwd
lcd /local/path
cd /remote/path
get remote.txt
put local.txt
mget *.log
mput *.conf
mkdir remotedir
rm file
bye
```

#### rsync over SSH (preferred for sync)

```bash
rsync -avz -e ssh ./app/ alice@host:/opt/app/
rsync -avz --delete -e "ssh -i key.pem" ./dist/ ubuntu@host:/var/www/
```

---

### 3. Key-based auth (recommended)

```bash
# On your laptop
ssh-keygen -t ed25519 -C "you@company.com"
# or
ssh-keygen -t rsa -b 4096

# Install public key on server
ssh-copy-id alice@host
# or manually append id_ed25519.pub to ~/.ssh/authorized_keys
```

Permissions on server:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

### 4. Server side (`sshd`)

Config: `/etc/ssh/sshd_config`

Common hardening knobs:

```text
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice deploy
```

Apply:

```bash
sudo sshd -t                  # test config
sudo systemctl reload ssh     # Debian/Ubuntu (service name may be ssh or sshd)
sudo systemctl reload sshd    # RHEL-like
```

Status / logs:

```bash
sudo systemctl status ssh
sudo journalctl -u ssh -e
ss -tlnp | grep ':22'
```

Firewall open (examples):

```bash
sudo ufw allow 22/tcp
# cloud: also open SG / NSG for 22 from your IP only
```

---

### 5. Ways to log into a cloud Linux VM

| Method | How |
|--------|-----|
| SSH key via provider | AWS key pair, Azure SSH key at create, GCP OS Login / metadata keys |
| Console / serial | Cloud console browser SSH or serial (break-glass) |
| Bastion / jump host | `ssh -J bastion user@private-ip` |
| SSM Session Manager | AWS: no inbound 22 required |
| Azure Bastion / Run Command | Managed access paths |
| Password (if enabled) | Rare on hardened images; reset via cloud tools |

Example jump:

```bash
ssh -i key.pem -J ubuntu@BASTION_IP ubuntu@10.0.1.20
```

---

### 6. Problem → resolve

**Problem:** `Permission denied (publickey)`  
**Resolve:** Wrong user (`ubuntu` vs `ec2-user`), wrong key, bad `authorized_keys` perms, or SG blocks 22.

**Problem:** Hang then timeout  
**Resolve:** Security group / NSG / local firewall; wrong public IP; instance stopped.

**Problem:** SFTP works, “shell” apps fail  
**Resolve:** User shell set to `nologin` / `false` intentionally for SFTP-only accounts.

---

### 7. SFTP-only user (brief)

```bash
sudo useradd -m -s /usr/sbin/nologin sftpuser
# Match ForceCommand internal-sftp + ChrootDirectory in sshd_config (advanced)
```

---

### 8. Interview soundbite

> SSH and SFTP both use **port 22**. I prefer keys over passwords, lock down `sshd_config`, restrict cloud SG to my IP, and use bastion or SSM when private subnets have no public SSH.


---

## NFS

---

### 1. What NFS is

NFS lets a Linux server export a directory so other Linux clients mount it over the network as if it were local. Common for shared configs, build caches, home dirs, or app content across nodes.

**Typical ports (NFSv4 often simplifies):**

| Service | Port (classic) |
|---------|----------------|
| rpcbind | 111 |
| nfs | 2049 |
| mountd / lockd | dynamic (or fixed in config) |

Cloud note: open the right SG/NSG between clients and NFS server (often **2049/tcp** for NFSv4).

---

### 2. How it works (flow)

```text
[NFS Server]                          [NFS Client]
 /data/share  ──export──►  nfsd
                              │
                              │  mount -t nfs server:/data/share /mnt/share
                              ▼
                         /mnt/share  (looks local)
```

1. Server puts path in `/etc/exports`  
2. `exportfs` / restart NFS  
3. Client mounts with `mount` or `/etc/fstab`  
4. Reads/writes go over the network with UID/GID semantics (permissions matter)

---

### 3. Server setup (Ubuntu/Debian style)

```bash
sudo apt update
sudo apt install -y nfs-kernel-server

sudo mkdir -p /data/share
sudo chown nobody:nogroup /data/share
sudo chmod 755 /data/share

echo '/data/share 192.168.1.0/24(rw,sync,no_subtree_check)' | sudo tee -a /etc/exports

sudo exportfs -ra
sudo systemctl enable --now nfs-server
sudo exportfs -v
```

**RHEL-like package:** `nfs-utils`; service often `nfs-server`.

---

### 4. Client setup

```bash
sudo apt install -y nfs-common    # Debian/Ubuntu
# sudo dnf install -y nfs-utils   # RHEL-like

sudo mkdir -p /mnt/share
sudo mount -t nfs SERVER_IP:/data/share /mnt/share

df -h /mnt/share
touch /mnt/share/test.txt
```

**Persist in `/etc/fstab`:**

```text
SERVER_IP:/data/share  /mnt/share  nfs  defaults,_netdev  0  0
```

```bash
sudo mount -a
```

---

### 5. Useful commands

```bash
showmount -e SERVER_IP     # list exports
exportfs -v                # server: what is exported
nfsstat -c                 # client stats
mount | grep nfs
umount /mnt/share
```

---

### 6. Problem statements & fixes

| Problem | Likely cause | Resolve |
|---------|--------------|---------|
| `mount.nfs: Connection timed out` | Firewall / SG, wrong IP | Allow 2049 (and 111 if needed); ping/ssh first |
| `access denied by server` | Client IP not in `/etc/exports` | Fix export CIDR; `exportfs -ra` |
| Permission denied on write | UID mismatch / export `ro` | Match UIDs or use `all_squash` carefully; check `rw` |
| Hang on boot | NFS in fstab without `_netdev` | Add `_netdev`; use `nofail` on cloud |
| Stale file handle | Server re-exported / recreated path | `umount -f` / remount |

---

### 7. Cloud vs local NFS

| Local lab | Cloud |
|-----------|-------|
| Same LAN, private IPs | VPC/VNet private IPs; no public NFS |
| DIY `nfs-kernel-server` | Often managed: AWS EFS, Azure Files NFS, GCP Filestore |
| You open host firewall | You open SG/NSG + mount targets |

Managed example idea (conceptual): create EFS → mount helper → `mount -t efs ...` instead of classic exports.

---

### 8. Interview soundbite

> NFS exports a path from a server; clients mount it. I set `/etc/exports`, open **2049**, align UIDs for write access, and on cloud prefer private networking or managed NFS (EFS/Filestore) over exposing NFS to the internet.


---

## Samba Overview

---

### What Samba is

Samba implements the **SMB/CIFS** protocol on Linux so Windows (and macOS) clients can share files and printers with Linux servers — the same style of “network drive” Windows users expect.

---

### Why it is required

| Need | Why Samba |
|------|-----------|
| Windows users need a mapped drive to Linux storage | Native SMB client on Windows |
| Mixed OS shops (Windows desktops + Linux file server) | Common bridge without teaching everyone NFS |
| AD domain join for file ACLs (enterprise) | Samba can integrate with Active Directory |

**NFS** is the usual Linux↔Linux network filesystem. **Samba** is the usual Linux↔Windows share path. Pick based on client OS.

---

### Use case (one-liner)

> File server on Ubuntu exporting `/srv/company` so Windows laptops map `\\fileserver\company` with username/password (or AD).

---

### What we intentionally skip here

Full `smb.conf`, AD join, winbind, and deep ACL tuning are out of scope for this hub. For Linux↔Linux sharing see [nfs.md](./administration.md#nfs). For secure remote shell/file copy see [ssh-sftp.md](./administration.md#ssh-and-sftp).

---

### Commands you might only need to recognize in interviews

```bash
sudo apt install samba
testparm                 # validate smb.conf
sudo systemctl status smbd
# Windows: net use Z: \\linux-host\share
```

Default SMB ports (awareness): **445/tcp** (and legacy 139).


---

## Cloud vs Local Linux

---

### 1. Big picture

| Topic | Local (PC / VMware / bare metal) | Cloud VM (AWS/Azure/GCP) |
|-------|----------------------------------|---------------------------|
| Disk image | ISO install or clone | Marketplace / AMI / golden image |
| First boot | Installer asks user/password | **cloud-init** injects user, keys, hostname |
| Default user | Name you typed | Distro/provider default (`ubuntu`, `ec2-user`, `azureuser`) |
| Network | Home LAN / NAT | VPC subnet, public/private IP, SG/NSG |
| Login | Console + SSH | SSH key, bastion, provider console, SSM |
| Disk grow | Resize partition manually | Often grow root via cloud tools + `growpart` |
| Time sync | NTP/chrony local | Chrony to cloud time sources |
| Metadata | None | Instance metadata service (IMDS) |
| Snapshots | Manual | AMI / snapshots / managed disks |

Same kernel userspace commands (`ls`, `systemctl`, `apt`) — **delivery and access differ**.

---

### 2. How cloud Linux is provisioned

```text
Create VM → attach image → inject SSH key / userdata
        → cloud-init runs on first boot
        → creates default user, authorized_keys, hostname
        → optional packages / scripts from userdata
```

Inspect cloud-init:

```bash
cloud-init status --long
sudo cat /var/log/cloud-init.log
ls /etc/cloud/cloud.cfg.d/
```

Userdata example (conceptual):

```yaml
#cloud-config
packages:
  - nginx
runcmd:
  - systemctl enable --now nginx
```

---

### 3. Login differences

#### Local VMware guest

- Console login in VMware window  
- Or SSH to guest IP if VM network bridged/NAT port-forward  

#### Cloud

```bash
# AWS Ubuntu
ssh -i my.pem ubuntu@PUBLIC_DNS

# AWS Amazon Linux
ssh -i my.pem ec2-user@PUBLIC_DNS

# Azure (name chosen at create)
ssh azureuser@PUBLIC_IP
```

**No public IP?** Use bastion, VPN, SSM Session Manager, Azure Bastion — not “wrong password.”

---

### 4. Problem statements (local vs cloud) & resolve

#### P1: Works on laptop VM, fails on cloud

**Symptom:** App binds `127.0.0.1` only; health check from LB fails.  
**Resolve:** Bind `0.0.0.0`; open SG to LB SG only; check `ss -tlnp`.

#### P2: Cannot SSH to new cloud VM

**Symptom:** Timeout.  
**Resolve:** SG inbound 22 from your IP; correct public IP; instance running; route table / NACL.

#### P3: Permission denied (publickey)

**Symptom:** Key rejected.  
**Resolve:** Matching private key; correct default username; key injected at launch (AWS: select key pair).

#### P4: Disk full after logging grew

**Local:** clear `/var/log`, expand VMDK + partition.  
**Cloud:** expand volume in console → `growpart` → `resize2fs`/`xfs_growfs`.

```bash
lsblk
sudo growpart /dev/xvda 1
sudo resize2fs /dev/xvda1
```

#### P5: Hostname / DNS surprises

**Cloud:** hostname from metadata; reverse DNS optional.  
**Resolve:** set hostname via cloud-init or `hostnamectl`; align with internal DNS.

#### P6: Time skew breaks TLS / Kerberos

```bash
timedatectl
sudo systemctl status chronyd || sudo systemctl status systemd-timesyncd
```

#### P7: “It rebooted and my manual change vanished”

**Cause:** Autoscaling replaced instance; ephemeral root.  
**Resolve:** bake AMI / use userdata / config management; store data on EBS/Azure Disk / NFS/EFS.

#### P8: NFS share from on-prem to cloud

**Resolve:** Site-to-site VPN / Direct Connect; private mount; or migrate to managed file service.

---

### 5. Networking mental model

```text
Local VMware:  Host ↔ VMnet (NAT/Bridged) ↔ Guest
Cloud:         Internet ↔ IGW ↔ Public subnet VM
               or Private subnet VM ↔ NAT / bastion / SSM
```

Always open **least** ports in Security Group / NSG (22 from admin IP, 80/443 from LB, not 0.0.0.0/0 for SSH).

---

### 6. Default users cheat sheet

| Image | User |
|-------|------|
| Ubuntu (AWS/GCP common) | `ubuntu` |
| Amazon Linux | `ec2-user` |
| RHEL on AWS | `ec2-user` |
| Debian | `admin` or `debian` |
| Azure Ubuntu | name you set / `azureuser` |
| CentOS-like | `centos` / `cloud-user` (image-dependent) |

Then add your own users — see [users-and-permissions.md](./administration.md#users-and-permissions).

---

### 7. Interview soundbite

> Local Linux and cloud Linux share the same admin commands, but cloud boots with **cloud-init**, default SSH users, and **security groups**. Failures are often network/IAM/key injection — not “Linux is different.” Ephemeral ASG instances need baked images or automation, not one-off SSH edits.


---

## SELinux and AppArmor

Mandatory Access Control (MAC) layers on top of normal Unix permissions. You don’t need to author policies from scratch — you need to **recognize blocks** and **debug safely**.

---

### 1. Why it exists

Even if a process runs as a user that can `rwx` a file, SELinux/AppArmor can still deny access based on **labels/profiles**. Common after moving web content or custom app paths.

---

### 2. Which distros

| Mechanism | Common on |
|-----------|-----------|
| **SELinux** | RHEL, Rocky, Alma, Fedora, Amazon Linux (often enforcing) |
| **AppArmor** | Ubuntu, Debian (profiles for packaged apps) |

---

### 3. SELinux — commands

```bash
getenforce                     # Enforcing | Permissive | Disabled
sestatus
sudo setenforce 0              # permissive until reboot (lab / break-glass)
sudo setenforce 1              # enforcing

# Persistent mode: /etc/selinux/config  (SELINUX=enforcing|permissive|disabled)
```

File contexts:

```bash
ls -Z /var/www/html
ps -eZ | head
sudo restorecon -Rv /var/www/html
sudo chcon -t httpd_sys_content_t /var/www/html/index.html   # temporary
# better long-term: semanage fcontext + restorecon
```

Booleans (feature toggles):

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on
```

Denials:

```bash
sudo ausearch -m AVC -ts recent
sudo journalctl | grep -i denied
# setroubleshoot / sealert on some systems
```

**Prod tip:** Prefer fix context / boolean over leaving permissive.

---

### 4. AppArmor — commands

```bash
sudo aa-status
sudo apparmor_status
ls /etc/apparmor.d/
```

```bash
# Put profile in complain (log only) vs enforce
sudo aa-complain /usr/sbin/nginx
sudo aa-enforce /usr/sbin/nginx
```

Logs: `dmesg` / `journalctl` / `/var/log/syslog` with `apparmor="DENIED"`.

---

### 5. Debug pattern

1. Normal Unix perms OK? (`ls -l`, user/group)  
2. Still denied? Check MAC: `getenforce` or `aa-status`  
3. Find denial in audit/journal  
4. Fix label/profile/boolean — don’t casually disable MAC on production  

---

### 6. Interview soundbite

> SELinux (RHEL-like) and AppArmor (Ubuntu) enforce MAC beyond chmod. I check `getenforce`/`aa-status`, read AVC/DENIED logs, and fix contexts (`restorecon`) or booleans instead of permanently disabling security.


---

## Hardening Checklist

High-signal controls — not a full CIS benchmark dump. Use as a review list for bastions and app VMs.

---

### 1. Identity & access

- [ ] No shared passwords; SSH **keys** preferred  
- [ ] `PermitRootLogin no` in `sshd_config`  
- [ ] `PasswordAuthentication no` (after keys work)  
- [ ] Named users + least-privilege `sudo` (`visudo` / `/etc/sudoers.d`)  
- [ ] Remove/disable unused users  
- [ ] MFA via IdP/bastion where org requires  

```bash
sudo grep -E '^(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/* 2>/dev/null
```

---

### 2. Network exposure

- [ ] Host firewall on (`ufw` / `firewalld`)  
- [ ] Cloud SG/NSG: SSH only from admin IPs / bastion  
- [ ] No public DB ports (3306/5432/6379)  
- [ ] Prefer private subnets + bastion / SSM  

```bash
sudo ufw status verbose
ss -tlnp
```

---

### 3. Patching

- [ ] Regular `apt upgrade` / `dnf upgrade` with change window  
- [ ] Critical CVE process documented  
- [ ] Reboot pipeline for kernel updates  
- [ ] Optional: unattended-upgrades (Ubuntu) for security only  

```bash
# Ubuntu security auto-updates (conceptual)
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

---

### 4. Services & attack surface

- [ ] Disable unused services (`systemctl disable --now`)  
- [ ] Only required packages installed  
- [ ] App runs as non-root user  
- [ ] File perms: secrets `600`, `.ssh` `700`  

```bash
systemctl list-unit-files --state=enabled
```

---

### 5. Logging & audit

- [ ] Persistent journal or rsyslog shipping  
- [ ] Auth logs monitored (`/var/log/auth.log` or `secure`)  
- [ ] Central log sink in prod (CloudWatch, ELK, etc.)  
- [ ] NTP/chrony time sync (forensic + TLS)  

```bash
timedatectl
sudo systemctl status chronyd 2>/dev/null || sudo systemctl status systemd-timesyncd
```

---

### 6. MAC & kernel

- [ ] SELinux enforcing (RHEL-like) or AppArmor enabled (Ubuntu) — don’t leave permissive forever  
- [ ] Avoid `chmod -R 777` “fixes”  

See [selinux-apparmor.md](./administration.md#selinux-and-apparmor).

---

### 7. Optional extras (name-drop)

| Tool / idea | Why |
|-------------|-----|
| fail2ban | Ban repeat SSH failures |
| AIDE / tripwire | File integrity |
| auditd | Syscall audit trail |
| Disk encryption | LUKS / cloud encrypted volumes |
| CIS / STIG images | Baseline hardened AMIs |

```bash
# fail2ban quick presence check
systemctl status fail2ban 2>/dev/null || true
```

---

### 8. Interview soundbite

> Hardening is layered: key-only SSH, no root login, minimal open ports, patch cadence, non-root services, logging/time sync, and SELinux/AppArmor left on. Cloud security groups are part of the host’s real attack surface.
