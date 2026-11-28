# Deployment Guide (Planned)

> **Status:** PLANNED — This is a pre-deployment implementation plan. None of the steps below have been executed yet.

## Prerequisites

- Virtualization platform (e.g., VirtualBox, VMware, or KVM) configured with an isolated lab network.
- Ubuntu Server LTS VM meeting Wazuh central component resource requirements.
- Windows 10/11 VM for endpoint telemetry generation.
- Administrative access to both VMs within the isolated lab.

---

## Step-by-Step Deployment Plan

### 1. Ubuntu Server Preparation
- [ ] Provision Ubuntu Linux VM on the isolated lab network.
- [ ] Configure static lab IP (placeholder: `<WAZUH_MANAGER_IP>`), hostname, and NTP time synchronization.
- [ ] Update OS packages and configure host firewall (`ufw`) to allow only required lab ports (e.g., `1514/tcp`, `1515/tcp`, `443/tcp` from lab subnet).
- [ ] Document baseline specs in [infrastructure/ubuntu-server/README.md](../infrastructure/ubuntu-server/README.md).

### 2. Wazuh Central Component Deployment
- [ ] Deploy Wazuh Indexer, Wazuh Server (Manager), and Wazuh Dashboard on the Ubuntu server.
- [ ] Verify core services (`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`) are active.
- [ ] Rotate default credentials and store secrets securely outside the repository.

### 3. Windows Endpoint Preparation
- [ ] Provision Windows 10/11 VM on the same isolated lab network.
- [ ] Verify Windows Security and System Event Logging policies (including Logon/Logoff auditing).
- [ ] Document endpoint baseline in [infrastructure/windows-endpoint/README.md](../infrastructure/windows-endpoint/README.md).

### 4. Wazuh Agent Installation
- [ ] Install the Wazuh Agent MSI on the Windows endpoint, pointing to `<WAZUH_MANAGER_IP>`.
- [ ] Configure `ossec.conf` for Windows EventChannel (`Security`, `System`) and Syscheck (FIM) paths.
- [ ] Document sanitized configuration notes in [configuration/windows-agent/README.md](../configuration/windows-agent/README.md).

### 5. Agent Registration and Connectivity Verification
- [ ] Enroll/register the Windows agent with the Wazuh Manager.
- [ ] Confirm agent status shows `Active` on the Manager and in the Wazuh Dashboard.

### 6. Event Collection Validation
- [ ] Generate benign baseline events on the Windows endpoint (e.g., local logon).
- [ ] Confirm events are decoded and indexed by checking Wazuh Dashboard Discover/Security Events.

### 7. Dashboard Verification
- [ ] Verify Dashboard accessibility over HTTPS from the lab management host.
- [ ] Confirm agent telemetry visualizations and FIM modules populate without errors.
- [ ] Capture sanitized verification screenshots in [evidence/screenshots/README.md](../evidence/screenshots/README.md).
