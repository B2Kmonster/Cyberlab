# 🔍 Nmap — Network Scanning Lab

Guide to using Nmap for network reconnaissance and port scanning in the cybersecurity lab.

---

## Overview

| Property | Value |
|---|---|
| **Tool** | Nmap (Network Mapper) |
| **Category** | Network Scanner / Reconnaissance |
| **Installed On** | Kali Linux |
| **Targets** | Windows Server, Metasploitable 2, Docker containers |

---

## Basic Scans

### Host Discovery

```bash
# Ping sweep — find live hosts on the lab network
nmap -sn 192.168.100.0/24
```

Expected results:
```text
192.168.100.10  — Kali Linux (self)
192.168.100.20  — Ubuntu Server
192.168.100.30  — Windows Server
192.168.100.40  — Metasploitable 2
```

### Port Scanning

```bash
# Quick top 1000 ports
nmap 192.168.100.40

# All 65535 ports
nmap -p- 192.168.100.40

# Specific ports
nmap -p 21,22,80,443,445,3306 192.168.100.40
```

---

## Advanced Scans

### Service Version Detection

```bash
nmap -sV 192.168.100.40
```

Detects specific service versions (e.g., `vsftpd 2.3.4`, `Apache 2.2.8`).

### OS Detection

```bash
nmap -O 192.168.100.40
```

### Aggressive Scan (OS + Version + Scripts + Traceroute)

```bash
nmap -A 192.168.100.40
```

### Vulnerability Scanning with NSE

```bash
# Run default vulnerability scripts
nmap --script vuln 192.168.100.40

# Run specific vulnerability script
nmap --script smb-vuln-ms17-010 192.168.100.30

# Scan for all SMB vulnerabilities
nmap --script smb-vuln* -p 445 192.168.100.30
```

---

## Lab-Specific Scans

### Scan Metasploitable 2

```bash
# Full reconnaissance
nmap -sV -sC -O -p- 192.168.100.40

# Expected open ports:
# 21  - vsftpd 2.3.4
# 22  - OpenSSH 4.7p1
# 23  - Telnet
# 25  - Postfix
# 80  - Apache 2.2.8
# 139 - Samba
# 445 - Samba
# 3306 - MySQL
# 5432 - PostgreSQL
# 5900 - VNC
# 6667 - UnrealIRCd
# 8080 - Apache Tomcat
```

### Scan Windows Server

```bash
# Service scan
nmap -sV -p 53,88,135,139,389,445,3389 192.168.100.30

# Expected services:
# 53   - DNS
# 88   - Kerberos
# 135  - RPC
# 139  - NetBIOS
# 389  - LDAP
# 445  - SMB
# 3389 - RDP
```

### Scan Docker Containers (on Kali localhost)

```bash
nmap -sV -p 3000,5000,5001,8000,8080 192.168.100.10
```

---

## Scan Types Reference

| Flag | Scan Type | Description |
|---|---|---|
| `-sS` | SYN Scan | Stealthy half-open scan (default) |
| `-sT` | TCP Connect | Full TCP handshake |
| `-sU` | UDP Scan | Scan UDP ports |
| `-sV` | Version Detection | Detect service versions |
| `-sC` | Script Scan | Run default NSE scripts |
| `-O` | OS Detection | Detect operating system |
| `-A` | Aggressive | OS + Version + Script + Traceroute |
| `-sn` | Ping Scan | Host discovery only |
| `-Pn` | No Ping | Skip host discovery |

---

## Output Formats

```bash
# Normal output
nmap -oN scan_results.txt 192.168.100.40

# XML output
nmap -oX scan_results.xml 192.168.100.40

# All formats
nmap -oA scan_results 192.168.100.40

# Grepable output
nmap -oG scan_results.gnmap 192.168.100.40
```

---

## Wazuh Detection

Nmap scans from Kali should trigger alerts on the Wazuh Dashboard:

1. Run an Nmap scan against Windows Server
2. Check the Wazuh Dashboard for alerts
3. Look for:
   - Multiple connection attempts
   - Port scan detection
   - Firewall drop events

This demonstrates the **attack → detect → analyze** workflow.

---

[← Back to README](../README.md) · [Next: Hydra →](Hydra.md)
