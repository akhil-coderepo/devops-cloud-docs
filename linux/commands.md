# Linux Commands — Command + Use Case (DevOps Pack)

Format: **command** → **what it’s for** → **example** → **typical outcome**.

Run these on Ubuntu/Debian unless noted. RHEL equivalents called out when different.

Related deep-dives: [filesystem-hierarchy.md](./filesystem-hierarchy.md) · [os-comparison.md](./os-comparison.md) · [systemd-services.md](./systemd-services.md) · [storage-lvm-fstab.md](./storage-lvm-fstab.md) · [logs-and-troubleshooting.md](./logs-and-troubleshooting.md) · [hardening-checklist.md](./hardening-checklist.md)

---

## 1. Getting oriented

### `pwd`
**Use case:** Show current directory.  
```bash
pwd
```
**Outcome:** `/home/akhil`

### `whoami`
**Use case:** Current username.  
```bash
whoami
```

### `id`
**Use case:** UID/GID and groups (permissions debugging).  
```bash
id
id jenkins
```

### `hostname` / `hostnamectl`
**Use case:** Machine name; systemd host details.  
```bash
hostname
hostnamectl
```

### `uname`
**Use case:** Kernel/OS arch info.  
```bash
uname -a
uname -r
```

### `date` / `timedatectl`
**Use case:** Time troubleshooting (certs, logs, cron).  
```bash
date
timedatectl
sudo timedatectl set-timezone Asia/Kolkata
```

### `uptime`
**Use case:** How long system ran + load averages.  
```bash
uptime
```

### `who` / `w` / `last`
**Use case:** Who is logged in; last logins.  
```bash
who
w
last -n 10
```

### `clear`
**Use case:** Clear terminal screen.  
```bash
clear
```

---

## 2. Files & directories

### `ls`
**Use case:** List files.  
```bash
ls
ls -la
ls -lh /var/log
ls -ltr
```
**Flags:** `-l` long, `-a` hidden, `-h` human sizes, `-t` sort by time, `-r` reverse.

### `cd`
**Use case:** Change directory.  
```bash
cd /var/log
cd ~
cd -
```

### `mkdir` / `rmdir`
**Use case:** Create/remove empty dirs.  
```bash
mkdir -p ~/labs/linux/demo
rmdir ~/labs/linux/demo  # empty only
```

### `touch`
**Use case:** Create empty file or update timestamp.  
```bash
touch notes.txt
```

### `cp`
**Use case:** Copy files/dirs.  
```bash
cp file.txt file.bak
cp -a /etc/nginx /tmp/nginx-backup
```

### `mv`
**Use case:** Rename/move.  
```bash
mv old.txt new.txt
mv app.jar /opt/app/
```

### `rm`
**Use case:** Delete (careful).  
```bash
rm file.txt
rm -rf build/   # recursive force — dangerous
```

### `tree`
**Use case:** Visual directory tree (`sudo apt install tree`).  
```bash
tree -L 2
```

### `find`
**Use case:** Search by name/size/time.  
```bash
find /var/log -name "*.log"
find /home -type f -size +100M
find /etc -mtime -1
```

### `locate` / `updatedb`
**Use case:** Fast filename DB search.  
```bash
sudo updatedb
locate sshd_config
```

### `which` / `type` / `whereis`
**Use case:** Where a command binary lives.  
```bash
which java
type mvn
whereis nginx
```

### `file`
**Use case:** Detect file type.  
```bash
file /bin/ls
file app.jar
```

### `stat`
**Use case:** Detailed inode/timestamps/permissions.  
```bash
stat /etc/passwd
```

---

## 3. Viewing file content

Editors deep-dive (`cat` / `nano` / `vi` / `vim` keys & exit): [editors.md](./editors.md).

### `cat`
**Use case:** Print whole file; concatenate; not a full editor.  
```bash
cat /etc/os-release
```

### `nano`
**Use case:** Simple edit (`Ctrl+O` save, `Ctrl+X` exit).  
```bash
nano file.txt
sudo nano /etc/hosts
```

### `vi` / `vim`
**Use case:** Modal edit on almost every server (`i` insert, `Esc`, `:wq` / `:q!`).  
```bash
vim file.txt
sudo vim /etc/fstab
```

### `less` / `more`
**Use case:** Page through large files.  
```bash
less /var/log/syslog
```

### `head` / `tail`
**Use case:** First/last lines; follow logs.  
```bash
head -n 20 /etc/passwd
tail -n 50 /var/log/syslog
tail -f /var/log/syslog
```

### `wc`
**Use case:** Line/word/byte counts.  
```bash
wc -l access.log
```

### `diff` / `vimdiff`
**Use case:** Compare configs.  
```bash
diff -u nginx.conf nginx.conf.bak
```

### `grep` / `rg` (if installed)
**Use case:** Search text.  
```bash
grep -R "Listen" /etc/ssh/
grep -i error /var/log/syslog | tail
```

### `awk` / `sed` / `cut` / `sort` / `uniq`
**Use case:** Text processing in pipelines.  
```bash
cut -d: -f1 /etc/passwd | head
ps aux | awk '{print $2,$11}' | head
sort file.txt | uniq -c | sort -nr | head
sed -i 's/foo/bar/' file.txt   # edit carefully
```

### `tee`
**Use case:** View and save output.  
```bash
mvn -v | tee mvn-version.txt
```

---

## 4. Permissions & ownership (see also users doc)

### `chmod`
**Use case:** Change mode bits.  
```bash
chmod 644 file.txt
chmod 755 script.sh
chmod -R u+rx logs/
```

### `chown` / `chgrp`
**Use case:** Change owner/group.  
```bash
sudo chown akhil:akhil file.txt
sudo chown -R www-data:www-data /var/www/html
```

### `umask`
**Use case:** Default permission mask for new files.  
```bash
umask
```

### `lsattr` / `chattr`
**Use case:** Special attributes (immutable bit etc.).  
```bash
sudo chattr +i /etc/important.conf
lsattr /etc/important.conf
```

---

## 5. Users & groups (quick commands)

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

Full guide: [users-and-permissions.md](./users-and-permissions.md)

---

## 6. Processes & jobs

### `ps`
**Use case:** Snapshot of processes.  
```bash
ps
ps aux
ps -ef
ps -u jenkins
ps aux | grep nginx
```

### `top`
**Use case:** Live CPU/MEM process monitor.  
```bash
top
```
Keys: `q` quit, `P` CPU sort, `M` MEM sort.

### `htop`
**Use case:** Friendlier interactive process UI (`sudo apt install htop`).  
```bash
htop
```

### `pstree`
**Use case:** Process tree (parent/child).  
```bash
pstree -p
```

### `kill` / `killall` / `pkill`
**Use case:** Send signals to processes.  
```bash
kill 1234
kill -9 1234          # SIGKILL last resort
pkill -f "java -jar"
```

### `nice` / `renice`
**Use case:** CPU priority.  
```bash
nice -n 10 ./batch.sh
sudo renice -n 5 -p 1234
```

### `jobs` / `bg` / `fg` / `nohup` / `&`
**Use case:** Shell job control / background.  
```bash
./long.sh &
jobs
nohup ./long.sh > out.log 2>&1 &
```

### `timeout`
**Use case:** Bound command runtime.  
```bash
timeout 30s curl http://example.com
```

---

## 7. System resources

### `free`
**Use case:** Memory/swap.  
```bash
free -h
```

### `vmstat`
**Use case:** Procs/memory/io/cpu summary.  
```bash
vmstat 1 5
```

### `iostat`
**Use case:** Disk IO (`sysstat` package).  
```bash
iostat -xz 1 3
```

### `mpstat`
**Use case:** Per-CPU stats.  
```bash
mpstat -P ALL 1 3
```

### `lscpu` / `lsmem` / `lsblk`
**Use case:** CPU/memory/block devices.  
```bash
lscpu
lsblk -f
```

### `df` / `du`
**Use case:** Filesystem free space / directory usage.  
```bash
df -h
du -sh /var/log/*
du -h --max-depth=1 /home | sort -h
```

### `ncdu`
**Use case:** Interactive disk usage (`apt install ncdu`).  
```bash
sudo ncdu /
```

---

## 8. Disk / filesystems / mounts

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

## 9. Networking

Port mapping / firewall / VMware NAT / SSH `-L` / Docker `-p`: [port-mapping.md](./port-mapping.md).

### `ip`
**Use case:** Modern interface/addr/route tool.  
```bash
ip a
ip -br a
ip r
ip neigh
```

### `ss`
**Use case:** Sockets (replacement for much of `netstat`).  
```bash
ss -lptn
ss -lptn | grep ':22'
ss -s
```

### `ping` / `traceroute` / `mtr` / `tracepath`
**Use case:** Connectivity & path.  
```bash
ping -c 4 8.8.8.8
traceroute google.com
```

### `curl` / `wget`
**Use case:** HTTP(S) tests / downloads.  
```bash
curl -I https://example.com
curl -v telnet://127.0.0.1:22
wget https://example.com/file.tgz
```

### `dig` / `nslookup` / `host`
**Use case:** DNS debugging.  
```bash
dig example.com
host google.com
```

### `nc` (`netcat`)
**Use case:** Port check / simple listener.  
```bash
nc -vz 127.0.0.1 22
```

### firewall quick
```bash
# Ubuntu ufw
sudo ufw status
sudo ufw allow 22/tcp
# firewalld (RHEL)
sudo firewall-cmd --list-all
```

### `tcpdump`
**Use case:** Packet capture.  
```bash
sudo tcpdump -i eth0 port 22 -n
```

---

## 10. SSH / SFTP / SCP (see ssh-sftp.md)

```bash
ssh user@host
ssh -i key.pem ec2-user@1.2.3.4
scp file.txt user@host:/tmp/
sftp user@host
rsync -avz ./dir/ user@host:/opt/dir/
```

Default SSH port: **22**.

---

## 11. Packages

Full distro matrix, low-downtime upgrades, browser `.deb`/`.rpm` installs: [package-managers.md](./package-managers.md).

### Debian/Ubuntu (`apt`)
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

### RHEL-like (`dnf`/`yum`)
```bash
sudo dnf update -y
sudo dnf install -y httpd
sudo dnf install -y ./package-1.2.3.x86_64.rpm
rpm -qa | head
```

---

## 12. Services (systemd)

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

## 13. Archives & compression

```bash
tar -czf backup.tgz /etc/nginx
tar -xzf backup.tgz
zip -r app.zip app/
unzip app.zip
gzip file
gunzip file.gz
```

---

## 14. Scheduling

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

## 15. Environment & shells

```bash
echo $PATH
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
env | sort
source ~/.bashrc
history
history | grep ssh
```

---

## 16. Compression of troubleshooting one-liners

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

## 17. Interview soundbite

> I navigate with `pwd/ls/cd/find`, inspect with `ps/top/htop/ss/df/free`, manage services with `systemctl/journalctl`, transfer with `scp/rsync/sftp`, and always confirm identity with `id` before changing permissions.
