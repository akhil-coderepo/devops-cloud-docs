# Cron & Scheduling (plus systemd timers)

Automate backups, cleanups, health scripts, and report jobs.

---

## 1. Cron vs systemd timers

| Tool | Best for |
|------|----------|
| **crontab** | Simple user/root schedules; universal knowledge |
| **systemd timers** | Dependency on services, randomized delay, journal integration |

---

## 2. Crontab format

```text
* * * * *  command
│ │ │ │ │
│ │ │ │ └─ day of week (0–7, Sun=0 or 7)
│ │ │ └─── month (1–12)
│ │ └───── day of month (1–31)
│ └─────── hour (0–23)
└───────── minute (0–59)
```

Examples:

```cron
0 2 * * *   /usr/local/bin/backup.sh
*/15 * * * * /usr/local/bin/healthcheck.sh
0 0 * * 0   /usr/bin/apt-get update
```

---

## 3. User & root crontabs

```bash
crontab -e                 # edit current user
crontab -l                 # list
crontab -r                 # remove all (careful)

sudo crontab -e            # root’s crontab
sudo crontab -u alice -l
```

System-wide:

| Path | Role |
|------|------|
| `/etc/crontab` | System crontab (includes user field) |
| `/etc/cron.d/` | Drop-in cron files |
| `/etc/cron.daily/` etc. | Run-parts directories |

```bash
ls /etc/cron.*
```

---

## 4. Environment gotchas

Cron has a **minimal PATH**. Use absolute paths:

```cron
0 3 * * * /usr/bin/tar -czf /backup/etc.tgz /etc
```

Logs:

```bash
grep CRON /var/log/syslog          # Ubuntu
grep CRON /var/log/cron            # RHEL-like often
journalctl -u cron -e              # or cron.service / crond
```

Redirect output:

```cron
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

## 5. `at` — one-shot

```bash
echo "/usr/local/bin/patch.sh" | at now + 30 minutes
atq
atrm <job>
```

---

## 6. systemd timer (sketch)

`backup.service` + `backup.timer`:

```ini
# backup.timer
[Unit]
Description=Nightly backup

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer
systemctl list-timers
journalctl -u backup.service
```

---

## 7. Interview soundbite

> Cron uses five time fields; I put scripts with absolute paths and log redirects. For tighter systemd integration I use timers. Failures show up in `/var/log/cron` or `syslog` and the job’s own log file.
