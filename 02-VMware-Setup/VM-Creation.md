# 🖥️ Virtual Machine Creation

Guide to creating and configuring virtual machines in VMware Workstation Pro for each lab component.

---

## VM Configuration Summary

| VM | RAM | CPU | Disk | Network Adapters |
|---|---|---|---|---|
| Kali Linux | 4 GB | 2 cores | 80 GB | NAT + Host-Only |
| Ubuntu Server | 4 GB | 2 cores | 50 GB | NAT + Host-Only |
| Windows Server 2025 | 4 GB | 2 cores | 60 GB | NAT + Host-Only |
| Metasploitable 2 | 512 MB | 1 core | 8 GB (pre-built) | NAT + Host-Only |

---

## Creating a New VM

### Step 1 — New Virtual Machine Wizard

1. Open VMware Workstation Pro
2. Click **File → New Virtual Machine**
3. Select **Custom (advanced)** for full control
4. Click **Next**

### Step 2 — Hardware Compatibility

- Select **Workstation 17.x** (or latest available)
- Click **Next**

### Step 3 — Guest OS Installation

- Select **Installer disc image file (ISO)**
- Browse to the downloaded ISO file
- Click **Next**

### Step 4 — Guest Operating System

| VM | OS Selection |
|---|---|
| Kali Linux | Linux → Debian 12.x 64-bit |
| Ubuntu Server | Linux → Ubuntu 64-bit |
| Windows Server 2025 | Microsoft Windows → Windows Server 2025 |

### Step 5 — Name and Location

- **Name:** Use descriptive names (e.g., `Kali-Linux`, `Ubuntu-Server`)
- **Location:** Use your designated VM folder (e.g., `D:\VMs\Kali-Linux`)

### Step 6 — Processor Configuration

| VM | Processors | Cores per Processor |
|---|---|---|
| Kali Linux | 1 | 2 |
| Ubuntu Server | 1 | 2 |
| Windows Server 2025 | 1 | 2 |
| Metasploitable 2 | 1 | 1 |

### Step 7 — Memory Allocation

| VM | RAM |
|---|---|
| Kali Linux | 4096 MB |
| Ubuntu Server | 4096 MB |
| Windows Server 2025 | 4096 MB |
| Metasploitable 2 | 512 MB |

### Step 8 — Network Configuration

- Select **NAT** for the primary adapter
- After VM creation, add a second adapter (see below)

### Step 9 — Disk Configuration

- **Disk type:** SCSI (recommended) or NVMe
- **Create a new virtual disk**
- **Disk size:** See table above
- **Store as single file** (better performance) or **split** (better portability)

---

## Adding the Second Network Adapter

After creating each VM, add the Host-Only adapter:

1. Right-click the VM → **Settings**
2. Click **Add** → **Network Adapter**
3. Select **Custom: VMnet2 (Host-Only)**
4. Ensure both adapters show:
   - ✅ **Connected**
   - ✅ **Connect at power on**
5. Click **OK**

```text
Network Adapter 1:  VMnet8 (NAT)      ← Internet access
Network Adapter 2:  VMnet2 (Host-Only) ← Internal lab
```

---

## Importing Metasploitable 2

Metasploitable 2 is distributed as a pre-built VMware VM:

1. Download the Metasploitable 2 `.zip` from [SourceForge](https://sourceforge.net/projects/metasploitable/)
2. Extract the archive to `D:\VMs\Metasploitable2\`
3. In VMware, click **File → Open**
4. Browse to the extracted `.vmx` file
5. Click **Open**
6. If prompted about the VM being moved or copied, select **I Copied It**
7. Add the second network adapter (VMnet2) as described above

---

## Post-Creation Checklist

For each VM, verify:

- [ ] Correct RAM allocation
- [ ] Correct CPU allocation
- [ ] Correct disk size
- [ ] Network Adapter 1 → VMnet8 (NAT)
- [ ] Network Adapter 2 → VMnet2 (Host-Only)
- [ ] Both adapters set to **Connected** and **Connect at power on**
- [ ] VM boots successfully from ISO or disk

---

[← VMware Installation](VMware-Installation.md) · [Next: UEFI Configuration →](UEFI-Configuration.md)
