# 💀 Metasploitable 2 Installation

Guide to importing and configuring Metasploitable 2 as a deliberately vulnerable target.

---

## Overview

| Property | Value |
|---|---|
| **Role** | Intentionally vulnerable target machine |
| **OS** | Ubuntu 8.04 (Hardy Heron) |
| **VMnet8 IP** | DHCP |
| **VMnet2 IP** | `192.168.100.40` |
| **RAM** | 512 MB |
| **CPU** | 1 core |
| **Disk** | ~8 GB (pre-built) |
| **Credentials** | `msfadmin` / `msfadmin` |

> ⚠️ **Warning:** Metasploitable 2 is intentionally vulnerable. **Never** expose it to the internet or untrusted networks. It should only be accessible on the isolated VMnet2 Host-Only network.

---

## What is Metasploitable 2?

Metasploitable 2 is a purposefully vulnerable Linux virtual machine designed for:

- Practicing penetration testing techniques
- Learning vulnerability exploitation
- Testing security tools (Nmap, Metasploit, etc.)
- Understanding common misconfigurations

### Vulnerable Services

| Service | Port | Vulnerability |
|---|---|---|
| vsftpd 2.3.4 | 21 | Backdoor command execution |
| OpenSSH 4.7p1 | 22 | Weak credentials |
| Telnet | 23 | Clear-text authentication |
| SMTP (Postfix) | 25 | Open relay |
| DNS (BIND) | 53 | Zone transfer |
| Apache 2.2.8 | 80 | Web application vulnerabilities |
| Samba 3.0.20 | 139, 445 | Remote code execution |
| MySQL 5.0.51a | 3306 | Weak credentials |
| PostgreSQL 8.3 | 5432 | Weak credentials |
| VNC | 5900 | Default password |
| IRC (UnrealIRCd) | 6667 | Backdoor |
| Apache Tomcat | 8080 | Default credentials |
| Java RMI | 1099 | Deserialization |

---

## Step 1 — Download Metasploitable 2

1. Go to [SourceForge — Metasploitable](https://sourceforge.net/projects/metasploitable/)
2. Download `Metasploitable2-Linux.zip`
3. Extract the archive:
   ```text
   Metasploitable2-Linux/
   ├── Metasploitable.vmdk
   ├── Metasploitable.vmx
   └── ...
   ```

---

## Step 2 — Import into VMware

1. Open VMware Workstation Pro
2. Click **File → Open**
3. Navigate to the extracted folder
4. Select `Metasploitable.vmx`
5. Click **Open**
6. If prompted about moving or copying, select **I Copied It**

---

## Step 3 — Configure VM Settings

1. Right-click the VM → **Settings**
2. Verify:
   - **Memory:** 512 MB
   - **Processors:** 1
3. **Network Adapters:**
   - Adapter 1 → **VMnet8 (NAT)**
   - Click **Add → Network Adapter** → **Custom: VMnet2 (Host-Only)**
4. Ensure both adapters:
   - ✅ Connected
   - ✅ Connect at power on

> **Important:** The firmware must remain **BIOS** (not UEFI). Metasploitable 2 does not support UEFI boot.

---

## Step 4 — Boot and Login

1. Power on the VM
2. Wait for the boot sequence to complete
3. Login:
   - **Username:** `msfadmin`
   - **Password:** `msfadmin`

---

## Step 5 — Verify Network

```bash
# Check interfaces
ifconfig

# Test internet (NAT)
ping -c 3 google.com

# Test internal network (Host-Only) — after static IP is configured
ping -c 3 192.168.100.10   # Kali
```

---

## Post-Import Notes

- Metasploitable 2 is a **legacy** system — do not update it
- All vulnerabilities are **intentional** — do not patch them
- The system uses legacy networking (`/etc/network/interfaces`)
- Default shell is Bash on Ubuntu 8.04

---

[← Back to README](../README.md) · [Next: Static IP →](Static-IP.md)
