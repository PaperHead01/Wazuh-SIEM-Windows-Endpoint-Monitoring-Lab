# Test Case: Service Installation Monitoring (Planned)

> **Status:** PLANNED — Not executed yet.

## Objective

Verify that installing a benign test Windows service generates Event ID `7045` in the Windows System Event Log and triggers a Wazuh alert.

## Prerequisites

- Wazuh Agent collecting `System` EventChannel logs.
- Isolated Windows 10/11 lab VM with administrative privileges for benign test service creation.

## Planned Test Steps

1. Create a benign dummy Windows service in the isolated lab VM (pointing to a harmless built-in or test executable).
2. Confirm Event ID `7045` is recorded in Windows Event Viewer (`System` log).
3. Verify the event is forwarded to Wazuh Manager and indexed in the Dashboard.
4. Remove the dummy test service after validation.

## Expected Results (To Be Verified)

- Wazuh alert captures `ServiceName`, `ImagePath`, and `AccountName`.
- Alert can be triaged using the SOC investigation workflow.

## Execution Log

- **Tested On:** *Pending deployment*
- **Outcome:** *Not yet executed*
