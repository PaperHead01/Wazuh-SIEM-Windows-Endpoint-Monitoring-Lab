# Contributing Guidelines

This repository is a personal Security Operations (SOC) learning lab maintained by Aditya Pandey. While primarily structured as a portfolio and study project, constructive feedback, detection rule suggestions, and documentation improvements are welcome.

## Standards for Contributions

1. **Authorized Defensive Scope Only:** All configurations, test cases, and scripts must strictly support defensive monitoring and authorized lab testing.
2. **Sanitization First:** Never include real credentials, API keys, tokens, public/private IP addresses from production networks, or un-sanitized endpoint logs. Use clearly labeled placeholders (e.g., `<WAZUH_MANAGER_IP>`).
3. **Honest Status Tracking:** Do not mark any deployment step, detection rule, or test case as verified or completed unless it has been tested and supported by sanitized evidence.
4. **Modular Documentation:** Keep documentation concise, structured, and aligned with the existing directory layout.
