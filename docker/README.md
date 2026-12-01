# Docker — Complete Learning Hub

End-to-end Docker notes for labs, production bootstrap, and interviews.  
**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Verified against:** Docker Engine **29.10.x** (Dec 2026)

---

## How to use this folder

Open files in order if you are learning from scratch. Jump to any topic if you already know the basics.

| # | Document | What you will learn |
|---|----------|---------------------|
| 1 | [installation-linux.md](./installation-linux.md) | Ubuntu/RHEL install, minimum hardware, permissions, post-install |
| 2 | [installation-windows.md](./installation-windows.md) | Docker Desktop + WSL2, requirements, common Windows pitfalls |
| 3 | [dockerfile.md](./dockerfile.md) | Writing Dockerfiles end-to-end, multi-stage, best practices |
| 4 | [commands.md](./commands.md) | Build, run, images, containers, prune, inspect, exec, logs |
| 5 | [networking.md](./networking.md) | Bridge, host, none, overlay, port mapping, DNS, debugging net |
| 6 | [docker-compose.md](./docker-compose.md) | Compose file, services, volumes, networks, profiles |
| 7 | [troubleshooting.md](./troubleshooting.md) | Debug failed starts, permission issues, disk, DNS, ports |
| 8 | [interview-questions.md](./interview-questions.md) | 80+ scenario-based Q&A: networking, volumes, envs, exec, security, Compose, CI/CD |

---

## Quick mental model

```
Dockerfile  -->  docker build  -->  Image  -->  docker run  -->  Container
                                      ^
                                      |
                              Registry (pull/push)
```

- **Image** = immutable template (layers + metadata)
- **Container** = running (or stopped) instance of an image
- **Registry** = store for images (Docker Hub, ECR, ACR, GHCR, Harbor)
- **Compose** = multi-container app definition as YAML

---

## Minimum lab checklist

- [ ] Docker installed (Linux Engine or Windows Desktop)
- [ ] `docker version` shows Client + Server
- [ ] `docker run hello-world` succeeds
- [ ] User can run Docker without constant `sudo` (Linux group) **or** understands rootless
- [ ] Built at least one custom image from a Dockerfile
- [ ] Used port mapping (`-p`) and verified from host
- [ ] Used a user-defined bridge network between two containers
- [ ] Wrote a `docker-compose.yml` with service + volume + network
- [ ] Pruned unused images/containers safely

---

## Official references

- Install: https://docs.docker.com/engine/install/
- Dockerfile reference: https://docs.docker.com/reference/dockerfile/
- CLI: https://docs.docker.com/reference/cli/docker/
- Networking: https://docs.docker.com/engine/network/
- Compose: https://docs.docker.com/compose/
