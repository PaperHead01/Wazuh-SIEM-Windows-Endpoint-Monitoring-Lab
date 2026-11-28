# Lab Architecture (Planned)

> **Status:** PLANNED — This document describes the target architecture. No components have been deployed or verified yet.

## Overview

The lab is designed to simulate a basic enterprise SOC monitoring pipeline using an isolated virtual network. Telemetry generated on a Windows 10/11 endpoint is forwarded by the Wazuh Agent to a centralized Wazuh server stack running on Ubuntu Linux, where events are parsed, evaluated against detection rules, indexed, and visualized for SOC investigation.

## Planned Data Flow

```mermaid
flowchart LR
    EP["Windows 10/11 Endpoint"] -->|"1. Generates Events & File Changes"| AG["Wazuh Agent"]
    AG -->|"2. Encrypted Events (TCP 1514)"| MGR["Wazuh Manager"]
    MGR -->|"3. Decoded & Rule-Matched Alerts"| IDX["Wazuh Indexer"]
    IDX -->|"4. Indexed Documents"| DASH["Wazuh Dashboard"]
    DASH -->|"5. Alert Triage & Search"| SOC["Alert Investigation"]
```

## Component Responsibilities

| Component | Host OS (Planned) | Primary Responsibilities |
| --- | --- | --- |
| **Windows Endpoint** | Windows 10/11 | Generates Security/System Event Logs (e.g., 4624, 4625, 7045) and hosts monitored directories for File Integrity Monitoring. |
| **Wazuh Agent** | Windows 10/11 | Collects configured Windows Event Logs and runs Syscheck (FIM), forwarding telemetry securely to the Wazuh Manager. |
| **Wazuh Manager** | Ubuntu Linux | Receives agent telemetry, decodes raw events, evaluates built-in and custom XML detection rules, and generates JSON alerts. |
| **Wazuh Indexer** | Ubuntu Linux | Stores and indexes alerts and system telemetry (OpenSearch-based) for fast querying and retention. |
| **Wazuh Dashboard** | Ubuntu Linux | Provides the web-based SIEM interface for alert visualization, log hunting, agent health monitoring, and rule tuning. |
| **Alert Investigation** | Analyst Workflow | Human-in-the-loop triage, evidence correlation, false-positive assessment, and incident reporting. |

## Network & Security Boundaries (Planned)

- **Isolation:** Both the Ubuntu server and Windows endpoint will reside on an isolated host-only or internal lab subnet.
- **No Public Exposure:** The Wazuh Dashboard (port 443/5601) and Manager API/enrollment ports (1514, 1515, 55000) will **never** be exposed directly to the public internet.
- **Least Privilege:** Agent enrollment will use dedicated keys/tokens, and administrative access will be restricted to lab management interfaces.
