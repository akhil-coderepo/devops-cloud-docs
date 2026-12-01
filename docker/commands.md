# Docker Commands Cheatsheet (Practical + Interview)

This file is the day-to-day CLI surface: images, containers, build/run, logs, exec, prune, inspect.

Official CLI reference: https://docs.docker.com/reference/cli/docker/

---

## 1. First checks

```bash
docker version          # Client + Server
docker info             # daemon config, storage driver, cgroup, proxies
docker context ls       # which engine endpoint you talk to
```

---

## 2. Images — pull, list, tag, push, remove

```bash
# Pull
docker pull nginx:1.27-alpine
docker pull python:3.12-slim

# List
docker images
docker image ls
docker image ls -a                  # include intermediate/dangling if shown by options
docker image ls --digests

# Inspect metadata
docker image inspect nginx:1.27-alpine
docker image history nginx:1.27-alpine

# Tag
docker tag nginx:1.27-alpine myregistry.local/nginx:1.27-alpine

# Push (requires docker login)
docker login
docker push myregistry.local/nginx:1.27-alpine

# Remove
docker rmi nginx:1.27-alpine
docker image rm <image_id>
```

Filter examples:

```bash
docker images --filter dangling=true
docker images --filter reference='nginx*'
```

---

## 3. Build images

```bash
docker build -t myapp:1.0 .
docker build -t myapp:1.0 -f Dockerfile.prod .
docker build --build-arg APP_VERSION=1.0.0 -t myapp:1.0.0 .
DOCKER_BUILDKIT=1 docker build -t myapp:1.0 .

# multi-platform (needs buildx)
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:1.0 --load .
```

---

## 4. Run containers (core flags)

```bash
docker run nginx:1.27-alpine
docker run --name web -d nginx:1.27-alpine
docker run --rm -it alpine:3.20 sh
```

### Critical flags

| Flag | Meaning |
|------|---------|
| `-d` | Detached (background) |
| `-it` | Interactive + TTY |
| `--name` | Container name |
| `--rm` | Remove container on exit |
| `-p host:container` | Publish ports |
| `-P` | Publish all EXPOSEd ports to ephemeral host ports |
| `-e KEY=VAL` | Environment variable |
| `--env-file .env` | Env from file |
| `-v /host:/container` | Bind mount |
| `-v volname:/container` | Named volume |
| `--mount type=...,source=...,target=...` | Explicit mount syntax |
| `--network` | Attach to network |
| `--restart unless-stopped` | Restart policy |
| `--memory`, `--cpus` | Resource limits |
| `--user` | UID/GID or user name |
| `--entrypoint` | Override ENTRYPOINT |
| `--health-cmd` | Runtime health (or rely on Dockerfile HEALTHCHECK) |
| `--read-only` | Read-only root FS |
| `--privileged` | Full host privileges (avoid unless required) |

### Port mapping examples

```bash
# host 8080 -> container 80
docker run -d --name web -p 8080:80 nginx:1.27-alpine

# localhost only on host
docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.27-alpine

# UDP
docker run -d --name dns-demo -p 5353:53/udp example/dns

# verify
curl -I http://127.0.0.1:8080
docker port web
```

### Volumes / bind mounts

```bash
docker volume create appdata
docker run -d --name db \
  -v appdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:16

# bind mount current directory (Linux/macOS/WSL)
docker run --rm -v "$PWD":/work -w /work alpine:3.20 ls -la
```

---

## 5. List / start / stop / restart / remove containers

```bash
docker ps                     # running
docker ps -a                  # all
docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}'

docker start web
docker stop web
docker restart web
docker kill web               # SIGKILL

docker rm web
docker rm -f web              # force remove running
docker container prune        # remove all stopped
```

---

## 6. Logs, exec, attach, top, stats

```bash
docker logs web
docker logs -f --tail 100 web
docker logs --since 30m web

docker exec -it web sh
docker exec -it web bash
docker exec web nginx -t

docker top web
docker stats
docker stats web
```

Copy files:

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./index.html web:/usr/share/nginx/html/index.html
```

---

## 7. Inspect & diff

```bash
docker inspect web
docker inspect --format='{{.State.Status}}' web
docker inspect --format='{{json .NetworkSettings.Networks}}' web | jq .
docker inspect --format='{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' web

docker diff web               # filesystem changes vs image
```

---

## 8. Prune & reclaim disk (safe patterns)

```bash
# show disk usage
docker system df
docker system df -v

# remove stopped containers
docker container prune -f

# remove unused networks
docker network prune -f

# remove unused volumes (DANGEROUS if unused != disposable)
docker volume prune

# remove dangling images only
docker image prune -f

# remove all unused images (not just dangling)
docker image prune -a

# nuclear option: unused containers/networks/images/build cache
docker system prune
docker system prune -a --volumes    # destructive; confirm carefully
```

Interview tip: explain difference between:

- dangling images (untagged)
- unused images (not referenced by containers)
- build cache reclaim (`docker builder prune`)

```bash
docker builder prune -af
```

---

## 9. Networks & volumes (quick commands)

Full theory → [networking.md](./networking.md)

```bash
docker network ls
docker network create appnet
docker network inspect appnet
docker network connect appnet web
docker network disconnect appnet web
docker network rm appnet

docker volume ls
docker volume inspect appdata
docker volume rm appdata
```

---

## 10. Registry login / save / load

```bash
docker login ghcr.io
docker logout

# export/import image tarball (air-gap / sharing)
docker save -o myapp.tar myapp:1.0
docker load -i myapp.tar

# container filesystem export (not a runnable image recipe)
docker export web > web-fs.tar
docker import web-fs.tar myweb:imported
```

---

## 11. Useful one-liners for troubleshooting

```bash
# which process listens on host port 8080 (Linux)
sudo ss -lptn 'sport = :8080'

# container IP on bridge
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web

# restart policy
docker update --restart unless-stopped web

# rename
docker rename web web-old
```

---

## 12. Command map: old vs modern

| Older style | Prefer |
|-------------|--------|
| `docker rm $(docker ps -aq)` | `docker container prune` / targeted rm |
| `docker-compose` binary | `docker compose` plugin |
| `docker rmi $(docker images -q)` | `docker image prune -a` with care |

---

## 13. Practice drill (do this once)

```bash
docker pull alpine:3.20
docker run --name drill -d -p 18080:80 nginx:1.27-alpine
docker ps
docker logs drill
docker exec -it drill sh -c 'ls /usr/share/nginx/html'
curl -I http://127.0.0.1:18080
docker stop drill && docker rm drill
docker image prune -f
docker system df
```
