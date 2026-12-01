# Logs & Troubleshooting Runbook

Where logs live, how to read them, and a DevOps incident loop that interviews expect.

---

## 1. Where logs are

| Source | Location / tool |
|--------|-----------------|
| systemd journal | `journalctl` → `/var/log/journal/` (if persistent) |
| General syslog | `/var/log/syslog` (Debian/Ubuntu) or `/var/log/messages` (RHEL) |
| Auth / SSH / sudo | `/var/log/auth.log` (Ubuntu) or `/var/log/secure` (RHEL) |
| Kernel | `dmesg`, `/var/log/kern.log`, `journalctl -k` |
| Boot | `journalctl -b`, `dmesg` |
| Packages | `/var/log/apt/`, `/var/log/dnf.log`, `/var/log/yum.log` |
| Cron | `/var/log/cron` or lines in syslog |
| nginx | `/var/log/nginx/access.log`, `error.log` |
| Apache | `/var/log/httpd/` or `/var/log/apache2/` |
| App custom | `/var/log/<app>/` or `/opt/<app>/logs` |
| Mail spool issues | `/var/log/mail.log` |

Folder map: [filesystem-hierarchy.md](./filesystem-hierarchy.md).

```bash
ls -la /var/log
sudo du -sh /var/log/* | sort -h
```

---

## 2. `journalctl` cheat sheet

```bash
journalctl                     # all (pager)
journalctl -b                  # current boot
journalctl -b -1               # previous boot
journalctl -u nginx -f         # follow unit
journalctl -u nginx --since "2026-12-01 10:00" --until "11:00"
journalctl -p err..alert
journalctl -k                  # kernel
journalctl --disk-usage
sudo journalctl --vacuum-size=300M
sudo journalctl --vacuum-time=7d
```

Enable persistent journal (if only volatile):

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

---

## 3. Classic text logs

```bash
sudo tail -n 100 /var/log/syslog
sudo tail -f /var/log/auth.log
sudo less /var/log/nginx/error.log
sudo grep -i error /var/log/syslog | tail
sudo zgrep -i fail /var/log/syslog.*.gz   # rotated
```

Logrotate config: `/etc/logrotate.conf`, `/etc/logrotate.d/`.

```bash
sudo logrotate -d /etc/logrotate.conf    # debug/dry
```

---

## 4. Incident loop (say this in interviews)

```text
1. Symptom     → user report / alert / LB health
2. Scope       → one host or fleet? which env?
3. Service     → systemctl status; journalctl -u
4. Resources   → top/htop, free -h, df -h, df -i
5. Network     → ss -tlnp, curl localhost, DNS, SG
6. Change      → recent deploy? apt history? cron?
7. Fix         → restart/reload/rollback/scale
8. Evidence    → save logs, timeline, RCA note
```

```bash
systemctl --failed
uptime
free -h
df -h
ss -tlnp
sudo journalctl -p err -b --no-pager | tail -n 50
```

---

## 5. Common scenarios

| Symptom | First checks |
|---------|----------------|
| 502 / app down | `systemctl status`, journal, `ss`, nginx error log |
| Cannot SSH | SG, `ss -tlnp \| grep 22`, auth.log/secure, disk full |
| Disk full | `df -h`, `/var/log`, journal vacuum, deleted-open files |
| High CPU | `top`, `pidstat`, app logs |
| Slow DNS | `resolvectl`, `dig`, `/etc/resolv.conf` |
| After reboot broken | `journalctl -b`, `fstab`, failed units |

```bash
# apt history (Ubuntu)
less /var/log/apt/history.log
```

---

## 6. Interview soundbite

> I start with `systemctl` + `journalctl -u`, then `/var/log` app files, then resources (`df`/`free`/`top`) and sockets (`ss`). Auth issues are `auth.log`/`secure`. I vacuum journals and rotate logs so `/var` doesn’t take down the box.
