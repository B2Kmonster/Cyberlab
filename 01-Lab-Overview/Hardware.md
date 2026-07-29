# 💻 Hardware Specifications

The entire cybersecurity lab runs on a single laptop, demonstrating that a professional-grade lab environment does not require enterprise hardware.

---

## Host Machine

| Component | Specification |
|---|---|
| **Laptop** | MSI Thin 15 |
| **Processor** | Intel Core i7-12650H (10 cores, 16 threads) |
| **Memory** | 16 GB DDR4 RAM |
| **Graphics** | NVIDIA GeForce RTX 3050 |
| **Storage** | 1 TB NVMe SSD |
| **Operating System** | Windows 11 |

---

## Resource Allocation

Running four VMs simultaneously requires careful resource management:

| VM | RAM | CPU Cores | Disk |
|---|---|---|---|
| Kali Linux | 4 GB | 2 | 80 GB |
| Ubuntu Server | 4 GB | 2 | 50 GB |
| Windows Server 2025 | 4 GB | 2 | 60 GB |
| Metasploitable 2 | 512 MB | 1 | 8 GB |
| **Total Allocated** | **12.5 GB** | **7** | **198 GB** |

> **Note:** With 16 GB total RAM, approximately 3.5 GB remains available for the Windows 11 host and VMware overhead. Close unnecessary applications on the host to ensure smooth operation.

---

## Recommendations for Similar Builds

| Component | Minimum | Recommended |
|---|---|---|
| RAM | 16 GB | 32 GB |
| CPU | 4 cores / 8 threads | 6+ cores / 12+ threads |
| Storage | 512 GB SSD | 1 TB NVMe SSD |
| Virtualization | Intel VT-x / AMD-V enabled | Same |

---

## BIOS Settings

Ensure the following BIOS settings are enabled before installing VMware:

- **Intel VT-x** (Virtualization Technology) — Required for VMware
- **Intel VT-d** (Directed I/O) — Recommended for performance
- **Hyper-V disabled** in Windows Features — Prevents conflicts with VMware

---

[← Back to README](../README.md)
