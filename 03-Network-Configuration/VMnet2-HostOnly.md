# 🔒 VMnet2 — Host-Only Network

Configuration guide for the VMnet2 Host-Only network, providing isolated internal communication between lab VMs.

---

## Purpose

VMnet2 (Host-Only) creates an **isolated internal network** for lab VMs to communicate with each other **without exposure to external networks**. This is critical for:

- Safe attack simulation between VMs
- Internal Wazuh agent-to-manager communication
- Active Directory domain traffic
- Controlled penetration testing

---

## How Host-Only Works in VMware

```mermaid
graph TD
    subgraph VMnet2["VMnet2 — Host-Only (192.168.100.0/24)"]
        Kali["🐉 Kali<br/>192.168.100.10"]
        Ubuntu["🟠 Ubuntu<br/>192.168.100.20"]
        Windows["🪟 Windows Server<br/>192.168.100.30"]
        Meta["💀 Metasploitable<br/>192.168.100.40"]
    end

    Kali <--> Ubuntu
    Kali <--> Windows
    Kali <--> Meta
    Ubuntu <--> Windows
```

- VMs can communicate with each other on this network
- **No internet access** through this adapter
- **No external devices** can reach this network
- Perfect for isolated attack/defense scenarios

---

## Configuration

### Virtual Network Editor Settings

1. Open VMware → **Edit → Virtual Network Editor**
2. Click **Change Settings** (Administrator)
3. Click **Add Network** → Select **VMnet2**
4. Configure:

| Setting | Value |
|---|---|
| Network Name | VMnet2 |
| Type | Host-Only |
| Subnet IP | `192.168.100.0` |
| Subnet Mask | `255.255.255.0` |
| DHCP | ❌ **Disabled** |
| Connect a host virtual adapter | ✅ Yes |

5. Click **Apply** → **OK**

> ⚠️ **Important:** DHCP must be **disabled** on VMnet2. All VMs use static IP addresses for consistency and reliability.

---

## VM Configuration

Each VM's **second network adapter** should be connected to VMnet2:

```text
Network Adapter 2:
  ├── Network connection: Custom (VMnet2)
  ├── Connected: ✅
  └── Connect at power on: ✅
```

---

## Static IP Assignments

| VM | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| Kali Linux | `192.168.100.10` | `255.255.255.0` | None |
| Ubuntu Server | `192.168.100.20` | `255.255.255.0` | None |
| Windows Server | `192.168.100.30` | `255.255.255.0` | None |
| Metasploitable 2 | `192.168.100.40` | `255.255.255.0` | None |

> **Note:** No default gateway is needed for the Host-Only network. Internet traffic routes through VMnet8 (NAT).

---

## Verification

After configuring static IPs, verify connectivity:

```bash
# From Kali (192.168.100.10)
ping 192.168.100.20   # Ubuntu
ping 192.168.100.30   # Windows Server
ping 192.168.100.40   # Metasploitable

# From Ubuntu (192.168.100.20)
ping 192.168.100.10   # Kali
ping 192.168.100.30   # Windows Server
```

All VMs should be able to ping each other on the `192.168.100.0/24` subnet.

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| VMs can't ping each other | Incorrect subnet on VMnet2 | Verify `192.168.100.0/24` in Virtual Network Editor |
| VM has no IP on Host-Only | Static IP not configured | See [Static IP Configuration](Static-IP.md) |
| APIPA address (169.254.x.x) | Adapter not connected | Enable "Connected" and "Connect at power on" |
| Adapter missing in VM | Second adapter not added | Add Network Adapter → Custom VMnet2 |

---

[← VMnet8 NAT](VMnet8-NAT.md) · [Next: Static IP Configuration →](Static-IP.md)
