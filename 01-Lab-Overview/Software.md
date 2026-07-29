# 📦 Software Inventory

All software used in this lab environment, including hypervisor, operating systems, security tools, and vulnerable applications.

---

## Core Platform

| Software | Version | Purpose |
|---|---|---|
| VMware Workstation Pro | 17 | Type-2 hypervisor for running all lab VMs |
| Windows 11 | Latest | Host operating system |

---

## Operating Systems

| OS | Version | Role in Lab |
|---|---|---|
| Kali Linux | Latest Rolling | Primary attack machine and Docker host |
| Ubuntu Server | 26.04 LTS | Wazuh SIEM host (Manager, Indexer, Dashboard) |
| Windows Server | 2025 | Domain Controller, DNS Server, Wazuh Agent endpoint |
| Metasploitable 2 | Latest | Intentionally vulnerable Linux target |

---

## Security Tools

| Tool | Category | Installed On |
|---|---|---|
| Wazuh Manager | SIEM / XDR | Ubuntu Server |
| Wazuh Indexer | Log Storage | Ubuntu Server |
| Wazuh Dashboard | Visualization | Ubuntu Server |
| Wazuh Agent | Endpoint Agent | Windows Server |
| Sysmon | Endpoint Telemetry | Windows Server |
| Nmap | Network Scanner | Kali Linux |
| Hydra | Password Cracker | Kali Linux |
| Metasploit Framework | Exploitation | Kali Linux |
| Burp Suite | Web App Proxy | Kali Linux |
| SpiderFoot | OSINT | Kali Linux (Docker) |

---

## Docker Containers

| Container | Port | Category |
|---|---|---|
| DVWA | `8080` | Web Application Vulnerabilities |
| OWASP Juice Shop | `3000` | Modern Web App Security |
| VAmPI | `5000` | API Security |
| SpiderFoot | `5001` | OSINT / Reconnaissance |
| MobSF | `8000` | Mobile App Security |

---

## Active Directory

| Component | Detail |
|---|---|
| Domain Name | `cyberlab.local` |
| Domain Controller | Windows Server 2025 |
| DNS Server | Integrated with AD DS |
| Forest Functional Level | Windows Server 2025 |

---

## Download Links

| Software | Source |
|---|---|
| VMware Workstation Pro | [vmware.com](https://www.vmware.com/products/workstation-pro.html) |
| Kali Linux | [kali.org](https://www.kali.org/get-kali/) |
| Ubuntu Server | [ubuntu.com](https://ubuntu.com/download/server) |
| Windows Server 2025 | [microsoft.com](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025) |
| Metasploitable 2 | [sourceforge.net](https://sourceforge.net/projects/metasploitable/) |
| Wazuh | [wazuh.com](https://wazuh.com/install/) |
| Sysmon | [learn.microsoft.com](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) |

---

[← Back to README](../README.md)
