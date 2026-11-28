# SOC Investigation Workflow

> **Status:** Standard Operating Procedure (Draft) — Ready for use once lab alerts are generated.

## Investigation Lifecycle

```mermaid
flowchart LR
    A["1. Alert"] --> B["2. Triage"]
    B --> C["3. Evidence Collection"]
    C --> D["4. Event Correlation"]
    D --> E["5. Investigation"]
    E --> F["6. Findings"]
    F --> G["7. Report"]
```

## Stage Breakdown

1. **Alert:** An alert surfaces in the Wazuh Dashboard (e.g., multiple 4625 failed logons or Event ID 7045 new service creation).
2. **Triage:** Verify timestamp, affected endpoint, rule ID, and severity. Determine whether the alert requires immediate deeper analysis or is an obvious benign event.
3. **Evidence Collection:** Gather surrounding raw logs from the Wazuh Indexer/Dashboard (preserving sanitized excerpts only—never commit sensitive data).
4. **Event Correlation:** Pivot around the user account, source IP, process, or file path across related Windows Security, System, and FIM events to build a timeline.
5. **Investigation:** Evaluate intent and impact. For example: Was a 4625 burst followed by a 4624 success? Was a 7045 service binary placed in a non-standard directory?
6. **Findings:** Classify the outcome as **True Positive (Simulated/Lab)**, **Benign True Positive**, or **False Positive**, and note any rule-tuning opportunities.
7. **Report:** Document the full timeline, evidence, and remediation recommendations using [investigations/templates/incident-report-template.md](../investigations/templates/incident-report-template.md).
