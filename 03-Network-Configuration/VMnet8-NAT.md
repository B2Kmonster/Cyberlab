# 🌐 VMnet8 — NAT Network

Configuration guide for the VMnet8 NAT network, providing internet access to all lab VMs.

---

## Purpose

VMnet8 (NAT) provides **internet connectivity** to all lab virtual machines through the host's network connection. This allows VMs to:

- Download packages and updates
- Pull Docker images
- Access external resources
- Browse the internet

---

## How NAT Works in VMware

```mermaid
graph LR
    VM["Virtual Machine"] --> VMnet8["VMnet8<br/>NAT Switch"]
    VMnet8 --> HostNAT["Host NAT Service"]
    HostNAT --> Internet["🌐 Internet"]
```

- VMs share the host's IP address for outbound traffic
- The host acts as a NAT gateway
- VMs get IP addresses via **DHCP** from VMware's built-in DHCP server
- External devices cannot directly reach VMs (isolation)

---

## Configuration

### Virtual Network Editor Settings

| Setting | Value |
|---|---|
| Network Name | VMnet8 |
| Type | NAT |
| Subnet | Default (e.g., `192.168.x.0`) |
| Subnet Mask | `255.255.255.0` |
| DHCP | ✅ Enabled |
| Connect a host virtual adapter | ✅ Yes |

### NAT Settings

1. Open **Virtual Network Editor**
2. Select **VMnet8**
3. Click **NAT Settings**
4. Verify:
   - Gateway IP is set (e.g., `192.168.x.2`)
   - DNS settings are configured

### DHCP Settings

1. Select **VMnet8**
2. Click **DHCP Settings**
3. Verify:
   - Start IP address range
   - End IP address range
   - Lease time

---

## VM Configuration

Each VM's **first network adapter** should be connected to VMnet8:

```text
Network Adapter 1:
  ├── Network connection: NAT
  ├── Connected: ✅
  └── Connect at power on: ✅
```

---

## IP Assignments (DHCP)

All VMs receive dynamic IPs on VMnet8 for internet access:

| VM | VMnet8 IP |
|---|---|
| Kali Linux | DHCP assigned |
| Ubuntu Server | DHCP assigned |
| Windows Server | DHCP assigned |
| Metasploitable 2 | DHCP assigned |

> **Note:** The VMnet8 IPs are used **only for internet access**. All internal lab communication uses VMnet2 static IPs.

---

## Verification

To verify NAT connectivity from any VM:

```bash
# Test internet connectivity
ping 8.8.8.8

# Test DNS resolution
ping google.com

# Check assigned IP
ip addr show    # Linux
ipconfig        # Windows
```

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| No internet on VM | NAT adapter not connected | Check "Connected" and "Connect at power on" |
| DHCP not assigning IPs | VMware DHCP service stopped | Restart VMware Network services |
| DNS not resolving | DNS settings misconfigured | Check NAT Settings → DNS |

---

[← Back to README](../README.md) · [Next: VMnet2 Host-Only →](VMnet2-HostOnly.md)
