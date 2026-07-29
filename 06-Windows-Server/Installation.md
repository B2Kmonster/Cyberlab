# 🪟 Windows Server 2025 Installation

Step-by-step guide to installing Windows Server 2025 as the domain controller and Wazuh agent endpoint.

---

## Overview

| Property | Value |
|---|---|
| **Role** | Domain Controller, DNS Server, Wazuh Agent endpoint |
| **OS** | Windows Server 2025 |
| **VMnet8 IP** | DHCP |
| **VMnet2 IP** | `192.168.100.30` |
| **RAM** | 4 GB |
| **CPU** | 2 cores |
| **Disk** | 60 GB |
| **Domain** | `cyberlab.local` |

---

## Step 1 — Download Windows Server 2025

1. Go to [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
2. Download the **ISO** file (180-day evaluation)
3. Save the ISO file

---

## Step 2 — Create the VM

Follow the [VM Creation Guide](../02-VMware-Setup/VM-Creation.md) with these settings:

| Setting | Value |
|---|---|
| Guest OS | Microsoft Windows → Windows Server 2025 |
| Name | `Windows-Server-2025` |
| Firmware | UEFI (Secure Boot **enabled**) |
| RAM | 4096 MB |
| CPU | 1 processor, 2 cores |
| Disk | 60 GB, single file |
| Adapter 1 | VMnet8 (NAT) |
| Adapter 2 | VMnet2 (Host-Only) |

---

## Step 3 — Install Windows Server

1. Boot the VM from the ISO
2. Select **Language**, **Time**, and **Keyboard** settings
3. Click **Install Now**
4. Select the edition:
   - **Windows Server 2025 Standard (Desktop Experience)** — Recommended for this lab
   - **Windows Server 2025 Standard (Server Core)** — CLI only
5. Accept the license terms
6. Select **Custom: Install Windows only**
7. Select the virtual disk and click **Next**
8. Wait for installation to complete
9. Set the **Administrator password**
10. Boot into Windows Server

---

## Step 4 — Post-Installation

### Install VMware Tools

1. In VMware, go to **VM → Install VMware Tools**
2. Open the mounted drive in File Explorer
3. Run the VMware Tools installer
4. Restart the VM

### Set Computer Name

```powershell
Rename-Computer -NewName "WIN-DC01" -Restart
```

### Configure Static IP on Host-Only Adapter

1. Open **Settings → Network & Internet**
2. Select the VMnet2 adapter (Ethernet 2)
3. Edit IP assignment → **Manual**
4. Configure:

| Setting | Value |
|---|---|
| IP address | `192.168.100.30` |
| Subnet mask | `255.255.255.0` |
| Gateway | (empty) |
| DNS | `127.0.0.1` |

Or via PowerShell:

```powershell
# Find adapter index
Get-NetAdapter

# Set static IP
New-NetIPAddress -InterfaceAlias "Ethernet 2" `
  -IPAddress 192.168.100.30 `
  -PrefixLength 24

# Set DNS to self (for AD)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" `
  -ServerAddresses 127.0.0.1
```

### Enable ICMP (Ping)

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4-In" `
  -Protocol ICMPv4 -IcmpType 8 -Action Allow -Direction Inbound
```

### Verify Connectivity

```powershell
# Internet
ping google.com

# Internal lab
ping 192.168.100.10   # Kali
ping 192.168.100.20   # Ubuntu
```

---

## Step 5 — Windows Update

```powershell
# Check for updates
Install-Module PSWindowsUpdate -Force
Get-WindowsUpdate
Install-WindowsUpdate -AcceptAll -AutoReboot
```

---

[← Back to README](../README.md) · [Next: Active Directory →](Active-Directory.md)
