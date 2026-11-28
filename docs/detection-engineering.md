# Detection Engineering Guide

> **Status:** Reference & Planning Document — Custom rules have not been deployed or tested yet.

## Core Concepts

Understanding the distinction between each stage of the SIEM pipeline prevents noisy alerting and blind spots:

1. **Log Collection:** Capturing raw telemetry from the endpoint (e.g., Windows Event Logs via `EventChannel` or file metadata via `Syscheck`) and transporting it to the SIEM. Collection alone does not create alerts.
2. **Event Analysis (Decoding):** Parsing raw log strings into structured fields (e.g., `win.system.eventID`, `win.eventdata.targetUserName`, `syscheck.path`) using Wazuh decoders.
3. **Detection Rules:** Logic evaluated by the Wazuh Manager against decoded events. Rules assign severity levels (`0`–`15`), MITRE ATT&CK mappings, and correlation conditions (e.g., frequency/timeframe).
4. **Alert Generation:** When an event matches a rule meeting the alert threshold (typically level `>= 3`), Wazuh writes an alert to `alerts.json` and forwards it to the Indexer/Dashboard.
5. **False-Positive Analysis:** Reviewing triggered alerts to distinguish benign administrative or system behavior from actual threats, then tuning rules (exclusions, parent-child correlation, or threshold adjustments) without blinding genuine detections.

---

## Custom Detection Rule Documentation Template

Use this template in `detections/` when designing and testing new Wazuh XML rules:

```markdown
### Rule Metadata
- **Rule ID:** `<e.g., 100100>`
- **Status:** `PLANNED | TESTING | VALIDATED`
- **Severity Level:** `<Wazuh Level 1-15>`
- **MITRE ATT&CK:** `<Tactic / Technique ID>`
- **Log Source:** `<e.g., Windows Security EventChannel>`

### Objective
Describe the attacker behavior or operational anomaly this rule detects.

### Detection Logic
Explain the parent rule (`if_sid`), matched fields, and thresholds.

### Expected False Positives
List known benign activities that may trigger this rule and how to filter them.

### Validation Test Case
Link to the corresponding test procedure in `test-cases/`.
```
