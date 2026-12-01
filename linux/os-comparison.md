# Linux vs Windows vs macOS — Comparison Notes

For interviews and day-to-day DevOps context: what differs when you administer or automate each OS.

---

## 1. Big picture

| Topic | Linux | Windows | macOS |
|-------|-------|---------|-------|
| Kernel | Linux kernel | Windows NT | XNU (Mach + BSD) |
| Typical use in DevOps | Servers, containers, cloud VMs, CI agents | Enterprise desktops, AD, some servers (.NET) | Developer laptops |
| Package style | `apt` / `dnf` / … | MSI / winget / Chocolatey | Homebrew / App Store / `.pkg` |
| Default shell | `bash` / `zsh` (distro) | PowerShell / cmd | `zsh` (default), bash available |
| Path separator | `/` | `\` (also `/` in many tools) | `/` |
| Case-sensitive FS | Usually yes (ext4, xfs) | Usually no (NTFS default) | Often case-**in**sensitive APFS (configurable) |
| Dominant remote admin | SSH (22) | RDP (3389), WinRM | SSH, Screen Sharing |
| Init / services | **systemd** (`systemctl`) | Service Control Manager (`services.msc`, `sc`) | `launchd` (`launchctl`) |
| Main config style | Text under `/etc` | Registry + config files | plists + `/etc` (Unix layer) |
| Firewall tools | `ufw` / `firewalld` / nftables | Windows Defender Firewall | Application Firewall / `pf` |
| Containers | Native home of Docker/K8s nodes | Docker Desktop / WSL2 / Hyper-V | Docker Desktop (VM under the hood) |
| Line endings | LF | CRLF (historical pain in git) | LF |
| Privileges | `root` + `sudo` | Administrator / UAC | `admin` + `sudo` |
| Home dir | `/home/user` (`/root` for root) | `C:\Users\user` | `/Users/user` |
| Logs | `/var/log`, `journalctl` | Event Viewer | Console.app, `log show`, `/var/log` |
| Package format | `.deb` / `.rpm` / … | `.msi` / `.exe` | `.dmg` / `.pkg` / bottles |
| Licensing | Mostly FOSS distros | Commercial (editions) | Apple proprietary + Unix userland |
| Cloud images | AMI / Azure URN / GCP images everywhere | Windows Server AMIs common | Rare as cloud server OS |

---

## 2. Filesystem & important paths

| Concept | Linux | Windows | macOS |
|---------|-------|---------|-------|
| System configs | `/etc` | Registry, `C:\Windows\System32\...` | `/etc`, `/Library`, `~/Library` |
| Logs | `/var/log` | Event Logs | `/var/log`, unified logging |
| Temp | `/tmp`, `/var/tmp` | `%TEMP%`, `C:\Windows\Temp` | `/tmp`, `$TMPDIR` |
| User data | `/home/user` | `C:\Users\user` | `/Users/user` |
| Optional apps | `/opt`, `/usr/local` | `C:\Program Files` | `/Applications`, `/usr/local` (Brew) |
| Devices | `/dev/sda` | `\\.\PHYSICALDRIVE0`, `C:` | `/dev/disk0` |

---

## 3. Admin commands (same job, different tool)

| Job | Linux | Windows | macOS |
|-----|-------|---------|-------|
| List processes | `ps`, `top`, `htop` | Task Manager, `Get-Process` | Activity Monitor, `ps`, `top` |
| Services | `systemctl` | `Get-Service`, `services.msc` | `launchctl` |
| Install software | `apt`/`dnf` | `winget` / MSI | `brew` |
| Network | `ip`, `ss` | `Get-NetIPAddress`, `netstat` | `ifconfig`, `networksetup` |
| Disk usage | `df -h`, `du` | Explorer, `Get-PSDrive` | Finder, `df -h` |
| Remote shell | `ssh` | RDP / WinRM / SSH (newer) | `ssh` |
| Firewall allow port | `ufw allow 80` | Firewall rules MMC / PowerShell | `pfctl` / Security settings |
| Who am I | `whoami`, `id` | `whoami` | `whoami`, `id` |

---

## 4. DevOps angle — why Linux dominates servers

- Cloud marketplace images, Kubernetes nodes, and most CI runners are Linux.  
- SSH + text configs + package repos automate cleanly.  
- Windows still wins for AD-joined desktops and many .NET line-of-business apps.  
- macOS is the common **dev laptop** OS; production APIs still target Linux.

**Interview line:** I develop on macOS/Windows as needed, but I operate **Linux** for servers — same Unix ideas as macOS (`ssh`, paths, permissions), different from Windows service/RDP/registry model.

---

## 5. Permissions model (quick)

| | Linux / macOS (Unix) | Windows |
|--|----------------------|---------|
| Core model | User / group / other + bits (`rwx`) | ACLs (richer by default) |
| Elevate | `sudo` | UAC / Run as administrator |
| Execute bit | Required on scripts (`chmod +x`) | Association / PATHEXT |

---

## 6. Networking defaults

| | Linux | Windows | macOS |
|--|-------|---------|-------|
| SSH server | Often installed/enabled on servers | Optional feature | Remote Login optional |
| RDP | Via xrdp (uncommon on servers) | Built-in for Server/Pro | Not native RDP host |
| Port scan debug | `ss -tlnp`, `curl` | `netstat`, Resource Monitor | `lsof -i`, `netstat` |

---

## 7. Interview soundbite

> Linux is the server/automation OS (systemd, `/etc`, `/var/log`, apt/dnf). Windows is SCM + Event Viewer + RDP/WinRM. macOS is Unix-like for laptops (launchd, Homebrew) and shares SSH/path habits with Linux, but production fleets are almost always Linux.
