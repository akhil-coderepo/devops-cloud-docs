# systemd & Services (DevOps Deep Dive)

`systemd` is **PID 1** on modern Linux. Almost every “is the app up?” interview answer goes through `systemctl` + `journalctl`.

---

## 1. Core ideas

| Concept | Meaning |
|---------|---------|
| Unit | Object systemd manages (`.service`, `.socket`, `.timer`, `.mount`, `.target`) |
| Target | Group of units (like runlevels): `multi-user.target`, `graphical.target` |
| Dependency | `Requires=`, `Wants=`, `After=`, `Before=` |
| Journal | Central logs via `journalctl` |

```bash
systemctl get-default
ls /lib/systemd/system /etc/systemd/system 2>/dev/null | head
```

---

## 2. Everyday service commands

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx          # config reload if supported
sudo systemctl enable nginx          # start at boot
sudo systemctl disable nginx
sudo systemctl enable --now nginx    # enable + start
sudo systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --type=service --state=running
systemctl list-units --failed
sudo systemctl daemon-reload         # after editing unit files
sudo systemctl reset-failed
```

---

## 3. Read logs for a service

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err
journalctl -b                        # this boot
journalctl -xe                       # last errors with context
```

---

## 4. Unit file anatomy (minimal service)

Path priorities:

1. `/etc/systemd/system/` — admin overrides (wins)  
2. `/usr/lib/systemd/system/` or `/lib/systemd/system/` — package defaults  

Example `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My App
After=network.target

[Service]
Type=simple
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/myapp --config /etc/myapp/config.yaml
Restart=on-failure
RestartSec=5
Environment=ENV=prod

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
```

**Override without editing vendor file:**

```bash
sudo systemctl edit nginx
# creates /etc/systemd/system/nginx.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

---

## 5. Service types (interview)

| Type | Meaning |
|------|---------|
| `simple` | Main process is `ExecStart` (default for many apps) |
| `forking` | Classic daemon double-fork; use `PIDFile=` |
| `oneshot` | Runs and exits (often with `RemainAfterExit=yes`) |
| `notify` | App signals readiness to systemd |

---

## 6. Targets & boot

```bash
systemctl list-units --type=target
systemctl get-default
sudo systemctl set-default multi-user.target
# Rescue / emergency (break-glass)
# systemctl isolate rescue.target
```

Legacy runlevel mapping (awareness): 3 ≈ multi-user, 5 ≈ graphical.

---

## 7. Timers (cron alternative)

```bash
systemctl list-timers --all
# Example: logrotate.timer, apt-daily.timer
systemctl status logrotate.timer
systemctl cat logrotate.timer
```

See also [cron-and-scheduling.md](./cron-and-scheduling.md).

---

## 8. Sockets & socket activation (awareness)

```bash
systemctl list-sockets
# Service can start on first connection
```

---

## 9. Troubleshooting pattern

1. `systemctl status <unit>` — active? exit code?  
2. `journalctl -u <unit> -e` — why it died  
3. `systemctl cat <unit>` — which ExecStart?  
4. `ss -tlnp` — is the port up?  
5. Fix config → `daemon-reload` if unit changed → `restart`/`reload`  

```bash
systemctl show nginx -p MainPID -p ActiveState -p FragmentPath
```

---

## 10. Interview soundbite

> systemd manages services with unit files; I use `systemctl` for lifecycle and `journalctl -u` for logs. Custom apps get a `.service` under `/etc/systemd/system`, `daemon-reload`, then `enable --now`. Prefer `systemctl edit` for overrides so package upgrades don’t wipe changes.
