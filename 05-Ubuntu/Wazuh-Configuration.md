# ⚙️ Wazuh Configuration

Guide to configuring the Wazuh Manager, registering agents, and navigating the Dashboard.

---

## Agent Registration

### Overview

```mermaid
graph LR
    Agent["Wazuh Agent<br/>Windows Server"] -->|"1. Registration (1515)"| Manager["Wazuh Manager<br/>Ubuntu Server"]
    Agent -->|"2. Events (1514)"| Manager
    Manager --> Dashboard["📊 Dashboard (443)"]
```

### Register an Agent via Dashboard

1. Log in to the Wazuh Dashboard at `https://192.168.100.20`
2. Navigate to **Agents → Deploy new agent**
3. Select:
   - **Operating system:** Windows
   - **Server address:** `192.168.100.20`
   - **Agent name:** `windows-server` (or descriptive name)
4. Copy the generated installation command
5. Run the command on the Windows Server (see [Wazuh Agent](../06-Windows-Server/Wazuh-Agent.md))

### Register an Agent via CLI

On the Wazuh Manager (Ubuntu Server):

```bash
# List registered agents
sudo /var/ossec/bin/manage_agents -l

# Add a new agent
sudo /var/ossec/bin/manage_agents -a 192.168.100.30 -n windows-server
```

---

## Dashboard Navigation

### Key Sections

| Section | Purpose |
|---|---|
| **Overview** | Summary of active agents, alerts, and security events |
| **Agents** | Individual agent status, configuration, and events |
| **Security Events** | Real-time security event stream |
| **Integrity Monitoring** | File integrity changes across endpoints |
| **Vulnerabilities** | CVE detection on monitored agents |
| **MITRE ATT&CK** | Alerts mapped to MITRE techniques |
| **Regulatory Compliance** | PCI DSS, GDPR, HIPAA dashboards |

### Dashboard URL

```text
https://192.168.100.20
```

---

## Manager Configuration

### Main Configuration File

```bash
sudo nano /var/ossec/etc/ossec.conf
```

### Key Configuration Sections

#### Remote Connection (Agent Communication)

```xml
<remote>
  <connection>secure</connection>
  <port>1514</port>
  <protocol>tcp</protocol>
</remote>
```

#### Log Analysis

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>
```

#### Active Response

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>600</timeout>
</active-response>
```

### Restart Manager After Changes

```bash
sudo systemctl restart wazuh-manager
```

---

## Custom Detection Rules

### Rule File Location

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

### Example: Detect Nmap Scan

```xml
<group name="local,syslog,nmap">
  <rule id="100001" level="10">
    <if_sid>5706</if_sid>
    <srcip>192.168.100.10</srcip>
    <description>Nmap scan detected from Kali Linux</description>
    <group>attack,recon,</group>
  </rule>
</group>
```

### Example: Detect Brute Force

```xml
<group name="local,authentication_failures">
  <rule id="100002" level="12">
    <if_matched_sid>5710</if_matched_sid>
    <same_srcip />
    <description>Multiple failed login attempts - possible brute force</description>
    <group>attack,brute_force,</group>
  </rule>
</group>
```

### Verify Rules

```bash
sudo /var/ossec/bin/wazuh-logtest
```

---

## Useful Commands

| Command | Purpose |
|---|---|
| `sudo /var/ossec/bin/manage_agents -l` | List registered agents |
| `sudo /var/ossec/bin/wazuh-control status` | Check Wazuh status |
| `sudo /var/ossec/bin/wazuh-control restart` | Restart all Wazuh services |
| `sudo tail -f /var/ossec/logs/ossec.log` | View live manager logs |
| `sudo tail -f /var/ossec/logs/alerts/alerts.json` | View live alerts |

---

## Alerting Levels

| Level | Severity | Example |
|---|---|---|
| 0–3 | Low | System events, informational |
| 4–7 | Medium | Authentication failures, policy violations |
| 8–11 | High | Multiple failures, suspicious activity |
| 12–15 | Critical | Active attacks, rootkit detection |

---

[← Wazuh Installation](Wazuh-Installation.md) · [Back to README →](../README.md)
