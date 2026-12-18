# Kong — Configure and integrate

Start DB-less Kong from [README.md](./README.md) (`kong:3.9.5`). Proxy is **8000**. Admin is **8001** and stays on localhost for this lab. Questions: [interview-questions.md](./interview-questions.md), section A through E, in that order.

---

## 1. Admin answers, proxy has no routes yet

```bash
curl -s http://localhost:8001/status
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
```

Status JSON means the node is up. The proxy returns 404 until a route exists. That 404 is Kong, not your app.

---

## 2. Service, then route, then a request

Use a public upstream you can replace later.

```bash
curl -s -X POST http://localhost:8001/services \
  -d name=httpbin \
  -d url=https://httpbin.org

curl -s -X POST http://localhost:8001/services/httpbin/routes \
  -d name=httpbin-get \
  -d paths[]=/demo \
  -d strip_path=true

curl -s http://localhost:8000/demo/get | head
```

You should see httpbin’s JSON. Order is service (where) then route (which requests). A route without a service cannot be called.

---

## 3. One plugin on that route

Rate-limit the route, not the world:

```bash
curl -s -X POST http://localhost:8001/routes/httpbin-get/plugins \
  -d name=rate-limiting \
  -d config.minute=5 \
  -d config.policy=local
```

Send six requests. The last ones are 429 from Kong. `policy=local` counts on this node only. More than one Kong node needs a shared policy (Redis) or the real limit is the config times the node count.

---

## 4. Point the same route at your service

Change the service URL to `http://payments.payments.svc.cluster.local` when Kong runs in the cluster, or to `http://host.docker.internal:8080` for a lab process. Call `/demo` again.

| Code | Meaning |
|------|---------|
| 404 | No route matched |
| 401 | Auth plugin rejected the call; the app did not run |
| 429 | Rate limit |
| 502 | Route matched; upstream connection failed |
| 504 | Upstream accepted and did not answer in time |

---

## 5. Keycloak, only after step 4 works

Enable the JWT plugin on the route. Set the JWKS URL to `https://auth.example.com/realms/company/protocol/openid-connect/certs` and the same issuer the API uses. A request without `Authorization: Bearer` is 401 from Kong. A request with a token from another realm is 401. The API still checks the token if you want defense in depth; issuer and audience must match. See [../keycloak/guide.md](../keycloak/guide.md).

---

## 6. Make it Git, not clicks

1. Dump or write `kong.yml` (DB-less) **or** a deck state file.
2. Commit it.
3. `deck gateway diff` then `deck gateway sync` in CI, or mount `kong.yml` and reload.
4. A click in the Admin UI that is not committed will be deleted on the next sync. That is correct.

Do not publish port 8001 on a public load balancer. On EKS, the proxy Service is what the ALB targets. The admin Service is ClusterIP or an internal rule.

Declarative config and the Kong Ingress Controller are two owners. Pick one for a given route.
