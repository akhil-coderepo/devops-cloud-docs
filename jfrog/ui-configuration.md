# Artifactory UI Configuration (Step-by-Step)

Do these in the UI after install. This is what interviewers mean by “how do you set up Artifactory for a team?”

Assume UI base URL: `http://localhost:8082/` (lab) or `https://artifactory.company.com/`

---

## 1. First-time onboarding wizard

1. Open the UI URL.
2. Log in as **admin** (set/change password immediately if prompted).
3. If an onboarding / Getting Started wizard appears:
   - Set **base URL** (public URL CI will use)
   - Choose to skip optional samples if you want a clean lab
   - Finish wizard
4. Confirm you land on the Administration / Platform dashboard.

**Outcome:** Admin can access **Administration** menu.

**Interview point:** Base URL wrong → CI callbacks/links break; set it correctly early.

---

## 2. Change admin password & disable anonymous access

### Change password
1. Click user avatar → **Edit Profile** / **Change Password**
2. Set a strong password; store in password manager

### Anonymous access (important)
1. Go to **Administration → Security → General** (wording may be **Settings → Security**)
2. Ensure **Allow Anonymous Access** is **OFF** for shared/lab-with-network exposure
3. Save

**Outcome:** Unauthenticated users cannot read/write repos.

---

## 3. Create users, groups, and tokens

### Create a CI user
1. **Administration → User Management → Users → New User**
2. Username: `ci-deployer`
3. Email: `ci@example.com`
4. Password: temporary (or disable password login if token-only policy)
5. Uncheck **Can Update Profile** if you want stricter control
6. Save

### Create groups
1. **User Management → Groups → New Group**
2. Create:
   - `developers` (read)
   - `ci-deployers` (deploy)
   - `release-managers` (promote/delete if needed)
3. Add `ci-deployer` user to `ci-deployers`

### Create Access Token (preferred for CI)
1. **Administration → User Management → Access Tokens** (or Identity → Access Tokens)
2. **Generate Token**
   - Description: `github-actions-main`
   - Token scope: user `ci-deployer` (or scoped permissions if available)
   - Expiry: e.g. 90 days (rotation policy)
3. Copy token **once** → store in CI secrets (`ARTIFACTORY_TOKEN`)

**Test:**

```bash
curl -H "Authorization: Bearer $ARTIFACTORY_TOKEN" \
  http://localhost:8082/artifactory/api/system/ping
```

**Outcome:** `OK`

---

## 4. Create repositories (core UI work)

You typically create **Local + Remote + Virtual**.

### 4.1 Local release repo
1. **Administration → Repositories → Repositories → Add Repository → Local Repository**
2. Package type: **Maven** (if available in your edition) or **Generic** for labs
3. Repository Key: `libs-release-local`
4. Settings to set:
   - **Handle Releases**: Yes
   - **Handle Snapshots**: No
   - **Suppress POM consistency checks**: leave default unless needed
   - **Max Unique Snapshots**: N/A for release
   - **Includes Pattern**: `**/*`
5. Save

### 4.2 Local snapshot repo
1. Add Local Repository
2. Key: `libs-snapshot-local`
3. Handle Snapshots: **Yes**
4. Handle Releases: **No**
5. Max Unique Snapshots: e.g. `10` (retention-ish for SNAPSHOT noise)
6. Save

### 4.3 Remote repo (Maven Central proxy)
1. Add Repository → **Remote Repository**
2. Package type: Maven/Generic as available
3. Key: `maven-central-remote`
4. URL: `https://repo.maven.apache.org/maven2/`
5. Enable **Store Artifacts Locally** (cache)
6. Offline mode: Off
7. Save

**Outcome:** External deps can be cached inside Artifactory.

### 4.4 Virtual repos (what clients should use)
1. Add Repository → **Virtual Repository**
2. Key: `libs-release`
3. Add included repos (order matters for resolution):
   - `libs-release-local`
   - `maven-central-remote`
4. Save
5. Create `libs-snapshot` virtual including `libs-snapshot-local` (+ optional remotes)

**Outcome:** Maven `settings.xml` mirror points to **one** virtual URL.

---

## 5. Permission targets (RBAC in UI)

1. **Administration → User Management → Permissions → New Permission**
2. Name: `perm-ci-deploy`
3. **Repositories** tab: select `libs-release-local`, `libs-snapshot-local`
4. **Groups** tab: `ci-deployers`
5. Actions for group:
   - Read: Yes
   - Deploy/Cache: Yes
   - Delete/Overwrite: No (recommended for release)
   - Annotate: optional
6. Save
7. Create `perm-dev-read` for `developers` on virtual repos with **Read only**

**Outcome:** CI can publish; developers can download; nobody casually deletes releases.

---

## 6. Repository layouts & checksum policies (UI knobs)

On each local Maven repo, review:

| Setting | Recommendation |
|---------|----------------|
| Checksum policy | Verify checksums client-side; keep server verification on if available |
| Includes/Excludes | Default `**/*` unless path governance needed |
| Blacked-out | Use carefully to freeze a repo |
| Xray indexing | If Xray licensed, enable indexing |

For **release** repos, enable **Prevent/Forbidden re-deployment** / disable overwrite if the UI offers it.

**Interview point:** Immutable releases are a policy + UI/repo setting, not only a team guideline.

---

## 7. Proxies (corporate networks)

1. **Administration → Proxies → Add**
2. Host/port/username
3. Assign proxy to remote repos that need internet
4. Test by resolving a Central dependency via virtual repo

**Outcome:** Remote repo can reach Maven Central through corporate proxy.

---

## 8. Cleanup / retention policies (UI)

1. Find **Cleanup** / **Watches** / **Retention** (menu names vary by version)
2. Create policy examples:
   - Delete unused cached remote artifacts older than 90 days
   - Keep last N SNAPSHOT unique builds
3. Dry-run if available; then enable schedule

**Outcome:** Disk does not grow forever from SNAPSHOT + remote cache.

---

## 9. Upload / browse artifacts in UI (manual verification)

1. **Application → Artifacts** (Package browser)
2. Open `libs-release-local`
3. **Deploy** button (UI upload) OR use curl/Maven
4. Confirm GAV path appears:
   - `com/example/demo/1.0.0/demo-1.0.0.jar`
   - `demo-1.0.0.pom`

**Outcome:** Visual confirmation of publish — useful in demos/interviews.

---

## 10. Property sets / labels (optional but asked sometimes)

1. Open an artifact in browser
2. Add properties e.g. `build.name=payments`, `git.sha=a1b2c3d`, `stage=qa`
3. Use properties later for search/promotion filters

**Interview point:** Properties help traceability beyond filename/version.

---

## 11. HTTP settings / Base URL / CORS (platform)

1. **Administration → General → Settings**
2. Confirm:
   - Custom Base URL
   - Server name
3. If UI behind reverse proxy, set correct public HTTPS URL

---

## 12. End-to-end UI checklist for a Maven platform

- [ ] Admin password changed; anonymous disabled
- [ ] `ci-deployer` user + group + token created
- [ ] Local snapshot + release repos created
- [ ] Remote Central proxy created
- [ ] Virtual repos created and used by clients
- [ ] Permission targets: read vs deploy vs no overwrite
- [ ] Redeploy forbidden on release repo
- [ ] Proxy configured if required
- [ ] Cleanup/retention enabled
- [ ] Test `mvn deploy` then browse artifact in UI
- [ ] Test dependency resolve through virtual repo

---

## 13. Screenshots-style walkthrough narrative (say this in interviews)

> After install I set the base URL, disable anonymous access, create a CI user and token, then create local release/snapshot repos, a Central remote, and virtual repos. I bind deploy permissions only to the CI group and block release overwrite. Developers point Maven at the virtual URL; CI deploys with tokens. I verify in the artifact browser and add retention so caches don’t fill the disk.
