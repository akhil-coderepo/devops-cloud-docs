# Docker Security Hardening (DevOps Interview Pack)

---

## 1. Image supply chain

- Pin tags + digests (never prod `:latest`)
- Use golden/minimal/distroless bases
- Multi-stage builds (no compilers in runtime)
- Scan with Trivy before push ([`../trivy/`](../trivy/))
- Optional: sign images (Cosign) and verify on deploy

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL app:1.4.2
```

---

## 2. Build-time secrets (BuildKit)

Don’t `ARG PASSWORD` into layers.

```bash
DOCKER_BUILDKIT=1 docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t app:1.4.2 .
```

Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

---

## 3. Runtime hardening flags

```bash
docker run -d --name api \
  --read-only \
  --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --user 10001:10001 \
  --memory 512m --cpus 1.0 \
  -p 8080:8080 \
  app:1.4.2
```

| Control | Why |
|---------|-----|
| Non-root USER | Limit breakout impact |
| `--read-only` | Prevent writable root FS |
| `--cap-drop ALL` | Remove Linux capabilities |
| no-new-privileges | Block privilege escalation |
| Resource limits | Contain noisy/DoS neighbors |
| Don’t mount docker.sock | Socket = host root-equivalent |

---

## 4. Network least privilege

- User-defined networks
- Frontend/backend segmentation
- Publish only required ports (`127.0.0.1:` for admin UIs)

---

## 5. Logging & forensics

- Rotate json-file logs
- Ship logs centrally
- Don’t log secrets

---

## 6. Rootless Docker (concept)

Run engine as non-root user for shared laptops/CI hardening. Know tradeoffs (port <1024, some features).

---

## 7. Interview soundbite

> Secure Docker means pinned scanned bases, secret-safe builds, non-root read-only runtimes with dropped capabilities, segmented networks, and no docker.sock in apps.
