# Trivy Interview Questions (Commands + Expected Output)

Each question includes:

- **Answer**
- **What the interviewer expects**
- **Commands**
- **Example outcome**

---

### 1) What is Trivy, in simple words?

**Answer:**  
Trivy is a security scanner. You give it a Docker image (or folder/IaC files), and it tells you known vulnerabilities (CVEs) and often the version that fixes them.

**Interviewer expects:** Tool purpose + where it fits (CI before deploy).

```bash
trivy --version
trivy image nginx:1.27.3-alpine
```

**Example outcome:** A table of libraries, CVE IDs, severity, installed version, fixed version.

---

### 2) Why scan images if the Dockerfile looks fine?

**Answer:**  
Your Dockerfile can be “correct” and still inherit vulnerable OS packages from the base image, or vulnerable libraries from `requirements.txt`/`package-lock.json`. Scanning checks the final built artifact, not just your text file.

**Interviewer expects:** Difference between source review and artifact scanning.

```bash
docker build -t myapp:1.0.0 .
trivy image myapp:1.0.0
```

---

### 3) Walk me through your scan → fix → rescan process.

**Answer:**  
Build → Trivy scan → read CRITICAL/HIGH → upgrade base/deps or multi-stage → rebuild new tag → scan with `--exit-code 1` → push only if clean.

**Interviewer expects:** A closed loop, not “we run Trivy sometimes.”

```bash
docker build -t myapp:1.0.1 .
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.0.1
docker push ghcr.io/org/myapp:1.0.1
```

**Outcome if clean:** exit code `0`, total HIGH/CRITICAL = 0.

---

### 4) How do you fail a pipeline when vulnerabilities are found?

**Answer:** Use `--exit-code 1` with severity filters.

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${GIT_SHA}
echo $?
```

**Outcome:** `1` fails Jenkins/GitHub Actions stage; `0` passes.

**Interviewer expects:** Enforcement, not reporting-only.

---

### 5) Do you scan `:latest`? Why/why not?

**Answer:** No for real pipelines. `:latest` changes underneath you. Pin versions/digests, scan those immutable references.

```bash
# bad
trivy image myapp:latest

# good
trivy image myapp:1.4.2
trivy image myapp@sha256:abc123...
```

---

### 6) CRITICAL CVE has a fixed version — what do you do?

**Answer:** Upgrade the package/base to the fixed version (or newer golden base), rebuild, rescan, deploy new digest.

```bash
# after bumping Dockerfile base
docker build -t myapp:1.4.3 .
trivy image --severity CRITICAL myapp:1.4.3
```

**Outcome:** That CVE disappears from report (or severity count drops).

---

### 7) CRITICAL CVE has no fixed version yet — what then?

**Answer:**  
Evaluate exploitability, remove the package if possible, switch base/distroless, add compensating controls, document temporary exception with expiry. Don’t pretend ignore equals fixed.

```bash
trivy image --ignore-unfixed myapp:1.4.2   # awareness only
```

**Interviewer expects:** Risk management maturity, not panic or silent ignore.

---

### 8) Where do you install Trivy — in the app image or on the build agent?

**Answer:** On the **build agent/CI**, not inside the production app image. The scanner is a build/security tool.

**Outcome expectation:** App image stays minimal; CI has Trivy binary or Trivy action/container.

---

### 9) How do you scan private registry images?

**Answer:** Authenticate to registry first, then scan the private reference.

```bash
docker login ghcr.io
trivy image ghcr.io/akhil-coderepo/myapp:1.4.2
```

**Outcome:** Trivy can read the image layers and report CVEs.

---

### 10) What’s the difference between `trivy image`, `trivy fs`, and `trivy config`?

**Answer:**

- `image` → scan container image
- `fs` → scan project filesystem/lockfiles
- `config` → scan misconfigurations (Dockerfile/K8s/Terraform, etc.)

```bash
trivy image myapp:1.4.2
trivy fs --severity HIGH,CRITICAL .
trivy config .
```

**Interviewer expects:** You know Trivy is broader than “docker CVE tool”.

---

### 11) How does Trivy relate to golden images?

**Answer:** Platform team maintains golden bases and scans them. App teams inherit fewer surprises. Apps still scan final images because app deps add CVEs too.

```bash
trivy image ghcr.io/org/golden/python:3.12.7
trivy image myapp:1.4.2
```

---

### 12) Multi-stage builds reduced CVEs — explain why.

**Answer:** Build tools with many packages never enter the final image. Final runtime image has fewer libraries, so fewer CVEs.

```bash
docker build -t myapp:multi .
trivy image myapp:multi
```

**Outcome:** Often much smaller vulnerability count than single-stage builder image.

---

### 13) Can Trivy replace all security tools?

**Answer:** No. It is strong for vuln/misconfig scanning. You still need secure coding, secret scanning, runtime controls, network policies, RBAC, penetration testing, etc.

**Interviewer expects:** Balanced answer.

---

### 14) Show me how you’d prove a release is safe enough to ship.

**Answer:**  
“Image built from pinned golden base, CI ran unit tests, Trivy gate passed for HIGH/CRITICAL, SBOM/report archived, digest pushed, staging deployed same digest.”

```bash
trivy image --format json -o trivy-1.4.3.json myapp:1.4.3
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.3
```

**Outcome:** Evidence artifacts + green gate.

---

### 15) Scenario: Prod image flagged after deploy. Your first steps?

**Answer:**  
1) Identify deployed digest  
2) `trivy image <digest>`  
3) Determine severity/exploitability  
4) Patch/rebuild  
5) Rescan  
6) Roll forward  
7) Add CI gate if missing  

```bash
trivy image myregistry/myapp@sha256:DEPLOYED
docker build -t myapp:1.4.4 .
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.4
```

---

### 16) Is mounting docker.sock to run Trivy in a container safe?

**Answer:** It works, but docker.sock access is powerful (root-equivalent). Prefer Trivy binary on CI runner, or carefully controlled builders.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.58.0 image myapp:1.4.2
```

---

### 17) What severities do you block?

**Answer (example policy):** Block CRITICAL always; block HIGH for production internet-facing services; MEDIUM tracked with SLA. Policy should be written, not vibes.

```bash
trivy image --exit-code 1 --severity CRITICAL,HIGH myapp:1.4.2
```

---

### 18) How do you keep scans fast in CI?

**Answer:** Cache Trivy DB between jobs, scan only built images, don’t scan `:latest` randomly, use severity filters in gates, parallelize wisely.

```bash
trivy image --download-db-only
trivy image --severity HIGH,CRITICAL myapp:${GIT_SHA}
```

---

### 19) What is an SBOM and how do you generate one with Trivy?

**Answer:**  
Software Bill of Materials lists components in the image/app. Generate CycloneDX/SPDX for compliance.

```bash
trivy image --format cyclonedx --output sbom.json app:1.4.2
```

**Outcome:** `sbom.json` artifact archived in CI.

---

### 20) How do you scan for secrets and misconfigurations?

```bash
trivy fs --scanners vuln,secret,misconfig .
trivy config .
```

**Answer:**  
Catch hardcoded keys and bad Dockerfile/K8s settings before ship.

---

### 21) When is `.trivyignore` acceptable?

**Answer:**  
Only with ticketed risk acceptance, owner, expiry, and compensating controls — never as silent permanent mute.

---

### 22) Air-gapped scanning approach?

**Answer:**  
Download DB on connected host, transfer cache, scan with skip-update flags on offline runner.

---

### 23) Difference between scanning jar vs scanning final image?

**Answer:**  
Image scan includes OS packages + app libs in the runtime artifact. Jar-only misses base image CVEs. Always scan the image you deploy.

---

### 24) How do Trivy and JFrog Xray compare in interviews?

**Answer:**  
Both find vulns. Xray integrates tightly into Artifactory policies; Trivy is widely used open scanner in CI for images/IaC/secrets/SBOM. Many orgs use Trivy even without Xray.

---

## Coverage checklist

- [ ] Install + DB update  
- [ ] image/fs/config scanners  
- [ ] severity gates `--exit-code 1`  
- [ ] fix → rebuild → rescan loop  
- [ ] SBOM export  
- [ ] secrets + misconfig  
- [ ] ignore policy discipline  
- [ ] private registry / offline  
- [ ] CI report artifacts  

## Mini mock interview (Trivy)

1. What is Trivy?  
2. Show command to fail CI on HIGH/CRITICAL.  
3. Explain fix loop after CRITICAL CVE.  
4. Why pinning beats `:latest`.  
5. Why multi-stage + golden images help Trivy results.  
6. What if no fixed version exists?  
7. Generate SBOM  
8. Secrets/misconfig scan  
9. When to use `.trivyignore`  

If you can answer those with commands, you’re ready.

Related: [advanced-scanning.md](./advanced-scanning.md)
