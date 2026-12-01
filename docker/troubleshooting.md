# Docker Troubleshooting & Debugging

Systematic debugging for install, run, networking, permissions, disk, and registries.

---

## 1. Debug loop (use every time)

1. **Reproduce** with the smallest command.
2. **Check daemon**: `docker info` / `systemctl status docker`.
3. **Check object state**: `docker ps -a`, `docker images`.
4. **Read logs**: `docker logs`, daemon journal.
5. **Inspect config**: `docker inspect`.
6. **Test network**: `docker port`, curl from host + from another container.
7. **Change one variable** (port, network, env, mount) and retest.

---

## 2. Daemon / install problems

### Docker daemon not running

```bash
# Linux
sudo systemctl status docker --no-pager
sudo journalctl -u docker -e --no-pager
sudo systemctl restart docker

# Windows
# Start Docker Desktop; wait until Engine running
docker version
```

### Client works, Server missing

Means CLI is installed but cannot talk to engine (Desktop stopped, wrong context, socket permissions).

```bash
docker context ls
ls -l /var/run/docker.sock
groups   # expect docker group membership
```

### Permission denied on docker.sock

```
Got permission denied while trying to connect to the Docker daemon socket
```

Fix:

```bash
sudo usermod -aG docker $USER
newgrp docker
# or re-login
```

Do **not** `chmod 666` the socket in real environments.

---

## 3. Image pull failures

| Error pattern | Cause | Fix |
|---------------|-------|-----|
| timeout / i/o | network, proxy, DNS | proxy settings; try another network |
| denied / unauthorized | private registry auth | `docker login` |
| not found | wrong tag/name | verify tag on registry UI |
| TLS / certificate | corporate SSL inspection | trust corporate CA / IT exception |
| toomanyrequests | Hub rate limit | login; mirror; reduce pulls |

```bash
docker pull nginx:1.27-alpine
docker info | grep -i proxy
```

---

## 4. Container exits immediately

```bash
docker ps -a
docker logs <container>
docker inspect --format='{{.State.Status}} {{.State.ExitCode}} {{.State.Error}}' <container>
```

Common causes:

- App crashed (bad config, missing env)
- CMD/ENTRYPOINT wrong
- Foreground process missing (daemonized process exits → container exits)
- Dependency not ready (DB not up)

Pattern for services: keep PID 1 in foreground (`nginx -g 'daemon off;'`, `postgres` official image already does this).

---

## 5. Port mapping issues

### Port already allocated

```bash
docker ps
sudo ss -lptn 'sport = :8080'    # Linux
# Windows PowerShell:
# Get-NetTCPConnection -LocalPort 8080
```

Choose another host port: `-p 8081:80`.

### Published but connection refused

Checklist:

1. App listens on `0.0.0.0`, not only `127.0.0.1` **inside** container.
2. Container port is correct (`8080:8000` vs `8080:80`).
3. Container still running (`docker ps`).
4. Host firewall / antivirus.
5. You bound to `127.0.0.1` but testing from another machine.

```bash
docker port web
docker exec web sh -c 'wget -qO- 127.0.0.1:80 | head'
curl -v http://127.0.0.1:8080
```

---

## 6. Volume / bind-mount problems

| Symptom | Cause | Fix |
|---------|-------|-----|
| Files missing in container | wrong path / relative path | use absolute host path |
| Permission denied in container | UID mismatch | align USER/uid or chown |
| Empty mount on Windows | path not shared / use WSL paths | put project in WSL `~`; enable file sharing |
| SELinux deny (RHEL) | context | `:Z` or `:z` on volume |

```bash
docker inspect -f '{{json .Mounts}}' web | jq .
```

---

## 7. Networking between containers

```bash
docker network ls
docker inspect <container> | jq '.[0].NetworkSettings.Networks'
docker exec api ping -c 2 db
docker exec api nslookup db
```

Remember:

- Same user-defined network required for DNS names.
- Use **service/container name + container port**.
- `localhost` is wrong for talking to sibling containers.

---

## 8. Disk full / no space left

```bash
df -h
docker system df
docker system df -v
```

Safe progressive cleanup:

```bash
docker container prune -f
docker image prune -f
docker builder prune -f
# only if you understand data loss:
# docker volume prune
# docker system prune -a
```

Move data-root if disk is structurally too small (`daemon.json` → `data-root`).

---

## 9. Resource limits / OOM kills

```bash
docker stats
docker inspect -f '{{.State.OOMKilled}}' web
```

Set limits:

```bash
docker run -d --memory=512m --cpus=1.0 --name api myapi:1.0
```

Symptoms: container restarts, exit 137 (SIGKILL often OOM-related).

---

## 10. Debugging interactive techniques

```bash
# shell into running container
docker exec -it web sh

# override entrypoint for broken image
docker run --rm -it --entrypoint sh myapp:1.0

# compare filesystem changes
docker diff web

# copy configs out
docker cp web:/etc/nginx/nginx.conf .
```

Useful debug image on a network:

```bash
docker run --rm -it --network container:web nicolaka/netshoot
```

---

## 11. Compose-specific debugging

```bash
docker compose ps
docker compose logs -f
docker compose config
docker compose exec api env
```

If `depends_on` “worked” but app still fails: dependency accepted TCP before it was ready → add healthchecks.

---

## 12. Windows Desktop specific

- Engine not starting → WSL2 / Virtual Machine Platform / BIOS virtualization.
- Works in PowerShell, not WSL → enable WSL Integration.
- Bind mounts flaky → develop inside WSL filesystem, not `/mnt/c/...` when possible.

```powershell
wsl -l -v
wsl --update
```

---

## 13. Logging & observability quick wins

```bash
docker logs -f --tail 200 api
docker events
```

Daemon.json log rotation (prevent disk fill):

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

---

## 14. Incident cheat-sheet

| Priority check | Command |
|----------------|---------|
| Is engine up? | `docker info` |
| Is container up? | `docker ps -a` |
| Why exited? | `docker logs` + inspect ExitCode |
| Port published? | `docker port` / `docker ps` |
| Can peers resolve? | `nslookup` / `ping` on network |
| Disk pressure? | `docker system df` + `df -h` |
| Permissions? | groups, mount UIDs, socket mode |

---

## 15. Practice scenarios (do these)

1. Start nginx published on `127.0.0.1:18080` and prove external LAN cannot reach it.
2. Two containers on `appnet`; break DNS by putting one on default bridge; fix it.
3. Fill disk with dangling images; reclaim with prune and record freed space.
4. Break an app with wrong `CMD`; fix using logs + `docker run --entrypoint`.
