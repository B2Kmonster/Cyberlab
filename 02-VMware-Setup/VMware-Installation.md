# 📥 VMware Workstation Pro Installation

Step-by-step guide to installing and configuring VMware Workstation Pro 17 on Windows 11.

---

## Prerequisites

- Windows 11 host machine
- **Intel VT-x** enabled in BIOS
- **Hyper-V disabled** in Windows Features
- Minimum 16 GB RAM
- At least 250 GB free disk space

---

## Step 1 — Download VMware Workstation Pro

1. Navigate to [VMware Workstation Pro](https://www.vmware.com/products/workstation-pro.html)
2. Download VMware Workstation Pro **17** for Windows
3. Save the installer to your Downloads folder

---

## Step 2 — Install VMware

1. Run the downloaded `.exe` installer as **Administrator**
2. Accept the license agreement
3. Choose the installation directory (default is fine)
4. Installation options:
   - ✅ Enhanced Keyboard Driver — recommended
   - ✅ Add VMware to System PATH
   - ☑️ Check for updates on startup (optional)
5. Click **Install** and wait for the process to complete
6. Restart your computer when prompted

---

## Step 3 — License Activation

1. Open VMware Workstation Pro
2. Go to **Help → Enter License Key**
3. Enter your license key
4. Verify activation under **Help → About VMware Workstation**

> **Note:** VMware Workstation Pro is now free for personal use. If prompted, select **Personal Use** during setup.

---

## Step 4 — Configure VM Storage Location

Set up a dedicated folder structure for your lab VMs:

```text
D:\VMs\
├── Kali-Linux\
├── Ubuntu-Server\
├── Windows-Server-2025\
└── Metasploitable2\
```

To change the default VM location:

1. Go to **Edit → Preferences**
2. Under **Default location for virtual machines**, set:
   ```
   D:\VMs
   ```
3. Click **OK**

---

## Step 5 — Configure Virtual Network Editor

This is critical for the lab networking:

1. Go to **Edit → Virtual Network Editor**
2. Click **Change Settings** (requires Administrator)
3. Verify the following networks exist:

| Network | Type | Subnet | Purpose |
|---|---|---|---|
| VMnet8 | NAT | Default (e.g., 192.168.x.0/24) | Internet access |
| VMnet2 | Host-Only | 192.168.100.0/24 | Internal lab network |

4. If VMnet2 does not exist, click **Add Network** and configure it as Host-Only with subnet `192.168.100.0` and mask `255.255.255.0`
5. **Disable DHCP** on VMnet2 (we use static IPs)
6. Click **Apply** and **OK**

---

## Step 6 — Verify Installation

1. Open VMware Workstation Pro
2. Confirm no error messages appear
3. Check **Help → About** to verify version 17
4. Open **Virtual Network Editor** to confirm VMnet8 and VMnet2 are configured

---

## Common Issues

| Issue | Solution |
|---|---|
| VMware won't start | Disable Hyper-V: `bcdedit /set hypervisorlaunchtype off` and reboot |
| "VT-x is disabled" error | Enable Intel VT-x in BIOS settings |
| Network Editor requires admin | Run VMware as Administrator |

---

[← Back to README](../README.md) · [Next: VM Creation →](VM-Creation.md)
