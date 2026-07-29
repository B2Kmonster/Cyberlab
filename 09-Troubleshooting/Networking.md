# 🌐 Networking Troubleshooting

Common network issues encountered during the lab build and their solutions.

---

## Problem: Kali and Ubuntu Could Not Ping Each Other

| Detail | Description |
|---|---|
| **Symptom** | `ping 192.168.100.20` from Kali failed, and vice versa |
| **Cause** | Incorrect Host-Only IP subnet; VMs were on different subnets |
| **Solution** | Reconfigured both VMs to use the `192.168.100.0/24` subnet on VMnet2 |

### Fix Steps

1. Open VMware → **Edit → Virtual Network Editor**
2. Select **VMnet2**
3. Verify:
   - Subnet IP: `192.168.100.0`
   - Subnet Mask: `255.255.255.0`
4. Reconfigure static IPs on both VMs:
   - Kali: `192.168.100.10/24`
   - Ubuntu: `192.168.100.20/24`
5. Verify:
   ```bash
   # From Kali
   ping -c 3 192.168.100.20
   
   # From Ubuntu
   ping -c 3 192.168.100.10
   ```

---

## Problem: Metasploitable eth1 Had No IP

| Detail | Description |
|---|---|
| **Symptom** | Metasploitable's `eth1` interface showed no IP address |
| **Cause** | Host-Only interface was not configured in `/etc/network/interfaces` |
| **Solution** | Edited `/etc/network/interfaces` to assign a static IP and restarted networking |

### Fix Steps

1. Edit the interfaces file:
   ```bash
   sudo nano /etc/network/interfaces
   ```

2. Add:
   ```text
   auto eth1
   iface eth1 inet static
       address 192.168.100.40
       netmask 255.255.255.0
   ```

3. Restart networking:
   ```bash
   sudo /etc/init.d/networking restart
   ```

4. Verify:
   ```bash
   ifconfig eth1
   ping -c 3 192.168.100.10
   ```

---

## Problem: Windows Server Not Responding to Pings

| Detail | Description |
|---|---|
| **Symptom** | Other VMs could not ping Windows Server at `192.168.100.30` |
| **Cause** | Windows Firewall blocks ICMP by default |
| **Solution** | Created a firewall rule to allow ICMPv4 |

### Fix Steps

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4-In" `
  -Protocol ICMPv4 -IcmpType 8 -Action Allow -Direction Inbound
```

Verify from another VM:
```bash
ping -c 3 192.168.100.30
```

---

## Problem: DNS Resolution Failing on Lab Network

| Detail | Description |
|---|---|
| **Symptom** | `nslookup kali.cyberlab.local` returned "server not found" |
| **Cause** | DNS records not created for lab VMs |
| **Solution** | Added A records for all lab VMs in the DNS zone |

### Fix Steps

```powershell
Add-DnsServerResourceRecordA -Name "kali" -ZoneName "cyberlab.local" -IPv4Address "192.168.100.10"
Add-DnsServerResourceRecordA -Name "ubuntu" -ZoneName "cyberlab.local" -IPv4Address "192.168.100.20"
Add-DnsServerResourceRecordA -Name "metasploitable" -ZoneName "cyberlab.local" -IPv4Address "192.168.100.40"
```

---

## Problem: Static IP Lost After Reboot

| Detail | Description |
|---|---|
| **Symptom** | VM's static IP reverted to DHCP after restart |
| **Cause** | NetworkManager overriding manual configuration |
| **Solution** | Used the correct configuration method for each OS |

### Fix by OS

| OS | Method | Configuration File |
|---|---|---|
| Kali Linux | NetworkManager (nmcli) | `/etc/NetworkManager/` |
| Ubuntu Server | Netplan | `/etc/netplan/*.yaml` |
| Windows Server | GUI or PowerShell | Network adapter settings |
| Metasploitable 2 | `/etc/network/interfaces` | `/etc/network/interfaces` |

---

## Problem: NAT and Host-Only Adapters Conflicting

| Detail | Description |
|---|---|
| **Symptom** | Default route pointing to Host-Only adapter instead of NAT |
| **Cause** | Both adapters configured with a default gateway |
| **Solution** | Only set a default gateway on the NAT adapter; leave Host-Only without a gateway |

### Fix Steps

The Host-Only adapter should only have:
- IP address (e.g., `192.168.100.x`)
- Subnet mask (`255.255.255.0`)
- **No default gateway**
- **No DNS** (unless using the lab DNS server)

---

## Diagnostic Commands

### Linux

```bash
# Show all interfaces
ip addr show

# Show routing table
ip route show

# Test connectivity
ping -c 3 <IP>

# Trace route
traceroute <IP>

# Check DNS
nslookup <hostname>

# Check listening ports
ss -tlnp
```

### Windows

```powershell
# Show IP configuration
ipconfig /all

# Show routing table
route print

# Test connectivity
ping <IP>

# Trace route
tracert <IP>

# Check DNS
nslookup <hostname>

# Check listening ports
netstat -an
```

---

[← VMware Troubleshooting](VMware.md) · [Next: Wazuh Troubleshooting →](Wazuh.md)
