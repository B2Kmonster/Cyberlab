# 🐞 VMware Troubleshooting

Common VMware Workstation issues encountered during the lab build and their solutions.

---

## Problem: Ubuntu Had No Internet

| Detail | Description |
|---|---|
| **Symptom** | Ubuntu Server could not reach the internet (`ping google.com` failed) |
| **Cause** | Only the Host-Only adapter was configured; no NAT adapter was present |
| **Solution** | Added a NAT adapter (VMnet8) to the VM and configured DHCP |

### Fix Steps

1. Power off the VM
2. VM Settings → **Add → Network Adapter**
3. Select **NAT**
4. Ensure **Connected** and **Connect at power on** are checked
5. Power on the VM
6. Verify:
   ```bash
   ip addr show
   ping google.com
   ```

---

## Problem: Windows Server Received APIPA Address (169.254.x.x)

| Detail | Description |
|---|---|
| **Symptom** | Windows Server had a `169.254.x.x` address instead of a valid IP |
| **Cause** | VMware network adapter was not set to "Connected" |
| **Solution** | Enabled "Connected" and "Connect at power on" for the adapter |

### Fix Steps

1. VM Settings → Select the network adapter
2. Check:
   - ✅ **Connected**
   - ✅ **Connect at power on**
3. Click **OK**
4. In Windows, run:
   ```powershell
   ipconfig /release
   ipconfig /renew
   ipconfig
   ```

### Understanding APIPA

APIPA (Automatic Private IP Addressing) assigns a `169.254.x.x` address when:
- The network adapter is disconnected
- DHCP server is unreachable
- Network cable (virtual) is not connected

---

## Problem: VM Won't Start — "VT-x is Disabled"

| Detail | Description |
|---|---|
| **Symptom** | VMware error: "This host supports Intel VT-x, but Intel VT-x is disabled" |
| **Cause** | Hardware virtualization not enabled in BIOS |
| **Solution** | Enable Intel VT-x in BIOS settings |

### Fix Steps

1. Restart the laptop
2. Enter BIOS (usually `F2`, `Del`, or `F10` during boot)
3. Navigate to **Advanced → CPU Configuration** (varies by manufacturer)
4. Enable **Intel Virtualization Technology (VT-x)**
5. Save and exit BIOS
6. Boot into Windows and try again

---

## Problem: VMware Won't Run Alongside Hyper-V

| Detail | Description |
|---|---|
| **Symptom** | VMware error about Hyper-V incompatibility |
| **Cause** | Windows Hyper-V or related features are enabled |
| **Solution** | Disable Hyper-V and related Windows features |

### Fix Steps

```powershell
# Disable Hyper-V
bcdedit /set hypervisorlaunchtype off

# Disable Windows features
Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All
Disable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
Disable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform

# Restart
Restart-Computer
```

---

## Problem: VM Runs Extremely Slowly

| Detail | Description |
|---|---|
| **Symptom** | VM is unresponsive or extremely slow |
| **Cause** | Over-allocation of RAM or CPU across VMs |
| **Solution** | Adjust resource allocation; don't exceed host capacity |

### Fix Steps

1. Check total allocated resources vs available:
   - Total VM RAM should not exceed ~80% of host RAM
   - Leave at least 2 CPU cores for the host
2. Reduce resources for VMs not in active use
3. Close unnecessary applications on the host
4. Consider running fewer VMs simultaneously

---

## Problem: VM Fails to Boot After Firmware Change

| Detail | Description |
|---|---|
| **Symptom** | "Operating system not found" or "Boot failure" after changing BIOS↔UEFI |
| **Cause** | OS was installed with different firmware type |
| **Solution** | Revert firmware setting or reinstall the OS |

### Fix Steps

1. Power off the VM
2. VM Settings → Options → Advanced
3. Change firmware back to the original type
4. If reinstalling, ensure firmware matches before beginning

---

[← Back to README](../README.md) · [Next: Networking Troubleshooting →](Networking.md)
