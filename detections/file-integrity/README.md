# File Integrity Monitoring (FIM) Detections (Planned)

> **Status:** PLANNED — Syscheck policies and alerts have not been deployed or tested yet.

## Scope

Using Wazuh Syscheck to monitor designated Windows directories for unauthorized file creation, modification, permission changes, and deletion.

## Planned Scenario: Critical Path Monitoring

- **Telemetry Source:** Wazuh Agent Syscheck (`realtime="yes"`)
- **Planned Monitored Events:**
  - File added
  - File modified (hash/size/mtime change)
  - File deleted
- **Key Fields to Inspect:** `syscheck.path`, `syscheck.event`, `syscheck.sha256_after`, `syscheck.uname_after`.
- **Expected False Positives:** Scheduled backups, temporary installer files, or user-initiated edits in non-restricted folders.
- **Status:** `PLANNED`

## Related Test Case

- [test-cases/file-integrity-monitoring/README.md](../../test-cases/file-integrity-monitoring/README.md)
