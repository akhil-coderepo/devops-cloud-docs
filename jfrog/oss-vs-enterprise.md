# Artifactory OSS vs Pro / Enterprise

Interviewers often ask: “Is JFrog free? What do we lose with OSS?”

---

## 1. Simple comparison

| Area | Artifactory OSS | Artifactory Pro / Enterprise (commercial) |
|------|-----------------|-------------------------------------------|
| Cost | Free (open source distribution) | Licensed |
| Generic repos | Yes | Yes |
| Maven / Gradle repos | Limited historically; check current OSS feature matrix for your version | Full Maven support typically expected in Pro |
| Docker registry features | Limited / edition-dependent | Full Docker/Helm/OCI features commonly in Pro |
| HA clustering | Not the OSS focus | Enterprise HA |
| Advanced security / Xray | Not included | Xray & advanced security add-ons |
| Support | Community | Vendor support/SLA |
| Federation / advanced replication | Limited | Enterprise features |

> **Important:** JFrog editions and exact OSS feature sets change over time. Always verify the feature matrix for **your exact version** before promising Docker+Maven-all-in-one on OSS in production.

For learning DevOps concepts (repos, auth, permissions, Maven deploy, promotion ideas), **OSS via Docker Compose** is enough to practice.

For many companies’ real Maven+Docker platform standards, **Pro/Enterprise** (or alternatives like Nexus) is what’s actually purchased.

---

## 2. What you can still learn on OSS

- Repository concepts: local / remote / virtual  
- Users, groups, permission targets  
- Access tokens & basic auth  
- Uploading/downloading artifacts via UI/REST  
- Wiring Maven `settings.xml` patterns  
- Backup/restore mindset, storage volumes  
- CI secret handling  

---

## 3. Common enterprise add-ons you’ll hear

- **JFrog Xray** — deep CVE/license scanning of artifacts  
- **Mission Control / Platform** — multi-instance governance  
- **Access Federation** — centralized identity  
- **Projects** — multi-team isolation  

Trivy (see [`../trivy/`](../trivy/)) is a popular open scanner used alongside registries even when Xray isn’t available.

---

## 4. Interview soundbite

> Artifactory OSS is great for learning repository management. Commercial editions unlock broader package types, HA, support, and security products like Xray. In interviews I separate *concepts* (immutable versions, virtual repos, RBAC) from *edition-specific features*.
