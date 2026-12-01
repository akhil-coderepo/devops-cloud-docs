# Docker Interview Questions — Commands, Outputs

How to read each question:

1. **Answer** — understand in one read  
2. **What interviewer expects** — the point they are testing  
3. **Commands** — what you should type  
4. **Example output / outcome** — what success looks like  

Also study: [how-docker-works.md](./how-docker-works.md) and [`../trivy/`](../trivy/).

---

## 1) Container vs VM

**Answer:**  
A VM includes a full guest operating system. A container shares the host’s Linux kernel and isolates the app with namespaces and cgroups. Containers are lighter and start faster.

**Interviewer expects:** Isolation model + density/startup tradeoff.

```bash
docker run --rm alpine:3.20.3 echo hello-from-container
```

**Outcome:**

```text
hello-from-container
```

You just ran an isolated process without booting a full VM.

---

## 2) What happens on `docker run nginx`?

**Answer:**  
Docker checks for the image, pulls if missing, creates a container from image layers, adds a writable layer, attaches networking, and starts the process.

**Interviewer expects:** Pull → create → network → start story.

```bash
docker run --name web -d -p 8080:80 nginx:1.27.3-alpine
docker ps
```

**Example output:**

```text
CONTAINER ID   IMAGE                    STATUS         PORTS                  NAMES
b31c...        nginx:1.27.3-alpine      Up 5 seconds   0.0.0.0:8080->80/tcp   web
```

```bash
curl -I http://127.0.0.1:8080
```

**Outcome:** HTTP response headers from nginx.

---

## 3) What is an image layer?

**Answer:**  
An image is a stack of read-only layers (usually one per Dockerfile instruction). Containers add one writable layer on top. Unchanged layers are reused (cache + disk savings).

**Interviewer expects:** Read-only stack + writable container layer + cache.

```bash
docker image history nginx:1.27.3-alpine
```

**Example output:**

```text
IMAGE     CREATED       CREATED BY                                     SIZE
...       3 weeks ago   CMD ["nginx" "-g" "daemon off;"]             0B
...       3 weeks ago   COPY ...                                      1.5kB
...       3 weeks ago   /bin/sh -c #(nop) ADD file:... in /           21MB
```

---

## 4) Why is my container disk almost free at start but image is large?

**Answer:**  
The large image layers are shared. A new container mostly adds a small writable layer until the app writes lots of data.

```bash
docker images nginx:1.27.3-alpine
docker run -d --name web2 nginx:1.27.3-alpine
docker ps -s
```

**Outcome:** `SIZE` for container writable data is usually much smaller than image size initially.

---

## 5) Docker Engine vs containerd vs runc

**Answer:**  
`dockerd` is the Docker API/service you talk to. `containerd` manages images/containers. `runc` creates the actual Linux container.

**Interviewer expects:** You know Docker is a stack, not one magic binary.

```bash
docker version
docker info
```

**Outcome:** Client/Server versions and runtime details (containerd).

---

## 6) Why avoid `:latest`?

**Answer:**  
`:latest` can change without you noticing. Builds become non-reproducible and prod can break after a re-pull. Always pin versions (and digests in production).

**Interviewer expects:** Reproducibility + safer rollbacks.

```bash
# bad
docker pull nginx:latest

# good
docker pull nginx:1.27.3-alpine
docker image inspect nginx:1.27.3-alpine --format '{{.Id}}'
```

**Outcome:** Stable image ID for that pinned tag/digest.

---

## 7) What is a golden Docker image?

**Answer:**  
A company-approved, version-pinned, scanned base image that teams must start from. It reduces random bases and centralizes patching.

**Interviewer expects:** Standardization + security baseline story.

```dockerfile
FROM ghcr.io/my-org/golden/python:3.12.7-2026.11.01
```

```bash
trivy image ghcr.io/my-org/golden/python:3.12.7-2026.11.01
```

**Outcome:** Known CVE baseline before app deps are added.

---

## 8) ENTRYPOINT vs CMD

**Answer:**  
ENTRYPOINT is the main program. CMD is default arguments (or the command if no ENTRYPOINT). `docker run image args` replaces CMD.

**Interviewer expects:** Exact override behavior + prefer exec form.

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

```bash
docker run myapp                 # python app.py --port 8080
docker run myapp --port 9090     # python app.py --port 9090
```

---

## 9) Why exec form over shell form?

**Answer:**  
Exec form makes your app PID 1 so it receives stop signals correctly. Shell form wraps through `/bin/sh` and can ignore SIGTERM until Docker force-kills.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

```bash
docker stop web
```

**Outcome:** Graceful stop instead of always waiting for kill timeout.

---

## 10) Multi-stage build — what problem does it solve?

**Answer:**  
You need compilers to build, but you don’t want those big vulnerable tools in the final image. Multi-stage copies only the final artifact into a small runtime image.

**Interviewer expects:** Smaller attack surface + fewer CVEs (not “multiple containers”).

```dockerfile
FROM golang:1.23.4 AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app

FROM gcr.io/distroless/static:nonroot
COPY --from=builder /out/app /app
ENTRYPOINT ["/app"]
```

```bash
docker build -t myapi:1.0.0 .
docker images myapi:1.0.0
trivy image myapi:1.0.0
```

**Outcome:** Small final image; scan usually cleaner than builder image.

---

## 11) Multi-container app vs multi-stage Dockerfile

**Answer:**  
Multi-stage = one service image built in stages. Multi-container = many services (api/db/web) usually with Compose.

```bash
docker compose up -d
docker compose ps
```

**Example output:**

```text
NAME      STATUS          PORTS
api       Up              8000/tcp
db        Up (healthy)    5432/tcp
web       Up              0.0.0.0:8080->80/tcp
```

---

## 12) How do you pass environment variables?

**Answer:**  
`-e`, `--env-file`, Compose `environment`/`env_file`, or image `ENV`. Prefer secrets manager for passwords.

```bash
docker run --rm -e APP_ENV=prod -e WELCOME=hi alpine:3.20.3 sh -c 'echo $APP_ENV $WELCOME'
```

**Outcome:**

```text
prod hi
```

```bash
docker run --rm --env-file .env alpine:3.20.3 env
```

**Outcome:** Prints env vars loaded from file.

**Interviewer expects:** Multiple injection methods + secret caution (`docker inspect` can reveal ENV).

---

## 13) How do you enter a running container?

**Answer:**  
Use `docker exec` to start a new process (shell) inside the container namespaces.

```bash
docker exec -it web sh
# inside:
pwd
ls /
exit
```

**Outcome:** Interactive shell in the container.  
If distroless/no shell: use logs + debug sidecar; don’t assume shell exists.

---

## 14) `exec` vs `attach`

**Answer:**  
`exec` runs a new command. `attach` connects to the main process I/O (riskier; Ctrl+C can kill app). Prefer `exec` for debugging.

```bash
docker exec -it web sh
# not preferred day-to-day:
# docker attach web
```

---

## 15) Container exits immediately — first commands?

**Answer:**  
Check status, logs, exit code. Then debug with overridden entrypoint.

```bash
docker ps -a
docker logs web
docker inspect --format='{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}' web
docker run --rm -it --entrypoint sh myapp:1.0.0
```

**Example outcome from inspect:**

```text
1 false 
```

Exit code `1` usually means app/config error; check logs next.

---

## 16) Exit code 137

**Answer:**  
Often killed by SIGKILL (128+9). Common cause: out-of-memory.

```bash
docker inspect --format='{{.State.OOMKilled}}' api
docker stats api
```

**Outcome:** `true` means OOM; raise memory limit or fix leak.

```bash
docker run -d --name api --memory=512m myapp:1.0.0
```

---

## 17) Named volume vs bind mount vs anonymous volume

**Answer:**  
Named volume = Docker-managed persistence (good for DB). Bind mount = host folder mapped in (good for dev code). Anonymous volume = unnamed, easy to forget/orphan.

**Interviewer expects:** Persistence choice + when each is appropriate.

```bash
docker volume create pgdata
docker run -d --name db -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16.4
docker volume inspect pgdata
```

**Outcome:** Volume exists; DB files persist after container removal (unless volume deleted).

```bash
docker rm -f db
docker run -d --name db2 -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16.4
```

**Outcome:** Data still there because volume persisted.

---

## 18) Data disappeared after `docker rm` — why?

**Answer:**  
Data was in container writable layer (or you used `docker rm -v` / `compose down -v`). Put important data on named volumes.

```bash
docker compose down      # keeps named volumes
docker compose down -v   # DELETES named volumes declared in compose
```

---

## 19) UID permission denied on bind mount

**Answer:**  
Container user ID doesn’t own the host folder. Align UIDs/ownership or run with matching `--user`.

```bash
docker run --rm -v "$PWD/data:/data" -w /data alpine:3.20.3 touch testfile
ls -l data
```

**Outcome:** File appears on host; if permission denied, fix ownership (`chown`) or user.

---

## 20) How does persistence survive reboot?

**Answer:**  
Images and volumes live on disk under Docker’s data root. After reboot, daemon starts (if enabled), volumes still exist, containers restart according to restart policy.

```bash
sudo systemctl is-enabled docker
docker update --restart unless-stopped web
```

---

## 21) Port mapping explained

**Answer:**  
`-p 8080:80` means host port 8080 forwards to container port 80. Containers talking to each other on the same network use the **container port**, not the host port.

```bash
docker run -d --name web -p 8080:80 nginx:1.27.3-alpine
docker port web
curl -I http://127.0.0.1:8080
```

**Example output:**

```text
80/tcp -> 0.0.0.0:8080
HTTP/1.1 200 OK
```

---

## 22) Why can’t service A resolve service B?

**Answer:**  
Usually not on the same user-defined network, wrong name, or using default bridge without DNS. Also check app listens on `0.0.0.0`.

```bash
docker network create appnet
docker run -d --name redis --network appnet redis:7.4.1
docker run --rm --network appnet alpine:3.20.3 sh -c 'nslookup redis && ping -c 1 redis'
```

**Outcome:** DNS resolves `redis` to a container IP; ping succeeds.

---

## 23) Default bridge vs user-defined bridge

**Answer:**  
User-defined bridges give automatic DNS by container name and cleaner isolation. Use them for real apps.

```bash
docker network ls
docker network create frontend
docker network create backend
```

---

## 24) Host networking tradeoff

**Answer:**  
Container shares host network namespace. Simple/fast, but less isolation and port conflicts with host.

```bash
# Linux
docker run --rm --network host nginx:1.27.3-alpine
```

**Outcome:** nginx binds host ports directly; `-p` not needed.

---

## 25) Frontend/backend network design

**Answer:**  
Put nginx+api on `frontend`, api+db on `backend`. Don’t publish DB ports publicly.

```bash
docker network create frontend
docker network create backend
# api attached to both; db only backend; web only frontend
```

**Interviewer expects:** Least-privilege network thinking.

---

## 26) EXPOSE vs publish

**Answer:**  
`EXPOSE` documents ports. It does not publish them. Publishing needs `-p`/`-P` or Compose `ports:`.

```dockerfile
EXPOSE 8080
```

```bash
docker run -d --name api -p 8080:8080 myapp:1.0.0
```

---

## 27) Copy files in/out

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf
docker cp ./index.html web:/usr/share/nginx/html/index.html
```

**Outcome:** File transferred between host and container filesystem.

---

## 28) Logs and disk fill

```bash
docker logs --tail 100 -f api
```

**Outcome:** Streams container stdout/stderr.

Prevent huge log files via daemon.json rotation (`max-size`, `max-file`).

---

## 29) Prune safely

```bash
docker system df
docker container prune -f
docker image prune -f
```

**Outcome:** Reclaims space from stopped containers/dangling images.  
Be careful with `volume prune` and `system prune -a --volumes` (data loss risk).

---

## 30) Resource limits

```bash
docker run -d --name api --memory=512m --cpus=1.0 myapp:1.0.0
docker stats api
```

**Example output:**

```text
CONTAINER   CPU %   MEM USAGE / LIMIT
api         2.10%   110MiB / 512MiB
```

**Interviewer expects:** You can both set and verify limits.

---

## 31) Why is `docker` group dangerous?

**Answer:**  
Access to docker.sock lets you mount the host filesystem and run privileged containers — effectively root on the host.

```bash
groups
ls -l /var/run/docker.sock
```

**Outcome:** Socket is root:docker; membership is powerful.

---

## 32) Hardening checklist (recite)

Non-root user, minimal/pinned base, multi-stage, no secrets in image, drop capabilities, no privileged, read-only FS when possible, don’t mount docker.sock, scan with Trivy, publish least ports.

```bash
trivy image --severity HIGH,CRITICAL myapp:1.0.0
```

---

## 33) Compose depends_on race

**Answer:**  
`depends_on` starts order only. App can still crash if DB isn’t ready. Use healthchecks + `service_healthy` and app retries.

```yaml
depends_on:
  db:
    condition: service_healthy
```

```bash
docker compose up -d
docker compose ps
```

**Outcome:** API starts after DB healthcheck passes.

---

## 34) Compose localhost mistake

**Answer:**  
From `api` container, database host is service name `db`, not `localhost`. `localhost` means the api container itself.

```bash
docker compose exec api sh -c 'nc -zv db 5432'
```

**Outcome:** Connection to `db:5432` succeeds on the Compose network.

---

## 35) Save/load air-gapped

```bash
docker save -o myapp_1.0.0.tar myapp:1.0.0
docker load -i myapp_1.0.0.tar
```

**Outcome:** Image imported on the offline machine with same tag.

---

## 36) Build cache busted every time

**Answer:**  
You copied full source before installing dependencies. Copy lockfiles, install, then copy source.

```bash
DOCKER_BUILDKIT=1 docker build -t myapp:1.0.0 .
```

**Outcome:** Faster rebuilds when only app code changes.

---

## 37) Secret in image history

**Answer:**  
Even if deleted later, earlier layers can still contain the secret. Use BuildKit secrets / multi-stage / runtime secret injection.

```bash
docker image history myapp:1.0.0
```

---

## 38) OverlayFS / storage driver

**Answer:**  
OverlayFS implements layered filesystems for images/containers. Modern Linux Docker usually uses `overlay2`.

```bash
docker info | grep -i 'Storage Driver'
```

**Example output:**

```text
Storage Driver: overlay2
```

---

## 39) Healthcheck meaning

**Answer:**  
Docker runs a check command and marks container healthy/unhealthy. Compose can wait on healthy status. Different from Kubernetes probes, same idea.

```bash
docker inspect --format='{{json .State.Health}}' web
```

---

## 40) When move from Compose to Kubernetes?

**Answer:**  
When you need multi-node HA, richer scheduling, rolling updates at scale, autoscaling, stronger multi-team isolation. Compose remains excellent for local/dev and small hosts.

---

## 41) Map Docker to Kubernetes (interview bridge)

| Docker | Kubernetes |
|--------|------------|
| Image | Image |
| Container | Container in a Pod |
| Run/restart | Deployment |
| Ports | Service/Ingress |
| Volume | Volume/PVC |
| Env | ConfigMap/Secret |
| Private networks | NetworkPolicy + ClusterIP |
| Compose file | Manifests/Helm |

---

## 42) How do you scan for vulnerabilities?

**Answer:**  
Build pinned image, scan with Trivy, fix, rebuild, rescan, push only if gate passes.

```bash
docker build -t myapp:1.4.2 .
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.2
```

**Outcome:** Exit `0` = no HIGH/CRITICAL; exit `1` = fail pipeline.  
Full guide: [`../trivy/`](../trivy/).

---

## 43) Image has CRITICAL CVE — what now?

**Answer:**  
Read fixed version, bump base/deps or remove package, rebuild new tag, rescan, deploy new digest. Don’t patch prod with `docker exec apt-get`.

```bash
trivy image --severity CRITICAL myapp:1.4.2
docker build -t myapp:1.4.3 .
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.3
```

---

## 44) VPN breaks container networking

**Answer:**  
Often Docker bridge subnet overlaps VPN routes (or MTU issues). Create networks with non-overlapping subnets.

```bash
docker network create --subnet 10.30.0.0/16 corpnet
```

---

## 45) Published port but connection refused

**Checklist:** container running? correct container port? app listening on `0.0.0.0`? bound only to `127.0.0.1`? host firewall?

```bash
docker ps
docker port web
docker logs web
curl -v http://127.0.0.1:8080
```

---

## 46) `docker compose down -v` danger

**Answer:**  
Deletes named volumes and can wipe database data. Use only when you intentionally want a clean slate.

---

## 47) Rootless Docker

**Answer:**  
Engine runs as non-root user. Safer on shared laptops; some features/limits differ. Know it exists for security discussions.

---

## 48) Windows Desktop vs Linux Engine

**Answer:**  
Desktop+WSL2 is for developer machines. Servers use Docker Engine on Linux. Cloud interviews mostly expect Linux containers.

```powershell
docker version
wsl -l -v
```

---

## 49) DinD vs docker.sock vs Kaniko

**Answer:**  
Docker-in-Docker needs privileged often. Socket mount is powerful/risky. Kaniko/buildah can build in CI without depending on privileged docker.sock.

**Interviewer expects:** Supply-chain/CI security awareness.

---

## 50) Full “explain Docker” speech (60 seconds)

> Docker packages apps as images made of read-only layers. A container is a running instance with a writable layer. We pin versions, use golden bases, and multi-stage builds to keep runtime small. Data that must survive goes into volumes. Services talk on user-defined networks; `-p` publishes to the host. We debug with logs/exec/inspect. We scan every image with Trivy, fix CVEs, rebuild, and only then push.

---

# Hands-on command sheet (memorize)

```bash
# build & run
docker build -t myapp:1.0.0 .
docker run -d --name api -p 8080:8080 --env-file .env -v data:/data --network appnet myapp:1.0.0

# debug
docker ps -a
docker logs -f api
docker exec -it api sh
docker inspect api

# storage/network
docker volume ls
docker network ls
docker port api

# cleanup
docker system df
docker image prune -f

# security
trivy image --severity HIGH,CRITICAL myapp:1.0.0
```

---

## Additional advanced scenarios

### 51) tmpfs vs volume?

**Answer:**  
tmpfs is memory-backed and dies with container (good for secrets/temp). Volumes persist on disk.

```bash
docker run --rm --tmpfs /tmp:rw,size=64m alpine:3.20.3 df -h /tmp
```

---

### 52) BuildKit secrets — why not ARG?

**Answer:**  
ARG/ENV can remain in image history. BuildKit `--secret` mounts secrets only during build.

---

### 53) How do you harden a running container?

**Answer:**  
Non-root, `--read-only`, `--cap-drop ALL`, `no-new-privileges`, resource limits, no docker.sock, least ports.

Details: [security-hardening.md](./security-hardening.md)

---

### 54) Backup a named volume without stopping knowledge?

**Answer:**  
Prefer app-consistent dumps for DBs; for files use a helper container tar of the volume. Document RPO/RTO.

Details: [volumes-and-persistence.md](./volumes-and-persistence.md)

---

### 55) init/`tini` — why?

**Answer:**  
Proper init as PID 1 reaps zombies and forwards signals when app isn’t a perfect PID 1.

---

# Coverage checklist

- [ ] Layers / writable layer / cache  
- [ ] Golden image + pin versions (no `:latest`)  
- [ ] Multi-stage vs multi-container  
- [ ] ENV / env-file / secrets caution  
- [ ] exec/logs/inspect/cp  
- [ ] Volumes / bind mounts / tmpfs / backup  
- [ ] Networks / DNS / port mapping  
- [ ] Compose healthchecks  
- [ ] Resource limits / OOM 137  
- [ ] Runtime hardening flags  
- [ ] BuildKit secrets  
- [ ] Security + Trivy fix loop  

Related:

- [how-docker-works.md](./how-docker-works.md)  
- [volumes-and-persistence.md](./volumes-and-persistence.md)  
- [security-hardening.md](./security-hardening.md)  
- [commands.md](./commands.md)  
- [networking.md](./networking.md)  
- [docker-compose.md](./docker-compose.md)  
- [troubleshooting.md](./troubleshooting.md)  
- [`../trivy/`](../trivy/)  
