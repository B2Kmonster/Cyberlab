# 🌐 DNS Configuration

Guide to configuring DNS on Windows Server 2025 for the `cyberlab.local` domain.

---

## Overview

DNS is automatically installed when promoting the server to a Domain Controller. This guide covers verification and additional configuration.

| Property | Value |
|---|---|
| **DNS Server** | `192.168.100.30` (Windows Server) |
| **Domain** | `cyberlab.local` |
| **Forward Lookup Zone** | `cyberlab.local` |
| **Reverse Lookup Zone** | `100.168.192.in-addr.arpa` |

---

## Step 1 — Verify DNS Installation

DNS is installed automatically during AD DS promotion. Verify:

```powershell
# Check DNS service
Get-Service DNS

# Verify DNS Server role
Get-WindowsFeature DNS
```

---

## Step 2 — Verify Forward Lookup Zone

```powershell
# List forward lookup zones
Get-DnsServerZone

# Check cyberlab.local zone
Get-DnsServerResourceRecord -ZoneName "cyberlab.local"
```

The `cyberlab.local` zone should contain:

| Record Type | Name | Value |
|---|---|---|
| SOA | `cyberlab.local` | Primary server |
| NS | `cyberlab.local` | `WIN-DC01.cyberlab.local` |
| A | `WIN-DC01` | `192.168.100.30` |

---

## Step 3 — Create Reverse Lookup Zone

### Using PowerShell

```powershell
Add-DnsServerPrimaryZone `
  -NetworkID "192.168.100.0/24" `
  -ReplicationScope "Forest"
```

### Using DNS Manager GUI

1. Open **Server Manager → Tools → DNS**
2. Expand the server name
3. Right-click **Reverse Lookup Zones → New Zone**
4. Select **Primary zone**
5. Select **To all DNS servers in this forest**
6. Select **IPv4 Reverse Lookup Zone**
7. Enter Network ID: `192.168.100`
8. Select **Allow only secure dynamic updates**
9. Click **Finish**

---

## Step 4 — Add DNS Records for Lab VMs

Create A records for each lab VM:

```powershell
# Kali Linux
Add-DnsServerResourceRecordA `
  -Name "kali" `
  -ZoneName "cyberlab.local" `
  -IPv4Address "192.168.100.10"

# Ubuntu Server
Add-DnsServerResourceRecordA `
  -Name "ubuntu" `
  -ZoneName "cyberlab.local" `
  -IPv4Address "192.168.100.20"

# Metasploitable
Add-DnsServerResourceRecordA `
  -Name "metasploitable" `
  -ZoneName "cyberlab.local" `
  -IPv4Address "192.168.100.40"
```

### Add PTR Records (Reverse)

```powershell
Add-DnsServerResourceRecordPtr `
  -Name "10" `
  -ZoneName "100.168.192.in-addr.arpa" `
  -PtrDomainName "kali.cyberlab.local"

Add-DnsServerResourceRecordPtr `
  -Name "20" `
  -ZoneName "100.168.192.in-addr.arpa" `
  -PtrDomainName "ubuntu.cyberlab.local"

Add-DnsServerResourceRecordPtr `
  -Name "40" `
  -ZoneName "100.168.192.in-addr.arpa" `
  -PtrDomainName "metasploitable.cyberlab.local"
```

---

## Step 5 — Configure DNS Forwarders

For internet name resolution, add external DNS forwarders:

```powershell
Add-DnsServerForwarder -IPAddress 8.8.8.8
Add-DnsServerForwarder -IPAddress 8.8.4.4
```

---

## Step 6 — Verify DNS Resolution

```powershell
# Forward lookup
nslookup kali.cyberlab.local 192.168.100.30
nslookup ubuntu.cyberlab.local 192.168.100.30

# Reverse lookup
nslookup 192.168.100.10 192.168.100.30
nslookup 192.168.100.20 192.168.100.30

# Internet resolution
nslookup google.com 192.168.100.30
```

---

## DNS Records Summary

| Hostname | Type | IP Address |
|---|---|---|
| `WIN-DC01.cyberlab.local` | A | `192.168.100.30` |
| `kali.cyberlab.local` | A | `192.168.100.10` |
| `ubuntu.cyberlab.local` | A | `192.168.100.20` |
| `metasploitable.cyberlab.local` | A | `192.168.100.40` |

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| DNS not resolving | DNS service stopped | `Start-Service DNS` |
| External names not resolving | No forwarders configured | Add `8.8.8.8` as forwarder |
| "Server not authoritative" | Missing zone | Verify forward lookup zone exists |
| Reverse lookup fails | No reverse zone | Create reverse lookup zone |

---

[← Active Directory](Active-Directory.md) · [Next: Wazuh Agent →](Wazuh-Agent.md)
