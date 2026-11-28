# Test Case: File Integrity Monitoring (Planned)

> **Status:** PLANNED — Not executed yet.

## Objective

Verify that Wazuh Syscheck detects file creation, modification, and deletion in a designated lab test directory on the Windows endpoint.

## Prerequisites

- Wazuh Agent `syscheck` enabled with real-time monitoring on a designated lab path (e.g., `C:\Lab-Monitor`).

## Planned Test Steps

1. **Create:** Create a benign text file (e.g., `fim-test.txt`) inside `C:\Lab-Monitor`.
2. **Modify:** Append a line of text to `fim-test.txt` and save it.
3. **Delete:** Delete `fim-test.txt`.
4. Inspect the Wazuh Dashboard Integrity Monitoring module for all three events.

## Expected Results (To Be Verified)

- Three distinct FIM alerts (`added`, `modified`, `deleted`) with file path and SHA-256 hash metadata.

## Execution Log

- **Tested On:** *Pending deployment*
- **Outcome:** *Not yet executed*
