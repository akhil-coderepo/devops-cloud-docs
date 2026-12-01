# Repositories, Versioning & Authentication

---

## 1. Repository types (must memorize)

| Type | Purpose | Example |
|------|---------|---------|
| **Local** | Store artifacts your org produces | `libs-release-local` |
| **Remote** | Proxy/cache an external repo | `maven-central-remote` |
| **Virtual** | Aggregate local+remote under one URL | `libs-release` (virtual) |

**Why virtual repos matter:** Maven `settings.xml` points to **one** virtual URL; Artifactory routes resolve/deploy according to rules.

```text
mvn clients
   |
   v
libs-release (virtual)
   ├── libs-release-local (local publishes)
   └── maven-central-remote (proxy Central)
```

---

## 2. Package / repo layouts you’ll configure

Depending on edition/features:

- Generic (always good for labs)
- Maven
- Gradle
- npm
- Docker / Helm / OCI (often commercial feature set)

For Maven learning path, create:

1. `libs-snapshot-local`  
2. `libs-release-local`  
3. `maven-central-remote`  
4. Virtual `libs-snapshot` / `libs-release`

---

## 3. Versioning best practices

| Practice | Why |
|----------|-----|
| Immutable release versions | `1.4.2` never overwritten |
| SNAPSHOT only in snapshot repos | Dev iteration |
| Include unique CI metadata when needed | `1.4.2-b348` / git SHA |
| Deny redeploy on release repos | Prevent supply-chain confusion |
| Keep POM + jar together | Maven consumers need metadata |

Upload path example (generic):

```text
my-app/1.4.2/my-app-1.4.2.jar
my-app/1.4.2/my-app-1.4.2.pom
```

Maven layout is GAV-based:

```text
com/example/payments-api/1.4.2/payments-api-1.4.2.jar
```

---

## 4. Authentication methods

### Basic auth (lab)

```bash
curl -u user:password ...
```

### Access token (preferred for CI)

```bash
curl -H "Authorization: Bearer $ARTIFACTORY_TOKEN" \
  https://artifactory.example.com/artifactory/api/system/ping
```

### Maven settings server

```xml
<server>
  <id>jfrog-releases</id>
  <username>ci-deployer</username>
  <password>${env.ARTIFACTORY_TOKEN}</password>
</server>
```

Some setups use username `token` / password `<reference-token>` — follow your Artifactory Access docs for the exact token format.

---

## 5. Users, groups, permissions (RBAC)

Minimum production-like model:

| Identity | Can do |
|----------|--------|
| `developers` | Read virtual repos |
| `ci-deployer` | Deploy to snapshot/release local |
| `release-managers` | Promote / overwrite policies (if any) |
| `admins` | Configure system |

Permission targets bind groups → repos → actions (deploy/read/delete/annotate).

**Never** let CI use personal admin passwords.

---

## 6. Commands cheat sheet

```bash
# ping
curl -H "Authorization: Bearer $TOKEN" \
  https://HOST/artifactory/api/system/ping

# upload generic
curl -H "Authorization: Bearer $TOKEN" \
  -T build/app.jar \
  "https://HOST/artifactory/lab-generic-local/app/1.0.0/app-1.0.0.jar"

# download
curl -H "Authorization: Bearer $TOKEN" \
  -O \
  "https://HOST/artifactory/lab-generic-local/app/1.0.0/app-1.0.0.jar"

# list storage summary (admin APIs vary by version)
curl -H "Authorization: Bearer $TOKEN" \
  https://HOST/artifactory/api/storageinfo
```

**Outcome:** `OK` on ping; 201 on upload; file retrieved on download.

---

## 7. Interview soundbite

> Local repos store our binaries, remote repos cache upstream, virtual repos give clients a single endpoint. Releases are immutable, auth uses tokens, and CI gets least-privilege deploy permissions.
