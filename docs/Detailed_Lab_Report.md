🧱 Windows Server 2022 Deployment Lab
🗓️ Date: May 2025
💻 Platform: Oracle VM VirtualBox
🧑🏽‍💻 Author: Latrisha Dodson
🎯 Objective

Design, deploy, and configure a Windows Server 2022 environment inside VirtualBox to simulate an enterprise network foundation.
The lab demonstrates virtualization, static IP networking, domain deployment, and user authentication — mirroring a real-world Active Directory infrastructure.

🧰 Tools & Technologies

VirtualBox – Virtualization platform for isolated lab environments

Windows Server 2022 ISO (Evaluation) – Core operating system

Active Directory Domain Services (AD DS) – Identity & access management

DNS Server – Internal name resolution

Command Prompt (ipconfig /all) – Network verification

🧩 Lab Architecture
Component	Role	Network	IP Address
DC1 (Domain Controller)	Windows Server 2022	Internal	192.168.10.10
Virtual Adapter 1	NAT (Internet Access)	N/A	DHCP
Virtual Adapter 2	Internal Network (CorpNet)	Static	192.168.10.10

📸 Screenshot: Network_Adapters_Config.png

⚙️ Phase 1 — VM Creation

Created VM named WinServer2022-DC1

Attached official ISO: SERVER_EVAL_x64FRE_en-us.iso

Assigned:

RAM: 4 GB

CPU: 2 cores

Storage: 60 GB (VDI, dynamically allocated)

Configured:

Adapter 1 → NAT

Adapter 2 → Internal Network (CorpNet)

📸 Screenshot:
VM_Creation_Settings.png
VM_Summary_Before_Creation.png

💿 Phase 2 — Windows Server Installation

Booted from ISO and installed:
Windows Server 2022 Standard (Desktop Experience)

Accepted license terms and created partitions

Set Administrator password: CyberLab@2025

Logged into the desktop environment

📸 Screenshots:
WindowsServer2022_SetupLanguage.png
WindowsServer2022_EditionSelect.png
WindowsServer2022_InstallProgress.png
WindowsServer2022_Desktop_FirstLogin.png

🌐 Phase 3 — Network Configuration

Verified both adapters (NAT + Internal) in VirtualBox

Assigned static IP settings:

Setting	Value
IP address	192.168.10.10
Subnet mask	255.255.255.0
Default gateway	192.168.10.1
DNS server	127.0.0.1

Verified with:

ipconfig /all


📸 Screenshots:
WindowsServer2022_StaticIP_Config.png
WindowsServer2022_IPConfig.png

🧾 Phase 4 — Rename the Server

Renamed from default (WIN-XXXXXX) to DC1 via
Server Manager → Local Server → Computer Name → Change.

📸 Screenshot:
WindowsServer2022_Rename_DC1.png
WindowsServer2022_NameConfirmed_DC1.png

🏗️ Phase 5 — Install Active Directory Domain Services

Opened Server Manager → Add Roles and Features

Selected Active Directory Domain Services → Add Features → Install

After installation, clicked Promote this server to a domain controller

📸 Screenshot:
WindowsServer2022_ADDS_RoleInstall.png

🌳 Phase 6 — Create Domain: corp.local

Deployment Configuration → Add a new forest

corp.local


Domain Controller Options:

DNS Server ✅

Global Catalog ✅

DSRM Password: CyberLab@2025

Accepted defaults for paths and NetBIOS name

Clicked Install (auto-restart triggered)

📸 Screenshots:
WindowsServer2022_ADDS_NewForest.png
WindowsServer2022_ADDS_DSRM.png
WindowsServer2022_ADDS_ReviewInstall.png

🧩 Phase 7 — Verify Domain Controller Status

Logged in using:

CORP\Administrator
Password: CyberLab@2025


Verified domain and DNS via:
Server Manager → Tools → Active Directory Users and Computers

📸 Screenshot:
WindowsServer2022_ADDS_Verification.png

🗂️ Phase 8 — Organizational Unit & User Creation

Create OU:

In ADUC, right-click corp.local → New → Organizational Unit → IT_Dept

📸 Screenshot:
WindowsServer2022_ADUC_IT_Dept.png

Create User:

Right-click IT_Dept → New → User

Name: Test User (testuser1)

Password: CyberLab@2025

Set Password never expires

📸 Screenshot:
WindowsServer2022_TestUser1_Created.png

Verify Login:
Log in as:

CORP\testuser1
Password: CyberLab@2025


📸 Screenshot:
WindowsServer2022_TestUser1_Login.png

✅ Lab Results

✅ Windows Server 2022 successfully deployed in VirtualBox

✅ Static IP and dual network adapters configured

✅ Active Directory Domain Services installed and configured

✅ Server promoted to Domain Controller for corp.local

✅ Organizational Unit and domain user successfully created

✅ Verified user authentication within internal network

🧠 Key Skills Demonstrated

Virtualization and server provisioning

Network segmentation and static IP assignment

Active Directory design and deployment

DNS and domain controller configuration

User and identity management fundamentals

📚 Next Steps (Optional Enhancements)

Configure Group Policy Objects (GPOs) for user or security policies

Install Windows Admin Center for web-based management

Create secondary DC clone (Sysprep + clone) for redundancy testing

Integrate with pfSense or Wazuh in future hybrid labs

🗃️ Repository Structure
Windows-Server-2022-Deployment-Lab/
│
├── README.md
├── docs/
│   ├── Active_Directory_Setup.md
│   ├── Network_Config_Screenshot.png
│   ├── Sysprep_Template_Creation.png
│   └── AD_Configuration.png
├── configs/
│   ├── network_plan.txt
│   └── admin_credentials_template.txt
└── screenshots/
    ├── WindowsServer2022_Desktop_FirstLogin.png
    ├── WindowsServer2022_ADDS_NewForest.png
    ├── WindowsServer2022_ADUC_IT_Dept.png
    └── WindowsServer2022_TestUser1_Login.png

🔗 References

Microsoft Evaluation Center — Windows Server 2022 ISO

VirtualBox User Manual

Microsoft Learn — Active Directory Domain Services