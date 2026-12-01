# Docker Compose (End-to-End)

Compose defines **multi-container applications** as YAML: services, networks, volumes, configs.

Use the plugin:

```bash
docker compose version
```

Docs: https://docs.docker.com/compose/

---

## 1. Why Compose exists

Instead of long `docker run` chains:

```bash
docker network create ...
docker run ... db
docker run ... api
docker run ... web
```

You declare intent once in `docker-compose.yml` and run:

```bash
docker compose up -d
```

---

## 2. Minimal Compose file

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
```

```bash
docker compose up -d
docker compose ps
curl -I http://127.0.0.1:8080
docker compose down
```

---

## 3. Full realistic example (web + api + db)

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: appsecret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgres://app:appsecret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend
      - frontend
    ports:
      - "8000:8000"

  web:
    image: nginx:1.27-alpine
    volumes:
      - ./web/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/html:/usr/share/nginx/html:ro
    depends_on:
      - api
    networks:
      - frontend
    ports:
      - "8080:80"

networks:
  frontend:
  backend:

volumes:
  pgdata:
```

Commands:

```bash
docker compose up -d --build
docker compose logs -f api
docker compose ps
docker compose exec api sh
docker compose down            # keep volumes
docker compose down -v         # delete named volumes too
```

---

## 4. Key YAML concepts

### services

Each service ≈ a container definition (can scale to multiple replicas with Swarm/k8s; Compose mainly one host).

### build vs image

```yaml
build:
  context: .
  dockerfile: Dockerfile
  args:
    APP_VERSION: "1.0.0"
image: myorg/api:1.0.0   # tag applied after build
```

### ports

```yaml
ports:
  - "8080:80"
  - "127.0.0.1:5432:5432"
```

### volumes

```yaml
volumes:
  - pgdata:/var/lib/postgresql/data          # named
  - ./config:/etc/app:ro                    # bind
```

### networks

```yaml
networks:
  frontend:
  backend:
    internal: true    # no external egress (use carefully)
```

### depends_on / healthcheck

`depends_on` controls **start order**, not full app readiness unless you use health conditions (Compose v2+).

### env_file

```yaml
env_file:
  - .env
```

Never commit real secrets. Use `.env.example` in git.

### profiles

```yaml
services:
  debugtools:
    image: nicolaka/netshoot
    profiles: ["debug"]
```

```bash
docker compose --profile debug up -d
```

### restart policies

```yaml
restart: unless-stopped
```

---

## 5. Everyday Compose CLI

```bash
docker compose up -d
docker compose up -d --build
docker compose build api
docker compose ps
docker compose logs -f
docker compose logs -f api
docker compose stop
docker compose start
docker compose restart api
docker compose exec api sh
docker compose pull
docker compose config          # render/validate final YAML
docker compose down
docker compose down -v --remove-orphans
```

Multiple files:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

Project name:

```bash
docker compose -p myshop up -d
```

---

## 6. Dev vs prod patterns

| Concern | Dev | Prod-minded |
|---------|-----|-------------|
| Source code | Bind-mount for hot reload | Copy into image only |
| Secrets | `.env` local | Vault / CI secrets / orchestrator |
| Scaling | Single host Compose | Kubernetes / ECS / Swarm |
| Builds | Local build | CI builds & pushes immutable tags |
| DB data | Named volume | Managed DB service often preferred |

Compose is excellent for **local integration** and small VMs. Orchestrators own large production fleets.

---

## 7. Networking rules inside Compose

- Services on the same Compose network resolve by **service name**.
- From `api` container, DB host is `db`, not `localhost`.
- `localhost` inside a container is that container itself.

---

## 8. Troubleshooting Compose

| Issue | Fix |
|-------|-----|
| Port already allocated | Change host port mapping |
| App can’t reach DB | Use service name; check networks; wait for healthcheck |
| Changes not applied | `up --build`; ensure correct compose file |
| Volume keeps old data | `down -v` only if safe to wipe |
| Env var missing | `compose config`; check `.env` path |

```bash
docker compose config
docker compose ps
docker compose logs api
docker inspect $(docker compose ps -q api)
```

---

## 9. Interview talking points

- Compose = declarative multi-container model for a project.
- Prefer healthchecks + `depends_on` conditions over blind sleeps.
- Separate frontend/backend networks when demonstrating security design.
- Know difference between bind mounts and named volumes.
- Be ready to translate a Compose file into Kubernetes Deployments/Services conceptually.
