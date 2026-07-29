# 🛡️ Cybersecurity Home Lab

A comprehensive cybersecurity lab environment built on VMware Workstation Pro, designed for hands-on practice in offensive security, defensive security, SOC monitoring, and penetration testing.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture](#-architecture)
- [Objectives](#-objectives)
- [Lab Components](#-lab-components)
- [IP Address Plan](#-ip-address-plan)
- [Technologies Used](#-technologies-used)
- [Documentation](#-documentation)
- [Troubleshooting](#-troubleshooting)
- [Lessons Learned](#-lessons-learned)
- [Future Improvements](#-future-improvements)

---

## 🎯 Project Overview

This lab provides a fully isolated, reproducible environment for developing and practicing cybersecurity skills across multiple domains:

| Domain | Description |
|---|---|
| **Offensive Security** | Penetration testing against vulnerable targets using industry-standard tools |
| **Defensive Security** | SIEM deployment, log analysis, and endpoint monitoring with Wazuh |
| **SOC Monitoring** | Real-time alert triage, dashboard analysis, and incident investigation |
| **Active Directory** | Domain controller deployment, user/group management, and AD attack simulation |
| **Web Application Security** | OWASP Top 10 exploitation using Docker-based vulnerable applications |
| **API Security** | REST API vulnerability assessment with VAmPI |
| **Mobile Application Security** | Static and dynamic analysis of mobile applications with MobSF |
| **Network Reconnaissance** | OSINT gathering and network mapping with SpiderFoot and Nmap |

---

## 🏗️ Architecture

```mermaid
graph TD
    Host["🖥️ Windows 11 Host<br/>MSI Thin 15"]

    Host --> VMware["VMware Workstation Pro 17"]

    VMware --> Kali["🐉 Kali Linux<br/>192.168.100.10"]
    VMware --> Ubuntu["🟠 Ubuntu Server<br/>192.168.100.20"]
    VMware --> WinServer["🪟 Windows Server 2025<br/>192.168.100.30"]
    VMware --> Meta["💀 Metasploitable 2<br/>192.168.100.40"]

    Ubuntu --> Wazuh["🔍 Wazuh Manager<br/>Dashboard · Indexer"]

    Kali --> Docker["🐳 Docker Engine"]

    Docker --> DVWA["DVWA<br/>:8080"]
    Docker --> JuiceShop["Juice Shop<br/>:3000"]
    Docker --> VAmPI["VAmPI<br/>:5000"]
    Docker --> SpiderFoot["SpiderFoot<br/>:5001"]
    Docker --> MobSF["MobSF<br/>:8000"]

    Kali -.->|Attack| WinServer
    Kali -.->|Attack| Meta
    Kali -.->|Attack| DVWA
    Kali -.->|Attack| JuiceShop

    WinServer --> Agent["Wazuh Agent + Sysmon"]
    Agent --> Wazuh
```

---

## 🎯 Objectives

- Build a **fully functional** cybersecurity lab from scratch on a single laptop
- Practice **offensive** techniques (scanning, exploitation, privilege escalation)
- Deploy **defensive** infrastructure (SIEM, endpoint monitoring, log analysis)
- Simulate a **corporate environment** with Active Directory and DNS
- Run **vulnerable applications** in Docker for safe, repeatable exploitation
- Document every step for **reproducibility** and **portfolio demonstration**

---

## 🧩 Lab Components

| VM | OS | Role | IP (VMnet2) |
|---|---|---|---|
| Kali Linux | Kali (Latest) | Attack Machine, Docker Host | `192.168.100.10` |
| Ubuntu Server | Ubuntu 26.04 | Wazuh SIEM (Manager, Indexer, Dashboard) | `192.168.100.20` |
| Windows Server | Server 2025 | Domain Controller, DNS, Wazuh Agent | `192.168.100.30` |
| Metasploitable 2 | Ubuntu 8.04 | Deliberately Vulnerable Target | `192.168.100.40` |

---

## 🌐 IP Address Plan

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

## 🛠️ Technologies Used

| Software | Version | Purpose |
|---|---|---|
| VMware Workstation Pro | 17 | Hypervisor |
| Kali Linux | Latest | Penetration Testing |
| Ubuntu Server | 26.04 | SIEM Host |
| Windows Server | 2025 | Active Directory / DNS |
| Metasploitable 2 | Latest | Vulnerable Target |
| Docker | Latest | Container Runtime |
| Wazuh | Latest | SIEM / XDR |
| Sysmon | Latest | Windows Endpoint Telemetry |
| DVWA | Latest | Web Application Vulnerabilities |
| OWASP Juice Shop | Latest | Modern Web Application Vulnerabilities |
| VAmPI | Latest | Vulnerable REST API |
| SpiderFoot | Latest | OSINT Reconnaissance |
| MobSF | Latest | Mobile Application Security |

---

## 📖 Documentation

Each section has its own detailed documentation with step-by-step instructions:

| # | Section | Description |
|---|---|---|
| 01 | [Lab Overview](01-Lab-Overview/) | Architecture, hardware, and software specifications |
| 02 | [VMware Setup](02-VMware-Setup/) | VMware installation, VM creation, UEFI configuration |
| 03 | [Network Configuration](03-Network-Configuration/) | VMnet8 NAT, VMnet2 Host-Only, static IPs, network diagrams |
| 04 | [Kali Linux](04-Kali-Linux/) | Installation, Docker setup, container lab |
| 05 | [Ubuntu / Wazuh](05-Ubuntu/) | Ubuntu installation, Wazuh SIEM deployment |
| 06 | [Windows Server](06-Windows-Server/) | Installation, Active Directory, DNS, Wazuh Agent |
| 07 | [Metasploitable 2](07-Metasploitable2/) | VMware import, static IP configuration |
| 08 | [Docker Lab](08-Docker-Lab/) | DVWA, Juice Shop, VAmPI, MobSF, SpiderFoot |
| 09 | [Troubleshooting](09-Troubleshooting/) | VMware, networking, Wazuh, and Docker issues |
| 10 | [Attack Labs](10-Attack-Labs/) | Nmap, Hydra, Burp Suite, Metasploit exercises |

---

## 🐞 Troubleshooting

Detailed troubleshooting documentation covering real problems encountered during the build:

- [VMware Issues](09-Troubleshooting/VMware.md) — adapter connectivity, APIPA addresses
- [Networking Issues](09-Troubleshooting/Networking.md) — subnet mismatches, ping failures
- [Wazuh Issues](09-Troubleshooting/Wazuh.md) — agent registration, dashboard access
- [Docker Issues](09-Troubleshooting/Docker.md) — image pull failures, unhealthy containers

---

## 📚 Lessons Learned

Through building this lab, I gained practical, hands-on experience in:

- **VMware Networking** — NAT vs Host-Only adapters, virtual switch configuration
- **Linux Networking** — Netplan, `/etc/network/interfaces`, static IP assignment
- **Docker Container Management** — Building images from source, container lifecycle
- **Active Directory** — Domain controller promotion, DNS integration, user management
- **Wazuh SIEM** — All-in-one deployment, agent enrollment, dashboard navigation
- **Endpoint Monitoring** — Sysmon deployment, log forwarding, alert correlation
- **Web Application Security** — SQL injection, XSS, command injection, file upload attacks
- **API Security** — Broken authentication, BOLA, mass assignment vulnerabilities
- **Mobile Application Security** — APK static analysis, manifest review
- **Network Troubleshooting** — Systematic debugging of connectivity issues across VMs

---

## 🚀 Future Improvements

| Enhancement | Purpose |
|---|---|
| Windows 11 Client VM | Domain-joined workstation for endpoint attack simulation |
| Sysmon Deployment | Enhanced Windows event logging and detection |
| Security Onion | Full-packet capture and network security monitoring |
| TheHive | Incident response and case management platform |
| Cortex | Observable analysis and active response |
| MISP | Threat intelligence sharing and IOC management |
| Velociraptor | Endpoint visibility and digital forensics |
| Docker Compose | Single-command deployment of all containers |
| Automated Attack Simulations | Scripted attack chains for detection testing |
| Custom Wazuh Rules | Tailored detection rules for lab-specific scenarios |

---

## 📜 License

This project is for **educational purposes only**. All tools and vulnerable applications are used in an isolated lab environment. Do not use these techniques against systems you do not own or have explicit permission to test.

---

> **Built by Bhuvan** — A hands-on cybersecurity lab portfolio demonstrating practical engineering and documentation skills.
