# Port Mapping on Linux Machines

How ports work, how traffic reaches a process, and how **port mapping / forwarding** is done on local VMs, bare metal, and cloud.

---

## 1. What a “port” is

A TCP/UDP **port** (0–65535) is an address on top of an IP so many services can share one host.

| Port | Common service |
|------|----------------|
| 22 | SSH / SFTP |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 8080 | Often app / proxy alternate HTTP |

**Ephemeral ports** (high numbers) are used by clients for outbound connections.

```bash
ss -tlnp                 # listening TCP ports + process
ss -ulnp                 # listening UDP
sudo lsof -iTCP -sTCP:LISTEN -P -n
```

---

## 2. How traffic reaches a Linux process (no magic)

```text
Client
  │
  │  dest IP:PORT  (e.g. 203.0.113.10:80)
  ▼
[ Cloud SG / NSG ] ────── must allow PORT
  ▼
[ Host firewall: ufw / firewalld / iptables/nftables ]
  ▼
[ Linux IP stack ]
  ▼
Process bound to 0.0.0.0:80 or 127.0.0.1:80
```

**Bind address matters:**

| Bind | Meaning |
|------|---------|
| `0.0.0.0:8080` | Accept on all interfaces (reachable remotely if firewall allows) |
| `127.0.0.1:8080` | Localhost only — needs SSH tunnel or reverse proxy to reach from outside |
| `10.0.1.5:8080` | Only that NIC/IP |

```bash
ss -tlnp | grep 8080
curl -I http://127.0.0.1:8080
```

---

## 3. “Port mapping” meanings (pick the right one)

| Context | What people mean | Mechanism |
|---------|------------------|-----------|
| **Firewall open** | Allow traffic to a port | `ufw allow` / `firewall-cmd` / SG rule |
| **DNAT / publish** | External port → internal port/host | iptables DNAT, cloud LB listener, VMware NAT |
| **SSH tunnel** | Local laptop port → remote service | `ssh -L` / `-R` |
| **Reverse proxy** | :443 → app :8080 on same host | nginx / Caddy |
| **Containers** | Host port → container port | `docker run -p 8080:80` |
| **VMware/VirtualBox** | Host port → guest port | NAT port forwarding UI |

---

## 4. Open / map ports on the Linux firewall

### Ubuntu (`ufw`)

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8080/tcp
# map idea: only allow from admin network
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw reload
```

### RHEL-like (`firewalld`)

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### nftables / iptables (awareness)

```bash
sudo iptables -L -n -v
sudo nft list ruleset
```

Cloud: **also** open the same port on the **Security Group / NSG** — guest firewall alone is not enough.

---

## 5. Host port → app port (same machine) with nginx

App listens on `127.0.0.1:8080`; public mapping is **443 → 8080**:

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;
    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
ss -tlnp | grep -E ':443|:8080'
```

---

## 6. SSH port forwarding (common DevOps “port map”)

### Local forward — laptop:9000 → remote’s localhost:8080

```bash
ssh -i key.pem -L 9000:127.0.0.1:8080 ubuntu@SERVER_IP
# browser on laptop: http://127.0.0.1:9000
```

Use case: admin UI bound only to localhost on the server.

### Remote forward — expose laptop service to server

```bash
ssh -R 9000:127.0.0.1:3000 ubuntu@SERVER_IP
```

### Jump / bastion

```bash
ssh -L 9000:10.0.1.20:8080 -J ubuntu@BASTION ubuntu@unused
# or ProxyJump in ~/.ssh/config
```

---

## 7. VMware on Windows — NAT port mapping (host → guest Linux)

When the guest uses **NAT**, the Windows host gets a private guest IP (e.g. `192.168.x.x`). Map host ports into the VM:

**VMware Workstation typical path:**  
Edit virtual network / NAT settings → **Port Forwarding** → add rule:

| Host port | Type | Guest IP | Guest port |
|-----------|------|----------|------------|
| 2222 | TCP | 192.168.56.128 | 22 |
| 8080 | TCP | 192.168.56.128 | 80 |

Then from Windows browser/terminal:

```text
ssh -p 2222 user@127.0.0.1
http://127.0.0.1:8080
```

Inside Linux guest, service still listens on **guest** port `80` / `22`; VMware maps **host** `8080` → guest `80`.

**Bridged mode:** guest gets LAN IP — open guest firewall; no NAT map required (use guest IP directly).

---

## 8. Cloud “port mapping”

| Piece | Role |
|-------|------|
| Security Group inbound `80` from `0.0.0.0/0` | Allows internet → instance ENI :80 |
| Load balancer listener 443 → target :8080 | Maps public HTTPS to app port |
| Elastic IP / public IP | Address clients use |
| DNAT on NVA / iptables | Advanced custom maps |

```bash
# On the instance — prove who listens
ss -tlnp
curl -I http://127.0.0.1:80
```

If SG allows 80 but `ss` shows nothing on 80 → app/firewall problem, not “mapping.”

---

## 9. Docker-style publish (if containers on the Linux host)

```bash
docker run -d --name web -p 8080:80 nginx
# Host :8080 maps into container :80
ss -tlnp | grep 8080
curl -I http://127.0.0.1:8080
```

Syntax: **`-p HOST_PORT:CONTAINER_PORT`**.

---

## 10. DNAT example (iptables) — external 8080 → internal 80

```bash
# Conceptual lab — prefer ufw/firewalld/LB in production
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j REDIRECT --to-ports 80
sudo iptables -t nat -L -n -v
```

Or forward to another machine:

```bash
sudo iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.0.1.50:80
sudo iptables -A FORWARD -p tcp -d 10.0.1.50 --dport 80 -j ACCEPT
# IP forwarding must be enabled:
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

---

## 11. End-to-end checklist (service not reachable)

1. Process listening? → `ss -tlnp`  
2. Bound to `127.0.0.1` only? → bind `0.0.0.0` or add tunnel/proxy  
3. Host firewall allow? → `ufw` / `firewalld`  
4. Cloud SG / NSG / NACL?  
5. VMware NAT forward / LB listener correct?  
6. App healthy locally? → `curl 127.0.0.1:PORT`  

---

## 12. Interview soundbite

> A port is just a listener on an IP. “Port mapping” is either firewall allow, NAT/LB forward (host:8080 → guest/app:80), SSH `-L`/`-R`, reverse proxy, or Docker `-p`. I always verify with `ss -tlnp` and `curl` on localhost before blaming the network.
