# Best Practices to Avoid Docker Image Vulnerabilities

Use this as your “how we don’t get burned again” checklist after learning Trivy.

---

## 1. Never use `:latest`

**Why:** `:latest` moves. Yesterday’s clean image can become tomorrow’s vulnerable image without your Dockerfile changing.

**Do this instead:**

```dockerfile
FROM node:22.11.0-bookworm-slim
```

```bash
docker pull nginx:1.27.3-alpine
```

In production, prefer digest pins:

```dockerfile
FROM node:22.11.0-bookworm-slim@sha256:REPLACE
```

---

## 2. Start from golden / minimal bases

- Use org **golden images** when available
- Prefer `slim`, `alpine`, or `distroless` over fat full OS images
- Don’t install `vim`, `curl`, `git`, compilers in runtime images “just in case”

**Problem solved:** Fewer packages → fewer CVEs → less patch work.

---

## 3. Use multi-stage builds

Keep Maven/Go/Node build toolchains in builder stage.  
Ship only the runtime artifact.

See: [../docker/how-docker-works.md](../docker/how-docker-works.md)

---

## 4. Scan in every pipeline (fail on HIGH/CRITICAL)

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${GIT_SHA}
```

**Outcome:** Vulnerable images cannot be promoted “by accident”.

Policy example many teams use:

- Block CRITICAL always
- Block HIGH for internet-facing apps
- Track MEDIUM with SLA

---

## 5. Rebuild regularly even if app code didn’t change

OS/base CVEs appear over time. Schedule:

- weekly rebuild of service images from updated golden bases
- emergency rebuild when CRITICAL CVE hits your bases

---

## 6. Don’t “patch” production containers by hand

Bad:

```bash
docker exec -u root app apt-get update && apt-get install -y --only-upgrade openssl
```

This drifts from the image, disappears on recreate, and bypasses auditability.

Good: fix Dockerfile/base → rebuild → rescan → redeploy same immutable artifact style.

---

## 7. Manage secrets correctly

- No passwords in Dockerfile `ENV`
- No secrets in git
- Use secret managers / orchestrator secrets
- Remember deleted secret layers can still exist in image history

Secrets aren’t always CVEs, but they are critical security findings.

---

## 8. Reduce attack surface at runtime

- Run as non-root (`USER`)
- Read-only root filesystem when possible
- Drop capabilities
- No `--privileged`
- Don’t mount docker.sock into apps
- Publish only required ports
- Segment networks (frontend/backend)

---

## 9. Keep dependency lockfiles + upgrade intentionally

- `package-lock.json`, `go.sum`, `requirements.txt`/`poetry.lock`
- Dependabot/Renovate for controlled upgrades
- Rescan after dependency bumps

---

## 10. Accept risk formally when needed

If a CVE has no fix yet:

1. Document exposure (is package reachable?)
2. Add compensating controls
3. Record exception with expiry date
4. Use `.trivyignore` only with ticket reference

Never silently ignore CRITICAL forever.

---

## 11. Recommended team workflow (end-to-end)

```text
1. Developer PR builds image with pinned tags
2. Trivy scan in CI (fail on HIGH/CRITICAL)
3. Merge only if scan passes + tests pass
4. Push digest to registry
5. Deploy digest to staging
6. Promote same digest to prod
7. Platform team refreshes golden bases + announces rebuild window
```

---

## 12. Quick “affected image” response playbook

If Trivy/security alert says an image is affected:

1. Identify deployed digest
2. Scan that digest
3. Patch base/deps
4. Rebuild new version
5. Rescan until gate passes
6. Deploy new digest
7. Retire old tag/digest from use
8. Add regression CI check / base bump

---

## 13. Commands worth memorizing

```bash
trivy --version
trivy image --severity HIGH,CRITICAL myapp:1.4.3
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.3
trivy image --format json -o report.json myapp:1.4.3
trivy config .
docker build -t myapp:1.4.4 .
docker push ghcr.io/org/myapp:1.4.4
```
