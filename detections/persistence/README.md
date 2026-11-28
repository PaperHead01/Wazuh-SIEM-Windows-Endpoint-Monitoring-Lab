# Persistence Detections (Planned)

> **Status:** PLANNED — Rules and test cases have not been executed yet.

## Scope

Monitoring Windows persistence mechanisms, starting with new Windows service creation.

## Planned Scenario: New Service Installation (Event ID 7045)

- **Log Source:** Windows `System` Event Log
- **Event ID:** `7045` (*A service was installed in the system*)
- **Objective:** Detect unauthorized or unexpected service installations that attackers or tools commonly use for persistence or privilege escalation.
- **Key Fields to Inspect:** `ServiceName`, `ImagePath`, `ServiceType`, `StartType`, `AccountName`.
- **Expected False Positives:** Legitimate software updates, Windows updates, and administrative tool installations.
- **Status:** `PLANNED`

## Related Test Case

- [test-cases/service-installation/README.md](../../test-cases/service-installation/README.md)
