# Backup & Restore — tar, gzip, rsync

Practical backup commands DevOps interviews expect, plus restore confidence checks.

---

## 1. What to back up (typical)

| Data | Examples |
|------|----------|
| Config | `/etc` |
| App | `/opt/app`, `/var/www` |
| State | `/var/lib/<service>` (careful: DBs prefer native dump) |
| User | `/home` |
| Secrets | separate secure store — not plain tarball in S3 without encryption |

Databases: use `pg_dump` / `mysqldump` / vendor tools, not only file copy of live DB files.

---

## 2. `tar` + compression

```bash
# Create
sudo tar -czf /backup/etc-$(date +%F).tgz -C / etc
sudo tar -czf app.tgz /opt/app

# List
tar -tzf app.tgz | head

# Extract
sudo tar -xzf /backup/etc-2026-12-01.tgz -C /restore/

# gzip single file
gzip -k file.log
gunzip file.log.gz
```

Flags: `c` create, `x` extract, `t` list, `z` gzip, `f` file, `v` verbose, `C` change dir.

---

## 3. `rsync` — incremental sync

```bash
# Local
rsync -aHAX --info=progress2 /var/www/ /backup/www/

# Remote over SSH
rsync -az -e ssh /var/www/ user@backuphost:/data/www/
rsync -az -e "ssh -i key.pem" ./dist/ ubuntu@host:/var/www/app/

# Mirror (delete extras on destination — careful)
rsync -a --delete /src/ /dst/
```

Common flags: `-a` archive, `-z` compress, `-v` verbose, `-n` dry-run, `--delete` mirror.

```bash
rsync -an --delete /src/ /dst/     # dry-run first
```

---

## 4. Cron + retention sketch

```bash
#!/usr/bin/env bash
set -euo pipefail
DEST=/backup
mkdir -p "$DEST"
tar -czf "$DEST/etc-$(date +%F).tgz" -C / etc
find "$DEST" -name 'etc-*.tgz' -mtime +14 -delete
```

Schedule: [cron-and-scheduling.md](./cron-and-scheduling.md).

---

## 5. Restore drill (say it in interviews)

1. Restore to a **side path** first (`/restore/...`), not blind overwrite  
2. Compare (`diff`, `rsync -n`)  
3. Stop service if replacing live data  
4. Place files + fix ownership (`chown`) + SELinux `restorecon` if needed  
5. Start service + health check  

```bash
sudo mkdir -p /restore
sudo tar -xzf etc-2026-12-01.tgz -C /restore
sudo rsync -a /restore/etc/nginx/ /etc/nginx/
sudo systemctl reload nginx
```

---

## 6. Cloud notes

- Snapshot disks (EBS / Azure Disk / GCP PD) for whole-volume rollback  
- Object storage (`aws s3 cp` / `az storage`) for tarball offsite  
- Versioning + encryption on the bucket  

---

## 7. Interview soundbite

> I use `tar` for point-in-time archives and `rsync` for efficient sync over SSH. Restores are tested to a side directory with ownership and service reload. Databases get logical dumps; disks get snapshots in cloud.
