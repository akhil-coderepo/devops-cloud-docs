# Linux — Complete DevOps Learning Hub

End-to-end Linux for DevOps / Cloud interviews and daily ops — from history and boot through packages, ports, storage, systemd, logs, hardening, and OS comparisons.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Focus distros in examples:** Ubuntu LTS / RHEL-like (Amazon Linux, Rocky) where noted

---

## Documents

| # | File | Purpose |
|---|------|---------|
| 1 | [history.md](./history.md) | Linux history, why it exists, why so many distributions |
| 2 | [boot-process.md](./boot-process.md) | Boot flow diagram + each step explained |
| 3 | [install-on-windows-vmware.md](./install-on-windows-vmware.md) | Install Linux on Windows using VMware (end-to-end) |
| 4 | [os-comparison.md](./os-comparison.md) | **Linux vs Windows vs macOS** comparison tables |
| 5 | [filesystem-hierarchy.md](./filesystem-hierarchy.md) | FHS: `/etc`, `/var/log`, `/tmp`, `/home`, … |
| 6 | [commands.md](./commands.md) | Linux commands with use cases |
| 7 | [editors.md](./editors.md) | `cat`, `nano`, `vi`/`vim` |
| 8 | [package-managers.md](./package-managers.md) | apt/dnf/zypper/…, low-downtime updates, browser installs |
| 9 | [port-mapping.md](./port-mapping.md) | Ports, firewall, NAT/VMware/SSH/Docker mapping |
| 10 | [networking-deep.md](./networking-deep.md) | IP, routes, DNS, sockets, debug playbook |
| 11 | [users-and-permissions.md](./users-and-permissions.md) | Users, groups, sudo, chmod/chown |
| 12 | [ssh-sftp.md](./ssh-sftp.md) | SSH (22), SFTP, cloud login methods |
| 13 | [systemd-services.md](./systemd-services.md) | systemctl, unit files, journalctl, timers |
| 14 | [storage-lvm-fstab.md](./storage-lvm-fstab.md) | Disks, LVM, fstab, grow partitions |
| 15 | [cron-and-scheduling.md](./cron-and-scheduling.md) | crontab + systemd timers |
| 16 | [logs-and-troubleshooting.md](./logs-and-troubleshooting.md) | `/var/log`, journalctl, incident loop |
| 17 | [shell-scripting-basics.md](./shell-scripting-basics.md) | Bash for DevOps automation |
| 18 | [selinux-apparmor.md](./selinux-apparmor.md) | MAC: SELinux & AppArmor |
| 19 | [backup-rsync.md](./backup-rsync.md) | tar, gzip, rsync, restore drill |
| 20 | [hardening-checklist.md](./hardening-checklist.md) | SSH, firewall, patching, surface reduction |
| 21 | [nfs.md](./nfs.md) | NFS shared filesystems |
| 22 | [samba-overview.md](./samba-overview.md) | Samba use case only (Windows SMB) |
| 23 | [cloud-vs-local.md](./cloud-vs-local.md) | Cloud Linux vs local VM |
| 24 | [interview-questions.md](./interview-questions.md) | End-to-end Linux interview Q&A |

---

## Suggested study order

1. History → Boot → **OS comparison** → **FHS / folders**  
2. Install lab VM (VMware)  
3. Commands + editors  
4. Packages + ports + networking  
5. Users + SSH  
6. systemd + storage + cron  
7. Logs/troubleshooting + scripting  
8. SELinux/AppArmor + backup + hardening  
9. NFS / Samba / cloud differences  
10. Interview bank out loud  

---

## Quick lab checklist

- [ ] Ubuntu VM running on VMware  
- [ ] Explain `/etc` vs `/var/log` vs `/tmp` vs `/home`  
- [ ] Compare Linux vs Windows vs macOS in one minute  
- [ ] Can `ssh` into the VM; create sudo user  
- [ ] Install package from repo + from downloaded `.deb`/`.rpm`  
- [ ] Map a port (VMware NAT or `ssh -L` or Docker `-p`)  
- [ ] Create a systemd service and read `journalctl -u`  
- [ ] Mount a disk / explain fstab; grow a filesystem  
- [ ] Schedule a cron job that logs under `/var/log`  
- [ ] `tar` backup + `rsync` dry-run restore  
- [ ] Know SELinux `getenforce` or AppArmor `aa-status`  
- [ ] Walk hardening: keys-only SSH, firewall, minimal ports  
