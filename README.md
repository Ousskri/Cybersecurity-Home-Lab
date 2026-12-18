# Cybersecurity Home Lab | Blue Team, Red Team, Purple Team & White Team
## Project Overview

This cybersecurity home lab is an ongoing hands-on project designed to develop practical skills in defensive security, offensive security, security analysis, penetration testing, threat detection, and incident response.

The environment combines centralized security monitoring with controlled security testing, providing a practical platform for understanding attacker techniques, identifying vulnerabilities, investigating security events, and evaluating defensive controls.

## Project Objectives

- Design and deploy a virtualized cybersecurity environment.
- Implement centralized security monitoring using SIEM and IDS technologies.
- Perform authorized penetration testing and vulnerability assessments.
- Analyze endpoint activity, security logs, and network traffic.
- Develop and validate custom detection rules.
- Investigate security incidents and potential false positives.
- Map observed security events to the MITRE ATT&CK framework.
- Practice incident response and remediation.
- Document technical procedures, findings, and lessons learned.
- Validate defensive controls through Purple Team exercises.
- Apply governance, risk management, and compliance principles.
- Provide reusable security configurations to support reproducibility.

## Technologies

| Technology | Purpose |
|---|---|
| Wazuh | SIEM and threat detection |
| Suricata | Network intrusion detection |
| Sysmon | Windows endpoint monitoring |
| VirtualBox | Virtualization |
| Ubuntu Server | Central security monitoring |
| Windows 10 | Endpoint security monitoring |
| Kali Linux | Offensive security testing |
| Metasploitable 2 | Intentionally vulnerable target |
| Nmap | Network reconnaissance |
| tcpdump | Network traffic analysis |
| MITRE ATT&CK | Adversary technique classification |
| Filebeat | Security alert forwarding |
| Chrony | Time synchronization |

## Lab Architecture

| Machine | Private IP | Role |
|---|---|---|
| Ubuntu SOC-Server | 10.10.10.30 | Central security monitoring |
| Kali Linux | 10.10.10.10 | Offensive security testing |
| Metasploitable 2 | 10.10.10.20 | Vulnerable target |
| Windows Host | 192.168.56.1 | Endpoint monitoring |

## Project Domains

### Blue Team — Defensive Security

- SIEM deployment and configuration
- Endpoint security monitoring
- Network intrusion detection
- File Integrity Monitoring
- Security alert analysis
- Custom detection rule development

### Red Team — Offensive Security

- Network reconnaissance
- Port scanning
- Service enumeration
- Vulnerability assessment
- Authorized penetration testing
- Controlled adversary simulations

### Purple Team — Attack and Defense

- Attack simulation and detection validation
- Correlation of endpoint and network events
- MITRE ATT&CK technique mapping
- Detection rule improvement
- Security control evaluation

### Security Analysis and Incident Response

- Security log analysis
- Network packet analysis
- False-positive investigation
- Threat hunting
- Incident investigation
- Containment and remediation
- Technical incident reporting

## Project Roadmap

| Phase | Status |
|---|---|
| Virtual infrastructure deployment | Completed |
| Wazuh SIEM deployment | Completed |
| Windows and Linux endpoint monitoring | Completed |
| Sysmon integration | Completed |
| Suricata IDS deployment | Completed |
| File Integrity Monitoring | Completed |
| Baseline detection engineering | Completed |
| Network reconnaissance | Completed |
| Vulnerability assessment | Completed |
| Penetration testing | Completed |
| Windows adversary simulation | Completed |
| Advanced threat hunting | Completed |
| Incident response exercises | Completed |

## Validated Security Tests

| Security Test | Result |
|---|---|
| Windows security event monitoring | Passed |
| Sysmon process monitoring | Passed |
| Linux authentication failure detection | Passed |
| File creation detection | Passed |
| File modification detection | Passed |
| File deletion detection | Passed |
| Custom FIM detection rules | Passed |
| Network reconnaissance detection | Passed |
| Suricata and Wazuh integration | Passed |
| Metasploitable syslog integration | Passed |
| Custom authentication correlation | Passed |
| Custom high-severity IDS detection | Passed |

## Project Documentation

| Section | Description |
|---|---|
| [Network Architecture](Architecture/README.md) | Network topology and infrastructure design |
| [Lab Setup](Lab-Setup/README.md) | Virtual machine and endpoint configuration |
| [Blue Team](Blue-Team/README.md) | Defensive security and centralized monitoring |
| [Detection Engineering](Blue-Team/Detection-Engineering.md) | Custom Wazuh rules and detection validation |
| [Red Team](Red-Team/README.md) | Offensive security and penetration testing |
| [Purple Team](Purple-Team/README.md) | Offensive and defensive security validation |
| [White Team](White-Team/README.md) | Governance, risk management, and security control assessment |
| [Security Analysis](Security-Analysis/README.md) | Alert investigations and troubleshooting |
| [Incident Response](Incident-Response/README.md) | Incident management and automated response |
| [Security Configurations](Configurations/README.md) | Downloadable Wazuh and Suricata configuration files |
## Downloadable Security Configurations

This project provides reusable security configuration
examples to support reproducibility and demonstrate
practical cybersecurity implementation.

| Configuration | Downloadable File |
|---|---|
| Custom Wazuh detection rules | [local_rules.xml](Configurations/Wazuh/local_rules.xml) |
| Legacy syslog integration | [wazuh-syslog.xml](Configurations/Wazuh/wazuh-syslog.xml) |
| Wazuh-Suricata integration | [wazuh-suricata.xml](Configurations/Wazuh/wazuh-suricata.xml) |
| File Integrity Monitoring | [wazuh-fim.xml](Configurations/Wazuh/wazuh-fim.xml) |
| Windows Sysmon integration | [wazuh-sysmon.xml](Configurations/Wazuh/wazuh-sysmon.xml) |
| Suricata network monitoring | [suricata.yaml](Configurations/Suricata/suricata.yaml) |

### Download Instructions

To download the entire project:

1. Click the green **Code** button.
2. Select **Download ZIP**.
3. Extract the archive.
4. Navigate to the **Configurations** directory.

Individual files can also be downloaded directly
from their respective GitHub file pages.

### Configuration Safety

All provided configurations are sanitized examples
intended for educational and authorized security testing.

Configuration excerpts must be reviewed, adapted,
and validated before deployment.

## Security and Ethics

All security exercises are restricted to personally owned or explicitly authorized systems. Penetration testing is conducted for educational purposes within controlled environments.

Destructive testing and actual exploitation are reserved for disposable virtual machines. Credentials, private keys, public IP addresses, and sensitive personal information must be excluded from public documentation. Private lab IP addresses are included for educational purposes and reproducibility.
## Author

**Oussama Krikrou**

Cybersecurity Professional | Software Developer

B.S. Cybersecurity and Information Assurance

CompTIA CySA+ | Security+ | PenTest+ | Network+

## Project Status

Ongoing — continuously expanding through practical cybersecurity exercises, security analysis, offensive security testing, and defensive security improvements.
