# Linux Commands and Operations

One file for this topic area — use your editor outline or search (Ctrl+F) to jump.

## Contents

- [Core Commands Cheat Sheet](#core-commands-cheat-sheet)
- [Editors (cat, nano, vi/vim)](#editors-cat-nano-vivim)
- [Package Managers and Updates](#package-managers-and-updates)
- [Port Mapping](#port-mapping)
- [Networking Deep Dive](#networking-deep-dive)
- [systemd and Services](#systemd-and-services)
- [Storage, LVM, fstab](#storage-lvm-fstab)
- [Cron and Scheduling](#cron-and-scheduling)
- [Logs and Troubleshooting](#logs-and-troubleshooting)
- [Shell Scripting Basics](#shell-scripting-basics)
- [Backup with tar and rsync](#backup-with-tar-and-rsync)


---

## Core Commands Cheat Sheet

Format: **command** → **what it’s for** → **example** → **typical outcome**.

Run these on Ubuntu/Debian unless noted. RHEL equivalents called out when different.

See also [fundamentals.md](./fundamentals.md) and [administration.md](./administration.md).

---

### 1. Getting oriented

#### `pwd`
**Use case:** Show current directory.  
```bash
pwd
```
**Outcome:** `/home/akhil`

#### `whoami`
**Use case:** Current username.  
```bash
whoami
```

#### `id`
**Use case:** UID/GID and groups (permissions debugging).  
```bash
id
id jenkins
```

#### `hostname` / `hostnamectl`
**Use case:** Machine name; systemd host details.  
```bash
hostname
hostnamectl
```

#### `uname`
**Use case:** Kernel/OS arch info.  
```bash
uname -a
uname -r
```

#### `date` / `timedatectl`
**Use case:** Time troubleshooting (certs, logs, cron).  
```bash
date
timedatectl
sudo timedatectl set-timezone Asia/Kolkata
```

#### `uptime`
**Use case:** How long system ran + load averages.  
```bash
uptime
```

#### `who` / `w` / `last`
**Use case:** Who is logged in; last logins.  
```bash
who
w
last -n 10
```

#### `clear`
**Use case:** Clear terminal screen.  
```bash
clear
```

---

### 2. Files & directories

#### `ls`
**Use case:** List files.  
```bash
ls
ls -la
ls -lh /var/log
ls -ltr
```
**Flags:** `-l` long, `-a` hidden, `-h` human sizes, `-t` sort by time, `-r` reverse.

#### `cd`
**Use case:** Change directory.  
```bash
cd /var/log
cd ~
cd -
```

#### `mkdir` / `rmdir`
**Use case:** Create/remove empty dirs.  
```bash
mkdir -p ~/labs/linux/demo
rmdir ~/labs/linux/demo  # empty only
```

#### `touch`
**Use case:** Create empty file or update timestamp.  
```bash
touch notes.txt
```

#### `cp`
**Use case:** Copy files/dirs.  
```bash
cp file.txt file.bak
cp -a /etc/nginx /tmp/nginx-backup
```

#### `mv`
**Use case:** Rename/move.  
```bash
mv old.txt new.txt
mv app.jar /opt/app/
```

#### `rm`
**Use case:** Delete (careful).  
```bash
rm file.txt
rm -rf build/   # recursive force — dangerous
```

#### `tree`
**Use case:** Visual directory tree (`sudo apt install tree`).  
```bash
tree -L 2
```

#### `find`
**Use case:** Search by name/size/time.  
```bash
find /var/log -name "*.log"
find /home -type f -size +100M
find /etc -mtime -1
```

#### `locate` / `updatedb`
**Use case:** Fast filename DB search.  
```bash
sudo updatedb
locate sshd_config
```

#### `which` / `type` / `whereis`
**Use case:** Where a command binary lives.  
```bash
which java
type mvn
whereis nginx
```

#### `file`
**Use case:** Detect file type.  
```bash
file /bin/ls
file app.jar
```

#### `stat`
**Use case:** Detailed inode/timestamps/permissions.  
```bash
stat /etc/passwd
```

---

### 3. Viewing file content

Editors deep-dive (`cat` / `nano` / `vi` / `vim` keys & exit): [editors.md](./commands.md#editors-cat-nano-vivim).

#### `cat`
**Use case:** Print whole file; concatenate; not a full editor.  
```bash
cat /etc/os-release
```

#### `nano`
**Use case:** Simple edit (`Ctrl+O` save, `Ctrl+X` exit).  
```bash
nano file.txt
sudo nano /etc/hosts
```

#### `vi` / `vim`
**Use case:** Modal edit on almost every server (`i` insert, `Esc`, `:wq` / `:q!`).  
```bash
vim file.txt
sudo vim /etc/fstab
```

#### `less` / `more`
**Use case:** Page through large files.  
```bash
less /var/log/syslog
```

#### `head` / `tail`
**Use case:** First/last lines; follow logs.  
```bash
head -n 20 /etc/passwd
tail -n 50 /var/log/syslog
tail -f /var/log/syslog
```

#### `wc`
**Use case:** Line/word/byte counts.  
```bash
wc -l access.log
```

#### `diff` / `vimdiff`
**Use case:** Compare configs.  
```bash
diff -u nginx.conf nginx.conf.bak
```

#### `grep` / `rg` (if installed)
**Use case:** Search text.  
```bash
grep -R "Listen" /etc/ssh/
grep -i error /var/log/syslog | tail
```

#### `awk` / `sed` / `cut` / `sort` / `uniq`
**Use case:** Text processing in pipelines.  
```bash
cut -d: -f1 /etc/passwd | head
ps aux | awk '{print $2,$11}' | head
sort file.txt | uniq -c | sort -nr | head
sed -i 's/foo/bar/' file.txt   # edit carefully
```

#### `tee`
**Use case:** View and save output.  
```bash
mvn -v | tee mvn-version.txt
```

---

### 4. Permissions & ownership (see also users doc)

#### `chmod`
**Use case:** Change mode bits.  
```bash
chmod 644 file.txt
chmod 755 script.sh
chmod -R u+rx logs/
```

#### `chown` / `chgrp`
**Use case:** Change owner/group.  
```bash
sudo chown akhil:akhil file.txt
sudo chown -R www-data:www-data /var/www/html
```

#### `umask`
**Use case:** Default permission mask for new files.  
```bash
umask
```

#### `lsattr` / `chattr`
**Use case:** Special attributes (immutable bit etc.).  
```bash
sudo chattr +i /etc/important.conf
lsattr /etc/important.conf
```

---

### 5. Users & groups (quick commands)

```bash
sudo adduser alice          # Debian/Ubuntu friendly
sudo useradd -m -s /bin/bash bob
sudo passwd bob
sudo usermod -aG sudo alice
sudo deluser alice          # Debian
getent passwd alice
groups alice
sudo visudo
```

Full guide: [users-and-permissions.md](./administration.md#users-and-permissions)

---

### 6. Processes & jobs

#### `ps`
**Use case:** Snapshot of processes.  
```bash
ps
ps aux
ps -ef
ps -u jenkins
ps aux | grep nginx
```

#### `top`
**Use case:** Live CPU/MEM process monitor.  
```bash
top
```
Keys: `q` quit, `P` CPU sort, `M` MEM sort.

#### `htop`
**Use case:** Friendlier interactive process UI (`sudo apt install htop`).  
```bash
htop
```

#### `pstree`
**Use case:** Process tree (parent/child).  
```bash
pstree -p
```

#### `kill` / `killall` / `pkill`
**Use case:** Send signals to processes.  
```bash
kill 1234
kill -9 1234          # SIGKILL last resort
pkill -f "java -jar"
```

#### `nice` / `renice`
**Use case:** CPU priority.  
```bash
nice -n 10 ./batch.sh
sudo renice -n 5 -p 1234
```

#### `jobs` / `bg` / `fg` / `nohup` / `&`
**Use case:** Shell job control / background.  
```bash
./long.sh &
jobs
nohup ./long.sh > out.log 2>&1 &
```

#### `timeout`
**Use case:** Bound command runtime.  
```bash
timeout 30s curl http://example.com
```

---

### 7. System resources

#### `free`
**Use case:** Memory/swap.  
```bash
free -h
```

#### `vmstat`
**Use case:** Procs/memory/io/cpu summary.  
```bash
vmstat 1 5
```

#### `iostat`
**Use case:** Disk IO (`sysstat` package).  
```bash
iostat -xz 1 3
```

#### `mpstat`
**Use case:** Per-CPU stats.  
```bash
mpstat -P ALL 1 3
```

#### `lscpu` / `lsmem` / `lsblk`
**Use case:** CPU/memory/block devices.  
```bash
lscpu
lsblk -f
```

#### `df` / `du`
**Use case:** Filesystem free space / directory usage.  
```bash
df -h
du -sh /var/log/*
du -h --max-depth=1 /home | sort -h
```

#### `ncdu`
**Use case:** Interactive disk usage (`apt install ncdu`).  
```bash
sudo ncdu /
```

---

### 8. Disk / filesystems / mounts

```bash
sudo fdisk -l
sudo parted -l
sudo mkfs.ext4 /dev/sdb1
sudo mount /dev/sdb1 /mnt/data
sudo umount /mnt/data
findmnt
cat /etc/fstab
sudo blkid
sudo fsck -N /dev/sdb1
```

**Use case:** Attach data disks (common on cloud VMs).

---

### 9. Networking

Port mapping / firewall / VMware NAT / SSH `-L` / Docker `-p`: [port-mapping.md](./commands.md#port-mapping).

#### `ip`
**Use case:** Modern interface/addr/route tool.  
```bash
ip a
ip -br a
ip r
ip neigh
```

#### `ss`
**Use case:** Sockets (replacement for much of `netstat`).  
```bash
ss -lptn
ss -lptn | grep ':22'
ss -s
```

#### `ping` / `traceroute` / `mtr` / `tracepath`
**Use case:** Connectivity & path.  
```bash
ping -c 4 8.8.8.8
traceroute google.com
```

#### `curl` / `wget`
**Use case:** HTTP(S) tests / downloads.  
```bash
curl -I https://example.com
curl -v telnet://127.0.0.1:22
wget https://example.com/file.tgz
```

#### `dig` / `nslookup` / `host`
**Use case:** DNS debugging.  
```bash
dig example.com
host google.com
```

#### `nc` (`netcat`)
**Use case:** Port check / simple listener.  
```bash
nc -vz 127.0.0.1 22
```

#### firewall quick
```bash
# Ubuntu ufw
sudo ufw status
sudo ufw allow 22/tcp
# firewalld (RHEL)
sudo firewall-cmd --list-all
```

#### `tcpdump`
**Use case:** Packet capture.  
```bash
sudo tcpdump -i eth0 port 22 -n
```

---

### 10. SSH / SFTP / SCP (see ssh-sftp.md)

```bash
ssh user@host
ssh -i key.pem ec2-user@1.2.3.4
scp file.txt user@host:/tmp/
sftp user@host
rsync -avz ./dir/ user@host:/opt/dir/
```

Default SSH port: **22**.

---

### 11. Packages

Full distro matrix, low-downtime upgrades, browser `.deb`/`.rpm` installs: [package-managers.md](./commands.md#package-managers-and-updates).

#### Debian/Ubuntu (`apt`)
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y nginx htop
sudo apt install -y ./package_1.2.3_amd64.deb   # local browser download
apt show nginx
apt list --installed | head
sudo apt remove nginx
sudo apt autoremove
```

#### RHEL-like (`dnf`/`yum`)
```bash
sudo dnf update -y
sudo dnf install -y httpd
sudo dnf install -y ./package-1.2.3.x86_64.rpm
rpm -qa | head
```

---

### 12. Services (systemd)

```bash
systemctl status ssh
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --failed
journalctl -u nginx -f
journalctl -b -p err
```

---

### 13. Archives & compression

```bash
tar -czf backup.tgz /etc/nginx
tar -xzf backup.tgz
zip -r app.zip app/
unzip app.zip
gzip file
gunzip file.gz
```

---

### 14. Scheduling

```bash
crontab -l
crontab -e
# system timers
systemctl list-timers
```

Cron example line:

```cron
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

### 15. Environment & shells

```bash
echo $PATH
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
env | sort
source ~/.bashrc
history
history | grep ssh
```

---

### 16. Compression of troubleshooting one-liners

```bash
# who/what/load
uptime; who; w

# disk full?
df -h; du -sh /* 2>/dev/null | sort -h | tail

# what's listening?
ss -lptn

# what's heavy?
ps aux --sort=-%mem | head
ps aux --sort=-%cpu | head

# recent errors
journalctl -p err..alert -n 50 --no-pager
```

---

### 17. Interview soundbite

> I navigate with `pwd/ls/cd/find`, inspect with `ps/top/htop/ss/df/free`, manage services with `systemctl/journalctl`, transfer with `scp/rsync/sftp`, and always confirm identity with `id` before changing permissions.


---

## Editors (cat, nano, vi/vim)

Day-to-day file view and edit for DevOps. Pick the tool by job size, then practice the exit keys (interviews love that).

---

### When to use which

| Tool | Role | Best for |
|------|------|----------|
| **`cat`** | Viewer / concatenator (not a real editor) | Short files, print to screen, join files, quick peek |
| **`nano`** | Simple full-screen editor | Beginners, fast one-off edits on a server |
| **`vi` / `vim`** | Modal power editor | Always available on minimal images; scripts, large edits, muscle memory |

Also useful (view-only): `less`, `more`, `head`, `tail` — see [commands.md](./commands.md).

---

### 1. `cat` — concatenate / print files

**Use case:** Dump file contents, create small files, combine files, feed pipelines.

```bash
cat /etc/hostname
cat file1.txt file2.txt              # print both
cat file1.txt file2.txt > merged.txt # join into one file
cat >> notes.txt                     # type lines, Ctrl+D to end (append)
cat > newfile.txt                    # create/overwrite from stdin, Ctrl+D
cat -n script.sh                     # show line numbers
cat -A file.txt                      # show non-printing chars (tabs, CRLF clues)
```

**Not for:** Huge logs (use `less` / `tail`). Editing mid-file (use `nano` / `vim`).

**Interview line:** `cat` reads; it does not navigate or search like an editor.

---

### 2. `nano` — friendly editor

**Install (if missing):**

```bash
sudo apt install -y nano      # Debian/Ubuntu
sudo dnf install -y nano      # RHEL-like
```

**Open / create:**

```bash
nano /etc/hosts
sudo nano /etc/ssh/sshd_config
nano ~/todo.txt
```

#### Essential shortcuts (bottom of screen shows `^` = Ctrl)

| Keys | Action |
|------|--------|
| `Ctrl+O` then Enter | Save (Write Out) |
| `Ctrl+X` | Exit (prompts if unsaved) |
| `Ctrl+W` | Search |
| `Ctrl+\` | Search and replace |
| `Ctrl+K` | Cut line |
| `Ctrl+U` | Paste |
| `Ctrl+G` | Help |
| `Ctrl+C` | Cursor position |

**Use case:** Edit `sshd_config`, cloud-init notes, or a unit drop-in when you want zero modal learning curve.

**Gotcha:** On some systems `nano` opens with soft-wrap; for configs prefer exact lines. Use `nano -w file` to disable wrap.

---

### 3. `vi` / `vim` — modal editor

Most servers ship **`vi`** or **`vim`**. Same core model: **Normal** (commands) vs **Insert** (typing).

```bash
vi /etc/fstab
vim nginx.conf
sudo vim /etc/sudoers.d/alice   # prefer visudo for sudoers
vim +120 big.log                # open at line 120
```

#### Modes (must memorize)

```text
Normal  --i / a / o-->  Insert  --Esc-->  Normal
Normal  --:-->  Command-line (:w :q :wq)
```

| Enter Insert | Meaning |
|--------------|---------|
| `i` | insert before cursor |
| `a` | append after cursor |
| `o` | new line below |
| `O` | new line above |
| `R` | replace mode |
| `Esc` | back to Normal |

#### Save / quit (from Normal, type `:`)

| Command | Action |
|---------|--------|
| `:w` | write (save) |
| `:q` | quit |
| `:wq` or `:x` | save and quit |
| `ZZ` | save and quit (Normal mode) |
| `:q!` | quit **without** saving |
| `:w!` | force write (if permissions allow) |
| `:wq!` | force save + quit |

#### Navigation (Normal)

| Key | Action |
|-----|--------|
| `h` `j` `k` `l` | left / down / up / right |
| `0` / `$` | start / end of line |
| `gg` / `G` | top / bottom of file |
| `Ctrl+f` / `Ctrl+b` | page forward / back |
| `:n` | go to line `n` (e.g. `:42`) |
| `w` / `b` | next / previous word |

#### Edit (Normal)

| Key | Action |
|-----|--------|
| `x` | delete character |
| `dd` | delete line |
| `yy` | yank (copy) line |
| `p` | paste after |
| `u` | undo |
| `Ctrl+r` | redo |
| `dw` / `d$` | delete word / to end of line |
| `cc` | change (delete) line and enter Insert |

#### Search / replace

```text
/pattern     search forward (n = next, N = previous)
?pattern     search backward
:%s/old/new/g     replace all in file
:set number       show line numbers
:set paste        safer paste from terminal
```

**Use case:** Edit configs on a minimal AMI with no `nano`; fix one line in `fstab`; survive “how do you exit vim?” in interviews.

**Install full vim (optional):**

```bash
sudo apt install -y vim
```

---

### 4. Side-by-side workflow examples

#### Quick peek then edit

```bash
cat /etc/hostname
sudo hostnamectl set-hostname app01
# or edit a config:
sudo nano /etc/hosts
# same job in vim:
sudo vim /etc/hosts
```

#### Create a small script

```bash
cat > ~/hello.sh <<'EOF'
#!/bin/bash
echo "hello"
EOF
chmod +x ~/hello.sh
```

Or open `nano ~/hello.sh` / `vim ~/hello.sh` and type the same content.

#### Stuck in vim?

1. Press `Esc`  
2. Type `:q!`  
3. Press Enter  

---

### 5. Related commands

| Command | Use case |
|---------|----------|
| `less file` | Scroll large files (`q` to quit) |
| `head` / `tail -f` | Start/end of file; follow logs |
| `sudo -e file` / `sudoedit` | Edit as root via `$EDITOR` safely |
| `update-alternatives --config editor` | Set default editor (Debian/Ubuntu) |
| `export EDITOR=vim` | Default for `crontab -e`, `visudo`, git |

```bash
echo 'export EDITOR=vim' >> ~/.bashrc
source ~/.bashrc
sudo update-alternatives --config editor
```

---

### 6. Interview soundbites

> **`cat`** prints or concatenates; I use it for short files and heredocs, not for editing.  
> **`nano`** is Ctrl-based (`Ctrl+O` save, `Ctrl+X` exit) — fastest for juniors on a bastion.  
> **`vi`/`vim`** is modal: `i` to insert, `Esc` then `:wq` to save-quit, `:q!` to abandon — available on almost every Linux image.


---

## Package Managers and Updates

How software gets onto a machine: **distro package managers**, **updates with low downtime**, and **install from a browser download** (`.deb` / `.rpm` / `.tar.gz`).

---

### 1. Distro → package manager cheat sheet

| Family | Examples | Installer / tool | Package format | Repos config |
|--------|----------|------------------|----------------|--------------|
| Debian/Ubuntu | Ubuntu, Debian, Mint | **`apt`** (`apt-get`, `dpkg`) | `.deb` | `/etc/apt/sources.list`, `sources.list.d/` |
| RHEL-like | RHEL, Rocky, Alma, Fedora, Amazon Linux 2023 | **`dnf`** (or **`yum`** on older) | `.rpm` | `/etc/yum.repos.d/` |
| SUSE | openSUSE, SLES | **`zypper`** | `.rpm` | `/etc/zypp/` |
| Arch | Arch, Manjaro | **`pacman`** | `.pkg.tar.zst` | `/etc/pacman.conf` |
| Alpine (containers) | Alpine | **`apk`** | `.apk` | `/etc/apk/repositories` |
| Gentoo | Gentoo | **`emerge`** | source ebuilds | `/etc/portage/` |

**Interview line:** Same goal (install/update/remove); different CLI and package format per family.

---

### 2. Core commands by family

#### Debian / Ubuntu (`apt`)

```bash
sudo apt update                          # refresh package index (not upgrade yet)
sudo apt upgrade -y                      # upgrade installed packages
sudo apt full-upgrade -y                 # may remove conflicting pkgs (careful on prod)
sudo apt install -y nginx                # install
sudo apt remove -y nginx                 # remove (keep configs)
sudo apt purge -y nginx                  # remove + configs
sudo apt autoremove -y                   # drop unused deps
apt list --upgradable                    # what would update
apt show nginx                           # package metadata
apt-cache search nginx                   # search
dpkg -l | grep nginx                     # is it installed?
dpkg -L nginx                            # files owned by package
```

#### RHEL-like (`dnf` / `yum`)

```bash
sudo dnf check-update                    # list available updates
sudo dnf upgrade -y                      # update packages
sudo dnf install -y nginx
sudo dnf remove -y nginx
sudo dnf search nginx
sudo dnf info nginx
rpm -qa | grep nginx
rpm -ql nginx
# Older Amazon Linux 2 / CentOS 7:
sudo yum update -y
sudo yum install -y nginx
```

#### SUSE (`zypper`)

```bash
sudo zypper refresh
sudo zypper update
sudo zypper install nginx
sudo zypper remove nginx
sudo zypper search nginx
```

#### Arch (`pacman`)

```bash
sudo pacman -Syu                         # sync + full system upgrade
sudo pacman -S nginx
sudo pacman -Rns nginx
pacman -Ss nginx
```

#### Alpine (`apk`)

```bash
sudo apk update
sudo apk upgrade
sudo apk add nginx
sudo apk del nginx
apk search nginx
```

---

### 3. Update with **minimum downtime**

Package updates are not zero-downtime by default — binaries/services restart. Pattern for production:

#### A. Prefer rolling / blue-green at the fleet level (best)

1. Take one node out of the load balancer  
2. Update + restart that node  
3. Health-check  
4. Put back in LB  
5. Repeat  

```bash
# Example single-node window (Ubuntu)
sudo apt update
sudo apt install --only-upgrade -y nginx   # or: sudo apt upgrade -y nginx
sudo systemctl reload nginx                # reload if supported (less downtime than restart)
# verify
curl -I http://127.0.0.1/
sudo systemctl status nginx
```

**`reload` vs `restart`:**  
- `systemctl reload` — re-read config, keep workers where possible (nginx, some DBs).  
- `systemctl restart` — full stop/start (brief outage on that node).

```bash
sudo systemctl reload nginx
sudo systemctl restart nginx
```

#### B. Update only what you need

```bash
# Ubuntu — one package
sudo apt install --only-upgrade -y openssl

# dnf — one package
sudo dnf upgrade -y openssl
```

Avoid surprise kernel upgrades in the same window unless you planned a reboot.

#### C. Hold / lock packages you must not change mid-change

```bash
# Debian/Ubuntu — prevent accidental upgrade
sudo apt-mark hold nginx
apt-mark showhold
sudo apt-mark unhold nginx

# dnf versionlock plugin (if installed)
sudo dnf install -y 'dnf-command(versionlock)'
sudo dnf versionlock add nginx
```

#### D. Kernel / reboot-required updates

```bash
# Ubuntu hint file
cat /var/run/reboot-required 2>/dev/null
# Live patch options (vendor): Canonical Livepatch, kpatch — reduce reboot need
```

Schedule reboot with LB drain for kernel CVE fixes.

#### E. Download first, apply in a short window

```bash
# Ubuntu — fetch packages without installing
sudo apt update
sudo apt upgrade --download-only -y

# Later (short maintenance):
sudo apt upgrade -y
sudo systemctl reload <service>
```

```bash
# dnf — download only
sudo dnf upgrade --downloadonly -y
```

#### F. Config-safe upgrades

When apt asks about modified configs: keep local (`N`) unless you intend vendor defaults. Prefer config management (Ansible) over interactive prompts — use noninteractive:

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" upgrade
```

---

### 4. Install from the **browser** (download → install)

Browser saves a file; Linux still installs via CLI (or software GUI). Typical artifacts:

| Download | Distro | Install command |
|----------|--------|-----------------|
| `pkg_1.2.3_amd64.deb` | Debian/Ubuntu | `sudo apt install ./pkg_1.2.3_amd64.deb` or `sudo dpkg -i ...` |
| `pkg-1.2.3.x86_64.rpm` | RHEL-like | `sudo dnf install ./pkg-1.2.3.x86_64.rpm` or `sudo rpm -ivh ...` |
| `app.tar.gz` / `.zip` | Any | extract + run binary or follow README |
| `.AppImage` | Any (desktop) | `chmod +x` + run |
| Vendor install script | Any | review script, then `bash install.sh` |

#### Step-by-step (recommended)

```bash
# 1) Download with browser to ~/Downloads  OR use CLI:
cd ~/Downloads
curl -LO https://example.com/releases/myapp_1.2.3_amd64.deb
# wget https://example.com/releases/myapp_1.2.3_amd64.deb

# 2) Verify checksum when vendor publishes one
sha256sum myapp_1.2.3_amd64.deb
# compare to website SHA256

# 3a) Debian/Ubuntu — apt resolves dependencies better than raw dpkg
sudo apt update
sudo apt install -y ./myapp_1.2.3_amd64.deb

# If you used dpkg and hit missing deps:
sudo dpkg -i myapp_1.2.3_amd64.deb
sudo apt-get install -f -y

# 3b) RHEL-like
sudo dnf install -y ./myapp-1.2.3.x86_64.rpm
# or
sudo rpm -ivh myapp-1.2.3.x86_64.rpm
sudo dnf install -y ./myapp-1.2.3.x86_64.rpm   # preferred for deps

# 3c) tarball
tar -xzf myapp-1.2.3-linux-amd64.tar.gz
cd myapp-1.2.3
./myapp --version
# optional: sudo mv myapp /usr/local/bin/
```

#### Browser + GUI (Ubuntu Desktop)

- **Ubuntu Software** / **App Center** — search and install from repos  
- Double-click `.deb` may open installer GUI — still the same `dpkg`/`apt` underneath  

Servers (cloud VMs) usually have **no browser** — use `curl`/`wget` from a release URL, or `scp` the file from your laptop:

```bash
scp ~/Downloads/myapp.deb ubuntu@SERVER_IP:~/
ssh ubuntu@SERVER_IP
sudo apt install -y ./myapp.deb
```

#### Add vendor apt/yum repo (better than one-off browser debs)

Many products document:

```bash
# Conceptual — follow vendor page exactly
curl -fsSL https://vendor.example/gpg | sudo gpg --dearmor -o /usr/share/keyrings/vendor.gpg
echo "deb [signed-by=/usr/share/keyrings/vendor.gpg] https://vendor.example/apt stable main" | sudo tee /etc/apt/sources.list.d/vendor.list
sudo apt update
sudo apt install -y vendor-app
```

Then updates become normal `apt upgrade` with less downtime drama.

---

### 5. Snap / Flatpak (optional awareness)

```bash
sudo snap install code --classic
flatpak install flathub org.example.App
```

Common on desktops; many servers stick to `apt`/`dnf`.

---

### 6. Problem → resolve

| Problem | Resolve |
|---------|---------|
| `Unable to locate package` | Wrong distro name; run `apt update` / enable universe/EPEL |
| `dpkg: dependency problems` | `sudo apt-get install -f -y` |
| Held packages block upgrade | `apt-mark showhold` → unhold if intentional |
| Update broke service | `systemctl status` + `journalctl -u`; roll back package version or restore from LB node |
| Browser `.deb` for wrong arch | Check `uname -m` vs `amd64`/`arm64` |
| GPG / NO_PUBKEY | Import vendor key per docs |

```bash
uname -m
dpkg --print-architecture
```

---

### 7. Interview soundbite

> I match the package manager to the family — `apt`/`dpkg` on Debian, `dnf`/`rpm` on RHEL. For low downtime I download first, upgrade one node behind the LB, prefer `reload` over `restart`, and pin critical packages. Browser downloads become `apt install ./file.deb` or `dnf install ./file.rpm` after checksum verify — on servers I `curl`/`scp` instead of a GUI browser.


---

## Port Mapping

How ports work, how traffic reaches a process, and how **port mapping / forwarding** is done on local VMs, bare metal, and cloud.

---

### 1. What a “port” is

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

### 2. How traffic reaches a Linux process (no magic)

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

### 3. “Port mapping” meanings (pick the right one)

| Context | What people mean | Mechanism |
|---------|------------------|-----------|
| **Firewall open** | Allow traffic to a port | `ufw allow` / `firewall-cmd` / SG rule |
| **DNAT / publish** | External port → internal port/host | iptables DNAT, cloud LB listener, VMware NAT |
| **SSH tunnel** | Local laptop port → remote service | `ssh -L` / `-R` |
| **Reverse proxy** | :443 → app :8080 on same host | nginx / Caddy |
| **Containers** | Host port → container port | `docker run -p 8080:80` |
| **VMware/VirtualBox** | Host port → guest port | NAT port forwarding UI |

---

### 4. Open / map ports on the Linux firewall

#### Ubuntu (`ufw`)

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

#### RHEL-like (`firewalld`)

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

#### nftables / iptables (awareness)

```bash
sudo iptables -L -n -v
sudo nft list ruleset
```

Cloud: **also** open the same port on the **Security Group / NSG** — guest firewall alone is not enough.

---

### 5. Host port → app port (same machine) with nginx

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

### 6. SSH port forwarding (common DevOps “port map”)

#### Local forward — laptop:9000 → remote’s localhost:8080

```bash
ssh -i key.pem -L 9000:127.0.0.1:8080 ubuntu@SERVER_IP
# browser on laptop: http://127.0.0.1:9000
```

Use case: admin UI bound only to localhost on the server.

#### Remote forward — expose laptop service to server

```bash
ssh -R 9000:127.0.0.1:3000 ubuntu@SERVER_IP
```

#### Jump / bastion

```bash
ssh -L 9000:10.0.1.20:8080 -J ubuntu@BASTION ubuntu@unused
# or ProxyJump in ~/.ssh/config
```

---

### 7. VMware on Windows — NAT port mapping (host → guest Linux)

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

### 8. Cloud “port mapping”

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

### 9. Docker-style publish (if containers on the Linux host)

```bash
docker run -d --name web -p 8080:80 nginx
# Host :8080 maps into container :80
ss -tlnp | grep 8080
curl -I http://127.0.0.1:8080
```

Syntax: **`-p HOST_PORT:CONTAINER_PORT`**.

---

### 10. DNAT example (iptables) — external 8080 → internal 80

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

### 11. End-to-end checklist (service not reachable)

1. Process listening? → `ss -tlnp`  
2. Bound to `127.0.0.1` only? → bind `0.0.0.0` or add tunnel/proxy  
3. Host firewall allow? → `ufw` / `firewalld`  
4. Cloud SG / NSG / NACL?  
5. VMware NAT forward / LB listener correct?  
6. App healthy locally? → `curl 127.0.0.1:PORT`  

---

### 12. Interview soundbite

> A port is just a listener on an IP. “Port mapping” is either firewall allow, NAT/LB forward (host:8080 → guest/app:80), SSH `-L`/`-R`, reverse proxy, or Docker `-p`. I always verify with `ss -tlnp` and `curl` on localhost before blaming the network.


---

## Networking Deep Dive

Beyond `ping`: interfaces, routes, DNS, sockets, and a repeatable debug playbook.

---

### 1. Interfaces & addresses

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

### 2. Routing

```bash
ip r
ip route get 8.8.8.8
# default via GATEWAY dev eth0
```

No default route → no internet even if LAN works.

---

### 3. DNS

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

### 4. Sockets & connectivity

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

### 5. Packet capture (careful on prod)

```bash
sudo tcpdump -i any port 443 -n
sudo tcpdump -i eth0 host 10.0.1.20 and port 22 -w /tmp/ssh.pcap
```

---

### 6. Firewall reminder

```bash
sudo ufw status verbose
sudo firewall-cmd --list-all
sudo iptables -L -n -v
sudo nft list ruleset
```

Cloud SG/NSG is a separate layer — see [port-mapping.md](./commands.md#port-mapping).

---

### 7. Bonding / HA (awareness)

NIC teaming for bandwidth/failover — `bond0` with slaves `eth0`/`eth1`. Configure via Netplan/NM; verify with `ip a` and `/proc/net/bonding/bond0`.

---

### 8. Troubleshooting playbook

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

### 9. Interview soundbite

> I debug bottom-up: link → IP → route → DNS → listener (`ss`) → firewall → security group. `ip` and `ss` replaced most of `ifconfig`/`netstat` on modern Linux.


---

## systemd and Services

`systemd` is **PID 1** on modern Linux. Almost every “is the app up?” interview answer goes through `systemctl` + `journalctl`.

---

### 1. Core ideas

| Concept | Meaning |
|---------|---------|
| Unit | Object systemd manages (`.service`, `.socket`, `.timer`, `.mount`, `.target`) |
| Target | Group of units (like runlevels): `multi-user.target`, `graphical.target` |
| Dependency | `Requires=`, `Wants=`, `After=`, `Before=` |
| Journal | Central logs via `journalctl` |

```bash
systemctl get-default
ls /lib/systemd/system /etc/systemd/system 2>/dev/null | head
```

---

### 2. Everyday service commands

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx          # config reload if supported
sudo systemctl enable nginx          # start at boot
sudo systemctl disable nginx
sudo systemctl enable --now nginx    # enable + start
sudo systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --type=service --state=running
systemctl list-units --failed
sudo systemctl daemon-reload         # after editing unit files
sudo systemctl reset-failed
```

---

### 3. Read logs for a service

```bash
journalctl -u nginx
journalctl -u nginx -f
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err
journalctl -b                        # this boot
journalctl -xe                       # last errors with context
```

---

### 4. Unit file anatomy (minimal service)

Path priorities:

1. `/etc/systemd/system/` — admin overrides (wins)  
2. `/usr/lib/systemd/system/` or `/lib/systemd/system/` — package defaults  

Example `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My App
After=network.target

[Service]
Type=simple
User=myapp
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/myapp --config /etc/myapp/config.yaml
Restart=on-failure
RestartSec=5
Environment=ENV=prod

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
```

**Override without editing vendor file:**

```bash
sudo systemctl edit nginx
# creates /etc/systemd/system/nginx.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

---

### 5. Service types (interview)

| Type | Meaning |
|------|---------|
| `simple` | Main process is `ExecStart` (default for many apps) |
| `forking` | Classic daemon double-fork; use `PIDFile=` |
| `oneshot` | Runs and exits (often with `RemainAfterExit=yes`) |
| `notify` | App signals readiness to systemd |

---

### 6. Targets & boot

```bash
systemctl list-units --type=target
systemctl get-default
sudo systemctl set-default multi-user.target
# Rescue / emergency (break-glass)
# systemctl isolate rescue.target
```

Legacy runlevel mapping (awareness): 3 ≈ multi-user, 5 ≈ graphical.

---

### 7. Timers (cron alternative)

```bash
systemctl list-timers --all
# Example: logrotate.timer, apt-daily.timer
systemctl status logrotate.timer
systemctl cat logrotate.timer
```

See also [cron-and-scheduling.md](./commands.md#cron-and-scheduling).

---

### 8. Sockets & socket activation (awareness)

```bash
systemctl list-sockets
# Service can start on first connection
```

---

### 9. Troubleshooting pattern

1. `systemctl status <unit>` — active? exit code?  
2. `journalctl -u <unit> -e` — why it died  
3. `systemctl cat <unit>` — which ExecStart?  
4. `ss -tlnp` — is the port up?  
5. Fix config → `daemon-reload` if unit changed → `restart`/`reload`  

```bash
systemctl show nginx -p MainPID -p ActiveState -p FragmentPath
```

---

### 10. Interview soundbite

> systemd manages services with unit files; I use `systemctl` for lifecycle and `journalctl -u` for logs. Custom apps get a `.service` under `/etc/systemd/system`, `daemon-reload`, then `enable --now`. Prefer `systemctl edit` for overrides so package upgrades don’t wipe changes.


---

## Storage, LVM, fstab

Cloud and bare-metal DevOps interviews hammer disk layout, mounting, and “disk full / need more space.”

---

### 1. Layers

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

### 2. Partitioning (quick)

```bash
sudo fdisk /dev/sdb          # interactive: n, p, w
# or
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1
```

**Filesystem choice (awareness):** `ext4` ubiquitous; `xfs` common on RHEL for large data.

---

### 3. Mount & `/etc/fstab`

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

### 4. LVM essentials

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

#### Grow LV (classic interview)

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

### 5. Expand cloud disk (no LVM)

```bash
lsblk
# After enlarging volume in AWS/Azure/GCP console:
sudo growpart /dev/xvda 1       # or /dev/nvme0n1 1
sudo resize2fs /dev/xvda1       # ext4
# sudo xfs_growfs /             # if root is xfs
df -h
```

---

### 6. Swap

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

### 7. Disk full — triage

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

### 8. Interview soundbite

> I read layout with `lsblk`/`df`, persist mounts in `fstab` with UUIDs and `nofail` on data disks, and use LVM when I need to grow volumes online (`lvextend` + `xfs_growfs`/`resize2fs`). On cloud I expand the volume in the console, then `growpart` + resize FS.


---

## Cron and Scheduling

Automate backups, cleanups, health scripts, and report jobs.

---

### 1. Cron vs systemd timers

| Tool | Best for |
|------|----------|
| **crontab** | Simple user/root schedules; universal knowledge |
| **systemd timers** | Dependency on services, randomized delay, journal integration |

---

### 2. Crontab format

```text
* * * * *  command
│ │ │ │ │
│ │ │ │ └─ day of week (0–7, Sun=0 or 7)
│ │ │ └─── month (1–12)
│ │ └───── day of month (1–31)
│ └─────── hour (0–23)
└───────── minute (0–59)
```

Examples:

```cron
0 2 * * *   /usr/local/bin/backup.sh
*/15 * * * * /usr/local/bin/healthcheck.sh
0 0 * * 0   /usr/bin/apt-get update
```

---

### 3. User & root crontabs

```bash
crontab -e                 # edit current user
crontab -l                 # list
crontab -r                 # remove all (careful)

sudo crontab -e            # root’s crontab
sudo crontab -u alice -l
```

System-wide:

| Path | Role |
|------|------|
| `/etc/crontab` | System crontab (includes user field) |
| `/etc/cron.d/` | Drop-in cron files |
| `/etc/cron.daily/` etc. | Run-parts directories |

```bash
ls /etc/cron.*
```

---

### 4. Environment gotchas

Cron has a **minimal PATH**. Use absolute paths:

```cron
0 3 * * * /usr/bin/tar -czf /backup/etc.tgz /etc
```

Logs:

```bash
grep CRON /var/log/syslog          # Ubuntu
grep CRON /var/log/cron            # RHEL-like often
journalctl -u cron -e              # or cron.service / crond
```

Redirect output:

```cron
0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

### 5. `at` — one-shot

```bash
echo "/usr/local/bin/patch.sh" | at now + 30 minutes
atq
atrm <job>
```

---

### 6. systemd timer (sketch)

`backup.service` + `backup.timer`:

```ini
# backup.timer
[Unit]
Description=Nightly backup

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer
systemctl list-timers
journalctl -u backup.service
```

---

### 7. Interview soundbite

> Cron uses five time fields; I put scripts with absolute paths and log redirects. For tighter systemd integration I use timers. Failures show up in `/var/log/cron` or `syslog` and the job’s own log file.


---

## Logs and Troubleshooting

Where logs live, how to read them, and a DevOps incident loop that interviews expect.

---

### 1. Where logs are

| Source | Location / tool |
|--------|-----------------|
| systemd journal | `journalctl` → `/var/log/journal/` (if persistent) |
| General syslog | `/var/log/syslog` (Debian/Ubuntu) or `/var/log/messages` (RHEL) |
| Auth / SSH / sudo | `/var/log/auth.log` (Ubuntu) or `/var/log/secure` (RHEL) |
| Kernel | `dmesg`, `/var/log/kern.log`, `journalctl -k` |
| Boot | `journalctl -b`, `dmesg` |
| Packages | `/var/log/apt/`, `/var/log/dnf.log`, `/var/log/yum.log` |
| Cron | `/var/log/cron` or lines in syslog |
| nginx | `/var/log/nginx/access.log`, `error.log` |
| Apache | `/var/log/httpd/` or `/var/log/apache2/` |
| App custom | `/var/log/<app>/` or `/opt/<app>/logs` |
| Mail spool issues | `/var/log/mail.log` |

Folder map: [Folder Structure](./fundamentals.md#folder-structure-fhs).

```bash
ls -la /var/log
sudo du -sh /var/log/* | sort -h
```

---

### 2. `journalctl` cheat sheet

```bash
journalctl                     # all (pager)
journalctl -b                  # current boot
journalctl -b -1               # previous boot
journalctl -u nginx -f         # follow unit
journalctl -u nginx --since "2026-12-01 10:00" --until "11:00"
journalctl -p err..alert
journalctl -k                  # kernel
journalctl --disk-usage
sudo journalctl --vacuum-size=300M
sudo journalctl --vacuum-time=7d
```

Enable persistent journal (if only volatile):

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

---

### 3. Classic text logs

```bash
sudo tail -n 100 /var/log/syslog
sudo tail -f /var/log/auth.log
sudo less /var/log/nginx/error.log
sudo grep -i error /var/log/syslog | tail
sudo zgrep -i fail /var/log/syslog.*.gz   # rotated
```

Logrotate config: `/etc/logrotate.conf`, `/etc/logrotate.d/`.

```bash
sudo logrotate -d /etc/logrotate.conf    # debug/dry
```

---

### 4. Incident loop (say this in interviews)

```text
1. Symptom     → user report / alert / LB health
2. Scope       → one host or fleet? which env?
3. Service     → systemctl status; journalctl -u
4. Resources   → top/htop, free -h, df -h, df -i
5. Network     → ss -tlnp, curl localhost, DNS, SG
6. Change      → recent deploy? apt history? cron?
7. Fix         → restart/reload/rollback/scale
8. Evidence    → save logs, timeline, RCA note
```

```bash
systemctl --failed
uptime
free -h
df -h
ss -tlnp
sudo journalctl -p err -b --no-pager | tail -n 50
```

---

### 5. Common scenarios

| Symptom | First checks |
|---------|----------------|
| 502 / app down | `systemctl status`, journal, `ss`, nginx error log |
| Cannot SSH | SG, `ss -tlnp \| grep 22`, auth.log/secure, disk full |
| Disk full | `df -h`, `/var/log`, journal vacuum, deleted-open files |
| High CPU | `top`, `pidstat`, app logs |
| Slow DNS | `resolvectl`, `dig`, `/etc/resolv.conf` |
| After reboot broken | `journalctl -b`, `fstab`, failed units |

```bash
# apt history (Ubuntu)
less /var/log/apt/history.log
```

---

### 6. Interview soundbite

> I start with `systemctl` + `journalctl -u`, then `/var/log` app files, then resources (`df`/`free`/`top`) and sockets (`ss`). Auth issues are `auth.log`/`secure`. I vacuum journals and rotate logs so `/var` doesn’t take down the box.


---

## Shell Scripting Basics

Enough Bash to automate checks, backups, and CI hooks — interview-ready, not a full language course.

---

### 1. Shebang & permissions

```bash
#!/usr/bin/env bash
set -euo pipefail   # exit on error; unset var fail; pipe fail
```

```bash
chmod +x script.sh
./script.sh
bash script.sh
```

---

### 2. Variables & quoting

```bash
NAME="nginx"
echo "Service: ${NAME}"
echo 'Literal $NAME'          # single quotes = no expand
echo "Today: $(date +%F)"     # command substitution
readonly ENV="prod"
```

**Positional:**

```bash
# ./script.sh a b
echo "$0"   # script name
echo "$1"   # a
echo "$#"   # argc
echo "$@"   # all args
```

---

### 3. Tests & branches

```bash
if [[ -f /etc/os-release ]]; then
  echo "linux release file exists"
elif [[ -d /etc ]]; then
  echo "etc exists"
else
  echo "unexpected"
fi

[[ -z "${VAR:-}" ]] && echo "empty or unset"
[[ -n "${VAR:-}" ]] && echo "non-empty"
[[ "$a" == "$b" ]]
[[ "$n" -gt 5 ]]
```

File tests: `-f` file, `-d` dir, `-x` executable, `-w` writable.

---

### 4. Loops

```bash
for f in /var/log/*.log; do
  echo "file=$f"
done

for i in {1..3}; do echo "$i"; done

while read -r line; do
  echo "$line"
done < /etc/hosts
```

---

### 5. Functions & exit codes

```bash
greet() {
  echo "hello $1"
  return 0
}
greet world

some_cmd
echo $?        # 0 = success
```

```bash
die() { echo "ERROR: $*" >&2; exit 1; }
[[ -f config.yaml ]] || die "missing config"
```

---

### 6. Useful patterns

```bash
# Log with timestamp
log() { echo "$(date -Is) $*"; }

# Require root
[[ $(id -u) -eq 0 ]] || { echo "run as root"; exit 1; }

# Simple service check
if systemctl is-active --quiet nginx; then
  log "nginx OK"
else
  log "nginx DOWN"
  systemctl status nginx --no-pager || true
  exit 1
fi
```

Redirects: `>` overwrite, `>>` append, `2>` stderr, `&>` both, `2>&1` stderr→stdout.

---

### 7. Cron-ready script skeleton

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=/var/log/mybackup.log
exec >>"$LOG" 2>&1
echo "=== $(date -Is) start ==="
/usr/bin/tar -czf /backup/etc-$(date +%F).tgz /etc
echo "=== done ==="
```

---

### 8. Interview soundbite

> I write Bash with `set -euo pipefail`, quote variables, check exit codes, and log to `/var/log`. Scripts used from cron use absolute paths and redirections.


---

## Backup with tar and rsync

Practical backup commands DevOps interviews expect, plus restore confidence checks.

---

### 1. What to back up (typical)

| Data | Examples |
|------|----------|
| Config | `/etc` |
| App | `/opt/app`, `/var/www` |
| State | `/var/lib/<service>` (careful: DBs prefer native dump) |
| User | `/home` |
| Secrets | separate secure store — not plain tarball in S3 without encryption |

Databases: use `pg_dump` / `mysqldump` / vendor tools, not only file copy of live DB files.

---

### 2. `tar` + compression

```bash
# Create
sudo tar -czf /backup/etc-$(date +%F).tgz -C / etc
sudo tar -czf app.tgz /opt/app

# List
tar -tzf app.tgz | head

# Extract
sudo tar -xzf /backup/etc-2026-12-01.tgz -C /restore/

# gzip single file
gzip -k file.log
gunzip file.log.gz
```

Flags: `c` create, `x` extract, `t` list, `z` gzip, `f` file, `v` verbose, `C` change dir.

---

### 3. `rsync` — incremental sync

```bash
# Local
rsync -aHAX --info=progress2 /var/www/ /backup/www/

# Remote over SSH
rsync -az -e ssh /var/www/ user@backuphost:/data/www/
rsync -az -e "ssh -i key.pem" ./dist/ ubuntu@host:/var/www/app/

# Mirror (delete extras on destination — careful)
rsync -a --delete /src/ /dst/
```

Common flags: `-a` archive, `-z` compress, `-v` verbose, `-n` dry-run, `--delete` mirror.

```bash
rsync -an --delete /src/ /dst/     # dry-run first
```

---

### 4. Cron + retention sketch

```bash
#!/usr/bin/env bash
set -euo pipefail
DEST=/backup
mkdir -p "$DEST"
tar -czf "$DEST/etc-$(date +%F).tgz" -C / etc
find "$DEST" -name 'etc-*.tgz' -mtime +14 -delete
```

Schedule: [cron-and-scheduling.md](./commands.md#cron-and-scheduling).

---

### 5. Restore drill (say it in interviews)

1. Restore to a **side path** first (`/restore/...`), not blind overwrite  
2. Compare (`diff`, `rsync -n`)  
3. Stop service if replacing live data  
4. Place files + fix ownership (`chown`) + SELinux `restorecon` if needed  
5. Start service + health check  

```bash
sudo mkdir -p /restore
sudo tar -xzf etc-2026-12-01.tgz -C /restore
sudo rsync -a /restore/etc/nginx/ /etc/nginx/
sudo systemctl reload nginx
```

---

### 6. Cloud notes

- Snapshot disks (EBS / Azure Disk / GCP PD) for whole-volume rollback  
- Object storage (`aws s3 cp` / `az storage`) for tarball offsite  
- Versioning + encryption on the bucket  

---

### 7. Interview soundbite

> I use `tar` for point-in-time archives and `rsync` for efficient sync over SSH. Restores are tested to a side directory with ownership and service reload. Databases get logical dumps; disks get snapshots in cloud.
