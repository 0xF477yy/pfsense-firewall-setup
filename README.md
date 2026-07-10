# Enterprise Firewall & Threat Intelligence Lab: pfSense & pfBlockerNG Deployment

Welcome to the **Enterprise Firewall & Threat Intelligence Lab** repository. This project documents the deployment, configuration, and validation of an enterprise-grade perimeter security gateway using **pfSense** and **pfBlockerNG** in a virtualized environment. 

This project was completed as part of the **Week 2 Task Brief** during the SOC (Security Operations Center) Internship at **ITSimplera Institute**.

---

## 📌 Project Objectives
* **Perimeter Defense**: Deploy and harden the pfSense firewall virtual appliance.
* **Threat Intelligence & Filtering**: Install and configure **pfBlockerNG** to implement IP and DNS-level blocking.
* **Geographical Access Control**: Set up GeoIP country blocking (e.g., blocking incoming/outgoing traffic to specified high-risk or non-business regions like the Netherlands, or other specific regions).
* **Content & Domain Filtering**: Implement DNS Blacklisting (DNSBL) to block specific domain names (e.g., `facebook.com`, `chat.com`) at the DNS resolver level.
* **Management Interface Hardening**: Implement strict WebGUI Access Control rules restricting management access to a specific Management workstation IP.
* **Monitoring & Log Analysis**: Validate configurations by monitoring real-time security alerts and logs.

---

## 🌐 Network Topology Diagram

The following diagram illustrates the architecture of the virtualized security laboratory. The pfSense firewall acts as the default gateway, separating the WAN (External Internet) from the LAN (Secure Internal Sandbox).

```mermaid
graph TD
    %% Define Styles
    classDef wan fill:#f9f,stroke:#333,stroke-width:2px;
    classDef lan fill:#bbf,stroke:#333,stroke-width:2px;
    classDef fw fill:#f96,stroke:#333,stroke-width:3px;
    classDef host fill:#eee,stroke:#333,stroke-width:1px;

    %% Nodes
    Internet((Internet / WAN)) -->|NAT / DHCP| WAN_Int[pfSense WAN Interface<br>IP: DHCP from Host Network]
    
    subgraph pfSense Firewall VM [pfSense Security Gateway]
        WAN_Int
        LAN_Int[pfSense LAN Interface<br>IP: 192.168.100.1/24]
        pfBlockerNG[pfBlockerNG Package<br>GeoIP & DNSBL Engine]
        
        WAN_Int <--> pfBlockerNG
        pfBlockerNG <--> LAN_Int
    end
    
    LAN_Int -->|DHCP / DNS| LAN_Switch[Virtual Internal Switch<br>Host-Only / Internal Net]
    
    subgraph LAN Sandbox [Protected LAN Subnet: 192.168.100.0/24]
        LAN_Switch --> Client_VM[Windows/Linux Client Workstation<br>IP: 192.168.100.10<br>Gateway: 192.168.100.1]
        LAN_Switch --> Admin_WS[Authorized Management workstation<br>IP: 192.168.100.50<br>Gateway: 192.168.100.1]
    end

    %% Apply Styles
    class Internet wan;
    class Client_VM,Admin_WS,LAN_Switch lan;
    class pfSenseVM,WAN_Int,LAN_Int,pfBlockerNG fw;
```

---

## 🛠️ Tech Stack & Tools
* **Hypervisor**: Oracle VM VirtualBox / VMware Workstation
* **Firewall Appliance**: pfSense Community Edition (CE) v2.7.x
* **Threat Feed Engine**: pfBlockerNG-devel (v3.2.x)
* **Threat Database**: MaxMind GeoIP Database (GeoLite2)
* **Client Workstation**: Windows 10/11 or Ubuntu Desktop (for validation testing)

---

## 🚀 Lab Implementation Steps

Here is the high-level roadmap of the deployment process. For detailed step-by-step configurations and CLI commands, refer to the [Setup Guide](docs/setup_guide.md).

```
┌──────────────────────────────────────┐
│  1. Hypervisor Network Configuration │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  2. pfSense installation & WAN/LAN   │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  3. Install pfBlockerNG-devel        │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  4. GeoIP Country Blocking Rule      │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  5. DNSBL Web Filtering Configuration│
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  6. Hardening WebGUI Access Control  │
└──────────────────┬───────────────────┘
                   ▼
┌──────────────────────────────────────┐
│  7. Logging & Verification Testing   │
└──────────────────────────────────────┘
```

---

## 🧪 Validation & Proof of Concept

### 1. GeoIP Blocking Test
* **Objective**: Block outgoing and incoming traffic to/from high-risk/specified regions (e.g., Netherlands).
* **Test Method**: Attempt to ping/traceroute/curl an IP block located in the target region.
* **Evidence**:
  * *Insert Screenshot of Ping command timing out/blocked by Firewall Rule.*
  * *Insert Screenshot of pfSense Firewall System Logs (Status > System Logs > Firewall) showing blocked packets.*

### 2. DNSBL Domain Filtering Test
* **Objective**: Prevent users on the LAN from accessing `facebook.com` and `chat.com`.
* **Test Method**: Perform `nslookup facebook.com` and attempt to browse to the site in a web browser.
* **Expected Result**: DNS lookup resolves to the pfBlockerNG Virtual IP (VIP) (default: `10.10.10.1`), and the browser displays the pfBlockerNG custom block screen.
* **Evidence**:
  * *Insert Screenshot of nslookup command resolving to 10.10.10.1.*
  * *Insert Screenshot of browser block page warning "Access Denied by pfBlockerNG DNSBL".*

### 3. WebGUI Management Interface Hardening Test
* **Objective**: Restrict HTTPS/HTTP WebGUI login access to the administration workstation (`192.168.100.50`) and block all other LAN clients.
* **Test Method**: 
  1. Access `https://192.168.100.1` from the admin workstation (Success).
  2. Access the same URL from a standard client VM (Blocked/Timeout).
* **Evidence**:
  * *Insert Screenshot of firewall rule configuration restricting TCP Port 443/80 access.*
  * *Insert Screenshot of client VM browser timing out and firewall log showing Blocked LAN packets to Destination port 443.*

---

## 📂 Repository Directory Structure

```directory
├── README.md                 <-- Main Project Overview (This File)
├── docs/
│   ├── setup_guide.md        <-- Detailed installation and configuration guide
│   └── interview_prep.md     <-- Q&A Study Guide for the Internship Viva/Interview
└── linkedin_draft.txt        <-- Professional LinkedIn post draft for submission
```

---

## 🎓 Internship Verification & Submission Links
* **Organization**: ITSimplera Institute
* **Project Post (LinkedIn)**: [Insert your LinkedIn Post Link here]
* **Documentation Submitter**: Faizan Ahmad Faiz

---

## 🛡️ License
This project is licensed under the MIT License - see the LICENSE file for details.
