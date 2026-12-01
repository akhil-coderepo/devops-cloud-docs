# Trivy Advanced Scanning (SBOM, Secrets, Misconfig, Policy)

---

## 1. Scan types beyond `trivy image`

| Command | Scans |
|---------|-------|
| `trivy image` | Container image CVEs (+ more with flags) |
| `trivy fs` | Filesystem / repo (lockfiles, etc.) |
| `trivy config` | Misconfigurations (Dockerfile, K8s, Terraform) |
| `trivy repo` | Remote git repository |
| `trivy k8s` | Live cluster resources (if supported in your version) |
| `trivy sbom` / SBOM formats | Generate or scan SBOMs |

```bash
trivy fs --scanners vuln,secret,misconfig .
trivy config .
trivy image --scanners vuln,secret,misconfig app:1.4.2
```

---

## 2. Generate SBOM (interview + compliance)

```bash
trivy image --format cyclonedx --output app-sbom.json app:1.4.2
trivy image --format spdx-json --output app-spdx.json app:1.4.2
ls -l app-sbom.json
```

**Outcome:** Machine-readable software bill of materials for audits and dependency tracking.

Scan an SBOM:

```bash
trivy sbom app-sbom.json
```

---

## 3. Secret scanning

```bash
trivy fs --scanners secret --severity HIGH,CRITICAL .
```

**Outcome:** Finds hardcoded keys/tokens in repo before they enter images.

---

## 4. Dockerfile / IaC misconfigurations

```bash
trivy config --severity HIGH,CRITICAL .
```

Examples of findings: running as root, using untrusted bases, privileged containers in K8s YAML.

---

## 5. Policy gating matrix

| Environment | Typical gate |
|-------------|--------------|
| PR build | Fail on CRITICAL |
| Main/release | Fail on HIGH,CRITICAL |
| Legacy exception | Ticketed `.trivyignore` with expiry |

```bash
trivy image --exit-code 1 --severity CRITICAL app:${GIT_SHA}
trivy image --exit-code 1 --severity HIGH,CRITICAL app:${GIT_SHA}
```

---

## 6. `.trivyignore` (use carefully)

```text
# .trivyignore
CVE-2024-12345  # ticket INC-778; expires 2026-03-01; not reachable path
```

```bash
trivy image --ignorefile .trivyignore app:1.4.2
```

**Interview point:** Ignore ≠ fixed. Requires risk acceptance.

---

## 7. Offline / air-gapped DB

```bash
trivy image --download-db-only
# copy cache DB to air-gapped runner
trivy image --skip-db-update --cache-dir /path/to/cache app:1.4.2
```

---

## 8. Private registry auth

```bash
docker login ghcr.io
trivy image ghcr.io/org/app:1.4.2
# or TRIVY_USERNAME / TRIVY_PASSWORD env vars (version-dependent)
```

---

## 9. Report artifacts in CI

```bash
trivy image --format table --output trivy.txt app:1.4.2
trivy image --format json --output trivy.json app:1.4.2
trivy image --format sarif --output trivy.sarif app:1.4.2
```

Archive reports with the build for audit.

---

## 10. Interview soundbite

> Trivy isn’t only image CVEs—we scan secrets and misconfigs, emit CycloneDX/SPDX SBOMs, gate CI by severity, and manage exceptions with tracked ignores.
