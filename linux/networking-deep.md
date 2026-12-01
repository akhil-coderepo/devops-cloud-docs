# Linux Networking — Deeper Troubleshooting

Beyond `ping`: interfaces, routes, DNS, sockets, and a repeatable debug playbook.

---

## 1. Interfaces & addresses

```bash
ip -br a
ip a
ip link set eth0 up
ip addr add 10.0.1.50/24 dev eth0      # ephemeral lab change
```

Persistent config differs by distro:

| Distro | Typical |
|--------|---------|
| Ubuntu (Netplan) | `/etc/netplan/*.yaml` → `sudo netplan apply` |
| RHEL (NetworkManager) | `nmcli`, `/etc/NetworkManager/` |
| Older | `/etc/network/interfaces`, `ifcfg-*` |

```bash
networkctl status          # systemd-networkd hosts
nmcli device status
nmcli connection show
```

---

## 2. Routing

```bash
ip r
ip route get 8.8.8.8
# default via GATEWAY dev eth0
```

No default route → no internet even if LAN works.

---

## 3. DNS

```bash
cat /etc/resolv.conf
resolvectl status          # systemd-resolved
dig example.com
getent hosts example.com
ping -c 2 example.com
```

**Problem:** IP ping works, name fails → DNS.  
**Problem:** Name fails inside Docker/K8s → different resolvers.

Files/tools: `/etc/hosts` (static overrides), `resolvectl flush-caches`.

---

## 4. Sockets & connectivity

```bash
ss -tlnp
ss -ulnp
ss -tp | head
curl -v --connect-timeout 3 http://HOST:PORT/
nc -vz HOST 443
traceroute HOST
mtr -r -c 5 HOST
```

---

## 5. Packet capture (careful on prod)

```bash
sudo tcpdump -i any port 443 -n
sudo tcpdump -i eth0 host 10.0.1.20 and port 22 -w /tmp/ssh.pcap
```

---

## 6. Firewall reminder

```bash
sudo ufw status verbose
sudo firewall-cmd --list-all
sudo iptables -L -n -v
sudo nft list ruleset
```

Cloud SG/NSG is a separate layer — see [port-mapping.md](./port-mapping.md).

---

## 7. Bonding / HA (awareness)

NIC teaming for bandwidth/failover — `bond0` with slaves `eth0`/`eth1`. Configure via Netplan/NM; verify with `ip a` and `/proc/net/bonding/bond0`.

---

## 8. Troubleshooting playbook

| Step | Command / check |
|------|-----------------|
| 1 Link up? | `ip -br a` |
| 2 IP + mask? | `ip a` |
| 3 Gateway? | `ip r` |
| 4 Gateway ping? | `ping -c 2 <gw>` |
| 5 Outside IP? | `ping -c 2 8.8.8.8` |
| 6 DNS? | `dig` / `resolvectl` |
| 7 Port open locally? | `ss -tlnp` |
| 8 Local curl? | `curl -I http://127.0.0.1:PORT` |
| 9 Host firewall? | ufw/firewalld |
| 10 Cloud SG? | Console |
| 11 Path? | `traceroute` / `mtr` |

---

## 9. Interview soundbite

> I debug bottom-up: link → IP → route → DNS → listener (`ss`) → firewall → security group. `ip` and `ss` replaced most of `ifconfig`/`netstat` on modern Linux.
