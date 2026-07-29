# 🔧 Static IP Configuration

Step-by-step instructions for assigning static IP addresses on VMnet2 (Host-Only) for each lab VM.

---

## IP Address Plan

| VM | IP Address | Subnet Mask | Interface |
|---|---|---|---|
| Kali Linux | `192.168.100.10` | `255.255.255.0` | `eth1` |
| Ubuntu Server | `192.168.100.20` | `255.255.255.0` | `ens37` or `eth1` |
| Windows Server | `192.168.100.30` | `255.255.255.0` | Ethernet 2 |
| Metasploitable 2 | `192.168.100.40` | `255.255.255.0` | `eth1` |

---

## Kali Linux — Static IP

### Identify the Host-Only Interface

```bash
ip addr show
```

Look for the interface connected to VMnet2 (typically `eth1` or `ens37`).

### Configure with NetworkManager (nmcli)

```bash
# Set static IP
sudo nmcli con mod "Wired connection 2" \
  ipv4.addresses 192.168.100.10/24 \
  ipv4.method manual

# Bring the connection up
sudo nmcli con up "Wired connection 2"
```

### Verify

```bash
ip addr show eth1
# Expected: 192.168.100.10/24
```

---

## Ubuntu Server — Static IP (Netplan)

### Edit Netplan Configuration

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

### Configuration

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true        # NAT adapter - internet
    ens37:
      dhcp4: false        # Host-Only adapter - static
      addresses:
        - 192.168.100.20/24
```

### Apply Configuration

```bash
sudo netplan apply
```

### Verify

```bash
ip addr show ens37
# Expected: 192.168.100.20/24
```

---

## Windows Server 2025 — Static IP

### Using GUI

1. Open **Settings → Network & Internet → Ethernet**
2. Click on the **VMnet2** adapter (Ethernet 2)
3. Click **Edit** next to IP assignment
4. Set to **Manual**
5. Enable **IPv4**
6. Configure:
   - **IP address:** `192.168.100.30`
   - **Subnet mask:** `255.255.255.0`
   - **Gateway:** (leave empty)
   - **DNS:** (leave empty or use `127.0.0.1` if DNS is installed)
7. Click **Save**

### Using PowerShell

```powershell
# Find the adapter index
Get-NetAdapter

# Set static IP (replace InterfaceIndex)
New-NetIPAddress -InterfaceIndex <INDEX> `
  -IPAddress 192.168.100.30 `
  -PrefixLength 24

# Verify
Get-NetIPAddress -InterfaceIndex <INDEX>
```

### Using sconfig (Server Core)

1. Run `sconfig`
2. Select **8** (Network Settings)
3. Select the VMnet2 adapter
4. Choose **1** (Set Network Adapter Address)
5. Enter:
   - **S** for Static
   - IP: `192.168.100.30`
   - Subnet: `255.255.255.0`
   - Gateway: (leave blank)

---

## Metasploitable 2 — Static IP

### Edit Network Interfaces

```bash
sudo nano /etc/network/interfaces
```

### Configuration

```text
# NAT adapter
auto eth0
iface eth0 inet dhcp

# Host-Only adapter
auto eth1
iface eth1 inet static
    address 192.168.100.40
    netmask 255.255.255.0
```

### Apply Configuration

```bash
sudo /etc/init.d/networking restart
```

### Verify

```bash
ifconfig eth1
# Expected: 192.168.100.40
```

> **Note:** Metasploitable 2 uses the older `ifconfig` and `/etc/network/interfaces` style configuration.

---

## Full Connectivity Test

Once all VMs have static IPs configured, run a full ping test:

```bash
# From Kali (192.168.100.10)
ping -c 3 192.168.100.20   # ✅ Ubuntu
ping -c 3 192.168.100.30   # ✅ Windows Server
ping -c 3 192.168.100.40   # ✅ Metasploitable

# From Ubuntu (192.168.100.20)
ping -c 3 192.168.100.10   # ✅ Kali
ping -c 3 192.168.100.30   # ✅ Windows Server
ping -c 3 192.168.100.40   # ✅ Metasploitable
```

> **Tip:** If Windows Server doesn't respond to pings, check Windows Firewall:
> ```powershell
> # Allow ICMP on Windows Server
> New-NetFirewallRule -DisplayName "Allow ICMPv4" -Protocol ICMPv4 -IcmpType 8 -Action Allow
> ```

---

[← VMnet2 Host-Only](VMnet2-HostOnly.md) · [Next: Network Diagram →](Network-Diagram.md)
