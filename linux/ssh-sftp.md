# SSH & SFTP on Linux

---

## 1. Ports and protocols

| Protocol | Default port | Purpose |
|----------|--------------|---------|
| **SSH** | **22/tcp** | Remote shell, tunnels, SCP |
| **SFTP** | **22/tcp** (same as SSH) | Secure file transfer over SSH subsystem |
| SCP | 22/tcp | Simple file copy over SSH |
| FTP | 21/tcp | Insecure; avoid on modern systems |
| FTPS | 990/tcp | FTP over TLS (different from SFTP) |

**Interview line:** SFTP is not FTP with SSL — it rides on SSH (port 22).

---

## 2. Client commands

### Login

```bash
ssh user@SERVER_IP
ssh -i ~/.ssh/mykey.pem ubuntu@ec2-xx.compute.amazonaws.com
ssh -p 2222 alice@host   # non-default port
```

### First connect

```text
The authenticity of host '...' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Host key stored in `~/.ssh/known_hosts`.

### Copy files (SCP)

```bash
scp file.txt alice@host:/home/alice/
scp -r ./app alice@host:/opt/app
scp alice@host:/var/log/app.log .
```

### SFTP interactive

```bash
sftp alice@host
sftp -i ~/.ssh/key ubuntu@host
```

Inside SFTP:

```text
ls
pwd
lcd /local/path
cd /remote/path
get remote.txt
put local.txt
mget *.log
mput *.conf
mkdir remotedir
rm file
bye
```

### rsync over SSH (preferred for sync)

```bash
rsync -avz -e ssh ./app/ alice@host:/opt/app/
rsync -avz --delete -e "ssh -i key.pem" ./dist/ ubuntu@host:/var/www/
```

---

## 3. Key-based auth (recommended)

```bash
# On your laptop
ssh-keygen -t ed25519 -C "you@company.com"
# or
ssh-keygen -t rsa -b 4096

# Install public key on server
ssh-copy-id alice@host
# or manually append id_ed25519.pub to ~/.ssh/authorized_keys
```

Permissions on server:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

## 4. Server side (`sshd`)

Config: `/etc/ssh/sshd_config`

Common hardening knobs:

```text
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice deploy
```

Apply:

```bash
sudo sshd -t                  # test config
sudo systemctl reload ssh     # Debian/Ubuntu (service name may be ssh or sshd)
sudo systemctl reload sshd    # RHEL-like
```

Status / logs:

```bash
sudo systemctl status ssh
sudo journalctl -u ssh -e
ss -tlnp | grep ':22'
```

Firewall open (examples):

```bash
sudo ufw allow 22/tcp
# cloud: also open SG / NSG for 22 from your IP only
```

---

## 5. Ways to log into a cloud Linux VM

| Method | How |
|--------|-----|
| SSH key via provider | AWS key pair, Azure SSH key at create, GCP OS Login / metadata keys |
| Console / serial | Cloud console browser SSH or serial (break-glass) |
| Bastion / jump host | `ssh -J bastion user@private-ip` |
| SSM Session Manager | AWS: no inbound 22 required |
| Azure Bastion / Run Command | Managed access paths |
| Password (if enabled) | Rare on hardened images; reset via cloud tools |

Example jump:

```bash
ssh -i key.pem -J ubuntu@BASTION_IP ubuntu@10.0.1.20
```

---

## 6. Problem → resolve

**Problem:** `Permission denied (publickey)`  
**Resolve:** Wrong user (`ubuntu` vs `ec2-user`), wrong key, bad `authorized_keys` perms, or SG blocks 22.

**Problem:** Hang then timeout  
**Resolve:** Security group / NSG / local firewall; wrong public IP; instance stopped.

**Problem:** SFTP works, “shell” apps fail  
**Resolve:** User shell set to `nologin` / `false` intentionally for SFTP-only accounts.

---

## 7. SFTP-only user (brief)

```bash
sudo useradd -m -s /usr/sbin/nologin sftpuser
# Match ForceCommand internal-sftp + ChrootDirectory in sshd_config (advanced)
```

---

## 8. Interview soundbite

> SSH and SFTP both use **port 22**. I prefer keys over passwords, lock down `sshd_config`, restrict cloud SG to my IP, and use bastion or SSM when private subnets have no public SSH.
