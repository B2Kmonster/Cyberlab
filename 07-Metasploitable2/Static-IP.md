# 🔧 Metasploitable 2 — Static IP Configuration

Guide to configuring a static IP address on Metasploitable 2 for the VMnet2 Host-Only network.

---

## Target Configuration

| Property | Value |
|---|---|
| Interface | `eth1` |
| IP Address | `192.168.100.40` |
| Subnet Mask | `255.255.255.0` |
| Gateway | None |

---

## Step 1 — Identify the Host-Only Interface

```bash
ifconfig
```

Look for two interfaces:
- `eth0` — NAT adapter (has a DHCP IP)
- `eth1` — Host-Only adapter (may show no IP or "Link encap" only)

---

## Step 2 — Configure Static IP

### Edit Network Interfaces

```bash
sudo nano /etc/network/interfaces
```

### Add the Host-Only Configuration

```text
# The loopback network interface
auto lo
iface lo inet loopback

# NAT adapter — Internet access
auto eth0
iface eth0 inet dhcp

# Host-Only adapter — Internal lab network
auto eth1
iface eth1 inet static
    address 192.168.100.40
    netmask 255.255.255.0
```

### Save and Exit

- Press `Ctrl + O` to save
- Press `Enter` to confirm
- Press `Ctrl + X` to exit

---

## Step 3 — Restart Networking

```bash
sudo /etc/init.d/networking restart
```

> **Note:** If the command fails, try bringing the interface up manually:
> ```bash
> sudo ifdown eth1
> sudo ifup eth1
> ```

---

## Step 4 — Verify Configuration

### Check IP Address

```bash
ifconfig eth1
```

Expected output:
```text
eth1      Link encap:Ethernet  HWaddr xx:xx:xx:xx:xx:xx
          inet addr:192.168.100.40  Bcast:192.168.100.255  Mask:255.255.255.0
          ...
```

### Test Connectivity

```bash
# Ping Kali
ping -c 3 192.168.100.10

# Ping Ubuntu
ping -c 3 192.168.100.20

# Ping Windows Server
ping -c 3 192.168.100.30
```

### Test from Other VMs

```bash
# From Kali
ping -c 3 192.168.100.40

# From Ubuntu
ping -c 3 192.168.100.40
```

---

## Persistence

The static IP configuration in `/etc/network/interfaces` is **persistent** across reboots. The settings will apply automatically each time Metasploitable 2 starts.

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| `eth1` not showing | Host-Only adapter not added | Add Network Adapter → VMnet2 in VM settings |
| No IP on `eth1` | Configuration not applied | Run `sudo /etc/init.d/networking restart` |
| Can't ping other VMs | Wrong subnet | Verify `192.168.100.0/24` in VMware Virtual Network Editor |
| "No such device" error | Interface name mismatch | Run `ifconfig -a` to find the correct interface name |

---

[← Metasploitable Installation](Installation.md) · [Back to README →](../README.md)
