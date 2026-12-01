# Trivy — Docker Image Vulnerability Scanning Hub

**Trivy** (people sometimes pronounce/type it like “trivia”) is an open-source scanner from Aqua Security.  
It finds **security vulnerabilities** (and more) in:

- Container images
- Filesystems / repos
- Infrastructure as Code (Terraform, K8s YAML, Dockerfile misconfigs)
- SBOM / licenses (depending on mode)

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Official docs:** https://trivy.dev/  
**GitHub:** https://github.com/aquasecurity/trivy

---

## Why Trivy exists (problem statement)

Docker images include OS packages + app libraries. Many have known CVEs.  
If you push without scanning, you may deploy images with critical remote-code-execution bugs.

Trivy answers:

> “What is vulnerable in this image, how bad is it, and what should I upgrade?”

---

## Documents in this folder

| File | Purpose |
|------|---------|
| [installation.md](./installation.md) | Install Trivy on Linux, Windows, macOS, CI |
| [scan-images.md](./scan-images.md) | Scan Docker images end-to-end with commands + sample output |
| [fix-rebuild-rescan.md](./fix-rebuild-rescan.md) | Fix CVEs → rebuild → push → scan again loop |
| [advanced-scanning.md](./advanced-scanning.md) | SBOM, secrets, misconfig, ignore policy, offline, reports |
| [best-practices.md](./best-practices.md) | How to avoid vulnerabilities in future |
| [interview-questions.md](./interview-questions.md) | Trivy + Docker security interview scenarios |

Related Docker docs:

- [../docker/how-docker-works.md](../docker/how-docker-works.md) — layers, golden images, multi-stage, pin versions
- [../docker/](../docker/) — full Docker hub

---

## 60-second mental model

```text
Build image (pinned tags)
        |
        v
   trivy image myapp:1.4.2
        |
   CRITICAL/HIGH found?
     /         \
   yes          no
    |            |
  fix Dockerfile  push digest to registry
  rebuild
  scan again
```

---

## Quick start (after install)

```bash
# scan a local image
trivy image nginx:1.27.3-alpine

# only show HIGH and CRITICAL
trivy image --severity HIGH,CRITICAL myapp:1.4.2

# fail CI if HIGH/CRITICAL exist
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.2
```

---

## Learning order

1. Install Trivy  
2. Scan a known image and read the report  
3. Build a vulnerable sample → scan → fix → rebuild → rescan  
4. Add Trivy to CI with `--exit-code 1`  
5. Practice interview questions  
