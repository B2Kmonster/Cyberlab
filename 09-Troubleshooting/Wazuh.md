# 🔍 Wazuh Troubleshooting

Common Wazuh issues encountered during the lab build and their solutions.

---

## Problem: Wazuh Dashboard Not Accessible

| Detail | Description |
|---|---|
| **Symptom** | Browser shows "Connection refused" when navigating to `https://192.168.100.20` |
| **Cause** | Wazuh Dashboard service not running or firewall blocking port 443 |
| **Solution** | Restart the dashboard service and open the firewall port |

### Fix Steps

```bash
# Check service status
sudo systemctl status wazuh-dashboard

# Restart if stopped
sudo systemctl restart wazuh-dashboard

# Open firewall port
sudo ufw allow 443/tcp

# Verify the service is listening
sudo ss -tlnp | grep 443
```

---

## Problem: Wazuh Agent Not Connecting

| Detail | Description |
|---|---|
| **Symptom** | Agent shows as "Disconnected" in the Wazuh Dashboard |
| **Cause** | Manager IP incorrect in agent config, or firewall blocking port 1514 |
| **Solution** | Verify manager address and open required ports |

### Fix Steps

**On the Agent (Windows Server):**

1. Check the agent configuration:
   ```text
   C:\Program Files (x86)\ossec-agent\ossec.conf
   ```

2. Verify the manager address:
   ```xml
   <server>
     <address>192.168.100.20</address>
   </server>
   ```

3. Restart the agent:
   ```powershell
   NET STOP Wazuh
   NET START Wazuh
   ```

**On the Manager (Ubuntu Server):**

```bash
# Open agent communication ports
sudo ufw allow 1514/tcp
sudo ufw allow 1515/tcp

# Check if manager is listening
sudo ss -tlnp | grep 1514

# List registered agents
sudo /var/ossec/bin/manage_agents -l

# Check manager logs
sudo tail -50 /var/ossec/logs/ossec.log
```

---

## Problem: Wazuh Indexer Not Starting

| Detail | Description |
|---|---|
| **Symptom** | `systemctl status wazuh-indexer` shows "failed" or "inactive" |
| **Cause** | Insufficient memory — Indexer requires significant heap space |
| **Solution** | Allocate more RAM to the Ubuntu VM or adjust heap size |

### Fix Steps

```bash
# Check available memory
free -h

# If low on memory, adjust indexer heap size
sudo nano /etc/wazuh-indexer/jvm.options

# Reduce heap size (e.g., from 1g to 512m)
-Xms512m
-Xmx512m

# Restart
sudo systemctl restart wazuh-indexer
```

---

## Problem: No Alerts Appearing in Dashboard

| Detail | Description |
|---|---|
| **Symptom** | Dashboard shows no security events despite active agents |
| **Cause** | Time range filter set incorrectly, or Indexer not receiving data |
| **Solution** | Adjust time filter and verify data pipeline |

### Fix Steps

1. In the Dashboard, change the time filter to **Last 24 hours** or **Last 7 days**
2. Verify the data pipeline:

```bash
# Check if manager is receiving events
sudo tail -f /var/ossec/logs/alerts/alerts.json

# Check indexer health
curl -k -u admin:<PASSWORD> https://192.168.100.20:9200/_cluster/health?pretty

# Check index exists
curl -k -u admin:<PASSWORD> https://192.168.100.20:9200/_cat/indices?v
```

---

## Problem: Agent Registration Fails

| Detail | Description |
|---|---|
| **Symptom** | Agent installation completes but registration with manager fails |
| **Cause** | Enrollment port (1515) blocked or manager not accepting registrations |
| **Solution** | Open port 1515 and verify authd service |

### Fix Steps

```bash
# On the Manager
sudo ufw allow 1515/tcp

# Check authd is running
sudo /var/ossec/bin/wazuh-control status

# Verify agent key
sudo /var/ossec/bin/manage_agents -l

# Restart manager
sudo systemctl restart wazuh-manager
```

---

## Problem: Forgot Dashboard Password

| Detail | Description |
|---|---|
| **Symptom** | Cannot log in to the Wazuh Dashboard |
| **Cause** | Initial password not saved |
| **Solution** | Extract passwords from the installation artifacts |

### Fix Steps

```bash
# Extract stored passwords
sudo tar -xvf /root/wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
sudo cat wazuh-install-files/wazuh-passwords.txt
```

---

## Useful Wazuh Commands

| Command | Purpose |
|---|---|
| `sudo /var/ossec/bin/wazuh-control status` | Check all Wazuh services |
| `sudo /var/ossec/bin/wazuh-control restart` | Restart all services |
| `sudo /var/ossec/bin/manage_agents -l` | List agents |
| `sudo tail -f /var/ossec/logs/ossec.log` | Live manager log |
| `sudo tail -f /var/ossec/logs/alerts/alerts.json` | Live alerts |
| `sudo /var/ossec/bin/wazuh-logtest` | Test detection rules |

---

[← Networking Troubleshooting](Networking.md) · [Next: Docker Troubleshooting →](Docker.md)
