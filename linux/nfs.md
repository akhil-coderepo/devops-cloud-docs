# NFS (Network File System)

---

## 1. What NFS is

NFS lets a Linux server export a directory so other Linux clients mount it over the network as if it were local. Common for shared configs, build caches, home dirs, or app content across nodes.

**Typical ports (NFSv4 often simplifies):**

| Service | Port (classic) |
|---------|----------------|
| rpcbind | 111 |
| nfs | 2049 |
| mountd / lockd | dynamic (or fixed in config) |

Cloud note: open the right SG/NSG between clients and NFS server (often **2049/tcp** for NFSv4).

---

## 2. How it works (flow)

```text
[NFS Server]                          [NFS Client]
 /data/share  ──export──►  nfsd
                              │
                              │  mount -t nfs server:/data/share /mnt/share
                              ▼
                         /mnt/share  (looks local)
```

1. Server puts path in `/etc/exports`  
2. `exportfs` / restart NFS  
3. Client mounts with `mount` or `/etc/fstab`  
4. Reads/writes go over the network with UID/GID semantics (permissions matter)

---

## 3. Server setup (Ubuntu/Debian style)

```bash
sudo apt update
sudo apt install -y nfs-kernel-server

sudo mkdir -p /data/share
sudo chown nobody:nogroup /data/share
sudo chmod 755 /data/share

echo '/data/share 192.168.1.0/24(rw,sync,no_subtree_check)' | sudo tee -a /etc/exports

sudo exportfs -ra
sudo systemctl enable --now nfs-server
sudo exportfs -v
```

**RHEL-like package:** `nfs-utils`; service often `nfs-server`.

---

## 4. Client setup

```bash
sudo apt install -y nfs-common    # Debian/Ubuntu
# sudo dnf install -y nfs-utils   # RHEL-like

sudo mkdir -p /mnt/share
sudo mount -t nfs SERVER_IP:/data/share /mnt/share

df -h /mnt/share
touch /mnt/share/test.txt
```

**Persist in `/etc/fstab`:**

```text
SERVER_IP:/data/share  /mnt/share  nfs  defaults,_netdev  0  0
```

```bash
sudo mount -a
```

---

## 5. Useful commands

```bash
showmount -e SERVER_IP     # list exports
exportfs -v                # server: what is exported
nfsstat -c                 # client stats
mount | grep nfs
umount /mnt/share
```

---

## 6. Problem statements & fixes

| Problem | Likely cause | Resolve |
|---------|--------------|---------|
| `mount.nfs: Connection timed out` | Firewall / SG, wrong IP | Allow 2049 (and 111 if needed); ping/ssh first |
| `access denied by server` | Client IP not in `/etc/exports` | Fix export CIDR; `exportfs -ra` |
| Permission denied on write | UID mismatch / export `ro` | Match UIDs or use `all_squash` carefully; check `rw` |
| Hang on boot | NFS in fstab without `_netdev` | Add `_netdev`; use `nofail` on cloud |
| Stale file handle | Server re-exported / recreated path | `umount -f` / remount |

---

## 7. Cloud vs local NFS

| Local lab | Cloud |
|-----------|-------|
| Same LAN, private IPs | VPC/VNet private IPs; no public NFS |
| DIY `nfs-kernel-server` | Often managed: AWS EFS, Azure Files NFS, GCP Filestore |
| You open host firewall | You open SG/NSG + mount targets |

Managed example idea (conceptual): create EFS → mount helper → `mount -t efs ...` instead of classic exports.

---

## 8. Interview soundbite

> NFS exports a path from a server; clients mount it. I set `/etc/exports`, open **2049**, align UIDs for write access, and on cloud prefer private networking or managed NFS (EFS/Filestore) over exposing NFS to the internet.
