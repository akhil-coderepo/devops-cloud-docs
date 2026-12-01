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
| 6 | [users-and-permissions.md](./users-and-permissions.md) | Users, groups, sudo, chmod/chown, read-only patterns |
| 7 | [ssh-sftp.md](./ssh-sftp.md) | SSH (22), SFTP, cloud login methods, default users |
| 8 | [nfs.md](./nfs.md) | NFS concepts, when to use, basic setup/commands |
| 9 | [cloud-vs-local.md](./cloud-vs-local.md) | Cloud Linux vs local VM: differences, problems, fixes |
| 10 | [samba-overview.md](./samba-overview.md) | Samba use case only (why it exists) |
| 11 | [interview-questions.md](./interview-questions.md) | End-to-end Linux interview Q&A |

---

## Suggested study order

1. History → Boot  
2. Install a lab VM (VMware)  
3. Commands + editors (`cat` / `nano` / `vim`) daily drill  
4. Users/permissions + SSH  
5. NFS + cloud differences  
6. Interview bank out loud  

---

## Quick lab checklist

- [ ] Ubuntu VM running on VMware  
- [ ] Can `ssh` into it  
- [ ] Create a non-root sudo user  
- [ ] Explain boot steps without notes  
- [ ] Know SSH port 22 + SFTP use case  
- [ ] Explain NFS vs local disk problem statement  
