# Windows Endpoint Infrastructure (Planned)

> **Status:** PLANNED — Endpoint VM has not been provisioned or configured yet.

## Purpose

The Windows 10/11 endpoint acts as the monitored target host, generating Windows Security and System Event Logs as well as file system changes for File Integrity Monitoring (FIM).

## Planned Specifications

| Attribute | Planned Value / Placeholder |
| --- | --- |
| **Operating System** | Windows 10 / Windows 11 |
| **Hostname** | `<WINDOWS_ENDPOINT_HOSTNAME>` |
| **Network Mode** | Same Isolated Lab Subnet as Wazuh Server |
| **Lab IP Address** | `<WINDOWS_ENDPOINT_IP>` |
| **Agent Software** | Wazuh Agent for Windows (Planned) |

## Planned Telemetry & Audit Baseline

- Enable/verify Windows Audit Policies for:
  - Logon / Logoff events (Event IDs `4624`, `4625`)
  - System service installation events (Event ID `7045`)
- Designate a non-production lab directory (e.g., `C:\Lab-Monitor\`) for safe FIM testing.
- Ensure only owned, isolated test VMs are used.
