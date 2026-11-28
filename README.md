# Wazuh SIEM — Windows Endpoint Monitoring Lab

![Status: Work in Progress](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow)
![SIEM: Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Endpoint: Windows 10%2F11](https://img.shields.io/badge/Endpoint-Windows%2010%2F11-0078D6)
![Server: Ubuntu Linux](https://img.shields.io/badge/Server-Ubuntu%20Linux-E95420)

<img width="754" height="429" alt="Screenshot 2026-11-28 at 8 00 27 PM" src="https://github.com/user-attachments/assets/a734c0fb-3a41-4334-ad9a-20dd54c5b1a4" />

A hands-on Security Operations (SOC) home lab focused on centralized log collection, Windows endpoint monitoring, security event analysis, detection engineering, and File Integrity Monitoring (FIM) using **Wazuh SIEM**.

> **Status:** Work in Progress — This repository currently contains the planned architecture, documentation scaffold, and engineering templates. Environment deployment, detection testing, and alert investigations have **not** been executed yet.

---

## Objectives

- Deploy a centralized Wazuh SIEM environment on an isolated Ubuntu Linux server.
- Connect a Windows 10/11 endpoint via the Wazuh Agent.
- Collect and analyze Windows Security and System Event Logs.
- Monitor authentication activity (successful and failed logons) and suspicious service installations.
- Configure File Integrity Monitoring (FIM / Syscheck) for critical paths.
- Develop, document, and validate custom Wazuh detection rules.
- Execute structured SOC alert investigations and document findings.

---

## Planned Architecture

> **Note:** The diagram below represents the **planned** lab architecture. No components are deployed or verified yet.

```mermaid
flowchart TD
    A["Windows 10/11 Endpoint\n(Security & System Logs + FIM)"] --> B["Wazuh Agent\n(Log Collector & Syscheck)"]
    B -->|"Encrypted Telemetry (Port 1514)"| C["Wazuh Manager\n(Analysis Engine & Ruleset)"]
    C --> D["Wazuh Indexer\n(OpenSearch Storage)"]
    D --> E["Wazuh Dashboard\n(SIEM UI & Visualization)"]
    E --> F["SOC Analyst\n(Alert Triage & Investigation)"]
```

See [docs/architecture.md](docs/architecture.md) for component responsibilities, network boundaries, and security controls.

---

## Technology Stack

- **SIEM Platform:** Wazuh (Manager, Indexer, Dashboard) — *Planned*
- **SIEM Host OS:** Ubuntu Linux Server — *Planned*
- **Monitored Endpoint:** Windows 10/11 — *Planned*
- **Telemetry Sources:** Windows Security Event Log, Windows System Event Log, Wazuh Syscheck (FIM)
- **Documentation & Diagrams:** Markdown, Mermaid

---

## Planned Detection Scenarios

All scenarios below are currently **PLANNED** and awaiting lab deployment and validation.

| Event / Capability | Monitoring Objective | Status | Details |
| --- | --- | --- | --- |
| Windows Event ID 4624 | Successful logon monitoring | PLANNED | [detections/authentication](detections/authentication/README.md) |
| Windows Event ID 4625 | Failed authentication attempts | PLANNED | [detections/authentication](detections/authentication/README.md) |
| Windows Event ID 7045 | New Windows service installation | PLANNED | [detections/persistence](detections/persistence/README.md) |
| File Integrity Monitoring | File creation, modification, and deletion | PLANNED | [detections/file-integrity](detections/file-integrity/README.md) |

See the full [Detection Catalog](detections/detection-catalog.md) for rule mapping and validation status.

---

## Implementation Roadmap

- [ ] Prepare isolated Ubuntu Linux server and Windows 10/11 endpoint
- [ ] Deploy Wazuh central components (Manager, Indexer, Dashboard)
- [ ] Install and register Windows Wazuh Agent
- [ ] Verify endpoint connectivity and baseline event collection
- [ ] Validate Windows authentication monitoring (Event IDs 4624 / 4625)
- [ ] Configure and test File Integrity Monitoring (FIM)
- [ ] Validate service installation detection (Event ID 7045)
- [ ] Author and test custom detection rules
- [ ] Conduct mock incident investigations and document reports
- [ ] Capture sanitized screenshots and sample logs as evidence

Track detailed milestones in [docs/project-roadmap.md](docs/project-roadmap.md).

---

## Documentation & Repository Structure

### Core Documentation
- [Architecture](docs/architecture.md) — Planned data flow, component roles, and lab isolation model
- [Deployment Guide](docs/deployment-guide.md) — Step-by-step planned deployment and verification checklist
- [Detection Engineering](docs/detection-engineering.md) — Log collection vs. rules vs. alerts, plus custom rule template
- [Investigation Workflow](docs/investigation-workflow.md) — SOC triage-to-report lifecycle
- [Project Roadmap](docs/project-roadmap.md) — Phased implementation plan

### Lab Modules
- [Infrastructure](infrastructure/ubuntu-server/README.md) — Ubuntu server & [Windows endpoint](infrastructure/windows-endpoint/README.md) baseline specs
- [Configuration](configuration/wazuh-manager/README.md) — Manager, [Windows agent](configuration/windows-agent/README.md), and [custom rules](configuration/custom-rules/README.md) placeholders
- [Detections](detections/detection-catalog.md) — Catalog and category notes (`authentication`, `persistence`, `file-integrity`)
- [Test Cases](test-cases/authentication-monitoring/README.md) — Planned validation procedures for auth, [services](test-cases/service-installation/README.md), and [FIM](test-cases/file-integrity-monitoring/README.md)
- [Investigations](investigations/README.md) — SOC investigation log and [Incident Report Template](investigations/templates/incident-report-template.md)
- [Evidence](evidence/screenshots/README.md) — Sanitized [screenshots](evidence/screenshots/README.md) and [sample logs](evidence/sample-logs/README.md) (to be populated after testing)
- [Scripts](scripts/README.md) — Planned helper scripts and sanitization utilities

---

## Security & Ethics Notice

This is an **authorized defensive security lab** conducted strictly on owned, isolated virtual machines. Never expose Wazuh management interfaces directly to the public internet, and never commit real credentials, tokens, private IP inventories, or un-sanitized endpoint logs to this repository.

---

**Author:** Aditya Pandey  
Cybersecurity | SOC Operations | Digital Forensics & Incident Response  
[GitHub](https://github.com/PaperHead01) · [LinkedIn](https://www.linkedin.com/in/adityapandey0805/)
