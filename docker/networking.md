# Docker Networking Concepts

Docker networking answers: **how containers talk to each other, to the host, and to the outside world**.

Official docs: https://docs.docker.com/engine/network/

---

## 1. Network drivers (must memorize)

| Driver | Scope | Typical use |
|--------|-------|-------------|
| **bridge** | Single host | Default for `docker run`; app + DB on one machine |
| **host** | Single host | Container shares host network namespace (Linux) |
| **none** | Single host | No network (except loopback) |
| **overlay** | Multi-host | Swarm / multi-node overlays |
| **macvlan/ipvlan** | Single/multi | Appear as physical LAN devices (advanced/network teams) |
| **container:<id>** | Single host | Share another container’s network namespace (e.g. sidecar pattern) |

Default network when you omit `--network`: **bridge** (`docker0` on Linux).

---

## 2. User-defined bridge vs default bridge

Prefer **user-defined bridges** for real apps.

| Feature | Default `bridge` | User-defined bridge |
|---------|------------------|---------------------|
| DNS by container name | Weak / legacy links | **Yes** (automatic DNS) |
| Isolation | Shared with all default-bridge containers | Better isolation per network |
| Recommended | Labs only | **Yes for Compose/apps** |

```bash
docker network create appnet
docker run -d --name db --network appnet postgres:16
docker run -d --name api --network appnet -p 8080:8080 myapi:1.0
# inside api: connect to host "db"
```

Inspect:

```bash
docker network ls
docker network inspect appnet
```

---

## 3. Port mapping (publish)

Containers listen on **container ports**. Hosts reach them via **published ports**.

```bash
docker run -d --name web -p 8080:80 nginx:1.27-alpine
# HOST:CONTAINER
# 8080 on host -> 80 in container
```

### Forms

```bash
-p 8080:80                 # all host interfaces
-p 127.0.0.1:8080:80       # host loopback only (safer for admin UIs)
-p 8080:80/tcp
-p 5353:53/udp
-P                         # map EXPOSEd ports to random high host ports
```

### Important theory

- `EXPOSE` in Dockerfile is **documentation** (and used by `-P`). It does **not** publish.
- Publishing creates host iptables/NAT (Linux) rules via docker proxy / iptables integration.
- Conflict: if host port busy → `Bind for 0.0.0.0:8080 failed: port is already allocated`.

Debug publish:

```bash
docker port web
docker ps --format 'table {{.Names}}\t{{.Ports}}'
curl -v http://127.0.0.1:8080
```

---

## 4. Container DNS and service discovery

On user-defined networks:

- Containers resolve each other by **name** / **network alias**.
- Embedded DNS at `127.0.0.11` inside containers.

```bash
docker network create demo
docker run -d --name redis --network demo redis:7
docker run --rm --network demo alpine:3.20 sh -c 'nslookup redis && ping -c 2 redis'
```

Aliases:

```bash
docker run -d --name api --network demo --network-alias backend myapi:1.0
```

---

## 5. Host network mode (Linux)

```bash
docker run --rm --network host nginx:1.27-alpine
```

- No isolation from host network namespace.
- `-p` is unnecessary / ignored in practice because container binds host ports directly.
- Useful for performance or tools needing host networking; weaker isolation.

Windows note: host networking support differs; Linux Engine behavior is the interview baseline.

---

## 6. None network

```bash
docker run --rm --network none alpine:3.20 ip addr
```

Only loopback. Used for ultra-locked batch jobs or locked-down builds.

---

## 7. Connecting / disconnecting networks

A container can attach to multiple networks.

```bash
docker network create front
docker network create back

docker run -d --name api --network back myapi:1.0
docker network connect front api
docker network disconnect back api
```

Classic pattern:

- `frontend` network: nginx + api
- `backend` network: api + database  
  Database not published publicly; only api can reach it.

---

## 8. Overlay networking (conceptual)

For Swarm (and conceptually similar to multi-host CNI ideas):

- VXLAN overlays span nodes.
- Services get virtual IPs / DNS names.
- In Kubernetes interviews, compare to ClusterIP / CNI — Docker overlay ≠ Kubernetes CNI, but “multi-host virtual network” idea transfers.

---

## 9. IP addresses, gateways, MTU

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
docker network inspect bridge
```

Custom subnet (avoid clashing with corporate VPN ranges):

```bash
docker network create \
  --driver bridge \
  --subnet 10.30.0.0/16 \
  --gateway 10.30.0.1 \
  corpnet
```

VPN issue tip: if container traffic breaks when VPN connects, subnet overlap is a prime suspect.

---

## 10. Port mapping lab (end-to-end)

```bash
docker network create weblab

docker run -d --name site --network weblab -p 18080:80 nginx:1.27-alpine

# From host
curl -I http://127.0.0.1:18080

# From another container on same network (use container port 80, not 18080)
docker run --rm --network weblab curlimages/curl:8.5.0 -I http://site/

# Cleanup
docker rm -f site
docker network rm weblab
```

Key learning: **host port ≠ container port**. Other containers use the container port + DNS name.

---

## 11. Debugging network problems

| Symptom | Checks |
|---------|--------|
| Can’t reach from host | `docker ps` ports; `docker port`; host firewall; bound to `127.0.0.1` only |
| Container A can’t reach B | Same network?; correct name?; app listening on `0.0.0.0` not `127.0.0.1` |
| DNS fails inside container | `/etc/resolv.conf`; corporate DNS; try IP directly |
| Intermittent timeouts | MTU/VPN; proxy env vars (`HTTP_PROXY`); conntrack exhaustion |
| Published port conflict | `ss -lptn` / `netstat` on host; choose another `-p` |

Inside container:

```bash
docker exec -it web sh
# then: wget, curl, nc, cat /etc/resolv.conf, ip route
```

Capture published proxy:

```bash
docker inspect web | jq '.[0].NetworkSettings'
```

---

## 12. Interview talking points (short)

- Default bridge is fine for hello-world; apps should use **user-defined networks**.
- DNS-based discovery works on user-defined networks.
- `-p` publishes to host; containers on same network talk on container ports.
- Host mode trades isolation for simplicity/performance.
- Design zero-trust between front/back networks; don’t publish DB ports publicly.
