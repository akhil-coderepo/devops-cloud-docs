# Docker Volumes & Persistence (Full Guide)

---

## 1. Why persistence is separate from images

Images are **immutable templates**. Containers are disposable.  
Anything that must survive `docker rm` belongs in:

- **Named volumes**
- **Bind mounts**
- External storage (EBS/Azure Disk/NFS) mounted in

```bash
docker volume create pgdata
docker run -d --name db \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16.4
```

---

## 2. Types compared

| Type | Command shape | Survives container delete? | Best for |
|------|---------------|----------------------------|----------|
| Named volume | `-v pgdata:/var/lib/postgresql/data` | Yes (until volume rm) | Databases, durable app data |
| Bind mount | `-v /host/path:/container/path` | Yes (host path) | Dev source, config files |
| Anonymous volume | `-v /var/lib/postgresql/data` | Yes but hard to track | Avoid for important data |
| tmpfs | `--tmpfs /tmp` | No (memory) | Sensitive temp files |

```bash
docker run --rm --tmpfs /cache:rw,size=64m alpine:3.20.3 df -h /cache
```

---

## 3. `--mount` vs `-v`

```bash
docker run --rm \
  --mount type=volume,source=pgdata,target=/var/lib/postgresql/data \
  postgres:16.4
```

```bash
docker run --rm \
  --mount type=bind,source=$PWD/config,target=/etc/app,readonly \
  myapp:1.0
```

Prefer `--mount` in scripts for clarity (`readonly`, `bind-propagation`, etc.).

---

## 4. Backup & restore named volumes

```bash
# backup
docker run --rm -v pgdata:/data -v $PWD:/backup alpine:3.20.3 \
  tar czf /backup/pgdata-backup.tgz -C /data .

# restore
docker run --rm -v pgdata:/data -v $PWD:/backup alpine:3.20.3 \
  tar xzf /backup/pgdata-backup.tgz -C /data
```

For Postgres, prefer `pg_dump` for logical consistency.

---

## 5. Permissions / UIDs

If container runs as UID 10001 but bind mount is root-owned → permission denied.

```bash
docker run --rm -v $PWD/data:/data -u 10001 alpine:3.20.3 touch /data/x
# fix host ownership or align USER
```

SELinux hosts may need `:Z` / `:z` on mounts.

---

## 6. Compose volumes

```yaml
services:
  db:
    image: postgres:16.4
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

```bash
docker compose down      # keeps volumes
docker compose down -v   # DELETES volumes
```

---

## 7. Interview soundbite

> Containers are ephemeral; durable state goes to named volumes or external disks. Bind mounts are for dev/config. Never put critical DB files only in the writable container layer.
