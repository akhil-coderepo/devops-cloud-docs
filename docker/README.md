# Docker — Complete Learning Hub

End-to-end Docker notes for labs, production bootstrap, and interviews.  
**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Verified against:** Docker Engine **29.10.x** (Dec 2026)

---

## How to use this folder

| # | Document | What you will learn |
|---|----------|---------------------|
| 1 | [how-docker-works.md](./how-docker-works.md) | Layers, golden images, multi-stage, why never use `:latest` |
| 2 | [installation-linux.md](./installation-linux.md) | Ubuntu/RHEL install, min hardware, permissions |
| 3 | [installation-windows.md](./installation-windows.md) | Docker Desktop + WSL2 |
| 4 | [dockerfile.md](./dockerfile.md) | Writing Dockerfiles end-to-end |
| 5 | [commands.md](./commands.md) | Build/run/images/prune/exec/logs |
| 6 | [networking.md](./networking.md) | Drivers, DNS, port mapping |
| 7 | [docker-compose.md](./docker-compose.md) | Multi-container apps |
| 8 | [volumes-and-persistence.md](./volumes-and-persistence.md) | Named/bind/tmpfs, backup/restore, Compose `-v` danger |
| 9 | [security-hardening.md](./security-hardening.md) | Non-root, caps, read-only, BuildKit secrets, supply chain |
| 10 | [troubleshooting.md](./troubleshooting.md) | Debug failures |
| 11 | [interview-questions.md](./interview-questions.md) | Commands + outputs + advanced scenarios |

**Image scanning (Trivy):** [`../trivy/`](../trivy/) — install, scan, fix, rebuild, rescan, best practices, interview Qs.

---

## Quick mental model

```
Dockerfile  -->  docker build  -->  Image (layers)  -->  docker run  -->  Container
                                         ^
                                         |
                                   Registry + Trivy scan
```

Rules we follow in this repo:

- Pin versions (never deploy `:latest`)
- Prefer golden/minimal bases
- Use multi-stage builds for compiled apps
- Persist data with named volumes
- Scan every image with Trivy before push

---

## Official references

- https://docs.docker.com/
- https://trivy.dev/
