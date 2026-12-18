# Security Configuration Files

## Overview

This directory contains reusable security configuration
examples from the Cybersecurity Home Lab.

These configurations demonstrate centralized security
monitoring, custom detection engineering, endpoint
monitoring, and network intrusion detection.

## Available Configurations

| Configuration | Purpose |
|---|---|
| [Custom Wazuh Rules](Wazuh/local_rules.xml) | Custom security detection rules |
| [Syslog Integration](Wazuh/wazuh-syslog.xml) | Legacy Linux log collection |
| [Suricata Integration](Wazuh/wazuh-suricata.xml) | Network security event collection |
| [File Integrity Monitoring](Wazuh/wazuh-fim.xml) | Real-time file monitoring |
| [Sysmon Integration](Wazuh/wazuh-sysmon.xml) | Windows endpoint telemetry |
| [Suricata Configuration](Suricata/suricata.yaml) | Network intrusion detection settings |

## Technologies

- Wazuh 4.14.11
- Suricata 8.0.3
- Microsoft Sysmon
- Ubuntu Linux
- Kali Linux
- Windows 10 Pro
- Metasploitable 2

## Download Instructions

To download all project configurations:

1. Navigate to the repository homepage.
2. Click the green Code button.
3. Select Download ZIP.
4. Extract the downloaded archive.
5. Navigate to the Configurations directory.

Individual configuration files can also be downloaded
directly from GitHub.

## Configuration Usage

These files contain sanitized configuration excerpts
intended for educational and authorized security testing.

Before applying any configuration:

1. Back up existing configuration files.
2. Review network addresses and interface names.
3. Adapt settings to the target environment.
4. Merge configuration excerpts into existing files.
5. Validate configuration syntax.
6. Restart the relevant services.
7. Verify operational status.

## Security Notice

These configuration files do not intentionally contain
passwords, private keys, enrollment credentials,
or authentication tokens.

Partial configuration files must not be used to
replace complete application configuration files.

## Disclaimer

These configurations are intended for educational
purposes and authorized cybersecurity testing.

## Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Lab Setup](../Lab-Setup/README.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Detection Engineering](../Blue-Team/Detection-Engineering.md)
- [White Team Governance](../White-Team/README.md)
