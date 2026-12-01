# SELinux & AppArmor — Brief but Interview-Complete

Mandatory Access Control (MAC) layers on top of normal Unix permissions. You don’t need to author policies from scratch — you need to **recognize blocks** and **debug safely**.

---

## 1. Why it exists

Even if a process runs as a user that can `rwx` a file, SELinux/AppArmor can still deny access based on **labels/profiles**. Common after moving web content or custom app paths.

---

## 2. Which distros

| Mechanism | Common on |
|-----------|-----------|
| **SELinux** | RHEL, Rocky, Alma, Fedora, Amazon Linux (often enforcing) |
| **AppArmor** | Ubuntu, Debian (profiles for packaged apps) |

---

## 3. SELinux — commands

```bash
getenforce                     # Enforcing | Permissive | Disabled
sestatus
sudo setenforce 0              # permissive until reboot (lab / break-glass)
sudo setenforce 1              # enforcing

# Persistent mode: /etc/selinux/config  (SELINUX=enforcing|permissive|disabled)
```

File contexts:

```bash
ls -Z /var/www/html
ps -eZ | head
sudo restorecon -Rv /var/www/html
sudo chcon -t httpd_sys_content_t /var/www/html/index.html   # temporary
# better long-term: semanage fcontext + restorecon
```

Booleans (feature toggles):

```bash
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on
```

Denials:

```bash
sudo ausearch -m AVC -ts recent
sudo journalctl | grep -i denied
# setroubleshoot / sealert on some systems
```

**Prod tip:** Prefer fix context / boolean over leaving permissive.

---

## 4. AppArmor — commands

```bash
sudo aa-status
sudo apparmor_status
ls /etc/apparmor.d/
```

```bash
# Put profile in complain (log only) vs enforce
sudo aa-complain /usr/sbin/nginx
sudo aa-enforce /usr/sbin/nginx
```

Logs: `dmesg` / `journalctl` / `/var/log/syslog` with `apparmor="DENIED"`.

---

## 5. Debug pattern

1. Normal Unix perms OK? (`ls -l`, user/group)  
2. Still denied? Check MAC: `getenforce` or `aa-status`  
3. Find denial in audit/journal  
4. Fix label/profile/boolean — don’t casually disable MAC on production  

---

## 6. Interview soundbite

> SELinux (RHEL-like) and AppArmor (Ubuntu) enforce MAC beyond chmod. I check `getenforce`/`aa-status`, read AVC/DENIED logs, and fix contexts (`restorecon`) or booleans instead of permanently disabling security.
