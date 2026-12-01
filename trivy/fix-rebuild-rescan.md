# Fix → Rebuild → Push → Rescan (Full Vulnerability Loop)

This is the practical lifecycle you should demonstrate in interviews and on the job.

```text
Scan  ->  Understand CVE  ->  Fix Dockerfile/base  ->  Rebuild  ->  Rescan  ->  Push
```

---

## 1. Start with a failing scan

```bash
docker build -t myapp:1.4.2 .
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:1.4.2
```

**Example outcome:**

```text
Total: 4 (HIGH: 3, CRITICAL: 1)
...
openssl  CVE-....  CRITICAL  Installed: 3.0.11  Fixed: 3.0.14
Exit code: 1
```

Meaning: image is **not** ready for production.

---

## 2. Understand the finding (simple English)

Ask yourself:

1. Is the package OS-level (`apt`/`apk`) or language-level (`pip`/`npm`)?
2. Is there a **Fixed Version**?
3. Is this package actually needed at runtime?
4. Can I remove it by switching to slim/distroless/multi-stage?

```bash
trivy image --severity CRITICAL myapp:1.4.2
```

If Fixed Version exists → upgrade path is clear.  
If unfixed → mitigate (remove package, change base, accept risk with approval, wait for patch).

---

## 3. Common fixes (choose what fits)

### Fix A — Upgrade the pinned base image

Before:

```dockerfile
FROM python:3.12.2-slim
```

After:

```dockerfile
FROM python:3.12.7-slim
```

Or better: your company golden image.

```dockerfile
FROM ghcr.io/my-org/golden/python:3.12.7-2026.11.01
```

### Fix B — Multi-stage so build tools never ship

If CVEs are in compilers/Maven/Go toolchain, keep them in builder stage only.

```dockerfile
FROM golang:1.23.4 AS builder
...
FROM gcr.io/distroless/static:nonroot
COPY --from=builder /out/app /app
```

### Fix C — Upgrade language dependencies

```bash
# Python example
pip install --upgrade "cryptography>=43.0.0"
pip freeze > requirements.txt
```

```bash
# Node example
npm update
# or bump package.json and npm install
```

### Fix D — Remove unnecessary packages

```dockerfile
# bad: debug tools left in runtime image
RUN apt-get update && apt-get install -y curl vim git openssh-client
```

Runtime images should be minimal. Fewer packages = fewer CVEs.

### Fix E — Distroless / alpine / slim tradeoffs

| Choice | Benefit | Watch-out |
|--------|---------|-----------|
| `slim` | Smaller than full | Still has OS packages |
| `alpine` | Very small | musl compatibility issues sometimes |
| `distroless` | Almost no shell/packages | Harder to exec/debug |

---

## 4. Rebuild after changes

```bash
docker build -t myapp:1.4.3 .
docker images | head
```

**Outcome:** New local image tag with your fixes.

Use a **new tag** (`1.4.3` or git SHA). Don’t silently reuse a tag that already shipped if you need audit clarity.

---

## 5. Rescan (prove the fix)

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 myapp:1.4.3
```

**Good outcome:**

```text
Total: 0 (HIGH: 0, CRITICAL: 0)
Exit code: 0
```

**If still failing:** read the new report and continue the loop. Sometimes upgrading one library reveals the next required bump.

Compare old vs new:

```bash
trivy image --severity HIGH,CRITICAL myapp:1.4.2 | tee old.txt
trivy image --severity HIGH,CRITICAL myapp:1.4.3 | tee new.txt
```

---

## 6. Push only after scan passes

```bash
docker tag myapp:1.4.3 ghcr.io/akhil-coderepo/myapp:1.4.3
docker push ghcr.io/akhil-coderepo/myapp:1.4.3

# capture digest
docker image inspect ghcr.io/akhil-coderepo/myapp:1.4.3 --format '{{index .RepoDigests 0}}'
```

**Outcome:** Registry has the fixed image. Deploy by tag+digest.

Optional: scan the remote reference again after push.

```bash
trivy image ghcr.io/akhil-coderepo/myapp:1.4.3
```

---

## 7. Full demo script (copy/paste lab)

```bash
# 0) prerequisites: docker + trivy installed
trivy --version
docker version

# 1) build
docker build -t demoapp:0.1.0 .

# 2) first scan (may fail)
trivy image --severity HIGH,CRITICAL demoapp:0.1.0 || true

# 3) fix Dockerfile / deps manually, then:
docker build -t demoapp:0.1.1 .

# 4) gate scan
trivy image --exit-code 1 --severity HIGH,CRITICAL demoapp:0.1.1

# 5) push (example)
# docker tag demoapp:0.1.1 ghcr.io/akhil-coderepo/demoapp:0.1.1
# docker push ghcr.io/akhil-coderepo/demoapp:0.1.1

# 6) final scan evidence for change ticket
trivy image --format table --severity HIGH,CRITICAL demoapp:0.1.1
```

---

## 8. What to write in a ticket / interview story

Use this STAR-style answer:

> We scanned `myapp:1.4.2` with Trivy and found a CRITICAL OpenSSL CVE. Fixed version was available in a newer slim base. I pinned `python:3.12.7-slim`, rebuilt as `1.4.3`, rescanned with `--exit-code 1` (clean), pushed digest to GHCR, and added the same Trivy gate in CI so regressions cannot ship.

---

## 9. If the image is already affected in production

1. Confirm digest currently deployed  
2. Scan that exact digest  
3. Build patched image  
4. Rescan  
5. Roll forward (preferred) or rollback to last known clean digest  
6. Add CI gate + golden base upgrade so it doesn’t repeat  

Persistence note: patching a running container with `exec apt-get install` is **not** a real fix. Rebuild the image.
