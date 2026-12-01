# Linux Boot Process — Flow Diagram & Step-by-Step

When you power on a machine (or start a VM/cloud instance), Linux does **not** jump straight to your shell. It goes through firmware → bootloader → kernel → init → services → login.

---

## 1. Flow diagram (BIOS/UEFI + systemd)

```mermaid
flowchart TD
  A[Power On / Reset] --> B[Firmware: BIOS or UEFI]
  B --> C[POST + hardware init]
  C --> D{Boot mode}
  D -->|Legacy BIOS| E[Read MBR / boot disk]
  D -->|UEFI| F[UEFI boot entry / EFI System Partition]
  E --> G[Bootloader: GRUB]
  F --> G
  G --> H[Load kernel + initramfs]
  H --> I[Kernel starts]
  I --> J[Mount initramfs / find root]
  J --> K[Switch to real root filesystem]
  K --> L[Start PID 1: systemd]
  L --> M[Targets: local-fs, network, multi-user/graphical]
  M --> N[getty / display manager / cloud-init]
  N --> O[Login prompt or SSH ready]
```

Classic short form interviewers expect:

```text
BIOS/UEFI → Bootloader (GRUB) → Kernel + initramfs → systemd (PID 1) → runlevel/target → login
```

---

## 2. Step 1 — Power on & firmware (BIOS/UEFI)

**What happens**

- Power reaches motherboard CPU/chipset.
- Firmware runs **POST** (Power-On Self-Test): RAM, disks, basic devices.
- Firmware decides **boot order** (disk, CD, network PXE).

**BIOS vs UEFI**

| | BIOS (legacy) | UEFI (modern) |
|--|---------------|---------------|
| Partition style often | MBR | GPT |
| Boot UI | Simple | Richer, Secure Boot support |
| Size limits | Older MBR limits | Large disks fine |

**If it fails:** beep codes / firmware errors, wrong boot order, disk not detected.

**Commands later (from OS) related to firmware boot:**

```bash
# see boot mode hints
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS-or-no-EFI
```

---

## 3. Step 2 — Bootloader (usually GRUB)

**What happens**

- Firmware loads the **bootloader**.
- On Linux PCs/VMs this is commonly **GRUB2**.
- GRUB shows a menu (kernel versions), loads:
  - `vmlinuz` (kernel)
  - `initrd.img` / `initramfs` (temporary root with drivers/scripts)

**Why bootloader exists**

Firmware is too dumb to understand Linux filesystems deeply; bootloader bridges firmware → kernel.

**Useful commands (after OS is up)**

```bash
# Ubuntu
ls /boot
sudo grub-editenv list
# view installed kernels
uname -r
```

**If it fails:** GRUB rescue, wrong disk, corrupted `/boot`, bad UUID in grub config.

---

## 4. Step 3 — Kernel initialization

**What happens**

- Kernel decompresses and starts.
- Detects CPUs, memory, buses.
- Initializes drivers needed early.
- Sets up process management, scheduler, namespaces/cgroups scaffolding, etc.

**You can see kernel messages later**

```bash
dmesg | head
journalctl -k -b | less
uname -a
```

**Outcome:** Kernel is alive but user space is not fully up yet.

---

## 5. Step 4 — initramfs (initial RAM filesystem)

**What happens**

- Kernel mounts a temporary root in RAM (`initramfs`).
- Scripts inside load modules (disk, LVM, RAID, encrypt).
- Locates real root device (by UUID/LABEL).
- Then **pivots/switches** to the real `/` filesystem.

**Why needed**

Root may be on LVM, software RAID, encrypted disk — drivers/tools must load before mounting `/`.

```bash
lsinitramfs /boot/initrd.img-$(uname -r) 2>/dev/null | head
# or lsinitrd on RHEL-like
```

**If it fails:** “Waiting for root device”, UUID mismatch, missing disk driver in initramfs.

---

## 6. Step 5 — PID 1 (`systemd` on modern distros)

**What happens**

- Kernel starts **PID 1** → almost always `systemd` today (older: SysV `init`, some use OpenRC).
- `systemd` reads unit files and brings the system to a **target** (goal state).

Common targets:

| Target | Meaning |
|--------|---------|
| `multi-user.target` | Server text/multi-user (no full GUI required) |
| `graphical.target` | Desktop GUI |
| `rescue.target` | Rescue/maintenance |
| `emergency.target` | Minimal emergency shell |

```bash
ps -p 1 -o pid,cmd
systemctl get-default
systemctl list-units --type=target
systemctl status
```

**Outcome:** Services start (network, sshd, cron, cloud-init, …).

---

## 7. Step 6 — Local filesystems & network

**What happens (via systemd units)**

- Mounts filesystems from `/etc/fstab`
- Starts networking (`NetworkManager`, `systemd-networkd`, cloud networking)
- Starts time sync, logging (`journald`/`rsyslog`)

```bash
findmnt /
cat /etc/fstab
ip a
systemctl status ssh || systemctl status sshd
```

---

## 8. Step 7 — Login services (getty / GUI / cloud-init / SSH)

**Local VM/console**

- `getty` shows `login:` on tty
- Or display manager starts GUI session

**Cloud VM**

- **cloud-init** may run on first boot: set hostname, inject SSH keys, create users, grow disk, run userdata scripts
- `sshd` listens on **port 22** so you can SSH from laptop

```bash
# cloud instance hints
cloud-init status 2>/dev/null
who
ss -lptn | grep ':22'
```

**Outcome:** System is administrable.

---

## 9. End-to-end narrative (say this in interviews)

> Power-on runs firmware POST and picks a boot device. The bootloader (GRUB) loads the Linux kernel and initramfs. The kernel initializes hardware, initramfs finds and mounts the real root, then starts systemd as PID 1. Systemd reaches multi-user or graphical target, mounts disks, brings up network and services like sshd. On cloud images, cloud-init configures keys/users on first boot, then we log in via SSH.

---

## 10. Quick troubleshooting map

| Symptom | Likely stage |
|---------|--------------|
| No display / firmware error | Firmware/POST |
| GRUB rescue | Bootloader |
| Kernel panic | Kernel/initramfs/root |
| Emergency mode / fstab error | Filesystem mount |
| No SSH | Network/sshd/security group |
| Cloud key login fails | cloud-init / wrong key / wrong user |

```bash
journalctl -b -p err..alert
systemctl --failed
```
