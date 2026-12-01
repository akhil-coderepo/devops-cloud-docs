# Linux Users, Groups & Permissions

---

## 1. Why this matters in DevOps

Cloud images often give you one default admin user. Real systems need:

- Named humans with least privilege  
- Service accounts for apps  
- Sudo for admin tasks  
- Correct file ownership for nginx/jenkins/etc.  

---

## 2. Default users (local vs cloud)

| Environment | Typical default admin user |
|-------------|----------------------------|
| Ubuntu cloud image | `ubuntu` |
| Debian cloud | `debian` / `admin` (varies) |
| Amazon Linux 2/2023 | `ec2-user` |
| RHEL/Rocky/Alma on cloud | `ec2-user` / `cloud-user` / distro-specific |
| Azure Ubuntu | `azureuser` (or the name you chose) |
| Local Ubuntu install | whatever you created at install |

Root may be disabled for SSH password login; you use `sudo`.

```bash
whoami
id
grep -E '^(ubuntu|ec2-user|azureuser)' /etc/passwd
```

---

## 3. Create a new user

### Ubuntu/Debian friendly

```bash
sudo adduser alice
```

Creates home, asks password, sets bash shell interactively.

### Lower-level portable

```bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
```

**Flags:** `-m` create home, `-s` shell.

**Outcome:**

```bash
id alice
ls -la /home/alice
```

---

## 4. Give admin (sudo) control

```bash
# Debian/Ubuntu
sudo usermod -aG sudo alice

# RHEL-like
sudo usermod -aG wheel alice
```

Alice logs out/in, then:

```bash
sudo whoami    # should print root
```

Edit sudoers safely:

```bash
sudo visudo
```

Example least-privilege sudoers drop-in (`/etc/sudoers.d/alice`):

```text
alice ALL=(ALL) NOPASSWD: /bin/systemctl restart nginx
```

---

## 5. Groups

```bash
sudo groupadd developers
sudo usermod -aG developers alice
groups alice
getent group developers
```

**Use case:** Shared project directory writable by group.

```bash
sudo mkdir -p /opt/project
sudo chown root:developers /opt/project
sudo chmod 2775 /opt/project   # setgid bit so new files inherit group
```

---

## 6. File permissions (read / write / execute)

```text
-rwxr-xr--  1 alice developers  120 Dec 1 10:00 script.sh
```

| Triplet | Meaning |
|---------|---------|
| owner `rwx` | user alice |
| group `r-x` | group developers |
| other `r--` | everyone else |

Numeric: `7=rwx`, `6=rw-`, `5=r-x`, `4=r--`, `0=---`

```bash
chmod 644 file.txt      # rw-r--r--
chmod 755 script.sh     # rwxr-xr-x
chmod 600 ~/.ssh/id_rsa # owner only
chmod 700 ~/.ssh
```

### “Read-only user” pattern

1. Create user `readonly`
2. Do **not** add to sudo  
3. Give membership only to groups that need read  
4. Directories `755` or `750`, files `644`/`640`  
5. For shared read data: group `readers` with `r-x` on dirs / `r--` on files  

```bash
sudo adduser --disabled-password --gecos "" readonly
sudo groupadd readers
sudo usermod -aG readers readonly
sudo chown root:readers /data/reports
sudo chmod 750 /data/reports
sudo chmod 640 /data/reports/*
```

### “Write user” / deploy user pattern

```bash
sudo adduser deploy
sudo mkdir -p /var/www/app
sudo chown deploy:deploy /var/www/app
sudo chmod 755 /var/www/app
# optional: allow deploy to restart service only via sudoers
```

---

## 7. Ownership commands

```bash
sudo chown alice:alice file.txt
sudo chown -R alice:developers /opt/project
sudo chgrp developers /opt/project
```

---

## 8. Lock / delete users

```bash
sudo passwd -l alice      # lock
sudo usermod -L alice
sudo deluser --remove-home alice   # Debian/Ubuntu
# or
sudo userdel -r alice
```

---

## 9. SSH key access for a user (cloud style)

```bash
sudo mkdir -p /home/alice/.ssh
sudo nano /home/alice/.ssh/authorized_keys   # paste public key
sudo chown -R alice:alice /home/alice/.ssh
sudo chmod 700 /home/alice/.ssh
sudo chmod 600 /home/alice/.ssh/authorized_keys
```

From laptop:

```bash
ssh -i ~/.ssh/alice_key alice@SERVER_IP
```

---

## 10. Interview soundbite

> Default cloud users differ by image (`ubuntu`, `ec2-user`, `azureuser`). I create named users, grant sudo only when needed, use groups for shared dirs, and set `chmod/chown` so service accounts own app paths. Read-only users get no sudo and group-based read access.
