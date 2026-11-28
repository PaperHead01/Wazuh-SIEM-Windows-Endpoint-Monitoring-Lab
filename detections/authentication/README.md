# Authentication Detections (Planned)

> **Status:** PLANNED — Rules and thresholds have not been tested yet.

## Scope

Monitoring Windows authentication telemetry from the `Security` Event Log to establish baseline logon visibility and detect suspicious authentication patterns.

## Planned Scenarios

### 1. Successful Logon Monitoring (Event ID 4624)
- **Objective:** Track interactive, remote, and service logons to establish user/host baselines and support correlation after failed logon bursts.
- **Key Fields to Inspect:** `TargetUserName`, `LogonType`, `IpAddress`, `WorkstationName`.
- **Status:** `PLANNED`

### 2. Failed Logon Monitoring (Event ID 4625)
- **Objective:** Identify repeated authentication failures, password guessing, or misconfigured services.
- **Key Fields to Inspect:** `TargetUserName`, `SubStatus` (failure reason), `IpAddress`, `LogonType`.
- **Status:** `PLANNED`

## Related Test Case

- [test-cases/authentication-monitoring/README.md](../../test-cases/authentication-monitoring/README.md)
