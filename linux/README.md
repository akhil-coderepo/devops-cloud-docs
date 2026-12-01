# Linux — DevOps Learning Hub

End-to-end Linux for DevOps / Cloud interviews. Content is consolidated into **a few large guides** so you can read one continuous flow instead of opening many small files.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Focus:** Ubuntu LTS / RHEL-like examples where noted

---

## Guides (4 files only)

| # | File | What’s inside |
|---|------|----------------|
| 1 | [fundamentals.md](./fundamentals.md) | History · boot process (diagram) · folder structure (`/var/log`, `/tmp`, `/etc`, …) · **Linux vs Windows vs macOS** · VMware install on Windows |
| 2 | [commands.md](./commands.md) | Full command pack · editors (`cat` / `nano` / `vim`) · package managers & low-downtime updates · port mapping · networking · systemd · storage/LVM/fstab · cron · logs & troubleshooting · shell scripting · tar/rsync backup |
| 3 | [administration.md](./administration.md) | Users & permissions · SSH/SFTP (port 22) · NFS · Samba (brief) · cloud vs local · SELinux/AppArmor · hardening checklist |
| 4 | [interview-questions.md](./interview-questions.md) | End-to-end interview Q&A with commands |

Use **Contents** at the top of each guide, or editor search (`Ctrl+F` / outline).

---

## Suggested study order

1. `fundamentals.md` top to bottom  
2. Lab VM from the VMware section in that same file  
3. `commands.md` daily drill  
4. `administration.md`  
5. `interview-questions.md` out loud  

---

## Quick lab checklist

- [ ] Explain boot + FHS (`/etc`, `/var/log`, `/tmp`)  
- [ ] One-minute Linux vs Windows vs macOS  
- [ ] Ubuntu on VMware + SSH  
- [ ] Install from apt and from a downloaded `.deb`  
- [ ] Map a port; confirm with `ss -tlnp`  
- [ ] systemd unit + `journalctl -u`  
- [ ] Cron job logging under `/var/log`  
- [ ] Users/sudo + key-based SSH  
- [ ] Interview bank without notes  
