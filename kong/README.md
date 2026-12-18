# Kong API Gateway Installation Guide

After install, follow [guide.md](./guide.md) in order. Questions: [interview-questions.md](./interview-questions.md).

**Version (OSS):** 3.9.5 (released 19 Nov 2026)  
**Docker images:** `kong:3.9.5` / `kong/kong:3.9.5`  
**Install hub:** https://developer.konghq.com/gateway/install/

> Enterprise line is separate (e.g. 3.16.x). These steps use **Kong Gateway OSS 3.9.5**.

---

## Prerequisites

- Docker + Docker Compose
- Ports: `8000` (proxy), `8443` (proxy TLS), `8001` (Admin API), `8444` (Admin TLS)
- For DB mode: PostgreSQL 13+

---

## Option A — DB-less mode (fastest lab)

```bash
docker run -d --name kong \
  --restart=unless-stopped \
  -e "KONG_DATABASE=off" \
  -e "KONG_PROXY_ACCESS_LOG=/dev/stdout" \
  -e "KONG_ADMIN_ACCESS_LOG=/dev/stdout" \
  -e "KONG_PROXY_ERROR_LOG=/dev/stderr" \
  -e "KONG_ADMIN_ERROR_LOG=/dev/stderr" \
  -e "KONG_ADMIN_LISTEN=0.0.0.0:8001" \
  -p 8000:8000 \
  -p 8443:8443 \
  -p 8001:8001 \
  -p 8444:8444 \
  kong:3.9.5
```

### Verify Admin API

```bash
curl -s http://localhost:8001/ | jq .version
# expect something like "3.9.5"
curl -s http://localhost:8001/status | jq .
```

---

## Option B — Docker Compose + PostgreSQL (full plugins)

Save as `docker-compose.yml`:

```yaml
services:
  kong-database:
    image: postgres:16
    container_name: kong-database
    restart: unless-stopped
    environment:
      POSTGRES_USER: kong
      POSTGRES_DB: kong
      POSTGRES_PASSWORD: kong
    volumes:
      - kong_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "kong"]
      interval: 5s
      timeout: 5s
      retries: 10

  kong-migrations:
    image: kong:3.9.5
    container_name: kong-migrations
    depends_on:
      kong-database:
        condition: service_healthy
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PG_DATABASE: kong
    command: kong migrations bootstrap

  kong:
    image: kong:3.9.5
    container_name: kong
    restart: unless-stopped
    depends_on:
      kong-migrations:
        condition: service_completed_successfully
    environment:
      KONG_DATABASE: postgres
      KONG_PG_HOST: kong-database
      KONG_PG_USER: kong
      KONG_PG_PASSWORD: kong
      KONG_PG_DATABASE: kong
      KONG_PROXY_ACCESS_LOG: /dev/stdout
      KONG_ADMIN_ACCESS_LOG: /dev/stdout
      KONG_PROXY_ERROR_LOG: /dev/stderr
      KONG_ADMIN_ERROR_LOG: /dev/stderr
      KONG_ADMIN_LISTEN: 0.0.0.0:8001
    ports:
      - "8000:8000"
      - "8443:8443"
      - "8001:8001"
      - "8444:8444"

volumes:
  kong_data:
```

```bash
docker compose up -d
docker compose logs -f kong
```

---

## Quick smoke test — proxy an upstream

```bash
# 1) Register a service (httpbin)
curl -s -X POST http://localhost:8001/services \
  --data name=httpbin \
  --data url=https://httpbin.org | jq .

# 2) Add a route
curl -s -X POST http://localhost:8001/services/httpbin/routes \
  --data "paths[]=/httpbin" | jq .

# 3) Call via Kong proxy
curl -s http://localhost:8000/httpbin/get | jq .
```

### Enable a plugin (rate limiting example)

```bash
curl -s -X POST http://localhost:8001/services/httpbin/plugins \
  --data name=rate-limiting \
  --data config.minute=5 \
  --data config.policy=local | jq .
```

---

## Post-install checklist

- [ ] `/status` returns healthy
- [ ] Service + route created
- [ ] Proxy request succeeds on `:8000`
- [ ] Admin API **not** exposed publicly in real environments (bind to localhost / mesh / VPN)
- [ ] Prefer declarative config (`kong.yml`) + GitOps for DB-less

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Migrations fail | Wait for Postgres healthy; re-run `kong migrations bootstrap` |
| Admin API unreachable | Check `KONG_ADMIN_LISTEN`; ensure port 8001 mapped |
| 404 on proxy | Route path mismatch; check trailing slash / strip-path |
| Plugin missing in DB-less | Some plugins need DB mode; check compatibility matrix |

---

## Interview talking points

- **API Gateway role:** AuthN/Z, rate limit, routing, transforms, observability at the edge.
- **DB vs DB-less:** DB for dynamic Admin API changes; DB-less + declarative YAML for GitOps.
- **Plugins:** JWT/OIDC, ACL, rate-limiting, request/response transform, OpenTelemetry.
- **Kong vs Nginx/Envoy/APISIX:** Plugin ecosystem, Admin API, Konnect control plane options.
- **Ingress Controller:** Kong Ingress Controller on Kubernetes (CRDs).
- **Security:** Never expose Admin API publicly; mTLS and OIDC at the gateway.
