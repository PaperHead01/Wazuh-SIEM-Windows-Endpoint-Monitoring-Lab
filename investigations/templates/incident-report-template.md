# SOC Incident Report Template

> Copy this template to `investigations/INC-XXXX-<short-name>.md` when documenting a lab investigation. Never include real credentials, tokens, or un-sanitized sensitive data.

---

- **Incident ID:** `INC-XXXX`
- **Detection Name:** `<Rule Name / Scenario>`
- **Severity:** `Low | Medium | High | Critical`
- **Timestamp (UTC):** `YYYY-MM-DDTHH:MM:SSZ`
- **Affected Endpoint:** `<WINDOWS_ENDPOINT_HOSTNAME>`

---

## Observed Activity

Summarize what triggered the alert and the initial scope of the activity.

## Relevant Logs

Include **sanitized** log excerpts (replace hostnames/IPs/usernames if sensitive):

```json
{
  "note": "Paste sanitized Wazuh alert JSON or Windows event excerpt here"
}
```

## Investigation Steps

1. Triage and initial validation of alert metadata.
2. Context gathering across surrounding Security, System, and FIM events.
3. Timeline reconstruction and correlation.

## Findings

Detail what actually occurred, root cause, and classification (`True Positive (Lab Simulation)` / `Benign True Positive` / `False Positive`).

## False-Positive Assessment

Explain whether the rule could fire on normal administrative/system activity and any tuning recommendations.

## Recommended Response

List containment, eradication, recovery, or rule-tuning actions appropriate for the scenario.

## Final Status

- **Status:** `Open | In Progress | Closed - Resolved | Closed - False Positive`
- **Analyst:** Aditya Pandey
