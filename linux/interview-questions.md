# Linux Interview Questions (End-to-End)

Answers include **commands** you can say out loud. Expand with labs from the other files in this folder.

---

## A. History & distributions

**Q1. Why did Linux appear, and what is the kernel vs a distribution?**  
**A:** Torvalds’ kernel (1991) + GNU userland → complete OS. A **distribution** packages kernel, init, packages, and policies (Ubuntu, RHEL, Debian, Amazon Linux).

**Q2. systemd vs SysV init?**  
**A:** systemd is the modern init (targets, dependencies, `systemctl`). SysV used runlevels and `/etc/init.d` scripts.

---

## B. Boot process

**Q3. Walk through Linux boot.**  
**A:** Firmware (BIOS/UEFI) → bootloader (GRUB) → kernel + initramfs → mounts root → **systemd** (`pid 1`) → multi-user / graphical target → getty/SSH.

**Q4. Commands to inspect boot?**  

```bash
who -b
uptime
systemctl get-default
systemctl list-units --type=target
journalctl -b
ls /boot
```

**Q5. What is initramfs?**  
**A:** Temporary root in RAM with modules needed to find/mount the real root (disk, LVM, encryption).

---

## C. Editors (`cat` / `nano` / `vi`)

**Q5b. `cat` vs `nano` vs `vim`?**  
**A:** `cat` prints/concatenates (not an editor). `nano` is Ctrl-save/exit for quick edits. `vi`/`vim` is modal and on almost every image — `i` insert, `Esc`, `:wq` / `:q!`.

**Q5c. How do you exit vim if stuck?**  
**A:** `Esc`, then `:q!` Enter (discard) or `:wq` Enter (save).

---

## D. Filesystem & navigation

**Q6. What does `ls -la` show?**  
**A:** Long listing including hidden (`.`) files, perms, owner, size, mtime.

**Q7. Find a file by name?**  

```bash
find /var -name "*.log" 2>/dev/null
locate nginx.conf   # if updatedb exists
```

**Q8. Disk full — how do you diagnose?**  

```bash
df -h
du -sh /* 2>/dev/null | sort -h
du -sh /var/log/*
lsof | grep deleted
```

---

## E. Processes & resources

**Q9. `ps`, `top`, `htop`?**  
**A:** `ps aux` snapshot; `top` live; `htop` interactive (nicer UI).  

```bash
ps aux | grep nginx
ps -ef --forest
kill PID
kill -9 PID          # last resort
systemctl status nginx
```

**Q10. Which process listens on 80?**  

```bash
ss -tlnp | grep :80
# or
sudo lsof -i :80
```

**Q11. Load average meaning?**  
**A:** Runnable/waiting processes over 1/5/15 minutes (`uptime`, `top`). Compare to CPU count.

---

## F. Users, groups, permissions

**Q12. Create user and grant sudo.**  

```bash
sudo adduser alice
sudo usermod -aG sudo alice    # wheel on RHEL
```

**Q13. Explain `chmod 755` and `chown`.**  
**A:** Owner rwx, group rx, other rx. `chown user:group file` changes ownership.

**Q14. How do you make a read-only user?**  
**A:** No sudo; group with read-only on data dirs (`750`/`640`); optional SFTP-only shell.

**Q15. Default cloud users?**  
**A:** `ubuntu`, `ec2-user`, `azureuser` — image-dependent; root SSH often disabled.

---

## G. SSH / SFTP

**Q16. Port for SSH and SFTP?**  
**A:** **22/tcp** for both. SFTP is SSH subsystem, not FTPS.

**Q17. Key-based login steps?**  

```bash
ssh-keygen -t ed25519
ssh-copy-id user@host
ssh -i ~/.ssh/id_ed25519 user@host
```

**Q18. Permission denied (publickey) — checklist?**  
**A:** Right username, right private key, `authorized_keys` present, `700` `.ssh` / `600` keys, SG allows 22.

---

## H. Networking

**Q19. Basic network debug?**  

```bash
ip a
ip r
ping -c 3 8.8.8.8
curl -I https://example.com
ss -tlnp
dig example.com
```

**Q20. Cloud SG vs Linux firewall?**  
**A:** Both can block. Cloud SG/NSG is outside the guest; `ufw`/`firewalld`/`iptables` inside. Check both.

---

## I. Packages & services

**Q21. Install a package?**  

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y nginx
# RHEL-like
sudo dnf install -y nginx
```

**Q21b. Different distros — which installer?**  
**A:** Debian/Ubuntu → `apt`/`dpkg` (`.deb`); RHEL/Rocky/AL → `dnf`/`yum`/`rpm` (`.rpm`); SUSE → `zypper`; Arch → `pacman`; Alpine → `apk`.

**Q21c. Install something downloaded from a browser?**  

```bash
sudo apt install -y ./package_1.2.3_amd64.deb
sudo dnf install -y ./package-1.2.3.x86_64.rpm
# verify checksum first; on servers use curl/scp (often no GUI browser)
```

**Q21d. Update with minimum downtime?**  
**A:** Drain one node from LB → download packages first → upgrade that node → prefer `systemctl reload` over `restart` → health-check → rejoin → roll. Hold critical packages; separate kernel reboot windows.

**Q22. Enable service on boot?**  

```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx
sudo journalctl -u nginx -e
```

**Q22b. How does port mapping work on Linux?**  
**A:** Process listens (`ss -tlnp`); firewall/SG allow the port; optional NAT/LB/VMware forward or `ssh -L` / Docker `-p HOST:CONTAINER` / nginx proxy to app port. See [port-mapping.md](./commands.md#port-mapping).

---

## J. NFS & Samba

**Q23. What is NFS?**  
**A:** Linux network filesystem; server exports path, client mounts. Port **2049** common for NFSv4.

**Q24. When Samba instead of NFS?**  
**A:** Windows clients need SMB shares (`\\server\share`). NFS for Unix/Linux clients.

---

## K. Cloud vs local

**Q25. How does cloud Linux differ on day 0?**  
**A:** cloud-init, injected SSH keys, default users, metadata service, SG/NSG, often no console password.

**Q26. Ways to access a private-subnet VM?**  
**A:** Bastion/jump host, VPN, AWS SSM, Azure Bastion / Run Command — not public SSH.

**Q27. Change lost after ASG replace?**  
**A:** Instance ephemeral; bake AMI, userdata, or config management; put state on durable volumes / NFS / object storage.

---

## L. Text & logs

**Q28. Search logs?**  

```bash
grep -R "ERROR" /var/log/app/
journalctl -u myapp --since "1 hour ago"
tail -f /var/log/syslog
```

**Q29. `sed` / `awk` one-liners you use?**  

```bash
sed -n '1,20p' file
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head
```

---

## M. Scenario round (problem → resolve)

**S1. Site down after deploy**  
`systemctl status` → `journalctl -u` → `ss -tlnp` → `df -h` → revert unit/package.

**S2. Cannot write to shared NFS**  
Check export `rw`, client IP allowed, UID mapping, mount options.

**S3. CPU 100%**  
`top`/`htop` → identify PID → `ps`/`strace` carefully → restart service or fix app leak.

**S4. Need temporary admin for contractor**  
Create user + SSH key + time-bound sudoers drop-in; remove user when done.

**S5. Transfer release artifacts securely**  
`scp`/`rsync -e ssh`/`sftp` on port 22; avoid FTP.

**S6. `/var` filled the disk**  
`df -h` → `du` on `/var/log` → rotate/vacuum journal → fix app log verbosity → confirm `ss`/services still healthy.

**S7. Permission denied but chmod looks fine (RHEL)**  
Check `getenforce`; AVC denials; `restorecon`; don’t leave SELinux permissive as the “fix.”

---

## N. Filesystem hierarchy & OS comparison

**Q28b. What is `/var/log`, `/tmp`, `/etc`, `/home`?**  
**A:** `/var/log` logs; `/tmp` temporary (often cleared on reboot); `/etc` configs; `/home` user homes. `/root` is root’s home. `/usr` programs; `/var/lib` service state.

**Q28c. Linux vs Windows vs macOS in one breath?**  
**A:** Linux = server/systemd/`apt|dnf`/SSH; Windows = SCM/Event Viewer/RDP/WinRM; macOS = laptop Unix (`launchd`, Homebrew) sharing SSH/path habits with Linux. Prod fleets → Linux.

---

## O. systemd, storage, cron

**Q29b. How do you manage a service?**  

```bash
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -f
sudo systemctl daemon-reload   # after unit edit
```

**Q29c. fstab and LVM grow?**  
**A:** Persist mounts in `/etc/fstab` with UUID + `nofail` for data disks. LVM: `lvextend` then `xfs_growfs` or `resize2fs`. Cloud: expand volume → `growpart` → resize FS.

**Q29d. Cron field order?**  
**A:** minute hour day-of-month month day-of-week + command; use absolute paths; log with `>> /var/log/... 2>&1`.

---

## P. Logs, scripting, MAC, backup, hardening

**Q30b. Where do you look when SSH login fails?**  
**A:** Cloud SG → `ss -tlnp` → `/var/log/auth.log` or `/var/log/secure` → `journalctl -u ssh` → disk full (`df`).

**Q30c. Bash safety?**  
**A:** `#!/usr/bin/env bash`, `set -euo pipefail`, quote vars, check `$?`, absolute paths in cron.

**Q30d. SELinux vs AppArmor?**  
**A:** SELinux common on RHEL-like (`getenforce`); AppArmor on Ubuntu (`aa-status`). Fix labels/profiles; don’t disable MAC as default answer.

**Q30e. Backup commands?**  

```bash
tar -czf etc.tgz -C / etc
rsync -az -e ssh /var/www/ user@host:/backup/www/
```

**Q30f. Hardening top five?**  
**A:** Key-only SSH, no root login, minimal open ports + SG, patch cadence, non-root services + logging/time sync.

---

## Q. Rapid-fire command list (say what each does)

| Command | One-line use |
|---------|----------------|
| `ls` | list directory |
| `cd` | change directory |
| `pwd` | print working directory |
| `cat` / `less` | view file |
| `nano` / `vim` / `vi` | edit files (Ctrl vs modal) |
| `cp` `mv` `rm` | copy / move / delete |
| `mkdir` `rmdir` | create / remove empty dir |
| `touch` | create empty file / update mtime |
| `chmod` `chown` | permissions / ownership |
| `ps` `top` `htop` `kill` | processes |
| `df` `du` | disk usage |
| `free -h` | memory |
| `ip` `ss` `ping` `curl` | network |
| `systemctl` `journalctl` | services / logs |
| `apt`/`dnf`/`yum` | packages |
| `useradd`/`adduser` `passwd` | users |
| `ssh` `scp` `sftp` `rsync` | remote access / copy |
| `find` `grep` `awk` `sed` | search / text |
| `tar` `gzip` `rsync` | archives / sync |
| `crontab` | schedule jobs |
| `getenforce` / `aa-status` | SELinux / AppArmor |
| `lsblk` `growpart` `resize2fs` | disks / expand |
| `date` `hostname` `uptime` `whoami` `id` | identity / time |
| `mount` `umount` `exportfs` | filesystems / NFS |
| `history` | past shell commands |
| `sudo` | elevate privilege |
| `man` / `--help` | documentation |

---

## R. Closing pitch (60 seconds)

> I can walk BIOS/UEFI → GRUB → kernel → systemd, navigate FHS (`/etc`, `/var/log`, `/tmp`), manage users and packages with low-downtime rollouts, debug with `ss`/`journalctl`/`df`, map ports, schedule cron, grow disks/LVM, back up with tar/rsync, and harden SSH/firewalls while leaving SELinux/AppArmor on. I contrast Linux servers with Windows (RDP/SCM) and macOS (dev laptops). Cloud adds cloud-init, default users, and security groups — same Linux skills, different delivery plane.
