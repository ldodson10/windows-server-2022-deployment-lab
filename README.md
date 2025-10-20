# 🧠 Windows Server 2022 Deployment Lab

### 🗓️ May 2025  
**Platform:** VirtualBox  
**Operating System:** Windows Server 2022 Evaluation (x64)  
**Lab Type:** Enterprise Network Simulation  

---

## 🎯 Objective
Design and deploy a **Windows Server 2022** environment within **VirtualBox** to simulate an enterprise domain infrastructure.  
This lab demonstrates hands-on proficiency with:
- Virtualization  
- Static IP configuration  
- DNS setup  
- Active Directory Domain Services (AD DS)  
- Identity and access management  

---

## 🧰 Tools & Technologies
- Oracle VirtualBox  
- Windows Server 2022 ISO (Evaluation)  
- Windows PowerShell  
- Active Directory Domain Services (AD DS)  
- DNS Server  
- Command Line Utilities (CMD)  

---

## 🏗️ Step 1 — Virtual Machine Creation

**Configuration Summary**
| Setting | Value |
|----------|--------|
| VM Name | WinServer2022-DC1 |
| Base Memory | 4096 MB |
| Processors | 2 |
| Hard Disk | 50 GB (VDI) |
| Network Adapter | NAT + Internal Network |
| OS Type | Windows Server 2022 (64-bit) |

📸 `./screenshots/WindowsServer2022_VMSetup.png`  
📸 `./screenshots/WindowsServer2022_Summary.png`

---

## ⚙️ Step 2 — Operating System Installation

1. Boot the VM using the Windows Server 2022 ISO.  
2. Choose **Standard Evaluation (Desktop Experience)**.  
3. Accept the license → select **Custom: Install Windows Only**.  
4. Install on the unallocated 50 GB disk.  
5. Set Administrator password `CyberLab@2025`.

📸 `./screenshots/WindowsServer2022_InstallProgress.png`  
📸 `./screenshots/WindowsServer2022_AdminPassword.png`

---

## 🌐 Step 3 — Static IP & Dual Network Configuration

**Adapter 1:** NAT  (Internet access)  
**Adapter 2:** Internal Network  (Private domain LAN)

| Field | Value |
|--------|--------|
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| Preferred DNS | 127.0.0.1 |

Verify:
```bash
ipconfig /all
ping 127.0.0.1

---

## 📚 Full Lab Documentation
For the complete technical walkthrough — including architecture tables, network diagrams, and phase-based setup steps — view the full report here:

➡️ [Detailed Lab Report](./docs/Detailed_Lab_Report.md)

---

**Author:** Latrisha Dodson  
**Date:** May 2025  
**Project:** Windows Server 2022 Deployment Lab  
**Platform:** Oracle VM VirtualBox  

---
