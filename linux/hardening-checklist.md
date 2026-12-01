# Linux Hardening Checklist (DevOps / Interview)

High-signal controls — not a full CIS benchmark dump. Use as a review list for bastions and app VMs.

---

## 1. Identity & access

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

## 2. Network exposure

- [ ] Host firewall on (`ufw` / `firewalld`)  
- [ ] Cloud SG/NSG: SSH only from admin IPs / bastion  
- [ ] No public DB ports (3306/5432/6379)  
- [ ] Prefer private subnets + bastion / SSM  

```bash
sudo ufw status verbose
ss -tlnp
```

---

## 3. Patching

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

## 4. Services & attack surface

- [ ] Disable unused services (`systemctl disable --now`)  
- [ ] Only required packages installed  
- [ ] App runs as non-root user  
- [ ] File perms: secrets `600`, `.ssh` `700`  

```bash
systemctl list-unit-files --state=enabled
```

---

## 5. Logging & audit

- [ ] Persistent journal or rsyslog shipping  
- [ ] Auth logs monitored (`/var/log/auth.log` or `secure`)  
- [ ] Central log sink in prod (CloudWatch, ELK, etc.)  
- [ ] NTP/chrony time sync (forensic + TLS)  

```bash
timedatectl
sudo systemctl status chronyd 2>/dev/null || sudo systemctl status systemd-timesyncd
```

---

## 6. MAC & kernel

- [ ] SELinux enforcing (RHEL-like) or AppArmor enabled (Ubuntu) — don’t leave permissive forever  
- [ ] Avoid `chmod -R 777` “fixes”  

See [selinux-apparmor.md](./selinux-apparmor.md).

---

## 7. Optional extras (name-drop)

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

## 8. Interview soundbite

> Hardening is layered: key-only SSH, no root login, minimal open ports, patch cadence, non-root services, logging/time sync, and SELinux/AppArmor left on. Cloud security groups are part of the host’s real attack surface.
