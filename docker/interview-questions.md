# Docker Interview Questions (Tough + Theoretical)

Use this after finishing the other Docker docs.  
Answers are written at a level expected for **mid → senior DevOps / SRE / Cloud Engineer** interviews.

---

## A. Fundamentals & architecture

### 1) What is the difference between a container and a VM?

**Answer:**  
A VM virtualizes hardware via a hypervisor and runs a full guest OS kernel. A container shares the **host kernel** and isolates processes with Linux **namespaces** (pid, net, mnt, uts, ipc, user) and controls resources with **cgroups**. Containers start faster and are denser; VMs provide stronger isolation and can run different kernels/OS.

### 2) Explain image layers. Are containers layered too?

**Answer:**  
Images are stacked read-only layers (content-addressable diffs). A container adds a thin **writable layer** on top. Using a Union filesystem (OverlayFS), reads fall through layers; writes go to the container layer (copy-on-write). This is why images are shareable and builds cache by instruction.

### 3) What is the difference between Docker Engine, containerd, and runc?

**Answer:**  
Historically Docker bundled many pieces. Modern stack: **dockerd** (API/UX/orchestration features) talks to **containerd** (image transfer, container lifecycle supervision), which uses **runc** (OCI runtime that creates containers via namespaces/cgroups). Understanding this shows you know containers beyond CLI sugar.

### 4) What is an OCI image / OCI runtime?

**Answer:**  
OCI (Open Container Initiative) standards define image format and runtime spec. Docker images today are OCI-compatible. Runtimes like runc implement the runtime spec. This matters for multi-engine portability (containerd, CRI-O, Podman).

---

## B. Dockerfile design

### 5) ENTRYPOINT vs CMD — exact semantics?

**Answer:**  
`ENTRYPOINT` sets the executable; `CMD` sets default arguments (or the command if ENTRYPOINT is absent). Exec form (`["cmd","arg"]`) is preferred for signal handling. If you provide args to `docker run`, they replace `CMD`, not `ENTRYPOINT` (unless `--entrypoint` overrides).

### 6) Why is `COPY` preferred over `ADD`?

**Answer:**  
`ADD` has extra magic (remote URLs, auto-extract tar) that makes builds less explicit and sometimes surprising. Prefer `COPY` for transparency; use `ADD` only when you intentionally need its features.

### 7) How do you optimize build cache?

**Answer:**  
Order instructions so rarely changing layers come first. Copy dependency manifests before source. Avoid `COPY . .` before `npm install`. Use BuildKit, multi-stage builds, and `.dockerignore` to keep context small.

### 8) How do secrets leak into images, and how do you prevent it?

**Answer:**  
Anything in a `RUN`/`ENV`/`COPY` can remain in a layer even if deleted later (history). Prevention: BuildKit secret mounts, multi-stage (leave secrets in builder), fetch secrets at runtime from vault, never bake credentials into git or image tags, scan images, use minimal bases.

### 9) What does `EXPOSE` actually do?

**Answer:**  
Documents intended ports and affects `-P` publishing behavior. It does **not** open ports on the host by itself. Publishing requires `-p`/`-P` or Compose `ports:`.

---

## C. Runtime, processes, signals

### 10) Why must PID 1 handle signals correctly?

**Answer:**  
The container’s PID 1 receives stop signals (`docker stop` → SIGTERM). If PID 1 is a shell that doesn’t forward signals, apps may not graceful-shutdown and get SIGKILL after timeout. Exec-form ENTRYPOINT/CMD and proper init (`tini`) help.

### 11) What is the difference between `docker stop` and `docker kill`?

**Answer:**  
`stop` sends SIGTERM then waits grace period then SIGKILL. `kill` sends SIGKILL immediately (default) — no graceful cleanup.

### 12) Exit code 137 — what often caused it?

**Answer:**  
137 = 128 + 9 (SIGKILL). Frequently OOM killer or forced kill after stop timeout. Check `OOMKilled` in inspect and memory limits.

---

## D. Storage

### 13) Bind mount vs named volume vs anonymous volume?

**Answer:**  
- **Bind mount:** host path mapped in; great for source code; couples to host layout.  
- **Named volume:** Docker-managed volume; portable lifecycle; preferred for DB data on Docker hosts.  
- **Anonymous volume:** unnamed; easy to leak/orphan; avoid for important data.

### 14) If I delete a file in a volume via container, is it gone on host?

**Answer:**  
For bind mounts and volumes, yes — it’s the same filesystem data (with driver specifics). Image layers are separate from volume data. Understand that volumes persist beyond container removal unless deleted.

### 15) How does OverlayFS copy-on-write affect disk usage?

**Answer:**  
Writing to files that exist in lower layers copies them upward (CoW). Large write-heavy workloads on the container layer can bloat local disk; use volumes for write-heavy paths.

---

## E. Networking (high-value)

### 16) Default bridge vs user-defined bridge?

**Answer:**  
User-defined bridges provide automatic **DNS-based service discovery** by container name and better isolation. Default bridge is legacy for linking and should not be the architecture for multi-service apps.

### 17) Explain port publishing packet flow (Linux).

**Answer:**  
Client → host IP:published port → Docker’s iptables NAT / userland proxy → container IP:container port on the bridge network. Containers on the same network communicate directly via bridge without host publish.

### 18) Why can container A not reach container B even though both run?

**Answer:**  
Different networks; wrong DNS name; app listening on localhost only; network policies/firewall; IPv6 mismatch; using host port instead of container port from inside the network.

### 19) What is host networking tradeoff?

**Answer:**  
No network namespace isolation; shares host stack; simplest port binding; weaker isolation and noisier port conflicts. Used for performance or network tools.

### 20) How do you design front/back segmentation with Docker networks?

**Answer:**  
Two networks: `frontend` (web, api) and `backend` (api, db). Do not attach web to backend. Do not publish DB ports publicly. This demonstrates least privilege networking.

---

## F. Security

### 21) Why is the `docker` group considered root-equivalent?

**Answer:**  
Socket access allows mounting host filesystem, privileged containers, and host PID/network namespaces — enough to escalate to root on the host. Treat like sudoers.

### 22) What are major container hardening controls?

**Answer:**  
Non-root user, read-only root FS, drop capabilities (`--cap-drop=ALL` then add needed), no `--privileged`, seccomp/AppArmor/SELinux profiles, resource limits, minimal images, image signing/scanning, secrets not in env if avoidable, user namespaces/rootless.

### 23) Privileged containers — when and why avoid?

**Answer:**  
`--privileged` disables most isolation (nearly all capabilities, device access). Avoid except rare device/system tooling. Prefer explicit `--device` and capabilities.

---

## G. Compose & multi-container

### 24) Does `depends_on` guarantee readiness?

**Answer:**  
No — classic `depends_on` guarantees start order only. Use healthchecks + `condition: service_healthy` (Compose v2) or retry logic in apps.

### 25) How would you translate Compose to Kubernetes in an interview?

**Answer:**  
Service → Deployment/StatefulSet; ports → Service/Ingress; volumes → PVC; networks → NetworkPolicy + ClusterIP; env → ConfigMap/Secret; depends_on → probes + ordering assumptions removed in favor of cloud-native retries.

---

## H. Performance & operations

### 26) How do you debug high disk usage by Docker?

**Answer:**  
`docker system df -v`, prune dangling objects, rotate container logs (`max-size`), move `data-root`, avoid storing large artifacts in images, use volumes for data, clean build cache.

### 27) Image tagging strategy for CI/CD?

**Answer:**  
Immutable tags (semver + git SHA). Avoid mutable `latest` for production deploys. Promote digests across environments. Keep build provenance.

### 28) What is multi-stage build impact on CVE surface?

**Answer:**  
Compiler toolchains and package managers stay in builder stage; runtime image only contains binary/assets → fewer packages → fewer CVEs and smaller pulls.

---

## I. Scenario questions (interviewers love these)

### 29) “Intermittent timeouts to DB only when developers connect to corporate VPN.” What do you check?

**Answer:**  
Subnet overlap between Docker bridge pools and VPN routes; MTU issues; DNS changes; HTTP proxy env injected into containers. Fix with custom `default-address-pools` / network subnets that don’t collide.

### 30) “Container works locally but fails in CI with permission denied writing to /app.” Why?

**Answer:**  
Image runs as non-root; CI mounts workspace owned by different UID; or read-only filesystem. Align USER/uid, fix mount ownership, or write to `/tmp`/volume.

### 31) “We published `8080:8080` but teammates hit connection refused while you can curl on the server.” Why?

**Answer:**  
Bound to `127.0.0.1:8080` only; security group/firewall closed; service listening only inside container network; wrong NIC. Check `docker ps` port binding and host firewall.

### 32) “How do you zero-downtime update a containerized app on a single Docker host?”

**Answer:**  
Discuss limits of single-host Docker: blue-green with two containers + reverse proxy reload, healthchecks, rolling with Orchestrator preferred. Be honest that Kubernetes/ECS is the scalable answer; Compose alone is limited.

---

## J. Rapid-fire definitions

| Term | One-line definition |
|------|---------------------|
| Namespace | Kernel isolation boundary (pid/net/mnt/...) |
| cgroup | Resource accounting/limits |
| Union FS | Layered filesystem view (OverlayFS) |
| Registry | Image storage/distribution service |
| Digest | Content-addressed immutable image id (`sha256:...`) |
| BuildKit | Modern builder engine (cache mounts, secrets, parallelism) |
| Rootless | Dockerd/user runs without root privileges |
| Sidecar | Helper container sharing network/volumes with app |

---

## K. Self-test checklist before interviews

- [ ] Explain namespaces + cgroups without notes  
- [ ] Draw image layer diagram and writable container layer  
- [ ] Write a multi-stage Dockerfile on a whiteboard  
- [ ] Explain `-p` vs container-to-container networking  
- [ ] Defend why `docker` group is dangerous  
- [ ] Debug a crashing container live (logs/inspect/exec)  
- [ ] Convert a 3-service Compose file into words a K8s engineer understands  
- [ ] Describe prune safety (what data dies)  

---

## L. Suggested study order (linked to this repo)

1. [installation-linux.md](./installation-linux.md) / [installation-windows.md](./installation-windows.md)  
2. [dockerfile.md](./dockerfile.md)  
3. [commands.md](./commands.md)  
4. [networking.md](./networking.md)  
5. [docker-compose.md](./docker-compose.md)  
6. [troubleshooting.md](./troubleshooting.md)  
7. Re-answer every question in this file out loud  
