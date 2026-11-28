# Test Case: Authentication Monitoring (Planned)

> **Status:** PLANNED — Not executed yet.

## Objective

Verify that the Windows Wazuh Agent collects Event IDs `4624` (Successful Logon) and `4625` (Failed Logon) and that the Wazuh Manager generates corresponding alerts.

## Prerequisites

- Wazuh Manager and Dashboard running on Ubuntu server.
- Windows Wazuh Agent enrolled and `Active`.
- Windows Security Event Log collection enabled (`eventchannel`).

## Planned Test Steps

1. **Baseline Successful Logon (4624):**
   - Sign in to the Windows lab VM with a standard test account.
   - Verify Event ID `4624` appears in the Wazuh Dashboard.
2. **Failed Logon Simulation (4625):**
   - Intentionally enter an incorrect password on the local Windows test account (within safe threshold so account is not locked out).
   - Verify Event ID `4625` appears in the Wazuh Dashboard and check whether threshold/brute-force correlation rules trigger.

## Expected Results (To Be Verified)

- Events decoded with accurate `TargetUserName` and `LogonType`.
- Alerts visible in Wazuh Dashboard under Security Events.

## Execution Log

- **Tested On:** *Pending deployment*
- **Outcome:** *Not yet executed*
