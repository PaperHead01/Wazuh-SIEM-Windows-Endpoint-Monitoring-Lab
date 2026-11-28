# Wazuh-SIEM-Windows-Endpoint-Monitoring-Lab
Building a Windows endpoint monitoring and threat detection lab using Wazuh SIEM, Ubuntu, and custom detection scenarios.
<img width="754" height="429" alt="Screenshot 2026-11-28 at 8 00 27 PM" src="https://github.com/user-attachments/assets/a734c0fb-3a41-4334-ad9a-20dd54c5b1a4" />
# Wazuh SIEM — Windows Endpoint Monitoring Lab

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Project-Work%20in%20Progress-orange?style=for-the-badge](https://img.shields.io/badge/Project-Work%20in%20Progress-orange?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/SIEM-Wazuh-00A67D?style=for-the-badge](https://img.shields.io/badge/SIEM-Wazuh-00A67D?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Endpoint-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white](https://img.shields.io/badge/Endpoint-Windows-0078D4?style=for-the-badge\&logo=windows\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Server-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white](https://img.shields.io/badge/Server-Ubuntu-E95420?style=for-the-badge\&logo=ubuntu\&logoColor=white)" />
\</p>

A hands-on Security Operations home lab focused on centralized log collection, Windows endpoint monitoring, security event analysis, and file integrity monitoring using **Wazuh SIEM**.

> **Status:** Work in Progress — environment setup, deployment, detection testing, and documentation are being developed incrementally.

## Objectives

- Deploy a centralized Wazuh SIEM environment.
- Connect a Windows endpoint to an Ubuntu-based Wazuh server.
- Collect and analyze Windows security events.
- Monitor authentication activity and suspicious service installations.
- Configure File Integrity Monitoring (FIM).
- Develop and test security detection scenarios.
- Document investigation workflows and findings.

## Planned Architecture

```mermaid
flowchart TD
    A["Windows 10/11 Endpoint"] --> B["Wazuh Agent"]
    B --> C["Wazuh Server / Manager"]
    C --> D["Wazuh Indexer"]
    D --> E["Wazuh Dashboard"]
    E --> F["Alert Analysis & Investigation"]
```

## Detection Scenarios

| Event / Capability        | Monitoring Objective                     |
| ------------------------- | ---------------------------------------- |
| Event ID 4624             | Successful logon activity                |
| Event ID 4625             | Failed authentication attempts           |
| Event ID 7045             | New Windows service installation         |
| File Integrity Monitoring | File creation, modification and deletion |

## Technology Stack

- **SIEM:** Wazuh
- **Server:** Ubuntu Linux
- **Endpoint:** Windows 10/11
- **Monitoring:** Windows Event Logs, Syscheck / FIM
- **Analysis:** Wazuh Dashboard
- **Documentation:** Markdown, Mermaid

## Implementation Roadmap

- [ ] Design and document SIEM architecture
- [ ] Deploy Wazuh central components
- [ ] Configure Windows endpoint agent
- [ ] Verify endpoint connectivity and event collection
- [ ] Monitor Windows authentication events
- [ ] Configure File Integrity Monitoring
- [ ] Test service installation detection
- [ ] Analyze generated alerts
- [ ] Document investigation findings
- [ ] Add screenshots and test evidence

## Evidence & Documentation

Screenshots, configuration files, detection test cases, and investigation notes will be added as the lab develops.

## Learning Outcomes

The project aims to demonstrate practical experience with SIEM deployment, endpoint telemetry, security event analysis, detection validation, and SOC investigation workflows.

---

**Author:** Aditya Pandey

Cybersecurity | SOC Operations | Digital Forensics & Incident Response

[GitHub](https://github.com/PaperHead01) · [LinkedIn](https://www.linkedin.com/in/adityapandey0805/)
