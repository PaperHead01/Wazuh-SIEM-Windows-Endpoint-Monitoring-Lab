# Evidence: Sample Logs (Planned)

> **Status:** PLANNED — No sample logs have been collected yet.

## Purpose

This directory will store **sanitized** JSON alert excerpts and Windows Event Log samples used for detection rule development and investigation write-ups.

## Sanitization Checklist

Before committing any log sample:
- [ ] Replace real hostnames, user accounts, and IP addresses with placeholders (e.g., `<WINDOWS_ENDPOINT_HOSTNAME>`, `<LAB_USER>`, `<WINDOWS_ENDPOINT_IP>`).
- [ ] Never commit raw `.evtx` files or unredacted `alerts.json` dumps.
