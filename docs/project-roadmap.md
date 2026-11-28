# Project Roadmap

> **Status:** Work in Progress — Phase 1 (Repository Foundation) is underway.

## Phase 1: Repository Foundation & Design
- [x] Define project scope, objectives, and security boundaries
- [ ] Finalize repository directory structure and documentation templates
- [ ] Review planned architecture and detection catalog

## Phase 2: Infrastructure & SIEM Deployment
- [ ] Provision isolated Ubuntu Server and Windows 10/11 VMs
- [ ] Deploy Wazuh Manager, Indexer, and Dashboard
- [ ] Install and register Windows Wazuh Agent
- [ ] Verify end-to-end telemetry ingestion

## Phase 3: Detection Engineering & Testing
- [ ] Validate baseline Windows Event ID 4624 (Successful Logon) collection
- [ ] Validate Event ID 4625 (Failed Logon) and brute-force threshold rules
- [ ] Validate Event ID 7045 (New Service Installation) detection
- [ ] Configure and test File Integrity Monitoring (FIM) rules
- [ ] Document test results in `test-cases/`

## Phase 4: SOC Investigations & Portfolio Evidence
- [ ] Execute structured investigations for simulated lab alerts
- [ ] Complete incident reports in `investigations/`
- [ ] Add sanitized screenshots and sample logs to `evidence/`
- [ ] Perform final documentation and security review
