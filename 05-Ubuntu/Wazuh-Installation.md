# 🔍 Wazuh Installation

Guide to installing Wazuh (Manager, Indexer, Dashboard) on Ubuntu Server using the all-in-one deployment method.

---

## Overview

Wazuh is an open-source SIEM/XDR platform that provides:

- **Threat detection** — Rule-based alert generation
- **Integrity monitoring** — File change detection
- **Vulnerability detection** — CVE scanning on endpoints
- **Incident response** — Automated response actions
- **Compliance** — PCI DSS, GDPR, HIPAA reporting

### Architecture

```mermaid
graph LR
    Agent["Wazuh Agent<br/>Windows Server"] -->|"Events"| Manager["Wazuh Manager<br/>Ubuntu Server"]
    Manager --> Indexer["Wazuh Indexer<br/>Ubuntu Server"]
    Indexer --> Dashboard["Wazuh Dashboard<br/>Ubuntu Server"]
    Dashboard --> Analyst["👤 SOC Analyst"]
```

### Components

| Component | Purpose | Port |
|---|---|---|
| Wazuh Manager | Receives and analyzes agent data | `1514`, `1515`, `55000` |
| Wazuh Indexer | Stores and indexes security events | `9200` |
| Wazuh Dashboard | Web UI for visualization and analysis | `443` |

---

## Prerequisites

- Ubuntu Server 26.04 LTS installed and updated
- Minimum 4 GB RAM (8 GB recommended for production)
- At least 20 GB free disk space
- Internet connectivity (NAT adapter)
- Root or sudo access

---

## Step 1 — Install Wazuh (All-in-One)

The all-in-one installation deploys Manager, Indexer, and Dashboard on a single server.

### Download and Run the Installation Script

```bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.9/config.yml
```

### Edit Configuration

```bash
nano config.yml
```

Set the server IP to the Host-Only address:

```yaml
nodes:
  indexer:
    - name: node-1
      ip: 192.168.100.20

  server:
    - name: wazuh-1
      ip: 192.168.100.20

  dashboard:
    - name: dashboard
      ip: 192.168.100.20
```

### Run the Installer

```bash
sudo bash wazuh-install.sh -a
```

> **Note:** The installation takes several minutes. Do not interrupt the process.

---

## Step 2 — Record Credentials

After installation, the script outputs the admin credentials:

```text
INFO: --- Summary ---
INFO: You can access the web interface:
    URL: https://192.168.100.20
    User: admin
    Password: <GENERATED_PASSWORD>
```

> ⚠️ **Important:** Save this password immediately. You will need it to access the dashboard.

---

## Step 3 — Verify Installation

### Check Service Status

```bash
# Wazuh Manager
sudo systemctl status wazuh-manager

# Wazuh Indexer
sudo systemctl status wazuh-indexer

# Wazuh Dashboard
sudo systemctl status wazuh-dashboard
```

All three services should show **active (running)**.

### Verify API

```bash
curl -k -u admin:<PASSWORD> https://192.168.100.20:55000/?pretty
```

Expected output should include the Wazuh API version information.

---

## Step 4 — Access the Dashboard

1. Open a browser (on Kali or the host machine)
2. Navigate to: `https://192.168.100.20`
3. Accept the self-signed certificate warning
4. Log in with:
   - **Username:** `admin`
   - **Password:** (the generated password from installation)

---

## Step 5 — Enable Services on Boot

```bash
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-indexer
sudo systemctl enable wazuh-dashboard
```

---

## Wazuh File Locations

| Path | Contents |
|---|---|
| `/var/ossec/etc/ossec.conf` | Manager configuration |
| `/var/ossec/logs/ossec.log` | Manager logs |
| `/var/ossec/rules/` | Detection rules |
| `/var/ossec/etc/decoders/` | Log decoders |
| `/etc/wazuh-indexer/` | Indexer configuration |
| `/etc/wazuh-dashboard/` | Dashboard configuration |

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| Dashboard not accessible | Service not running | `sudo systemctl restart wazuh-dashboard` |
| "Connection refused" on 443 | Firewall blocking | `sudo ufw allow 443/tcp` |
| Indexer not starting | Insufficient memory | Ensure at least 4 GB RAM allocated |
| Installation script fails | No internet | Verify NAT adapter connectivity |

---

[← Ubuntu Installation](Installation.md) · [Next: Wazuh Configuration →](Wazuh-Configuration.md)
