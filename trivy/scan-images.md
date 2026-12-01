# Scan Docker Images with Trivy (Commands + Sample Output)

This page shows exactly what to run, what you should see, and how to read the result.

---

## 1. Scan a local image (most common)

First, make sure the image exists locally:

```bash
docker images
```

**Example output:**

```text
REPOSITORY   TAG           IMAGE ID       CREATED       SIZE
myapp        1.4.2         9f2a1c...      2 hours ago   120MB
nginx        1.27.3-alpine 2c9e9d...      3 weeks ago   21MB
```

Scan it:

```bash
trivy image myapp:1.4.2
```

**Example output (shortened):**

```text
myapp:1.4.2 (debian 12.7)
=========================
Total: 12 (UNKNOWN: 0, LOW: 3, MEDIUM: 5, HIGH: 3, CRITICAL: 1)

┌───────────────┬────────────────┬──────────┬──────────────┬───────────────────┬───────────────┐
│    Library    │ Vulnerability  │ Severity │    Status    │ Installed Version │ Fixed Version │
├───────────────┼────────────────┼──────────┼──────────────┼───────────────────┼───────────────┤
│ openssl       │ CVE-2024-XXXX  │ CRITICAL │ fixed        │ 3.0.11-1~deb12u1  │ 3.0.14-1~deb12u2 │
│ curl          │ CVE-2024-YYYY  │ HIGH     │ fixed        │ 7.88.1-10+deb12u5 │ 7.88.1-10+deb12u8 │
└───────────────┴────────────────┴──────────┴──────────────┴───────────────────┴───────────────┘
```

### How to read this (simple English)

| Column | Meaning |
|--------|---------|
| Library | Package that has the bug |
| Vulnerability | CVE ID |
| Severity | How bad (CRITICAL/HIGH/MEDIUM/LOW) |
| Status | Often whether a fix exists |
| Installed Version | What your image currently has |
| Fixed Version | What you should upgrade to |

**Outcome:** You now know *what is vulnerable* and often *how to fix it*.

---

## 2. Show only the serious issues

```bash
trivy image --severity HIGH,CRITICAL myapp:1.4.2
```

**Outcome:** Cleaner report for on-call / CI. Ignores LOW/MEDIUM noise.

---

## 3. Fail the command if vulnerabilities exist (CI gate)

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:1.4.2
echo $?
```

**Possible outcomes:**

- Exit code `0` → no HIGH/CRITICAL found (good to promote)
- Exit code `1` → findings exist (fail the pipeline)

Interviewers love this pattern because it proves you can **enforce** scanning, not only “run a tool”.

---

## 4. Useful output formats

### Table (default, human friendly)

```bash
trivy image --format table myapp:1.4.2
```

### JSON (for automation)

```bash
trivy image --format json -o trivy-report.json myapp:1.4.2
ls -l trivy-report.json
```

**Outcome:** Machine-readable report you can archive in CI artifacts.

### SARIF (GitHub code scanning style)

```bash
trivy image --format sarif -o trivy-results.sarif myapp:1.4.2
```

---

## 5. Scan an image from a registry

```bash
docker pull nginx:1.27.3-alpine
trivy image nginx:1.27.3-alpine
```

Or let Trivy pull/remote-scan depending on setup:

```bash
trivy image docker.io/library/nginx:1.27.3-alpine
```

Always prefer **pinned versions**, never `:latest`.

---

## 6. Scan by digest (strongest reproducibility)

```bash
docker image inspect myapp:1.4.2 --format '{{index .RepoDigests 0}}'
trivy image myapp@sha256:REPLACE_WITH_REAL_DIGEST
```

**Outcome:** You scan exactly the bits you will deploy.

---

## 7. Scan Dockerfile / misconfigurations too

Trivy is not only CVEs in packages. It can also catch bad Dockerfile practices.

```bash
trivy config .
trivy config ./Dockerfile
```

**Example finding ideas:** running as root, using untrusted bases, missing healthchecks (rule packs vary).

Also:

```bash
trivy fs --severity HIGH,CRITICAL .
```

**Outcome:** Scans files in the repo (lockfiles, etc.) before image build.

---

## 8. Filter and focus

```bash
# ignore unfixed vulns (sometimes used carefully)
trivy image --ignore-unfixed myapp:1.4.2

# write ignore file for accepted risks (use sparingly)
# .trivyignore
# CVE-2024-AAAA
```

```bash
trivy image --ignorefile .trivyignore myapp:1.4.2
```

**Interview caution:** Ignoring CVEs needs written risk acceptance, not silent habit.

---

## 9. Scan using Trivy container (if binary not installed)

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.58.0 image myapp:1.4.2
```

**Outcome:** Same style report, tool runs inside a container.  
**Security note:** Mounting docker.sock is powerful; use only on trusted build agents.

---

## 10. What interviewers expect when they say “How do you scan images?”

Say this out loud:

1. Build with pinned tags (not `:latest`)
2. `trivy image --severity HIGH,CRITICAL app:version`
3. Read CVE + fixed version
4. Patch base/packages or move to golden/distroless
5. Rebuild and rescan
6. In CI use `--exit-code 1` so bad images cannot ship
7. Push digest only after scan passes

Next step: [fix-rebuild-rescan.md](./fix-rebuild-rescan.md)
