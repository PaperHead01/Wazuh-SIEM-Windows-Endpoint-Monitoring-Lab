# Windows Wazuh Agent Configuration (Planned)

> **Status:** PLANNED — Agent is not installed yet. The snippet below is an unverified planning template with placeholders.

## Purpose

This directory documents the planned Windows Wazuh Agent configuration (`C:\Program Files (x86)\ossec-agent\ossec.conf`) used to collect Windows Event Logs and monitor file integrity.

## Planned Configuration Template (Placeholder)

```xml
<!-- TEMPLATE ONLY — NOT DEPLOYED OR VERIFIED -->
<ossec_config>
  <client>
    <server>
      <!-- Replace with isolated lab Wazuh Manager IP -->
      <address>&lt;WAZUH_MANAGER_IP&gt;</address>
      <port>1514</port>
      <protocol>tcp</protocol>
    </server>
  </client>

  <!-- Collect Windows Security Event Log (e.g., 4624, 4625) -->
  <localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
  </localfile>

  <!-- Collect Windows System Event Log (e.g., 7045) -->
  <localfile>
    <location>System</location>
    <log_format>eventchannel</log_format>
  </localfile>

  <!-- Planned File Integrity Monitoring (Syscheck) target -->
  <syscheck>
    <disabled>no</disabled>
    <directories check_all="yes" realtime="yes">C:\Lab-Monitor</directories>
  </syscheck>
</ossec_config>
```

## Next Steps

- Validate exact XML schema against the installed Wazuh Agent version during deployment.
- Update this directory with sanitized working excerpts after connectivity is verified.
