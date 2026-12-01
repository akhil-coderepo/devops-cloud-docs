# Linux Folder Structure (FHS) & Where Things Live

Linux follows the **Filesystem Hierarchy Standard (FHS)**. Paths are predictable across distros — interview gold.

---

## 1. Top-level map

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

## 2. Paths you must know (DevOps)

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

## 3. Logging locations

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

Deep dive: [logs-and-troubleshooting.md](./logs-and-troubleshooting.md).

---

## 4. `/tmp` vs `/var/tmp` vs `/var/cache`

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

## 5. Useful exploration commands

```bash
ls /
ls /var/log
du -sh /var/log/* 2>/dev/null | sort -h
readlink -f /bin/bash
find /etc -name '*ssh*' 2>/dev/null
```

---

## 6. Interview soundbite

> `/etc` is config, `/var/log` is logs, `/tmp` is temporary, `/home` is users, `/usr` is programs, `/var/lib` is service state. On systemd hosts I also use `journalctl` under `/var/log/journal`.
