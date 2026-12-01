# Docker Interview Questions — Complete Scenario Bank

Use this after finishing the other Docker docs in this folder.  
Level: **mid → senior DevOps / SRE / Cloud / Platform Engineer**.

Format: **scenario first**, then a strong answer you can speak in interviews.  
Goal: cover **every** Docker surface interviewers commonly test — not just one concept.

---

## How to practice

1. Cover the question with your hand and answer out loud in 60–90 seconds.  
2. Then read the answer and note gaps.  
3. Tie every answer to a command you would actually run (`logs`, `inspect`, `exec`, `compose config`, etc.).

---

# PART 1 — Architecture & isolation

### 1) Scenario: “Explain containers vs VMs to a hiring manager who is not deeply technical.”

**Answer:**  
VMs package a full guest OS on virtual hardware. Containers package an app + dependencies and share the **host kernel**. Isolation comes from Linux **namespaces** (what you can see) and **cgroups** (how much CPU/RAM you get). Containers start in seconds and pack denser; VMs isolate kernels/OS versions more strongly.

### 2) Scenario: “Walk me through what happens when you run `docker run nginx`.”

**Answer:**  
CLI talks to `dockerd` → image pulled if missing → containerd prepares the bundle → `runc` creates namespaces/cgroups and starts the process → networking attaches to a bridge → ports published if requested → writable container layer created on top of image layers. PID 1 inside is nginx (or entrypoint).

### 3) Scenario: “Image is 800MB but a new container barely uses extra disk at start. Why?”

**Answer:**  
Image layers are shared read-only. A container only adds a thin writable layer (copy-on-write). Disk grows when the app writes files into the container filesystem (not into volumes).

### 4) Scenario: “What’s the difference between Docker Engine, containerd, and runc?”

**Answer:**  
`dockerd` = Docker API/UX. `containerd` = image + container lifecycle supervision. `runc` = OCI runtime that actually creates the container. Docker is a product stack on top of OCI building blocks.

### 5) Scenario: “Why can a Linux container not run a Windows kernel binary (and vice versa)?”

**Answer:**  
Containers share the host kernel. You need matching kernel family (Linux on Linux; Windows containers on Windows). On Docker Desktop, “Linux containers” run via a Linux VM/WSL2.

---

# PART 2 — Images, registries, tagging, layers

### 6) Scenario: “Prod pulled `myapp:latest` overnight and broke. What went wrong and how do you prevent it?”

**Answer:**  
`latest` is mutable. Someone pushed a new digest to the same tag. Prevent with immutable tags (`1.4.2`, `sha-<git>`), deploy by **digest**, pin bases, and promote artifacts through environments instead of rebuilding differently per env.

### 7) Scenario: “Show how you verify exactly which bits are running in prod.”

**Answer:**  
`docker image inspect --format='{{index .RepoDigests 0}}' myapp:1.4.2` or record digest at deploy time. Prefer registry digests (`image@sha256:...`) in Compose/K8s manifests.

### 8) Scenario: “CI builds are slow every commit even when only app code changed. Diagnose.”

**Answer:**  
Dockerfile order likely copies all source before dependency install, busting cache. Fix: copy lockfiles → install → copy source last. Enable BuildKit, use `.dockerignore`, and cache mounts for package managers.

### 9) Scenario: “How do you move an image to an air-gapped datacenter?”

**Answer:**  
`docker save -o app.tar myapp:1.4.2` then `docker load -i app.tar` on target (or use registry mirroring/offline Harbor). Prefer saving the exact digest used in prod.

### 10) Scenario: “Explain dangling vs unused images, and a safe cleanup order.”

**Answer:**  
Dangling = untagged intermediate leftovers. Unused = not referenced by a container. Safe order: `docker system df` → `container prune` → `image prune` (dangling) → careful `image prune -a` → `builder prune`. Never blindly `volume prune` in prod.

### 11) Scenario: “Hub rate limit (`toomanyrequests`) in CI. Options?”

**Answer:**  
Authenticate pulls, use a pull-through cache/mirror, pin internal base images in your registry (ECR/ACR/GHCR/Harbor), reduce rebuild frequency, and cache layers in CI.

---

# PART 3 — Dockerfile, ENTRYPOINT/CMD, build args, multi-stage

### 12) Scenario: “Whiteboard a production Dockerfile for a Go API.”

**Answer points:**  
Multi-stage: `golang` builder compiles static binary → distroless/alpine/scratch runtime copies binary only → non-root user → `EXPOSE` → exec-form `ENTRYPOINT` → HEALTHCHECK optional → no secrets in layers → pinned base tags.

### 13) Scenario: “`docker run myimg foo` doesn’t do what you expect. How do ENTRYPOINT/CMD interact?”

**Answer:**  
Exec-form `ENTRYPOINT ["app"]` + `CMD ["--help"]` means `foo` replaces CMD args → `app foo`. If ENTRYPOINT is shell-form, arg behavior and signals get messy. `--entrypoint` overrides ENTRYPOINT entirely.

### 14) Scenario: “Why prefer exec form over shell form?”

**Answer:**  
Exec form makes your app PID 1 (better signals). Shell form wraps in `/bin/sh -c`, which may not forward SIGTERM → slow/forced kills on `docker stop`.

### 15) Scenario: “What’s the difference between `ARG` and `ENV`?”

**Answer:**  
`ARG` = build-time only (unless you copy into `ENV`). `ENV` persists into the image and container runtime. Don’t put secrets in either; they can leak via history/inspect.

### 16) Scenario: “You deleted a secret file in a later Dockerfile layer. Is it gone?”

**Answer:**  
Not from image history. Earlier layers still contain it. Use multi-stage (secret only in builder), BuildKit `--secret`, or inject at runtime.

### 17) Scenario: “When is `ADD` acceptable vs `COPY`?”

**Answer:**  
Default to `COPY`. Use `ADD` only when you intentionally need auto-extract of local tar (and even then many teams still prefer explicit `RUN tar`).

### 18) Scenario: “What belongs in `.dockerignore` and why does it matter?”

**Answer:**  
`.git`, `node_modules`, local venvs, docs, `.env`, IDE files. Smaller context = faster builds + less secret/context leakage into the daemon.

---

# PART 4 — Running containers, exec, logs, lifecycle

### 19) Scenario: “App container exits immediately. Your first 5 commands?”

**Answer:**  
1) `docker ps -a`  
2) `docker logs <id>`  
3) `docker inspect` ExitCode/OOMKilled/Error  
4) `docker run --rm -it --entrypoint sh image` to debug  
5) Recreate with corrected env/cmd/ports

### 20) Scenario: “How do you get a shell inside a running container? What if there’s no shell?”

**Answer:**  
`docker exec -it <name> sh` or `bash`. Distroless/scratch often have **no shell** — debug with ephemeral sidecar on the same network/pid (`nicolaka/netshoot`), or copy binaries, or use `docker cp` + logs/metrics. Don’t assume `exec` always works.

### 21) Scenario: “Difference between `docker attach` and `docker exec`?”

**Answer:**  
`attach` connects to PID 1 stdio (risky; Ctrl+C can signal the app). `exec` starts a **new** process in the same namespaces — preferred for debugging.

### 22) Scenario: “How do you copy files in/out of a container?”

**Answer:**  
`docker cp container:/path ./local` and reverse. For ongoing data, use volumes/bind mounts instead of cp.

### 23) Scenario: “Explain `docker stop` vs `docker kill` vs restart policies.”

**Answer:**  
`stop` = SIGTERM then grace then SIGKILL. `kill` = immediate SIGKILL by default. Restart policies (`no`, `on-failure`, `always`, `unless-stopped`) control daemon auto-restart behavior after exit.

### 24) Scenario: “Exit code 137 in on-call. What do you check?”

**Answer:**  
Often SIGKILL from OOM. `docker inspect` → `OOMKilled`, `docker stats`, memory limits, app leaks. Also stop-timeout kills.

### 25) Scenario: “How do you follow logs and avoid disk fill from logs?”

**Answer:**  
`docker logs -f --tail 200`. Configure `json-file` rotation in `daemon.json` (`max-size`, `max-file`) or use central logging drivers.

---

# PART 5 — Environment variables & configuration

### 26) Scenario: “List every common way to pass configuration into a container.”

**Answer:**  
`-e KEY=VAL`, `--env-file`, Compose `environment` / `env_file`, image `ENV`, runtime secrets/files mounted as volumes, command-line args, config files bind-mounted, orchestrator ConfigMap/Secret (conceptually). Prefer 12-factor: config via env, secrets via secret store.

### 27) Scenario: “`.env` works on your laptop Compose but not in CI. Why?”

**Answer:**  
Compose auto-reads `.env` from project directory for interpolation. CI may run from another cwd, missing file, or expects differently named secrets. Run `docker compose config` to see resolved YAML.

### 28) Scenario: “Is putting DB passwords in `ENV` okay?”

**Answer:**  
Common but imperfect: visible in `docker inspect`, process env, crash dumps, and sometimes logs. Better: secret mounts, tmpfs, vault agents, cloud secret stores. Never bake into image layers.

### 29) Scenario: “App ignores your `-e` settings. Debug path?”

**Answer:**  
`docker exec` → `env` / printconfig. Check if entrypoint script overwrites env, wrong container name, Compose service vs container env, and whether app reads different variable names.

### 30) Scenario: “How do build-time args differ from runtime env in CI/CD?”

**Answer:**  
Build args influence image content (BASE_IMAGE, VERSION labels). Runtime env influences process behavior per environment (DEV/STAGE/PROD) without rebuilding. Rebuild only when code/dependencies change.

---

# PART 6 — Volumes, bind mounts, persistence

### 31) Scenario: “Postgres data disappears after `docker rm`. What did you do wrong?”

**Answer:**  
Data was in the container writable layer (or anonymous volume you removed). Persist with a **named volume** or bind mount to durable storage. `docker rm -v` also deletes anonymous volumes.

### 32) Scenario: “Named volume vs bind mount — when do you choose each?”

**Answer:**  
**Named volume:** DB data, portable Docker-managed lifecycle, better for Linux servers.  
**Bind mount:** source code hot-reload, host config files, explicit host paths in labs.  
Avoid bind-mounting into prod containers for app code when an image should be immutable.

### 33) Scenario: “Explain anonymous volumes and why they surprise people.”

**Answer:**  
Dockerfile `VOLUME` or `-v /data` without a name creates anonymous volumes. They persist after container delete unless removed, are easy to orphan, and can hide state. Prefer named volumes.

### 34) Scenario: “UID 1000 in container can’t write to bind-mounted folder owned by root. Fix options?”

**Answer:**  
Align host dir ownership with container user, run with matching `--user`, fix image to use correct uid, or (less ideal) loosen permissions. On RHEL, also consider SELinux `:Z`/`:z`.

### 35) Scenario: “Where are named volumes stored on Linux, and how do you back them up?”

**Answer:**  
Typically under `/var/lib/docker/volumes/<name>/_data`. Backup by running a temporary container that mounts the volume and `tar`/`rsync`s out, or snapshot the filesystem. Don’t corrupt by copying while DB is hot without proper dump tools.

### 36) Scenario: “What’s the difference between volume mount syntax `-v` and `--mount`?”

**Answer:**  
Both can express binds/volumes. `--mount` is more explicit/verbose (`type=bind,source=...,target=...,readonly`) and clearer for complex options; `-v` is shorter legacy-friendly syntax.

### 37) Scenario: “Can two containers share the same volume? Risks?”

**Answer:**  
Yes — common for sidecars. Risks: file locking, concurrent write corruption (esp. databases), permission clashes. Databases should have **one writer** pattern.

### 38) Scenario: “Container filesystem is full but volume has space. Explain.”

**Answer:**  
Writable layer / overlay disk for container FS is separate from volume mounts. Large writes to non-mounted paths fill `/var/lib/docker`. Put write-heavy paths on volumes.

### 39) Scenario: “`docker compose down` vs `down -v` — production impact?”

**Answer:**  
`down` stops/removes containers/networks. `down -v` also deletes **named volumes declared in the file** → data loss. Never run `-v` casually on prod-like data.

### 40) Scenario: “How does persistence work across host reboot?”

**Answer:**  
Images/volumes persist on disk. Containers restart based on restart policy / Compose/systemd. Named volume data survives reboot; ensure Docker daemon enabled (`systemctl enable docker`).

---

# PART 7 — Networking & port mapping (deep)

### 41) Scenario: “Service A cannot resolve service B by name. Checklist?”

**Answer:**  
Same user-defined network? Correct service/container name? Typo? Using default bridge (no DNS)? Looking up host port instead of container port? `/etc/resolv.conf` / corporate DNS issues? Test IP directly then fix DNS/network attach.

### 42) Scenario: “Why do we create user-defined bridges instead of using default bridge?”

**Answer:**  
Automatic DNS discovery, better isolation, cleaner Compose networking. Default bridge is legacy for serious multi-container apps.

### 43) Scenario: “Explain `-p 8080:80` packet path from laptop browser to nginx container.”

**Answer:**  
Browser → host:8080 → Docker publishes via iptables DNAT/userland proxy → bridge → containerIP:80 → nginx listens in net namespace. From another container on same network, use `http://web:80` (container port), not `:8080`.

### 44) Scenario: “You published ports but teammates outside the VM can’t connect; you can via localhost. Why?”

**Answer:**  
Bound as `127.0.0.1:8080:80`, host firewall/security group closed, or listening only on loopback. Publish `0.0.0.0` intentionally and open firewall.

### 45) Scenario: “Port already allocated. How do you find the offender?”

**Answer:**  
`docker ps` for container publishes; host `ss -lptn` / `netstat` / PowerShell `Get-NetTCPConnection`. Change host port mapping.

### 46) Scenario: “What does `EXPOSE` do in networking interviews?”

**Answer:**  
Documentation + used by `-P`. Does not publish by itself. Publishing is `-p`/`ports:`.

### 47) Scenario: “Host network mode — when would you use it and what do you lose?”

**Answer:**  
Use for max network performance or tools needing host interfaces. Lose network namespace isolation; port binds collide with host; `-p` becomes irrelevant on Linux host mode.

### 48) Scenario: “Design frontend/backend segmentation for nginx + api + mysql.”

**Answer:**  
Networks: `frontend` (nginx, api), `backend` (api, mysql). Mysql not on frontend; no public `-p` for 3306. Nginx only published 80/443. Least privilege east-west.

### 49) Scenario: “Overlay networks — what problem do they solve?”

**Answer:**  
Multi-host container networking (Swarm). Conceptually similar interview bridge to Kubernetes CNI, but don’t claim Docker overlay == Kubernetes networking.

### 50) Scenario: “VPN connects and container traffic breaks. What’s a common Docker cause?”

**Answer:**  
Docker bridge subnet overlaps VPN routes. Fix with custom `default-address-pools` / network `--subnet` outside VPN ranges; check MTU.

### 51) Scenario: “Container can reach internet but not corporate DNS names.”

**Answer:**  
Daemon DNS config, embedded DNS forwarding, `/etc/docker/daemon.json` dns settings, or network mode. Inspect container `resolv.conf`.

### 52) Scenario: “How do you debug with a netshoot/sidecar approach?”

**Answer:**  
`docker run --rm -it --network container:<target> nicolaka/netshoot` then `curl`, `dig`, `tcpdump`. Especially useful when target image has no shell.

---

# PART 8 — Resources, performance, cgroups

### 53) Scenario: “How do you limit CPU/memory and prove it’s applied?”

**Answer:**  
`docker run --memory=512m --cpus=1.0 ...` then `docker stats` and inspect HostConfig. In Compose: `mem_limit` / `deploy.resources` depending on compose version/mode — know which syntax your environment supports.

### 54) Scenario: “Noisy neighbor on a shared Docker host. What knobs exist?”

**Answer:**  
Memory/CPU limits, PIDs limit, IO limits where supported, restart policies, separate hosts/nodes for critical tenants, move to orchestrator with proper requests/limits.

### 55) Scenario: “Container is throttled / latency spikes under load. Investigation?”

**Answer:**  
`docker stats`, host steal time, CPU shares/quotas, disk IO on overlay vs volume, connection tracking, logging spam, DNS latency.

---

# PART 9 — Security & permissions

### 56) Scenario: “Why is being in the `docker` group almost like having root?”

**Answer:**  
Docker socket access can mount host FS, run privileged containers, and escape to host root. Treat like sudo.

### 57) Scenario: “Hardening checklist you should recite in interviews.”

**Answer:**  
Non-root user, read-only root FS, drop capabilities, no privileged, minimal image, scan/sign, secrets not in image, resource limits, user-defined networks, don’t expose docker.sock to containers, rootless where possible.

### 58) Scenario: “App needs docker.sock mounted for ‘dynamic deploys’. What’s the risk?”

**Answer:**  
Full control of host Docker = host compromise if app is RCE’d. Prefer Docker API over TCP with auth, Controllers outside app, or Kubernetes APIs with RBAC — never casually mount socket into untrusted apps.

### 59) Scenario: “Explain capabilities vs privileged.”

**Answer:**  
Linux capabilities are fine-grained powers. `--privileged` essentially gives almost all capabilities + device access — nuclear option. Prefer `--cap-add` only what’s needed.

### 60) Scenario: “Image CVE found in base OS packages. Response process?”

**Answer:**  
Rebuild from patched base, multi-stage reduce surface, move to distroless/slim, accept/risk-register if unreachable code path (careful), redeploy immutably, scan in CI gate.

---

# PART 10 — Docker Compose scenarios

### 61) Scenario: “Translate this verbal architecture into Compose services.”

API + Redis + Postgres + Nginx.  
**Answer should include:** services, `build`/`image`, env, depends_on+healthcheck, named volume for Postgres, networks front/back, ports only on nginx (and maybe api for debug).

### 62) Scenario: “`depends_on` alone still races — DB not ready. Fix?”

**Answer:**  
Healthcheck on DB + `condition: service_healthy`, app retry logic, or entrypoint wait scripts (healthcheck preferred over blind sleep).

### 63) Scenario: “How do you run only one service with its dependencies for debugging?”

**Answer:**  
`docker compose up db redis api` or profiles. Use `docker compose logs -f api`, `exec`, and `config` to validate.

### 64) Scenario: “Multiple compose files for dev vs prod — how?”

**Answer:**  
`docker compose -f compose.yml -f compose.prod.yml config/up`. Keep secrets out of git; override ports/replicas/restart/image tags per env.

### 65) Scenario: “Compose project name conflicts on a shared host.”

**Answer:**  
`-p projectname` isolates containers/networks/volumes prefixes. Explain collisions when two teammates use defaults.

---

# PART 11 — Storage drivers, logging drivers, daemon config

### 66) Scenario: “What is OverlayFS and why do interviews ask about storage drivers?”

**Answer:**  
OverlayFS is the common union filesystem implementing image layers. Storage driver choice affects performance/compatibility. Today `overlay2` is standard on modern Linux; know where data lives (`/var/lib/docker`).

### 67) Scenario: “Daemon.json settings you should know.”

**Answer:**  
`log-opts` rotation, `data-root`, `registry-mirrors`, `insecure-registries` (lab only), DNS, `bip`/address pools, live-restore. Always restart daemon carefully after changes.

### 68) Scenario: “live-restore — what does it do?”

**Answer:**  
Allows containers to keep running during dockerd restart (best-effort). Useful for daemon upgrades; not a HA strategy.

---

# PART 12 — Healthchecks, readiness, observability

### 69) Scenario: “HEALTHCHECK vs orchestrator probes.”

**Answer:**  
Docker HEALTHCHECK updates container health status locally. K8s uses liveness/readiness/startup probes. In Compose, healthchecks gate depends_on conditions. Don’t confuse “process up” with “ready for traffic.”

### 70) Scenario: “How do you expose metrics from containerized apps?”

**Answer:**  
App listens on metrics port; publish carefully or scrape on private network; use exporters as sidecars; never expose admin/metrics publicly without auth.

---

# PART 13 — Windows / Desktop / WSL scenarios

### 71) Scenario: “Docker works in PowerShell but not inside Ubuntu WSL.”

**Answer:**  
Enable Docker Desktop WSL integration for that distro; restart terminals; verify `docker context`. Prefer keeping project files in WSL filesystem for bind-mount performance.

### 72) Scenario: “Linux vs Windows containers — what do you pick for cloud DevOps interviews?”

**Answer:**  
Linux containers by default (EKS/AKS/GKE/Linux VMs). Windows containers are a specialized path.

---

# PART 14 — CI/CD & supply chain scenarios

### 73) Scenario: “Design a safe image pipeline from commit to production.”

**Answer:**  
Build in CI → unit test → scan → sign → push immutable tag/digest → deploy to staging → smoke test → promote same digest to prod (don’t rebuild). SBOM optional but strong signal.

### 74) Scenario: “Why ‘build on prod host’ is a smell?”

**Answer:**  
Non-reproducible, pollutes prod with compilers/secrets, drifts from CI. Prod should pull trusted artifacts only.

### 75) Scenario: “Multi-arch (amd64/arm64) — how?”

**Answer:**  
`docker buildx` with `--platform linux/amd64,linux/arm64`, push manifest lists. Important for Apple Silicon + cloud AMD mix.

---

# PART 15 — Troubleshooting war stories (composite scenarios)

### 76) Scenario: “API returns 502 through nginx container randomly.”

**Answer path:**  
Check upstream DNS name, upstream port (container vs published), keepalive, upstream crashes (`logs`), resource OOM, network disconnects, health of api, nginx config bind-mount mistakes, MTU/VPN.

### 77) Scenario: “Node disk 100% overnight on Docker host.”

**Answer path:**  
`df`, `docker system df -v`, unbounded json logs, image sprawl, build cache, anonymous volumes, container writable layer growth. Enable log rotation; prune policy; move data-root; alert on disk.

### 78) Scenario: “Permission denied creating files in `/app/uploads` only in container.”

**Answer path:**  
USER directive uid, volume ownership, read-only root FS, SELinux, path actually on volume?, directory missing + non-root can’t create.

### 79) Scenario: “`docker exec` says container is not running, but `docker ps -a` shows Exited (1).”

**Answer:**  
Exec only works on running containers. Fix crash via logs; start a fresh debug container from same image with shell entrypoint.

### 80) Scenario: “Team mounts whole repo into container and ships that as ‘prod’.”

**Answer:**  
Explain immutability: prod should run the image built in CI, not bind-mounted host code. Bind mounts are for dev. Drift and security issues otherwise.

---

# PART 16 — Orchestration bridge questions (still Docker interviews)

### 81) Scenario: “When do you stop using Compose and move to Kubernetes/ECS?”

**Answer:**  
Multi-host HA, rolling updates, service discovery at scale, autoscaling, stronger scheduling/self-healing, multi-team tenancy. Compose stays for local/dev and small single-host stacks.

### 82) Scenario: “Map Docker primitives to Kubernetes primitives.”

**Answer:**  
Image→Image; container→container in Pod; run/restart→Deployment; ports→Service/Ingress; volume→Volume/PVC; env→ConfigMap/Secret; private networks→NetworkPolicy + ClusterIP; compose file→manifests/Helm.

### 83) Scenario: “Docker-in-Docker vs socket mount vs Kaniko/buildah in CI — tradeoffs?”

**Answer:**  
DinD: isolation but privileged often. Socket mount: fast but host takeover risk. Kaniko/buildah: build without privileged Docker socket — preferred in many hardened CI systems.

---

# PART 17 — Rapid-fire definitions (expect interruptions)

| Term | Say this |
|------|----------|
| Namespace | Isolation of views (pid/net/mnt/uts/ipc/user) |
| cgroup | Resource limits/accounting |
| OverlayFS | Layered union filesystem for images |
| Writable layer | Container’s thin CoW layer |
| Registry | Image distribution service |
| Digest | Immutable content hash |
| Bridge network | Single-host virtual switch |
| Published port | Host NAT mapping to container port |
| Named volume | Docker-managed persistent storage |
| Bind mount | Host path projected into container |
| Exec form | JSON array CMD/ENTRYPOINT |
| BuildKit | Modern builder (cache, secrets, parallel) |
| Context | Files sent to daemon for build |
| Rootless | Engine/user without root privileges |
| Compose project | Namespaced set of services/networks/volumes |
| Healthcheck | Local readiness/liveness style check |
| Restart policy | Daemon behavior when container exits |
| Privileged | Near-full host capability exposure |
| Docker socket | API endpoint; root-equivalent access |
| Multi-stage | Separate build & runtime images |

---

# PART 18 — Commands you should be able to write blind

```bash
# identity / health of engine
docker version
docker info

# images
docker pull nginx:1.27-alpine
docker images
docker image history <img>
docker rmi <img>
docker system df

# build/run
docker build -t myapp:1.0 .
docker run -d --name api --restart unless-stopped \
  -e SPRING_PROFILES_ACTIVE=prod \
  --env-file ./prod.env \
  -p 8080:8080 \
  -v appdata:/data \
  --network appnet \
  --memory 512m --cpus 1.0 \
  myapp:1.0

# day-2 debug
docker ps -a
docker logs -f --tail 200 api
docker exec -it api sh
docker inspect api
docker port api
docker stats api

# persistence / net
docker volume ls
docker volume inspect appdata
docker network ls
docker network inspect appnet

# compose
docker compose up -d --build
docker compose ps
docker compose logs -f
docker compose exec api sh
docker compose down

# cleanup
docker container prune
docker image prune
docker builder prune
```

---

# PART 19 — Full mock interview script (30–40 min)

Ask a peer to grill you in this order:

1. Containers vs VMs + namespaces/cgroups  
2. Walk through `docker run`  
3. Write a multi-stage Dockerfile on whiteboard  
4. ENTRYPOINT/CMD traps  
5. Env/secret handling  
6. Volume vs bind mount persistence story with Postgres  
7. User-defined network + port publishing deep dive  
8. Debug: container exits / 137 / cannot exec  
9. Compose 3-service design with healthchecks  
10. Security: docker group, socket mount, non-root  
11. Disk full on Docker host  
12. CI tagging/digests/promotion  
13. When to move to Kubernetes  

If you can answer all without notes, you are interview-ready on Docker.

---

# PART 20 — Coverage checklist (don’t skip any box)

- [ ] Architecture (namespaces, cgroups, layers, engine stack)  
- [ ] Images/tags/digests/registries/save-load/prune  
- [ ] Dockerfile (FROM, RUN, COPY/ADD, ARG/ENV, USER, EXPOSE, HEALTHCHECK)  
- [ ] ENTRYPOINT vs CMD + signals + PID 1  
- [ ] Build cache, BuildKit, multi-stage, dockerignore  
- [ ] Run flags (`-d/-it/--rm/-p/-e/-v/--mount/--network/--restart`)  
- [ ] `exec` / `attach` / `logs` / `cp` / `inspect` / `stats`  
- [ ] Environment variables & env files & secret patterns  
- [ ] Named volumes, bind mounts, anonymous volumes, persistence, backup  
- [ ] UID/permissions/SELinux mount issues  
- [ ] Bridge/host/none/overlay, DNS, aliases, segmentation  
- [ ] Port publishing, `-P`, localhost binding, firewall/VPN/MTU  
- [ ] Resource limits & OOM  
- [ ] Security hardening & docker.sock risks  
- [ ] Compose (services, networks, volumes, depends_on, health, profiles)  
- [ ] Daemon.json, logging rotation, data-root  
- [ ] Desktop/WSL specifics  
- [ ] CI/CD supply chain, multi-arch  
- [ ] Mapping Docker → Kubernetes concepts  

---

## Related docs in this folder

- [installation-linux.md](./installation-linux.md)  
- [installation-windows.md](./installation-windows.md)  
- [dockerfile.md](./dockerfile.md)  
- [commands.md](./commands.md)  
- [networking.md](./networking.md)  
- [docker-compose.md](./docker-compose.md)  
- [troubleshooting.md](./troubleshooting.md)  
