# Keycloak — Complete End-to-End Guide

Identity and access for apps/APIs: concepts, Cognito comparison, Docker & EKS, realms/multi-app, JWT, UI, integration. Interviews: [interview-questions.md](./interview-questions.md).

**Lab version:** **26.8.2** · image `quay.io/keycloak/keycloak:26.8.2`

---

## Contents

- [1. What is Keycloak?](#1-what-is-keycloak)
- [2. Problem statements we solve](#2-problem-statements-we-solve)
- [3. Keycloak vs AWS Cognito](#3-keycloak-vs-aws-cognito)
- [4. Cost comparison](#4-cost-comparison)
- [5. Core concepts (realm, client, user, role, IdP)](#5-core-concepts-realm-client-user-role-idp)
- [6. One Keycloak or many? (multi-env / multi-app)](#6-one-keycloak-or-many-multi-env--multi-app)
- [7. Do we need to expose it? Admin UI & endpoints](#7-do-we-need-to-expose-it-admin-ui--endpoints)
- [8. JWT tokens (access, ID, refresh)](#8-jwt-tokens-access-id-refresh)
- [9. Install — Docker (local)](#9-install--docker-local)
- [10. Install — Docker Compose + Postgres](#10-install--docker-compose--postgres)
- [11. Run on Amazon EKS](#11-run-on-amazon-eks)
- [12. Admin UI walkthrough](#12-admin-ui-walkthrough)
- [13. Interlink applications (OIDC/OAuth)](#13-interlink-applications-oidcoauth)
- [14. Users, groups, roles, permissions](#14-users-groups-roles-permissions)
- [15. Protocols & federation](#15-protocols--federation)
- [16. Security hardening checklist](#16-security-hardening-checklist)
- [17. Troubleshooting](#17-troubleshooting)
- [18. Interview soundbite](#18-interview-soundbite)
- [19. Lab, in order](#19-lab-in-order)
- [20. EKS, in order](#20-eks-in-order)
- [21. Integrate an API, then Kong](#21-integrate-an-api-then-kong)

---

## 1. What is Keycloak?

**Keycloak** is an open-source **Identity and Access Management (IAM)** server. It provides:

| Capability | Meaning |
|------------|---------|
| **Authentication** | Who are you? (login, MFA, social login, SSO) |
| **Authorization** | What may you do? (roles, groups, policies, optional Authorization Services) |
| **SSO** | Login once → many apps |
| **Identity brokering** | Login via Google/GitHub/corp IdP |
| **User federation** | Sync/lookup users in LDAP/AD |
| **Token issuer** | Issues **JWT** / OIDC tokens apps trust |

Standards: **OpenID Connect (OIDC)**, **OAuth 2.0**, **SAML 2.0**.

Admin UI + account console ship with the server. Modern distro runs on **Quarkus**.

---

## 2. Problem statements we solve

| Problem | Without Keycloak (or similar IAM) | With Keycloak |
|---------|-----------------------------------|---------------|
| Every app has its own user table/login | Password sprawl, inconsistent security | Central identity |
| No SSO across microservices / portals | Users re-login everywhere | One login session (SSO) |
| Partners need SAML/OIDC | Custom glue per app | Standard federation |
| APIs need bearer auth | Homegrown JWT code, weak validation | Standard token issuance + JWKS |
| Dev/stage/prod identity isolation | Copy-paste user DBs | Realms / separate clusters |
| Compliance (audit login, MFA) | Ad hoc | Central policies, events |

**Interview line:** Keycloak centralizes **authn/authz** so product teams don’t each invent login.

It does **not** replace: WAF, API gateway rate limits, or cloud IAM for AWS API calls (that’s IAM users/roles). Cognito is the managed AWS cousin for *app* users.

---

## 3. Keycloak vs AWS Cognito

| Topic | **Keycloak** | **Amazon Cognito** |
|-------|----------------|--------------------|
| Model | Self-managed (or you operate it) open source | Fully managed AWS service |
| Where it runs | Docker, VM, **EKS**, on-prem | AWS regions (User Pools / Identity Pools) |
| Protocols | OIDC, OAuth2, SAML (rich) | OIDC/OAuth2 focused; SAML/OIDC federation supported |
| Admin UX | Full **Admin Console** UI | AWS Console + APIs/SDKs |
| Customization | Themes, SPIs, custom providers | Hosted UI / Managed Login; less deep SPI freedom |
| Multi-tenancy | **Realms** (and orgs patterns) | Multiple **User Pools** (or pool design) |
| MFA / passwordless | Configurable | Essentials/Plus tiers (passkeys, etc.) |
| LDAP/AD | Built-in federation | Via federation / sync patterns |
| Ops burden | **You** patch, HA, DB, backups, upgrades | AWS operates control plane |
| Lock-in | Portable (standards + export) | AWS-centric SDKs/triggers |
| Best fit | Hybrid/multi-cloud, deep customization, on-prem, cost at huge scale with existing k8s | Fast AWS-native apps, low ops, tight Cognito↔API Gateway/ALB integration |

**Cognito Identity Pools** (federated AWS credentials) ≠ Keycloak’s main job — that’s minting temporary AWS creds. Keycloak ≈ **Cognito User Pools** + more protocol/admin depth.

---

## 4. Cost comparison

Numbers change — always check [Cognito pricing](https://aws.amazon.com/cognito/pricing/) and your AWS bill. Directionally:

### Cognito (managed)

- Priced mainly on **MAU** (monthly active users) by tier (Lite / Essentials / Plus).  
- **Free tier** historically ~**10,000 MAU**/month for Lite/Essentials (direct/social sign-in) — confirm current free tier.  
- Extra: SMS MFA, advanced security (Plus/ASF), M2M token volume, etc.  
- **No** EC2/EKS bill for the IdP itself.

### Keycloak (self-hosted)

- **Software license: $0** (Apache License).  
- You pay **infrastructure + people**:
  - EKS nodes / EC2, load balancer, Postgres (RDS), storage, observability  
  - Example ballpark: small HA pair + RDS might be **hundreds USD/month** even with few users  
  - At **very large MAU**, Keycloak on existing Kubernetes can beat Cognito’s per-MAU curve  
  - At **small MAU**, Cognito free tier + near-zero ops usually wins  

| Scenario | Often cheaper / better |
|----------|-------------------------|
| Startup, &lt;10k MAU, AWS-only | **Cognito** |
| Need SAML-heavy enterprise + on-prem | **Keycloak** |
| Already run EKS, many apps, customize themes/SPI | **Keycloak** |
| Want zero IdP ops | **Cognito** (or Auth0/Okta SaaS) |

**Interview line:** Cognito = OpEx per MAU + low ops; Keycloak = infra/ops OpEx + $0 license + control.

---

## 5. Core concepts (realm, client, user, role, IdP)

```text
Keycloak Server
 └── Realm (tenant / isolation boundary)
      ├── Users / Groups
      ├── Roles (realm roles, client roles)
      ├── Clients (each app / API)
      ├── Identity Providers (Google, SAML IdP, …)
      └── Authentication flows / MFA policies
```

| Term | Meaning |
|------|---------|
| **Realm** | Isolated namespace of users/clients/roles. `master` = admin realm (don’t put business apps here). |
| **Client** | An application or API registered to get tokens (OIDC client_id). |
| **User** | Identity in a realm |
| **Role** | Authorization claim (`admin`, `viewer`) |
| **Group** | Bundle users; often map to roles |
| **IdP** | External login source |
| **Authentication flow** | Browser login steps (password, OTP, …) |
| **Client scope / mappers** | What goes into the JWT |

---

## 6. One Keycloak or many? (multi-env / multi-app)

### Four/five apps — do you need four/five Keycloaks?

**Usually no.** One Keycloak **cluster** can serve many applications via **multiple clients** (and optionally **multiple realms**).

| Design | When to use |
|--------|-------------|
| **1 Keycloak + 1 realm + N clients** | Same company, same user population, many apps/APIs |
| **1 Keycloak + N realms** | Hard isolation (different brands, separate user dirs, different admins) — e.g. `acme-retail`, `acme-partners` |
| **N Keycloak installations** | Separate **environments** (dev/stage/prod), or strict blast-radius / compliance, or different networks |

### Environments (dev / stage / prod)

**Recommended:** separate Keycloak **deployments** (or at least separate DBs) per environment — don’t share prod users with dev.

```text
prod-eks  → Keycloak-prod  → realm company → clients app-web, app-api, …
stage-eks → Keycloak-stage → …
dev       → Keycloak-dev (Docker OK)
```

### Multiple AWS accounts

| Pattern | Approach |
|---------|----------|
| Apps in many accounts, one identity | One shared Keycloak (or Cognito) in a **shared services** account; apps trust its issuer URL |
| Account-level isolation | Keycloak per account/env |
| AWS API access | Cognito Identity Pools or IAM Identity Center — different problem than app SSO |

**Crystal-clear answer for interviews:**

> One Keycloak handles **many apps** through **clients**. Use **realms** for tenant isolation. Use **separate Keycloak instances** for **prod vs non-prod** (and sometimes per compliance boundary) — not one new Keycloak per random microservice.

---

## 7. Do we need to expose it? Admin UI & endpoints

### What must be reachable?

| Audience | Needs access to | Expose? |
|----------|-----------------|--------|
| End users (browser login) | Keycloak **frontend** / login pages, token endpoints | **Yes** — usually public HTTPS or via corporate VPN |
| Applications (backends) | Token endpoint, **JWKS** (`certs`), sometimes userinfo | **Yes** from app network (public or private) |
| Administrators | **Admin Console** UI | **Prefer not public** — VPN, private ALB, IP allowlist, or break-glass only |
| Health | `/health` (when enabled) | Internal (probes) |

### Admin UI

- URL (lab): `http://localhost:8080` → Administration Console  
- Prod: `https://auth.example.com` (hostname set via `KC_HOSTNAME`)  
- Login with bootstrap admin (then create realm admins; restrict `master`)

### Typical public endpoints (OIDC)

```text
https://auth.example.com/realms/{realm}/.well-known/openid-configuration
https://auth.example.com/realms/{realm}/protocol/openid-connect/token
https://auth.example.com/realms/{realm}/protocol/openid-connect/auth
https://auth.example.com/realms/{realm}/protocol/openid-connect/certs   # JWKS
```

**Apps don’t need the Admin UI exposed** — only the realm’s OIDC endpoints + login UI for users.

### Exposure patterns

| Pattern | Use |
|---------|-----|
| Public ALB/Ingress TLS → Keycloak | SaaS login on internet |
| Private Link / internal NLB | Apps + users on VPN only |
| Split: public login, admin on private URL | Stronger hardening |

---

## 8. JWT tokens (access, ID, refresh)

**JWT** = JSON Web Token — signed (usually **RS256**) compact string: `header.payload.signature`.

| Token | Purpose |
|-------|---------|
| **ID token** | OIDC identity for the client (who logged in) — for the app, not for calling APIs as a bearer in all designs |
| **Access token** | Authorization to call APIs; APIs validate signature + claims (`aud`, `iss`, `exp`, roles) |
| **Refresh token** | Get new access/ID tokens without re-login (treat as secret) |

### Validation (API side)

1. Fetch JWKS from Keycloak (`…/certs`)  
2. Verify signature, `iss`, `aud`/`azp`, `exp`  
3. Enforce roles/scopes  

### Example: get token (direct access grant — lab only)

```bash
curl -s -X POST "http://localhost:8080/realms/myrealm/protocol/openid-connect/token" \
  -d "client_id=my-api" \
  -d "client_secret=SECRET" \
  -d "username=alice" \
  -d "password=alice" \
  -d "grant_type=password" | jq .
```

Prefer **Authorization Code + PKCE** for public browser/mobile apps; **client credentials** for M2M.

Decode payload (no verify) for learning:

```bash
# paste payload section into jwt.io OR:
echo '<payload>' | base64 -d 2>/dev/null; echo
```

Common claims: `sub`, `preferred_username`, `email`, `realm_access.roles`, `resource_access`.

---

## 9. Install — Docker (local)

**Dev only** (`start-dev` = HTTP, relaxed, embedded-style convenience):

```bash
docker run -d \
  --name keycloak \
  --restart=unless-stopped \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.8.2 \
  start-dev
```

Open: http://localhost:8080 → **Administration Console** → `admin` / `admin`

```bash
curl -s http://localhost:8080/realms/master | head
docker logs keycloak --tail 50
```

> Never use `start-dev` + default admin password on the public internet.

---

## 10. Install — Docker Compose + Postgres

Closer to production shape:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak
    volumes:
      - keycloak_pg:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 5s
      timeout: 5s
      retries: 10

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.2
    depends_on:
      postgres:
        condition: service_healthy
    command: start --hostname-strict=false
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: change-me-now
      KC_HTTP_ENABLED: "true"
      KC_HEALTH_ENABLED: "true"
      KC_PROXY_HEADERS: xforwarded
    ports:
      - "8080:8080"

volumes:
  keycloak_pg:
```

```bash
docker compose up -d
docker compose logs -f keycloak
```

Production notes: set `KC_HOSTNAME=https://auth.example.com`, TLS at proxy, strong secrets, `start --optimized` with a built image per Keycloak container docs.

---

## 11. Run on Amazon EKS

### Architecture

```text
Internet / Corp users
        │
     ALB Ingress (TLS)
        │
  Keycloak Service (ClusterIP)
        │
  Keycloak Pods (Deployment/StatefulSet) ──▶ RDS PostgreSQL
        │
  In-cluster apps validate JWT via JWKS
```

### High-level steps

1. **RDS Postgres** (Multi-AZ for prod) in private subnets.  
2. EKS cluster; store DB password in Secrets Manager / K8s Secret.  
3. Deploy Keycloak (Bitnami/official Operator/Helm — org choice) with env:
   - `KC_DB=postgres`, JDBC URL to RDS  
   - `KC_HOSTNAME=https://auth.example.com`  
   - `KC_PROXY_HEADERS=xforwarded`  
   - replicas ≥ 2 for HA  
4. **Ingress / AWS Load Balancer Controller** → ACM certificate.  
5. Security groups: ALB → pods 8080; pods → RDS 5432.  
6. DNS: `auth.example.com` → ALB.  
7. Configure realms/clients; point apps at issuer URL.  

### Expose on EKS?

- **Yes** for login/token/JWKS (usually internet or mesh).  
- Admin Console: protect (IP allowlist annotation, separate internal ingress, or VPN).  

### Health

Enable health; probe paths per current Keycloak docs (`/health/live`, `/health/ready` when `KC_HEALTH_ENABLED=true`).

### Cluster-internal only apps

If only in-cluster services need tokens, you can keep Keycloak on an **internal ALB** — users then need VPN or a public login path. Most customer-facing apps need a **public** auth hostname.

---

## 12. Admin UI walkthrough

1. Open Admin Console → login.  
2. Create realm **myrealm** (avoid using `master` for apps).  
3. **Clients → Create**:
   - Client ID: `my-web`
   - Client type: OpenID Connect  
   - Valid redirect URIs: `http://localhost:3000/*`  
   - Web origins: `http://localhost:3000`  
4. Create client `my-api` (confidential) for backend — get **client secret**.  
5. **Users → Add user** → set password (Temporary off for lab).  
6. **Realm roles** → create `user` / `admin` → assign to user.  
7. Client scopes / mappers if you need custom JWT claims.  
8. Test login via account console or get token with curl.

---

## 13. Interlink applications (OIDC/OAuth)

### Browser SPA / web app

1. Register public client (PKCE).  
2. Redirect user to Keycloak authorize URL.  
3. App receives auth code → token endpoint → ID + access token.  
4. Call APIs with `Authorization: Bearer <access_token>`.  

Libraries: `keycloak-js`, AppAuth, Spring Security OAuth, etc.

### Backend API

1. Middleware validates JWT with JWKS from Keycloak.  
2. Check `iss` = `https://auth.example.com/realms/myrealm`.  
3. Enforce roles from `realm_access` / `resource_access`.  

### Spring Boot sketch (conceptual)

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/myrealm
```

### Node / Express sketch

Use `express-jwt` / `jwks-rsa` with Keycloak JWKS URI.

### Service-to-service

Client credentials grant:

```bash
curl -s -X POST "$KEYCLOAK/realms/myrealm/protocol/openid-connect/token" \
  -d "client_id=my-api" \
  -d "client_secret=SECRET" \
  -d "grant_type=client_credentials"
```

### Logout / SSO

Use OIDC logout endpoint; SSO cookie is on Keycloak domain — logging out of IdP ends SSO session.

---

## 14. Users, groups, roles, permissions

```bash
# UI paths
Users → Create
Groups → Create → Members
Realm roles → Create → Assign role to user
Clients → my-api → Roles → client roles
```

| Mechanism | Use |
|-----------|-----|
| Realm role | Cross-app permission |
| Client role | App-specific permission |
| Groups | Org structure → map to roles |
| Authorization Services | Fine-grained resources/policies (advanced) |

Password policy, brute-force detection, MFA: Realm settings → Security defenses / Authentication.

---

## 15. Protocols & federation

| Protocol | Use |
|----------|-----|
| OIDC / OAuth2 | Modern apps & APIs (default choice) |
| SAML | Enterprise SSO with older IdPs/SPs |
| Social IdPs | Google, GitHub, … as broker |
| LDAP/AD | User federation |

Brokering: User hits Keycloak → redirects to Google → Keycloak issues **its own** tokens to your apps (apps only trust Keycloak).

---

## 16. Security hardening checklist

- [ ] No `start-dev` in prod  
- [ ] Postgres (RDS), backups, Multi-AZ  
- [ ] Strong admin passwords; limit Admin UI exposure  
- [ ] TLS everywhere; correct `KC_HOSTNAME`  
- [ ] Separate realms/instances for prod vs non-prod  
- [ ] Confidential clients store secrets in vault — not git  
- [ ] Short access token TTL; rotate refresh thoughtfully  
- [ ] MFA for admins / high-risk users  
- [ ] Review authentication flows; disable unused grants (e.g. direct access in prod)  
- [ ] Keep Keycloak image updated (26.x patches)  
- [ ] Network policies: only ALB → KC; KC → RDS  

---

## 17. Troubleshooting

| Symptom | Fix |
|---------|-----|
| App redirect error | Valid redirect URI mismatch (exact scheme/host/port/path rules) |
| Invalid token signature | Wrong realm JWKS; clock skew; wrong issuer-uri |
| HTTPS redirect loops | `KC_PROXY_HEADERS` / proxy TLS settings |
| Cannot login Admin | Bootstrap env vars; check logs; master realm |
| DB connection fail | JDBC URL, SG, password Secret |
| CORS errors | Web origins on client |
| User has no roles in JWT | Assign roles; check mappers / client scopes |
| EKS 502 | Pods not Ready; wrong Ingress service port |

```bash
docker logs keycloak --tail 100
curl -s http://localhost:8080/realms/myrealm/.well-known/openid-configuration | jq .
```

---

## 18. Interview soundbite

> Keycloak is open-source IAM for SSO and token-based auth. Unlike **Cognito**, I operate it (Docker/EKS + Postgres) for control and $0 license — Cognito wins on managed ops and small MAU free tier. One Keycloak serves many apps via **clients**; **realms** isolate tenants; **separate installs** for prod/dev. Users hit the login UI; APIs validate **JWTs** from JWKS. Admin UI stays locked down; OIDC endpoints are what you expose.

---

## 19. Lab, in order

Do these in sequence on one machine. Each step uses the result of the previous one. Version **26.8.2**.

### Step 1 — Start Keycloak

```bash
docker run -d \
  --name keycloak \
  --restart=unless-stopped \
  -p 8080:8080 \
  -p 9000:9000 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.8.2 \
  start-dev
```

Port **8080** is the login and token API. Port **9000** is the management port (health). Wait until the log says it is listening, then:

```bash
curl -sf http://localhost:9000/health/ready
curl -sf http://localhost:8080/realms/master | head -c 200
```

Open http://localhost:8080 and sign in to the Administration Console as `admin` / `admin`.

### Step 2 — Sign in the admin CLI inside the container

```bash
docker exec keycloak /opt/keycloak/bin/kcadm.sh \
  config credentials \
  --server http://localhost:8080 \
  --realm master \
  --user admin \
  --password admin
```

### Step 3 — Create the business realm

```bash
docker exec keycloak /opt/keycloak/bin/kcadm.sh create realms \
  -s realm=company \
  -s enabled=true \
  -s displayName=Company
```

Do not put the web app in `master`.

### Step 4 — Create the API client (confidential)

```bash
docker exec keycloak /opt/keycloak/bin/kcadm.sh create clients \
  -r company \
  -s clientId=payments-api \
  -s enabled=true \
  -s protocol=openid-connect \
  -s publicClient=false \
  -s clientAuthenticatorType=client-secret \
  -s serviceAccountsEnabled=true \
  -s directAccessGrantsEnabled=true \
  -s standardFlowEnabled=false
```

`directAccessGrantsEnabled` is **lab only** so the next curl can use a username and password. Turn it off before this client is used for real users. Browser apps use `standardFlowEnabled=true` and PKCE, not this grant.

Client secret:

```bash
CID=$(docker exec keycloak /opt/keycloak/bin/kcadm.sh get clients -r company -q clientId=payments-api --fields id --format csv --noquotes | tail -n 1)
docker exec keycloak /opt/keycloak/bin/kcadm.sh get clients/$CID/client-secret -r company
```

### Step 5 — Create a realm role, a user, and a password

```bash
docker exec keycloak /opt/keycloak/bin/kcadm.sh create roles -r company -s name=payments-reader

docker exec keycloak /opt/keycloak/bin/kcadm.sh create users -r company \
  -s username=alice \
  -s enabled=true \
  -s email=alice@example.com

docker exec keycloak /opt/keycloak/bin/kcadm.sh set-password -r company --username alice --new-password alice --temporary=false

UID=$(docker exec keycloak /opt/keycloak/bin/kcadm.sh get users -r company -q username=alice --fields id --format csv --noquotes | tail -n 1)
docker exec keycloak /opt/keycloak/bin/kcadm.sh add-roles -r company --uid "$UID" --rolename payments-reader
```

### Step 6 — Prove the token

Replace `SECRET` with the value from step 4.

```bash
curl -s -X POST "http://localhost:8080/realms/company/protocol/openid-connect/token" \
  -d "client_id=payments-api" \
  -d "client_secret=SECRET" \
  -d "username=alice" \
  -d "password=alice" \
  -d "grant_type=password" | jq -r .access_token
```

Discovery and keys (what an API will use):

```bash
curl -s http://localhost:8080/realms/company/.well-known/openid-configuration | jq .issuer
curl -s http://localhost:8080/realms/company/protocol/openid-connect/certs | jq '.keys | length'
```

Decode the middle segment of the access token. You should see `iss` ending in `/realms/company` and `payments-reader` under `realm_access.roles`. If the role is missing, step 5 did not assign it, or the client is not using the realm-roles scope (it is on by default).

### Step 7 — Stop using the lab grant

In the Admin Console: realm **company** → client **payments-api** → turn **Direct access grants** off when you are done with curl. Leave **Service accounts roles** on if machines will call `client_credentials`.

---

## 20. EKS, in order

Do this only after section 19 makes sense. Production does not use `start-dev`.

1. **Database.** RDS PostgreSQL, Multi-AZ, private subnets, database `keycloak`. The password lives in Secrets Manager and is synced into a Kubernetes Secret named `keycloak-db`. Keycloak pods must reach port 5432. App pods do not.
2. **Image.** `quay.io/keycloak/keycloak:26.8.2`. Pin it. Do not float `latest`.
3. **Command.** `start`, not `start-dev`.
4. **Required environment.**

| Variable | Value |
|----------|--------|
| `KC_DB` | `postgres` |
| `KC_DB_URL` | `jdbc:postgresql://<rds-host>:5432/keycloak` |
| `KC_DB_USERNAME` / `KC_DB_PASSWORD` | from the Secret |
| `KC_HOSTNAME` | `https://auth.example.com` |
| `KC_PROXY_HEADERS` | `xforwarded` |
| `KC_HTTP_ENABLED` | `true` (TLS ends at the ALB) |
| `KC_HEALTH_ENABLED` | `true` |
| `KC_BOOTSTRAP_ADMIN_USERNAME` / `PASSWORD` | first boot only, then rotate |

5. **Ports and probes.** Container port 8080 for traffic. Container port 9000 for management. Readiness is `GET http://:9000/health/ready`. Liveness is `GET http://:9000/health/live`. Probing 8080 `/` will pass while the database is still down.
6. **Replicas.** At least 2. They share the database. They do not each get a private H2 database. Set `KC_CACHE=ispn` and `KC_CACHE_STACK=kubernetes`, and give the pods a headless Service so the nodes discover each other. Without that, login works on one pod and fails on the other. One replica is acceptable only for a lab, and then `KC_CACHE=local` is enough.
7. **Service.** ClusterIP, port 80 → 8080. A second internal Service or the same pod’s 9000 is only for probes, not for users.
8. **Ingress.** AWS Load Balancer Controller, ACM certificate, host `auth.example.com`. The target group health check must hit **9000** `/health/ready`, or you run a dedicated health port mapping. If the ALB only knows port 8080, point it at 8080 and accept that you need a separate kube probe on 9000.
9. **DNS.** `auth.example.com` to that ALB. The issuer in every app must be `https://auth.example.com/realms/company`. An issuer of `http://keycloak.auth.svc` will not match tokens users obtained from the public host.
10. **Admin Console.** Second ingress, internal ALB, or a VPN. The public host still serves the login page and the token endpoint. That part has to be reachable by browsers.
11. **Ship it.** The Deployment and Ingress live in Git. Argo CD (or the same pipeline you use for other platform apps) applies them. See [../argocd/guide.md](../argocd/guide.md). Do not `kubectl apply` from a laptop as the steady state.

Backup is an RDS snapshot plus a realm export before an upgrade (`kc.sh export`). A snapshot without a tested restore is not a backup.

---

## 21. Integrate an API, then Kong

Order matters: Keycloak issues tokens, the API checks them, the gateway checks them only if the gateway is on the path.

### Step 1 — API

The service needs the issuer, not the admin password.

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/company
```

The API downloads `.../protocol/openid-connect/certs`, checks the signature, and rejects tokens whose `iss`, `exp`, or audience is wrong. Map `realm_access.roles` (or a client role) to the method that needs `payments-reader`. A valid signature with the wrong role is **403**. A bad signature or a wrong issuer is **401**.

### Step 2 — Browser app

A second client, public, standard flow on, PKCE on, direct access grants off. Valid redirect URI is the exact callback (`https://app.example.com/callback`), not `*`. Web origin is `https://app.example.com` or the browser fails before the API is involved.

### Step 3 — Kong, only if Kong is the front door

Kong does not replace Keycloak. It checks the bearer token Keycloak already issued. Point the JWT plugin at the same JWKS URL and the same issuer. See [../kong/interview-questions.md](../kong/interview-questions.md). If both Kong and the API validate tokens, they must agree on issuer and audience or one of them will 401 a token the other accepted.

### Step 4 — Machine clients

`grant_type=client_credentials` with `payments-api` and its secret, stored in a Kubernetes Secret or Secrets Manager. No user password. Rotate the secret in Keycloak and in the secret store together, then restart the caller.

### What “done” looks like

1. `curl` to `/.well-known/openid-configuration` returns the public hostname as `issuer`.
2. A user token contains the role the API checks.
3. The API returns 200 with that token and 401 with a token from another realm.
4. The Admin Console is not on the public listener without a restriction.
5. Direct access grants are off on every client that is not a short-lived lab.
