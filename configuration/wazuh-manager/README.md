# Wazuh Manager Configuration (Planned)

> **Status:** PLANNED — No Wazuh Manager configuration has been deployed or exported yet.

## Purpose

This directory will store **sanitized** configuration references and snippets from the Wazuh Manager (`/var/ossec/etc/ossec.conf`) once deployed on the Ubuntu server.

## Planned Configuration Areas

- **Agent Communication (`<remote>`):** Secure TCP communication on port `1514`.
- **Agent Enrollment (`<auth>`):** Controlled registration on port `1515` within the lab subnet.
- **Ruleset & Decoders:** Integration of custom XML rules stored in `local_rules.xml`.
- **Alerting Thresholds:** Baseline `log_alert_level` and `email_alert_level` tuning.

## Sanitization Reminder

Before committing any configuration file here:
- Replace all IP addresses with `<WAZUH_MANAGER_IP>` or `<LAB_SUBNET>`.
- Strip any enrollment passwords, API tokens, or certificates.
