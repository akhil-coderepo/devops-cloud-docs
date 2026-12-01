# Linux — Complete DevOps Learning Hub

End-to-end Linux for DevOps / Cloud interviews and daily ops: history, boot, VM install on Windows, commands, users, SSH/SFTP, NFS, cloud vs local, and interview bank.

**Owner:** [akhil-coderepo](https://github.com/akhil-coderepo)  
**Focus distros in examples:** Ubuntu LTS / RHEL-like (Amazon Linux, Rocky) where noted

---

## Documents

| # | File | Purpose |
|---|------|---------|
| 1 | [history.md](./history.md) | Linux history, why it exists, why so many distributions |
| 2 | [boot-process.md](./boot-process.md) | Boot flow diagram + each step explained |
| 3 | [install-on-windows-vmware.md](./install-on-windows-vmware.md) | Install Linux on Windows using VMware (end-to-end) |
| 4 | [commands.md](./commands.md) | Linux commands with use cases (ls → processes → network → disk…) |
| 5 | [editors.md](./editors.md) | `cat`, `nano`, `vi`/`vim` — when to use, keys, save/quit |
| 6 | [package-managers.md](./package-managers.md) | apt/dnf/zypper/…, low-downtime updates, browser `.deb`/`.rpm` installs |
| 7 | [port-mapping.md](./port-mapping.md) | Ports, firewall, NAT/VMware/SSH/Docker mapping |
| 8 | [users-and-permissions.md](./users-and-permissions.md) | Users, groups, sudo, chmod/chown, read-only patterns |
| 9 | [ssh-sftp.md](./ssh-sftp.md) | SSH (22), SFTP, cloud login methods, default users |
| 10 | [nfs.md](./nfs.md) | NFS concepts, when to use, basic setup/commands |
| 11 | [cloud-vs-local.md](./cloud-vs-local.md) | Cloud Linux vs local VM: differences, problems, fixes |
| 12 | [samba-overview.md](./samba-overview.md) | Samba use case only (why it exists) |
| 13 | [interview-questions.md](./interview-questions.md) | End-to-end Linux interview Q&A |

---

## Suggested study order

1. History → Boot  
2. Install a lab VM (VMware)  
3. Commands + editors (`cat` / `nano` / `vim`) daily drill  
4. Package managers + low-downtime updates + port mapping  
5. Users/permissions + SSH  
6. NFS + cloud differences  
7. Interview bank out loud  

---

## Quick lab checklist

- [ ] Ubuntu VM running on VMware  
- [ ] Can `ssh` into it  
- [ ] Create a non-root sudo user  
- [ ] Explain boot steps without notes  
- [ ] Know SSH port 22 + SFTP use case  
- [ ] Install a `.deb`/`.rpm` from download; upgrade with reload/LB drain  
- [ ] Map a host port → guest/app port (VMware NAT or `ssh -L` or `-p`)  
- [ ] Explain NFS vs local disk problem statement  
