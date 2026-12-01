# Samba — Brief Overview (Use Case Only)

---

## What Samba is

Samba implements the **SMB/CIFS** protocol on Linux so Windows (and macOS) clients can share files and printers with Linux servers — the same style of “network drive” Windows users expect.

---

## Why it is required

| Need | Why Samba |
|------|-----------|
| Windows users need a mapped drive to Linux storage | Native SMB client on Windows |
| Mixed OS shops (Windows desktops + Linux file server) | Common bridge without teaching everyone NFS |
| AD domain join for file ACLs (enterprise) | Samba can integrate with Active Directory |

**NFS** is the usual Linux↔Linux network filesystem. **Samba** is the usual Linux↔Windows share path. Pick based on client OS.

---

## Use case (one-liner)

> File server on Ubuntu exporting `/srv/company` so Windows laptops map `\\fileserver\company` with username/password (or AD).

---

## What we intentionally skip here

Full `smb.conf`, AD join, winbind, and deep ACL tuning are out of scope for this hub. For Linux↔Linux sharing see [nfs.md](./nfs.md). For secure remote shell/file copy see [ssh-sftp.md](./ssh-sftp.md).

---

## Commands you might only need to recognize in interviews

```bash
sudo apt install samba
testparm                 # validate smb.conf
sudo systemctl status smbd
# Windows: net use Z: \\linux-host\share
```

Default SMB ports (awareness): **445/tcp** (and legacy 139).
