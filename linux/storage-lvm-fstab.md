# Storage — Disks, Partitions, LVM, fstab, Expand

Cloud and bare-metal DevOps interviews hammer disk layout, mounting, and “disk full / need more space.”

---

## 1. Layers

```text
Physical disk (/dev/nvme0n1, /dev/sda)
    → Partition (/dev/sda1)  OR  whole disk PV
        → Optional LVM: PV → VG → LV
            → Filesystem (ext4, xfs)
                → Mount point (/ , /var, /data)
```

```bash
lsblk -f
sudo fdisk -l
sudo parted -l
df -h
findmnt
```

---

## 2. Partitioning (quick)

```bash
sudo fdisk /dev/sdb          # interactive: n, p, w
# or
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1
```

**Filesystem choice (awareness):** `ext4` ubiquitous; `xfs` common on RHEL for large data.

---

## 3. Mount & `/etc/fstab`

```bash
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
df -h /data
```

Persistent mount — `/etc/fstab`:

```text
UUID=xxxx-xxxx  /data  ext4  defaults,nofail  0  2
```

```bash
sudo blkid
sudo findmnt --verify
sudo mount -a
```

| Field | Meaning |
|-------|---------|
| device / UUID | What to mount (prefer UUID) |
| mount point | Where |
| type | ext4, xfs, nfs, … |
| options | `defaults`, `nofail`, `_netdev` (network disks) |
| dump | usually 0 |
| pass | fsck order (`1` for `/`, `2` for others, `0` skip) |

**Cloud tip:** use `nofail` so a missing data disk doesn’t block boot.

---

## 4. LVM essentials

| Piece | Role |
|-------|------|
| PV | Physical Volume — disk/partition given to LVM |
| VG | Volume Group — pool of PVs |
| LV | Logical Volume — “virtual partition” you format & mount |

```bash
# Install tools if needed: lvm2
sudo pvcreate /dev/sdb
sudo vgcreate vgdata /dev/sdb
sudo lvcreate -n lvapp -L 20G vgdata
sudo mkfs.xfs /dev/vgdata/lvapp
sudo mkdir -p /app
sudo mount /dev/vgdata/lvapp /app

sudo pvs; sudo vgs; sudo lvs
```

### Grow LV (classic interview)

```bash
# After adding disk to VG or extending disk:
sudo pvresize /dev/sdb          # if disk grew
sudo lvextend -L +10G /dev/vgdata/lvapp
# or use free VG space:
sudo lvextend -l +100%FREE /dev/vgdata/lvapp

# Grow filesystem
sudo xfs_growfs /app            # xfs (mounted)
sudo resize2fs /dev/vgdata/lvapp  # ext4
```

---

## 5. Expand cloud disk (no LVM)

```bash
lsblk
# After enlarging volume in AWS/Azure/GCP console:
sudo growpart /dev/xvda 1       # or /dev/nvme0n1 1
sudo resize2fs /dev/xvda1       # ext4
# sudo xfs_growfs /             # if root is xfs
df -h
```

---

## 6. Swap

```bash
free -h
swapon --show
# file-based swap example
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
# add to fstab: /swapfile none swap sw 0 0
```

---

## 7. Disk full — triage

```bash
df -h
df -i                           # inode exhaustion
sudo du -xh / --max-depth=1 2>/dev/null | sort -h
sudo du -xh /var/log | sort -h | tail
sudo lsof | grep deleted        # space held by deleted-open files
sudo journalctl --disk-usage
sudo journalctl --vacuum-size=200M
```

---

## 8. Interview soundbite

> I read layout with `lsblk`/`df`, persist mounts in `fstab` with UUIDs and `nofail` on data disks, and use LVM when I need to grow volumes online (`lvextend` + `xfs_growfs`/`resize2fs`). On cloud I expand the volume in the console, then `growpart` + resize FS.
