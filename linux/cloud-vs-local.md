# Cloud-Provided Linux vs Local Linux Machines

---

## 1. Big picture

| Topic | Local (PC / VMware / bare metal) | Cloud VM (AWS/Azure/GCP) |
|-------|----------------------------------|---------------------------|
| Disk image | ISO install or clone | Marketplace / AMI / golden image |
| First boot | Installer asks user/password | **cloud-init** injects user, keys, hostname |
| Default user | Name you typed | Distro/provider default (`ubuntu`, `ec2-user`, `azureuser`) |
| Network | Home LAN / NAT | VPC subnet, public/private IP, SG/NSG |
| Login | Console + SSH | SSH key, bastion, provider console, SSM |
| Disk grow | Resize partition manually | Often grow root via cloud tools + `growpart` |
| Time sync | NTP/chrony local | Chrony to cloud time sources |
| Metadata | None | Instance metadata service (IMDS) |
| Snapshots | Manual | AMI / snapshots / managed disks |

Same kernel userspace commands (`ls`, `systemctl`, `apt`) — **delivery and access differ**.

---

## 2. How cloud Linux is provisioned

```text
Create VM → attach image → inject SSH key / userdata
        → cloud-init runs on first boot
        → creates default user, authorized_keys, hostname
        → optional packages / scripts from userdata
```

Inspect cloud-init:

```bash
cloud-init status --long
sudo cat /var/log/cloud-init.log
ls /etc/cloud/cloud.cfg.d/
```

Userdata example (conceptual):

```yaml
#cloud-config
packages:
  - nginx
runcmd:
  - systemctl enable --now nginx
```

---

## 3. Login differences

### Local VMware guest

- Console login in VMware window  
- Or SSH to guest IP if VM network bridged/NAT port-forward  

### Cloud

```bash
# AWS Ubuntu
ssh -i my.pem ubuntu@PUBLIC_DNS

# AWS Amazon Linux
ssh -i my.pem ec2-user@PUBLIC_DNS

# Azure (name chosen at create)
ssh azureuser@PUBLIC_IP
```

**No public IP?** Use bastion, VPN, SSM Session Manager, Azure Bastion — not “wrong password.”

---

## 4. Problem statements (local vs cloud) & resolve

### P1: Works on laptop VM, fails on cloud

**Symptom:** App binds `127.0.0.1` only; health check from LB fails.  
**Resolve:** Bind `0.0.0.0`; open SG to LB SG only; check `ss -tlnp`.

### P2: Cannot SSH to new cloud VM

**Symptom:** Timeout.  
**Resolve:** SG inbound 22 from your IP; correct public IP; instance running; route table / NACL.

### P3: Permission denied (publickey)

**Symptom:** Key rejected.  
**Resolve:** Matching private key; correct default username; key injected at launch (AWS: select key pair).

### P4: Disk full after logging grew

**Local:** clear `/var/log`, expand VMDK + partition.  
**Cloud:** expand volume in console → `growpart` → `resize2fs`/`xfs_growfs`.

```bash
lsblk
sudo growpart /dev/xvda 1
sudo resize2fs /dev/xvda1
```

### P5: Hostname / DNS surprises

**Cloud:** hostname from metadata; reverse DNS optional.  
**Resolve:** set hostname via cloud-init or `hostnamectl`; align with internal DNS.

### P6: Time skew breaks TLS / Kerberos

```bash
timedatectl
sudo systemctl status chronyd || sudo systemctl status systemd-timesyncd
```

### P7: “It rebooted and my manual change vanished”

**Cause:** Autoscaling replaced instance; ephemeral root.  
**Resolve:** bake AMI / use userdata / config management; store data on EBS/Azure Disk / NFS/EFS.

### P8: NFS share from on-prem to cloud

**Resolve:** Site-to-site VPN / Direct Connect; private mount; or migrate to managed file service.

---

## 5. Networking mental model

```text
Local VMware:  Host ↔ VMnet (NAT/Bridged) ↔ Guest
Cloud:         Internet ↔ IGW ↔ Public subnet VM
               or Private subnet VM ↔ NAT / bastion / SSM
```

Always open **least** ports in Security Group / NSG (22 from admin IP, 80/443 from LB, not 0.0.0.0/0 for SSH).

---

## 6. Default users cheat sheet

| Image | User |
|-------|------|
| Ubuntu (AWS/GCP common) | `ubuntu` |
| Amazon Linux | `ec2-user` |
| RHEL on AWS | `ec2-user` |
| Debian | `admin` or `debian` |
| Azure Ubuntu | name you set / `azureuser` |
| CentOS-like | `centos` / `cloud-user` (image-dependent) |

Then add your own users — see [users-and-permissions.md](./users-and-permissions.md).

---

## 7. Interview soundbite

> Local Linux and cloud Linux share the same admin commands, but cloud boots with **cloud-init**, default SSH users, and **security groups**. Failures are often network/IAM/key injection — not “Linux is different.” Ephemeral ASG instances need baked images or automation, not one-off SSH edits.
