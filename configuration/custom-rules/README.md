# Custom Wazuh Rules (Planned)

> **Status:** PLANNED — No custom rules have been deployed or tested with `wazuh-logtest` yet.

## Purpose

This directory will house custom Wazuh XML detection rules (typically placed in `/var/ossec/etc/rules/local_rules.xml` on the Wazuh Manager) along with tuning notes.

## Planned Rule ID Allocation

Wazuh reserves rule IDs `100000`–`120000` for user-defined custom rules:

| Planned Rule ID Range | Category | Status |
| --- | --- | --- |
| `100100` – `100199` | Authentication Monitoring (4624 / 4625) | PLANNED |
| `100200` – `100299` | Persistence / Service Installation (7045) | PLANNED |
| `100300` – `100399` | File Integrity Monitoring (Syscheck) | PLANNED |

## Conceptual Rule Template (Placeholder)

```xml
<!-- TEMPLATE ONLY — NOT DEPLOYED OR TESTED -->
<group name="local,windows,">
  <rule id="100100" level="5">
    <!-- Parent rule ID to be verified against deployed Wazuh ruleset -->
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4625$</field>
    <description>Lab: Windows failed logon detected (Event ID 4625).</description>
  </rule>
</group>
```

## Validation Requirement

Every rule added here must be tested using `wazuh-logtest` and a documented test case in `test-cases/` before being marked `VALIDATED`.
