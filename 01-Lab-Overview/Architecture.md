# 🏗️ Lab Architecture

This document provides a visual overview of the entire cybersecurity lab, including network topology, service architecture, and attack flows.

---

## Overall Lab Architecture

```mermaid
graph TD
    Host["🖥️ Windows 11 Host"]

    Host --> VMware["VMware Workstation Pro 17"]

    VMware --> Kali["🐉 Kali Linux<br/>192.168.100.10"]
    VMware --> Ubuntu["🟠 Ubuntu Server<br/>192.168.100.20"]
    VMware --> WinServer["🪟 Windows Server 2025<br/>192.168.100.30"]
    VMware --> Meta["💀 Metasploitable 2<br/>192.168.100.40"]

    Ubuntu --> Wazuh["🔍 Wazuh Manager"]

    Kali --> Docker["🐳 Docker"]

    Docker --> DVWA
    Docker --> JuiceShop["Juice Shop"]
    Docker --> VAmPI
    Docker --> SpiderFoot
    Docker --> MobSF

    Kali -.->|Attack| WinServer
    Kali -.->|Attack| Meta
    Kali -.->|Attack| DVWA
    Kali -.->|Attack| JuiceShop

    WinServer --> Agent["Wazuh Agent"]
    Agent --> Wazuh
```

---

## VMware Network Architecture

```mermaid
graph LR
    Internet["🌐 Internet"] --> NAT["VMnet8 — NAT"]

    NAT --> Kali["Kali"]
    NAT --> Ubuntu["Ubuntu"]
    NAT --> Windows["Windows Server"]
    NAT --> Meta["Metasploitable"]

    subgraph VMnet2["VMnet2 — Host-Only Network"]
        Kali
        Ubuntu
        Windows
        Meta
    end
```

All VMs have **two network adapters**:

| Adapter | Network | Purpose |
|---|---|---|
| Adapter 1 | VMnet8 (NAT) | Internet access, package downloads, updates |
| Adapter 2 | VMnet2 (Host-Only) | Isolated internal lab communication |

---

## IP Address Plan

```text
VMnet8 — NAT (Internet Access)
═══════════════════════════════════
Kali Linux          DHCP
Ubuntu Server       DHCP
Windows Server      DHCP
Metasploitable 2    DHCP

VMnet2 — Host-Only (Internal Lab)
═══════════════════════════════════
Kali Linux          192.168.100.10
Ubuntu Server       192.168.100.20
Windows Server      192.168.100.30
Metasploitable 2    192.168.100.40
```

---

## Wazuh Architecture

```mermaid
graph LR
    Kali["🐉 Kali<br/>Attacker"] --> Attack["Attack Traffic"]

    Attack --> Windows["🪟 Windows Server"]
    Attack --> Meta["💀 Metasploitable"]

    Windows --> WazuhAgent["Wazuh Agent<br/>+ Sysmon"]

    WazuhAgent --> Ubuntu["🟠 Ubuntu Server<br/>Wazuh Manager"]

    Ubuntu --> Dashboard["📊 Wazuh Dashboard"]

    Dashboard --> Analyst["👤 SOC Analyst"]
```

### Wazuh Components

| Component | Host | Purpose |
|---|---|---|
| Wazuh Manager | Ubuntu Server | Receives and processes agent data |
| Wazuh Indexer | Ubuntu Server | Stores and indexes security events |
| Wazuh Dashboard | Ubuntu Server | Web UI for alert visualization and analysis |
| Wazuh Agent | Windows Server | Collects logs, Sysmon events, and forwards to Manager |

---

## Docker Architecture

```mermaid
graph TD
    Docker["🐳 Docker Engine<br/>on Kali Linux"]

    Docker --> DVWA["DVWA<br/>localhost:8080"]
    Docker --> JuiceShop["Juice Shop<br/>localhost:3000"]
    Docker --> VAmPI["VAmPI<br/>localhost:5000"]
    Docker --> SpiderFoot["SpiderFoot<br/>localhost:5001"]
    Docker --> MobSF["MobSF<br/>localhost:8000"]
```

### Docker Services

| Service | Port | Purpose |
|---|---|---|
| DVWA | `8080` | Classic web application vulnerabilities (SQLi, XSS, file upload) |
| OWASP Juice Shop | `3000` | Modern web application security challenges |
| VAmPI | `5000` | Vulnerable REST API for API security testing |
| SpiderFoot | `5001` | OSINT reconnaissance and intelligence gathering |
| MobSF | `8000` | Mobile application static and dynamic analysis |

---

## Attack Flow

```mermaid
graph LR
    Kali["🐉 Kali Linux"] --> Nmap["Nmap Scan"]

    Nmap --> Windows["🪟 Windows Server"]

    Windows --> Wazuh["🔍 Wazuh"]

    Wazuh --> Dashboard["📊 Dashboard"]
```

This flow demonstrates the **attack-detect-analyze** cycle:

1. **Attack** — Kali launches scans or exploits against targets
2. **Detect** — Wazuh Agent on Windows Server captures the activity via Sysmon
3. **Analyze** — Wazuh Manager processes the events and triggers alerts
4. **Investigate** — SOC Analyst reviews alerts on the Wazuh Dashboard

---

## Active Directory Architecture

```mermaid
graph TD
    Domain["🏢 cyberlab.local"]

    Domain --> DC["🪟 Windows Server 2025<br/>Domain Controller"]

    DC --> DNS["DNS Server"]
    DC --> Users["Users & Computers"]
    DC --> Groups["Security Groups"]
    DC --> Policies["Group Policies"]
```

---

## Future Architecture

```mermaid
graph TD
    Kali["🐉 Kali"] --> DockerApps["Docker Applications"]

    DockerApps --> DVWA
    DockerApps --> JuiceShop["Juice Shop"]
    DockerApps --> MobSF
    DockerApps --> SpiderFoot

    Kali --> WindowsServer["🪟 Windows Server"]
    Kali --> Metasploitable["💀 Metasploitable"]

    WindowsServer --> ActiveDirectory["Active Directory"]
    WindowsServer --> Sysmon

    Sysmon --> Wazuh["🔍 Wazuh"]

    Ubuntu["🟠 Ubuntu"] --> Wazuh
    Ubuntu --> Dashboard["📊 Dashboard"]

    Future["🚀 Planned"] --> SecurityOnion["Security Onion"]
    Future --> Velociraptor
    Future --> TheHive
    Future --> Cortex
    Future --> MISP
```

---

[← Back to README](../README.md)
