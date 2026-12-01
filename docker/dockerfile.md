# Writing Dockerfiles (End-to-End)

A **Dockerfile** is a text recipe that produces an **image**.  
Every instruction creates a layer (conceptually). Order matters for cache efficiency and security.

Official reference: https://docs.docker.com/reference/dockerfile/

---

## 1. Mental model

```
FROM base-image
WORKDIR /app
COPY source → image filesystem
RUN build/install steps
ENV / ARG configuration
EXPOSE documentation of ports
USER non-root
CMD / ENTRYPOINT how the container starts
```

Build:

```bash
docker build -t myapp:1.0 .
```

Run:

```bash
docker run --rm -p 8080:8080 myapp:1.0
```

---

## 2. Core instructions (must know)

| Instruction | Purpose | Notes |
|-------------|---------|-------|
| `FROM` | Base image | Always first (except parser directives) |
| `WORKDIR` | Set working directory | Creates dir if missing; prefer absolute paths |
| `COPY` | Copy files from build context | Safer default than `ADD` |
| `ADD` | Copy + extra magic | Can extract tar / fetch URL — avoid unless needed |
| `RUN` | Execute build-time commands | Chain with `&&` to reduce layers |
| `ENV` | Persist env vars in image | Visible in runtime |
| `ARG` | Build-time variables | Not persisted unless copied into `ENV` |
| `EXPOSE` | Documents ports | Does **not** publish ports by itself |
| `USER` | Run as non-root user | Security best practice |
| `VOLUME` | Declare mount points | Runtime mounts still preferred explicitly |
| `ENTRYPOINT` | Fixed executable | Good for “this image is a tool” |
| `CMD` | Default args / command | Overridable at `docker run` |
| `HEALTHCHECK` | Container health probe | Orchestrators can use it |
| `LABEL` | Metadata | maintainer, version, ocilabels |

---

## 3. ENTRYPOINT vs CMD (interview favorite)

| Form | Example | Behavior |
|------|---------|----------|
| Shell form CMD | `CMD echo hi` | Runs via `/bin/sh -c` |
| Exec form CMD | `CMD ["nginx","-g","daemon off;"]` | Preferred (signals work) |
| ENTRYPOINT + CMD | `ENTRYPOINT ["app"]` + `CMD ["--help"]` | CMD becomes default args |

```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8080"]
```

```bash
docker run myapp                 # python app.py --port 8080
docker run myapp --port 9090     # replaces CMD args
```

---

## 4. Complete beginner example (static site / nginx)

Project:

```
web/
  Dockerfile
  index.html
```

`index.html`:

```html
<!doctype html>
<html><body><h1>Hello from Docker</h1></body></html>
```

`Dockerfile`:

```dockerfile
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build & run:

```bash
cd web
docker build -t demo-web:1.0 .
docker run --rm -d --name demo-web -p 8080:80 demo-web:1.0
curl http://localhost:8080
docker stop demo-web
```

---

## 5. Complete app example (Python Flask)

```
flaskapp/
  Dockerfile
  requirements.txt
  app.py
```

`requirements.txt`:

```text
flask==3.0.3
```

`app.py`:

```python
from flask import Flask
app = Flask(__name__)

@app.get("/")
def hello():
    return {"message": "ok"}

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
```

`Dockerfile` (single-stage, learning):

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000
USER nobody
CMD ["python", "app.py"]
```

```bash
docker build -t flaskapp:1.0 .
docker run --rm -p 8000:8000 flaskapp:1.0
```

---

## 6. Multi-stage build (production style)

Goal: compile/build in a fat image, ship a thin runtime image.

```dockerfile
# ===== build stage =====
FROM golang:1.23 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/app ./cmd/app

# ===== runtime stage =====
FROM gcr.io/distroless/static:nonroot
COPY --from=builder /out/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

Benefits:

- Smaller attack surface
- Smaller pull times
- Build tools not present in prod image

---

## 7. `.dockerignore` (do not skip)

Create `.dockerignore` next to Dockerfile:

```gitignore
.git
.gitignore
Dockerfile*
docker-compose*.yml
node_modules
venv
__pycache__
*.md
.env
.idea
.vscode
```

Why: smaller context upload, faster builds, avoid leaking secrets into image layers.

---

## 8. Build cache best practices

1. Copy dependency manifests first (`package.json`, `go.mod`, `requirements.txt`).
2. Run install/build.
3. Copy application source last.
4. Keep `RUN` commands ordered from least → most frequently changing when possible.
5. Use BuildKit:

```bash
DOCKER_BUILDKIT=1 docker build -t myapp:1.0 .
```

---

## 9. ARG / ENV patterns

```dockerfile
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
```

```bash
docker build --build-arg APP_VERSION=1.2.3 -t myapp:1.2.3 .
```

Secrets:

- Do **not** put passwords in `ENV` or `ARG` that remain in history.
- Prefer BuildKit secrets (`--secret`) or runtime secret mounts / orchestrator secrets.

---

## 10. Non-root user pattern (Debian/Ubuntu base)

```dockerfile
FROM node:22-bookworm-slim
WORKDIR /app
RUN useradd -m -u 10001 appuser
COPY --chown=appuser:appuser package*.json ./
RUN npm ci --omit=dev
COPY --chown=appuser:appuser . .
USER appuser
EXPOSE 3000
CMD ["node", "server.js"]
```

---

## 11. HEALTHCHECK example

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -f http://127.0.0.1:8000/ || exit 1
```

Inspect:

```bash
docker inspect --format='{{json .State.Health}}' <container>
```

---

## 12. Tagging & naming conventions

```bash
docker build -t ghcr.io/akhil-coderepo/demo-web:1.0.0 .
docker tag ghcr.io/akhil-coderepo/demo-web:1.0.0 ghcr.io/akhil-coderepo/demo-web:latest
```

Good tags:

- Immutable semver: `1.4.2`
- Git SHA: `sha-a1b2c3d`
- Avoid relying only on `latest` in production

---

## 13. Common Dockerfile anti-patterns

| Anti-pattern | Why bad | Better |
|--------------|---------|--------|
| `COPY . .` then `RUN npm install` | Busts cache always | Copy lockfile first |
| Running as root | Privilege escalation risk | `USER` non-root |
| Huge base (`ubuntu` full) for tiny app | Size + CVEs | `slim` / `alpine` / distroless |
| Storing secrets in layers | Recoverable from history | secrets mounts / runtime env from vault |
| Using `latest` base unmanaged | Breaks builds suddenly | Pin digests/tags |
| Shell form ENTRYPOINT | Signal handling issues | Exec form JSON array |

---

## 14. Verify image contents

```bash
docker image history myapp:1.0
docker inspect myapp:1.0
docker run --rm -it --entrypoint sh myapp:1.0   # if shell exists
```

Scan (optional but interview-positive):

```bash
docker scout quickview myapp:1.0
# or trivy image myapp:1.0
```

---

## 15. Checklist before you call an image “done”

- [ ] Pinned base image tag
- [ ] `.dockerignore` present
- [ ] Runs as non-root when possible
- [ ] `EXPOSE` matches real listen port
- [ ] CMD/ENTRYPOINT use exec form
- [ ] No secrets in image
- [ ] Multi-stage used if compiled language
- [ ] Documented run command in README
