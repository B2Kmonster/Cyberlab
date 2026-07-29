# 📊 Network Diagram

Visual reference for all network configurations in the cybersecurity lab.

---

## Complete Network Topology

```mermaid
graph TD
    Internet["🌐 Internet"]
    Internet --> NAT["VMnet8 — NAT"]

    NAT --> Kali["🐉 Kali Linux<br/>NAT: DHCP<br/>Host-Only: 192.168.100.10"]
    NAT --> Ubuntu["🟠 Ubuntu Server<br/>NAT: DHCP<br/>Host-Only: 192.168.100.20"]
    NAT --> WinServer["🪟 Windows Server<br/>NAT: DHCP<br/>Host-Only: 192.168.100.30"]
    NAT --> Meta["💀 Metasploitable 2<br/>NAT: DHCP<br/>Host-Only: 192.168.100.40"]

    subgraph HostOnly["VMnet2 — Host-Only (192.168.100.0/24)"]
        Kali
        Ubuntu
        WinServer
        Meta
    end
```

---

## Dual-Adapter Design

Each VM has **two network adapters** providing separate functions:

```mermaid
graph LR
    VM["Virtual Machine"]
    VM --> Adapter1["Adapter 1<br/>VMnet8 NAT<br/>🌐 Internet"]
    VM --> Adapter2["Adapter 2<br/>VMnet2 Host-Only<br/>🔒 Internal Lab"]
```

| Adapter | Network | IP Method | Purpose |
|---|---|---|---|
| Adapter 1 | VMnet8 (NAT) | DHCP | Internet access, updates, downloads |
| Adapter 2 | VMnet2 (Host-Only) | Static | Internal lab communication, attacks |

---

## IP Address Map

```text
┌──────────────────────────────────────────────────────────────────┐
│                        VMnet8 — NAT                              │
│                    (Internet Access)                              │
│                                                                  │
│   Kali ─── DHCP        Ubuntu ─── DHCP                          │
│   WinServer ─── DHCP   Metasploitable ─── DHCP                  │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    VMnet2 — Host-Only                             │
│               (Internal Lab Network)                             │
│              Subnet: 192.168.100.0/24                            │
│                                                                  │
│   🐉 Kali Linux .............. 192.168.100.10                    │
│   🟠 Ubuntu Server ........... 192.168.100.20                    │
│   🪟 Windows Server 2025 ..... 192.168.100.30                    │
│   💀 Metasploitable 2 ........ 192.168.100.40                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## Traffic Flow Diagram

### Attack Traffic

```mermaid
graph LR
    Kali["🐉 Kali<br/>192.168.100.10"]
    Kali -->|"Nmap / Hydra / Metasploit"| WinServer["🪟 Windows Server<br/>192.168.100.30"]
    Kali -->|"Nmap / Metasploit"| Meta["💀 Metasploitable<br/>192.168.100.40"]
    Kali -->|"Burp Suite"| Docker["🐳 Docker Apps<br/>localhost"]
```

### Monitoring Traffic

```mermaid
graph LR
    WinServer["🪟 Windows Server<br/>Wazuh Agent + Sysmon"] -->|"Logs & Events"| Ubuntu["🟠 Ubuntu Server<br/>Wazuh Manager"]
    Ubuntu --> Dashboard["📊 Wazuh Dashboard<br/>https://192.168.100.20"]
```

### DNS Traffic

```mermaid
graph LR
    Clients["Domain Members"] -->|"DNS Queries"| WinServer["🪟 Windows Server<br/>DNS Server"]
    WinServer -->|"cyberlab.local"| AD["Active Directory"]
```

---

## Port Reference

| Service | Host | Port | Protocol |
|---|---|---|---|
| Wazuh Dashboard | `192.168.100.20` | `443` | HTTPS |
| Wazuh API | `192.168.100.20` | `55000` | HTTPS |
| Wazuh Agent | `192.168.100.20` | `1514` | TCP |
| DNS | `192.168.100.30` | `53` | TCP/UDP |
| LDAP | `192.168.100.30` | `389` | TCP |
| RDP | `192.168.100.30` | `3389` | TCP |
| DVWA | `192.168.100.10` | `8080` | HTTP |
| Juice Shop | `192.168.100.10` | `3000` | HTTP |
| VAmPI | `192.168.100.10` | `5000` | HTTP |
| SpiderFoot | `192.168.100.10` | `5001` | HTTP |
| MobSF | `192.168.100.10` | `8000` | HTTP |

---

[← Static IP](Static-IP.md) · [Back to README →](../README.md)
