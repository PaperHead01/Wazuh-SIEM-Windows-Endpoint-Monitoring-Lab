# Detection Catalog

> **Status:** PLANNED — All detection scenarios below are in the planning phase and have not been deployed or tested.

## Planned Monitoring Scenarios

| Event | Purpose | Log Source | Category | Status | Documentation |
| --- | --- | --- | --- | --- | --- |
| Windows Event ID 4624 | Successful logon monitoring | Windows Security | Authentication | **PLANNED** | [authentication](authentication/README.md) |
| Windows Event ID 4625 | Failed logon monitoring | Windows Security | Authentication | **PLANNED** | [authentication](authentication/README.md) |
| Windows Event ID 7045 | New service installation monitoring | Windows System | Persistence | **PLANNED** | [persistence](persistence/README.md) |
| File Integrity Monitoring | File creation, modification, and deletion | Wazuh Syscheck | File Integrity | **PLANNED** | [file-integrity](file-integrity/README.md) |

## Status Definitions

- **PLANNED:** Scenario documented; not yet configured or tested in the lab.
- **TESTING:** Rule/configuration deployed in lab; undergoing validation.
- **VALIDATED:** Tested with a documented procedure and verified via sanitized alert evidence.
