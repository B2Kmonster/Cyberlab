# 🛡️ Wazuh Agent & Sysmon

Guide to installing the Wazuh Agent and Sysmon on Windows Server 2025 for endpoint monitoring.

---

## Overview

```mermaid
graph LR
    Windows["🪟 Windows Server"] --> Sysmon["Sysmon<br/>Event Collection"]
    Sysmon --> Agent["Wazuh Agent<br/>Log Forwarding"]
    Agent -->|"TCP 1514"| Manager["🟠 Wazuh Manager<br/>192.168.100.20"]
    Manager --> Dashboard["📊 Dashboard"]
```

---

## Part 1 — Wazuh Agent Installation

### Step 1 — Download the Agent

Option A: Download from the Wazuh Dashboard

1. Log in to `https://192.168.100.20`
2. Navigate to **Agents → Deploy new agent**
3. Select **Windows** as the operating system
4. Set the server address: `192.168.100.20`
5. Copy the generated PowerShell command

Option B: Download directly

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.0-1.msi `
  -OutFile $env:TEMP\wazuh-agent.msi
```

### Step 2 — Install the Agent

```powershell
# Install with manager address
msiexec.exe /i $env:TEMP\wazuh-agent.msi /q `
  WAZUH_MANAGER="192.168.100.20" `
  WAZUH_AGENT_NAME="windows-server"
```

Or if using the Dashboard-generated command, paste and run it directly in an elevated PowerShell.

### Step 3 — Start the Agent Service

```powershell
NET START Wazuh
```

### Step 4 — Verify Agent Connection

On the **Wazuh Dashboard**:

1. Navigate to **Agents**
2. The `windows-server` agent should appear with status **Active**

On the **Wazuh Manager** (Ubuntu):

```bash
sudo /var/ossec/bin/manage_agents -l
```

---

## Part 2 — Sysmon Installation

Sysmon (System Monitor) provides detailed Windows event logging that the Wazuh Agent collects and forwards.

### Step 1 — Download Sysmon

```powershell
# Download Sysmon
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip `
  -OutFile $env:TEMP\Sysmon.zip

# Extract
Expand-Archive -Path $env:TEMP\Sysmon.zip -DestinationPath $env:TEMP\Sysmon
```

### Step 2 — Download Sysmon Configuration

Use the community-maintained SwiftOnSecurity configuration:

```powershell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml `
  -OutFile $env:TEMP\Sysmon\sysmonconfig.xml
```

### Step 3 — Install Sysmon

```powershell
cd $env:TEMP\Sysmon
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

### Step 4 — Verify Sysmon

```powershell
# Check Sysmon service
Get-Service Sysmon64

# View recent Sysmon events
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

---

## Part 3 — Configure Wazuh Agent for Sysmon

### Edit the Agent Configuration

Edit the Wazuh Agent configuration to collect Sysmon logs:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the following inside the `<ossec_config>` block:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

### Restart the Wazuh Agent

```powershell
NET STOP Wazuh
NET START Wazuh
```

---

## What Sysmon Detects

| Event ID | Description | Security Value |
|---|---|---|
| 1 | Process creation | Detects malicious process execution |
| 3 | Network connection | Identifies C2 communication |
| 7 | Image loaded | Detects DLL injection |
| 8 | CreateRemoteThread | Identifies process injection |
| 10 | ProcessAccess | Detects credential dumping |
| 11 | FileCreate | Monitors file drops |
| 13 | Registry modification | Detects persistence mechanisms |
| 22 | DNS query | Identifies malicious DNS lookups |

---

## Verification

### Test Alert Generation

From Kali, run a port scan against Windows Server:

```bash
nmap -sV 192.168.100.30
```

Then check the Wazuh Dashboard:

1. Navigate to **Security Events**
2. Filter by agent: `windows-server`
3. Look for alerts related to the Nmap scan

---

## Agent File Locations

| Path | Contents |
|---|---|
| `C:\Program Files (x86)\ossec-agent\ossec.conf` | Agent configuration |
| `C:\Program Files (x86)\ossec-agent\ossec.log` | Agent logs |
| `C:\Program Files (x86)\ossec-agent\shared\` | Shared configuration from Manager |

---

[← DNS](DNS.md) · [Back to README →](../README.md)
