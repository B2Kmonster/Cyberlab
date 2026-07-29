# ⚙️ UEFI Configuration

Guide to selecting and configuring BIOS or UEFI firmware for each virtual machine in the lab.

---

## BIOS vs UEFI

| Feature | BIOS (Legacy) | UEFI |
|---|---|---|
| Boot speed | Slower | Faster |
| Secure Boot | ❌ Not supported | ✅ Supported |
| Disk partitioning | MBR | GPT |
| Max disk size | 2 TB | 9.4 ZB |
| Modern OS support | Limited | Full |

---

## Firmware Selection Per VM

| VM | Firmware | Secure Boot | Reason |
|---|---|---|---|
| Kali Linux | UEFI | Disabled | Kali supports UEFI; Secure Boot may block custom drivers |
| Ubuntu Server | UEFI | Optional | Ubuntu supports Secure Boot natively |
| Windows Server 2025 | UEFI | Enabled | Required for modern Windows security features |
| Metasploitable 2 | BIOS | N/A | Legacy VM, does not support UEFI |

---

## Configuring Firmware Type

### Method 1 — During VM Creation

When using the **Custom (advanced)** wizard:

1. At the **Firmware Type** step, select:
   - **UEFI** for Kali, Ubuntu, and Windows Server
   - **BIOS** for Metasploitable 2
2. Optionally enable **Secure Boot** (Windows Server recommended)

### Method 2 — After VM Creation

1. **Power off** the VM completely
2. Right-click the VM → **Settings**
3. Go to the **Options** tab
4. Select **Advanced**
5. Under **Firmware type**, select:
   - **UEFI** or **BIOS** as appropriate
6. Check or uncheck **Enable secure boot** as needed
7. Click **OK**

> ⚠️ **Warning:** Changing firmware type after OS installation will prevent the VM from booting. Only change this setting before installing the OS.

---

## Configuring Secure Boot

### Enabling Secure Boot (Windows Server)

1. VM Settings → Options → Advanced
2. Set Firmware type to **UEFI**
3. Check **Enable secure boot**
4. Click **OK**

### Disabling Secure Boot (Kali Linux)

Secure Boot can interfere with Kali's custom kernel modules:

1. VM Settings → Options → Advanced
2. Set Firmware type to **UEFI**
3. **Uncheck** Enable secure boot
4. Click **OK**

---

## VMware VMX File Configuration

For advanced users, firmware settings can also be configured directly in the `.vmx` file:

```ini
# UEFI firmware
firmware = "efi"

# BIOS firmware
firmware = "bios"

# Enable Secure Boot (UEFI only)
uefi.secureBoot.enabled = "TRUE"
```

> **Note:** Always power off the VM before editing the `.vmx` file.

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| "Operating system not found" | Wrong firmware type selected | Match firmware to OS requirements |
| VM won't boot after changing firmware | OS was installed with different firmware | Reinstall OS with correct firmware |
| Secure Boot blocks drivers | Unsigned drivers on Secure Boot system | Disable Secure Boot for Kali |
| Metasploitable fails to boot with UEFI | Legacy OS doesn't support UEFI | Use BIOS firmware |

---

[← VM Creation](VM-Creation.md) · [Back to README →](../README.md)
