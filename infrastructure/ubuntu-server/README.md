# Ubuntu Server Infrastructure (Planned)

> **Status:** PLANNED — VM has not been provisioned or configured yet.

## Purpose

The Ubuntu Linux server will host the centralized Wazuh SIEM stack (Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard) inside an isolated lab network.

## Planned Specifications

| Attribute | Planned Value / Placeholder |
| --- | --- |
| **Operating System** | Ubuntu Server LTS (e.g., 22.04 / 24.04 LTS) |
| **Hostname** | `<WAZUH_SERVER_HOSTNAME>` |
| **Network Mode** | Isolated Host-Only / Internal Lab Subnet |
| **Lab IP Address** | `<WAZUH_MANAGER_IP>` |
| **CPU / RAM / Disk** | Minimum 4 vCPU, 8 GB RAM, 50 GB Disk (planned) |

## Planned Hardening & Network Rules

- Restrict inbound traffic via `ufw` to the isolated lab subnet only:
  - `1514/tcp` — Wazuh Agent event transport
  - `1515/tcp` — Wazuh Agent enrollment
  - `443/tcp` — Wazuh Dashboard (lab management host only)
- Keep SSH restricted to lab management access.
- Never expose the server directly to the public internet.
