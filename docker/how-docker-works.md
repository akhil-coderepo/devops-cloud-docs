# How Docker Works — Layers, Golden Images, Multi-Stage, Version Pinning

Read this when you want the **big picture** in simple English: what Docker is doing under the hood, why images are layered, what a “golden image” is, how multi-stage builds work, and why you should **never use `:latest` in real work**.

---

## 1. How Docker works (simple story)

Think of Docker in four steps:

1. **Dockerfile** = recipe (text instructions)
2. **Build** = cook the recipe → produces an **image**
3. **Image** = sealed template (read-only layers stacked together)
4. **Run** = start a **container** (a live process using that template + a thin writable top layer)

```text
Dockerfile  --docker build-->  Image  --docker run-->  Container
                                   |
                                   v
                              Registry (push/pull)
```

### What problem does this solve?

Without containers, every server is configured differently (“it works on my machine”).  
With Docker, the **same image** runs the same way on laptop, CI, and server.

### Commands and typical outcome

```bash
docker build -t myapp:1.0.0 .
```

**Outcome:** Creates a local image tagged `myapp:1.0.0`.

```bash
docker images
```

**Example output:**

```text
REPOSITORY   TAG      IMAGE ID       CREATED          SIZE
myapp        1.0.0    a1b2c3d4e5f6   20 seconds ago   85MB
```

```bash
docker run --rm -p 8080:8080 myapp:1.0.0
```

**Outcome:** Starts a container from that image; host port `8080` maps to container port `8080`.

---

## 2. Docker layers (very important for interviews)

### Simple explanation

An image is not one big blob. It is a **stack of layers**.

Each Dockerfile instruction usually creates a layer:

```dockerfile
FROM python:3.12-slim          # layer: base OS + Python
WORKDIR /app                   # layer: metadata / workdir
COPY requirements.txt .        # layer: dependency file
RUN pip install -r requirements.txt   # layer: installed packages
COPY app.py .                  # layer: your code
```

When you start a container, Docker adds one more layer on top:

```text
[ writable container layer ]   <-- your app can write here
[ COPY app.py ]
[ RUN pip install ... ]
[ COPY requirements.txt ]
[ WORKDIR ]
[ FROM python:3.12-slim ]
```

- Lower layers = **read-only**, shared by many containers
- Top layer = **writable**, unique to that container
- Writes use **copy-on-write** (change a file → copy it up to the writable layer)

### Why layers matter

| Benefit | Meaning |
|---------|---------|
| Faster builds | Unchanged layers are **cached** |
| Smaller disk | Many containers share the same base layers |
| Faster pulls | Registries transfer only missing layers |
| Security awareness | A bad secret in an old layer can still exist in history |

### Commands to see layers

```bash
docker image history myapp:1.0.0
```

**Example output:**

```text
IMAGE          CREATED        CREATED BY                                      SIZE
a1b2c3d4e5f6   1 minute ago   CMD ["python" "app.py"]                        0B
b2c3d4e5f607   1 minute ago   COPY app.py .                                  4kB
c3d4e5f60718   1 minute ago   RUN pip install -r requirements.txt            40MB
d4e5f6071829   1 minute ago   COPY requirements.txt .                        1kB
e5f60718293a   2 weeks ago    /bin/sh -c #(nop)  CMD ["python3"]            0B
...
```

```bash
docker image inspect myapp:1.0.0 --format '{{json .RootFS.Layers}}'
```

**Outcome:** Prints layer checksums (content hashes). Interviewers like that you know layers are content-addressed.

### Interview expectation

They want you to say:

> Images are stacked read-only layers. Containers add a thin writable layer. Cache works because unchanged instructions reuse layers. Deleting a file in a later layer does **not** remove it from earlier layers.

---

## 3. Golden Docker image (what it is + why teams use it)

### Simple explanation

A **golden image** (also called a base/standard/approved image) is a **company-approved base image** that every team starts from.

Example:

```text
company.registry/golden/python:3.12.7-secure
company.registry/golden/nodejs:22.11.0-secure
company.registry/golden/jre:21.0.5-secure
```

It usually already includes:

- Approved OS patch level
- Non-root user conventions
- Security baselines (minimal packages)
- Required agents/certs/logging standards (sometimes)
- Known, scanned vulnerability baseline

### Problem statement it solves

Without golden images:

- Team A uses random `python:latest`
- Team B uses old `ubuntu:18.04`
- Security finds different CVEs everywhere
- Patching is chaos

With golden images:

- One place to patch/scan
- Developers start from a trusted baseline
- Faster reviews (“are you on golden?”)

### Typical use case

```dockerfile
# Instead of FROM python:latest
FROM ghcr.io/my-org/golden/python:3.12.7-2026.11.01
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER appuser
CMD ["python", "app.py"]
```

### Commands around golden images

```bash
# pull approved base
docker pull ghcr.io/my-org/golden/python:3.12.7-2026.11.01

# build app FROM golden
docker build -t myapi:1.4.2 .

# scan before promote
trivy image myapi:1.4.2
```

### Interview expectation

Say:

> Golden image = centrally maintained, version-pinned, scanned base image. Apps inherit security patches from platform team. We never build production apps from random public `:latest` bases.

More scanning detail → [`../trivy/`](../trivy/).

---

## 4. Multi-stage builds (not “multi-container in one Dockerfile”)

### Clarify the terms (people mix these up)

| Term | Meaning |
|------|---------|
| **Multi-stage Dockerfile** | One Dockerfile, multiple `FROM` stages (build stage + runtime stage) |
| **Multi-container app** | Multiple containers (api, db, web) — usually **Compose**, not one Dockerfile |
| **Multiple layers** | Every image has layers; not the same as multi-stage |

What you meant by “multiple stages / multi layer build” in one Dockerfile is almost always **multi-stage builds**.

### Problem statement multi-stage solves

Build tools (compilers, Maven, npm, Go toolchain) are huge and increase CVEs.  
You need them to **build**, but you do **not** want them in the **final running image**.

### Simple example (Go)

```dockerfile
# ===== Stage 1: builder =====
FROM golang:1.23.4 AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

# ===== Stage 2: runtime (small + safer) =====
FROM gcr.io/distroless/static:nonroot
COPY --from=builder /out/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

### What happens when you build

```bash
docker build -t myapi:1.0.0 .
```

**Outcome:**

- Stage `builder` compiles the binary
- Final image keeps **only** the binary (+ tiny runtime base)
- Compiler packages are **not** in the final image

```bash
docker image ls myapi:1.0.0
docker image history myapi:1.0.0
```

**Outcome:** Final image size much smaller than a single-stage `golang` image.

### Node example

```dockerfile
FROM node:22.11.0-bookworm AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:22.11.0-bookworm AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22.11.0-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Commands used in this workflow

```bash
docker build -t myapi:1.0.0 .
docker run --rm -p 8080:8080 myapi:1.0.0
docker image ls
trivy image myapi:1.0.0
```

### Interview expectation

> Multi-stage separates build-time dependencies from runtime. Final image is smaller, faster to pull, and has fewer vulnerabilities. It is different from running multiple containers.

---

## 5. Never use `:latest` — always pin versions

### Simple rule

**Do not pull or deploy `:latest` for anything important.**

Bad:

```dockerfile
FROM node:latest
```

```bash
docker pull nginx:latest
```

Good:

```dockerfile
FROM node:22.11.0-bookworm-slim
```

```bash
docker pull nginx:1.27.3-alpine
```

Even better for production: pin by **digest**

```dockerfile
FROM node:22.11.0-bookworm-slim@sha256:4f0exampledigestreplacewithreal
```

### Problem `:latest` causes

1. Build Monday ≠ build Friday (silent base change)
2. Prod can break overnight after a re-pull
3. You cannot explain exactly what ran during an incident
4. Security scans become inconsistent

### Recommended tagging strategy

| Tag type | Example | Use |
|----------|---------|-----|
| App semver | `myapi:1.4.2` | Release |
| Git SHA | `myapi:sha-a1b2c3d` | Traceability |
| Base pin | `python:3.12.7-slim` | Reproducible builds |
| Digest | `image@sha256:...` | Strongest immutability |

### Commands

```bash
# see what latest currently points to (it can change later)
docker pull nginx:latest
docker image inspect nginx:latest --format '{{.Id}} {{.RepoDigests}}'

# prefer explicit version
docker pull nginx:1.27.3-alpine
docker tag nginx:1.27.3-alpine myregistry.local/nginx:1.27.3-alpine
docker push myregistry.local/nginx:1.27.3-alpine
```

### Interview expectation

> We pin versions (and digests in prod) so builds are reproducible and rollbacks are exact. `:latest` is for quick local experiments only, never CI/prod policy.

---

## 6. Security vulnerabilities in images (handoff to Trivy)

Images often contain OS packages and language libraries with CVEs.

Typical loop:

1. Build image with pinned tags  
2. Scan with **Trivy**  
3. Fix Dockerfile / upgrade base / remove packages  
4. Rebuild  
5. Rescan until policy passes  
6. Push digest to registry  

Full end-to-end guide: **[`../trivy/`](../trivy/)**

---

## 7. Multi-container apps (Compose) vs multi-stage (Dockerfile)

| Goal | Tool |
|------|------|
| Smaller/safer single service image | Multi-stage **Dockerfile** |
| Run api + db + redis together | **Docker Compose** (multi-container) |

Compose example lives in [`docker-compose.md`](./docker-compose.md).

---

## 8. Quick practice lab

```bash
# 1) build a pinned, multi-stage-friendly app image
docker build -t demoapi:1.0.0 .

# 2) inspect layers
docker image history demoapi:1.0.0

# 3) run
docker run --rm -d --name demoapi -p 8080:8080 demoapi:1.0.0

# 4) verify
curl -I http://127.0.0.1:8080

# 5) scan (after Trivy installed)
trivy image demoapi:1.0.0

# 6) cleanup
docker rm -f demoapi
```

---

## 9. One-page interview speech (memorize)

> Docker packages apps as images made of read-only layers. A container is a running instance with a writable top layer. We use golden, version-pinned base images—not `:latest`. Multi-stage Dockerfiles keep build tools out of runtime images. Multi-container systems use Compose. We scan every image with Trivy, fix CVEs, rebuild, and only then push.
