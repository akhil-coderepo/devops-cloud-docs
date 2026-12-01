# Keycloak Installation Guide

**Version:** 26.8.2 (released 5 Nov 2026)  
**Official downloads:** https://www.keycloak.org/downloads  
**Container:** `quay.io/keycloak/keycloak:26.8.2`  
**Requires:** OpenJDK **25** (for ZIP/tar distro)

---

## Prerequisites

- Docker **or** OpenJDK 25
- Minimum 2 CPU, 2–4 GB RAM
- Ports: `8080` (HTTP), `8443` (HTTPS)

---

## Option A — Docker (dev mode, fastest)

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

Open: `http://localhost:8080`  
Login: `admin` / `admin`

> `start-dev` is for local labs only. Use `start` + DB + hostname settings for production.

### Verify

```bash
curl -s http://localhost:8080/realms/master | head
docker logs keycloak --tail 50
```

---

## Option B — Docker Compose + PostgreSQL (closer to prod)

Save as `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16
    container_name: keycloak-db
    restart: unless-stopped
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
    container_name: keycloak
    restart: unless-stopped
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
      KC_BOOTSTRAP_ADMIN_PASSWORD: ChangeMeStrong!
      KC_HTTP_ENABLED: "true"
      KC_HEALTH_ENABLED: "true"
    ports:
      - "8080:8080"

volumes:
  keycloak_pg:
```

```bash
docker compose up -d
docker compose logs -f keycloak
```

---

## Option C — Official ZIP / TAR (bare metal)

### 1. Install OpenJDK 25

```bash
sudo apt update
sudo apt install -y openjdk-25-jdk
java -version
```

### 2. Download & extract

```bash
wget https://github.com/keycloak/keycloak/releases/download/26.8.2/keycloak-26.8.2.zip
unzip keycloak-26.8.2.zip
cd keycloak-26.8.2
```

### 3. Start (dev)

```bash
# Linux/macOS
bin/kc.sh start-dev

# Windows
bin\kc.bat start-dev
```

Set bootstrap admin via env before first start if prompted:

```bash
export KC_BOOTSTRAP_ADMIN_USERNAME=admin
export KC_BOOTSTRAP_ADMIN_PASSWORD=admin
bin/kc.sh start-dev
```

---

## First-login lab (OAuth/OIDC)

1. Create a **Realm** (e.g. `demo`).
2. Create a **Client** (OpenID Connect, confidential or public SPA).
3. Create a **User** + set password (Temporary = Off).
4. Test token endpoint:

```bash
curl -s -X POST "http://localhost:8080/realms/demo/protocol/openid-connect/token" \
  -d "client_id=<client>" \
  -d "username=<user>" \
  -d "password=<pass>" \
  -d "grant_type=password" | jq .
```

---

## Post-install checklist

- [ ] Admin console loads
- [ ] Realm + client + user created
- [ ] Token issued successfully
- [ ] For production: external Postgres/MySQL, TLS, hostname URL, disable HTTP, backup strategy

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Image pull fails | Use `quay.io/keycloak/keycloak:26.8.2` (not Docker Hub alone) |
| Can't login after restart (dev) | Dev mode H2 is ephemeral unless volume-mounted |
| JDK errors on ZIP install | Install OpenJDK **25** (required for 26.8.x) |
| Hostname errors in prod mode | Set `KC_HOSTNAME` / `KC_HOSTNAME_URL` correctly |

---

## Interview talking points

- **IdP / IAM:** Realms isolate tenants; clients = apps; users + roles/groups = authZ.
- **OIDC vs SAML:** OIDC (JWT) for modern APIs/SPAs; SAML still common in enterprise SSO.
- **Flows:** Authorization Code + PKCE (preferred for public clients); Client Credentials for M2M.
- **Federation:** LDAP/AD, social IdPs, identity brokering.
- **Tokens:** Access / refresh / ID tokens; introspection & userinfo endpoints.
- **Cloud-native:** Quarkus-based, operator for Kubernetes, health/metrics endpoints.
