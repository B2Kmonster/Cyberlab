# 🐉 Kali Linux Installation

Step-by-step guide to installing Kali Linux as the primary attack machine in the cybersecurity lab.

---

## Overview

| Property | Value |
|---|---|
| **Role** | Primary attack machine, Docker host |
| **OS** | Kali Linux (Latest Rolling Release) |
| **VMnet8 IP** | DHCP |
| **VMnet2 IP** | `192.168.100.10` |
| **RAM** | 4 GB |
| **CPU** | 2 cores |
| **Disk** | 80 GB |

---

## Step 1 — Download Kali Linux

1. Go to [kali.org/get-kali](https://www.kali.org/get-kali/)
2. Download the **Installer** ISO (64-bit)
3. Alternatively, download the **VMware pre-built image** for faster setup

---

## Step 2 — Create the VM

Follow the [VM Creation Guide](../02-VMware-Setup/VM-Creation.md) with these settings:

| Setting | Value |
|---|---|
| Guest OS | Linux → Debian 12.x 64-bit |
| Name | `Kali-Linux` |
| Firmware | UEFI (Secure Boot **disabled**) |
| RAM | 4096 MB |
| CPU | 1 processor, 2 cores |
| Disk | 80 GB, single file |
| Adapter 1 | VMnet8 (NAT) |
| Adapter 2 | VMnet2 (Host-Only) |

---

## Step 3 — Install Kali Linux

1. Boot the VM from the ISO
2. Select **Graphical Install**
3. Configure:
   - **Language:** English
   - **Location:** Your location
   - **Keyboard:** Your layout
   - **Hostname:** `kali`
   - **Domain:** (leave blank)
   - **Full name:** Your name
   - **Username:** `kali` (or your preference)
   - **Password:** Set a strong password
4. **Partitioning:**
   - Select **Guided — use entire disk**
   - Select the virtual disk
   - **All files in one partition**
   - Confirm and write changes
5. **Software Selection:**
   - ✅ Kali desktop environment (Xfce recommended for lower resource usage)
   - ✅ Top 10 tools
   - ✅ Default tools
6. **GRUB:**
   - Install to the primary disk
7. Complete installation and reboot

---

## Step 4 — Post-Installation

### Update the System

```bash
sudo apt update && sudo apt full-upgrade -y
```

### Install VMware Tools (Open VM Tools)

```bash
sudo apt install -y open-vm-tools open-vm-tools-desktop
```

### Verify Network Adapters

```bash
ip addr show
```

You should see two interfaces:
- `eth0` (or `ens33`) — NAT adapter with DHCP IP
- `eth1` (or `ens37`) — Host-Only adapter (unconfigured)

### Configure Static IP on Host-Only Adapter

See [Static IP Configuration](../03-Network-Configuration/Static-IP.md) for detailed instructions.

```bash
sudo nmcli con mod "Wired connection 2" \
  ipv4.addresses 192.168.100.10/24 \
  ipv4.method manual

sudo nmcli con up "Wired connection 2"
```

### Verify Connectivity

```bash
# Internet (via NAT)
ping -c 3 google.com

# Internal lab (via Host-Only)
ping -c 3 192.168.100.20   # Ubuntu
ping -c 3 192.168.100.30   # Windows Server
```

---

## Step 5 — Install Essential Tools

Kali comes with many tools pre-installed. Verify key tools:

```bash
# Verify core tools
nmap --version
msfconsole --version
hydra -h
nikto -Version
sqlmap --version
```

### Install Additional Tools

```bash
sudo apt install -y \
  seclists \
  wordlists \
  gobuster \
  feroxbuster \
  enum4linux \
  bloodhound \
  crackmapexec
```

---

## Installed Tools Reference

| Tool | Category | Purpose |
|---|---|---|
| Nmap | Scanning | Network discovery and port scanning |
| Metasploit | Exploitation | Penetration testing framework |
| Hydra | Brute Force | Password cracking |
| Burp Suite | Web App | HTTP proxy and web vulnerability scanner |
| SQLMap | Web App | Automated SQL injection |
| Nikto | Web App | Web server scanner |
| Gobuster | Web App | Directory and file brute-forcing |
| BloodHound | AD | Active Directory attack path mapping |
| CrackMapExec | AD | AD enumeration and exploitation |

---

[← Back to README](../README.md) · [Next: Docker Installation →](Docker.md)
