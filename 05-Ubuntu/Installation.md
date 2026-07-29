# 🟠 Ubuntu Server Installation

Step-by-step guide to installing Ubuntu Server as the Wazuh SIEM host.

---

## Overview

| Property | Value |
|---|---|
| **Role** | Wazuh SIEM host (Manager, Indexer, Dashboard) |
| **OS** | Ubuntu Server 26.04 LTS |
| **VMnet8 IP** | DHCP |
| **VMnet2 IP** | `192.168.100.20` |
| **RAM** | 4 GB |
| **CPU** | 2 cores |
| **Disk** | 50 GB |

---

## Step 1 — Download Ubuntu Server

1. Go to [ubuntu.com/download/server](https://ubuntu.com/download/server)
2. Download **Ubuntu Server 26.04 LTS** ISO
3. Save the ISO file

---

## Step 2 — Create the VM

Follow the [VM Creation Guide](../02-VMware-Setup/VM-Creation.md) with these settings:

| Setting | Value |
|---|---|
| Guest OS | Linux → Ubuntu 64-bit |
| Name | `Ubuntu-Server` |
| Firmware | UEFI |
| RAM | 4096 MB |
| CPU | 1 processor, 2 cores |
| Disk | 50 GB, single file |
| Adapter 1 | VMnet8 (NAT) |
| Adapter 2 | VMnet2 (Host-Only) |

---

## Step 3 — Install Ubuntu Server

1. Boot the VM from the ISO
2. Select **Install Ubuntu Server**
3. Configure:
   - **Language:** English
   - **Keyboard:** Your layout
   - **Installation type:** Ubuntu Server (minimized optional)
   - **Network:**
     - `ens33` (NAT) — DHCP (auto-configured)
     - `ens37` (Host-Only) — Leave unconfigured for now
   - **Storage:**
     - Use entire disk
     - Confirm and write changes
   - **Profile:**
     - **Your name:** Your name
     - **Server name:** `ubuntu-server`
     - **Username:** Your username
     - **Password:** Set a strong password
   - **SSH:** ✅ Install OpenSSH server
   - **Snaps:** Skip (none required)
4. Wait for installation to complete
5. Reboot when prompted

---

## Step 4 — Post-Installation

### Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

### Install VMware Tools

```bash
sudo apt install -y open-vm-tools
```

### Configure Static IP on Host-Only Adapter

Edit the Netplan configuration:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
    ens37:
      dhcp4: false
      addresses:
        - 192.168.100.20/24
```

Apply:

```bash
sudo netplan apply
```

### Verify Network

```bash
# Check interfaces
ip addr show

# Test internet
ping -c 3 google.com

# Test internal lab
ping -c 3 192.168.100.10   # Kali
```

---

## Step 5 — System Hardening (Optional)

### Configure Firewall

```bash
# Enable UFW
sudo ufw enable

# Allow SSH
sudo ufw allow 22/tcp

# Allow Wazuh ports
sudo ufw allow 443/tcp     # Dashboard
sudo ufw allow 1514/tcp    # Agent communication
sudo ufw allow 1515/tcp    # Agent enrollment
sudo ufw allow 55000/tcp   # Wazuh API

# Check status
sudo ufw status
```

### Set Timezone

```bash
sudo timedatectl set-timezone Asia/Kolkata
```

---

## SSH Access

Once SSH is configured, you can manage the server remotely:

```bash
# From Kali
ssh username@192.168.100.20

# From Windows (PowerShell)
ssh username@192.168.100.20
```

---

[← Back to README](../README.md) · [Next: Wazuh Installation →](Wazuh-Installation.md)
