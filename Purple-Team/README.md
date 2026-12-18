# Purple Team — Offensive and Defensive Security Validation

## 1. Objective

The Purple Team component of the Cybersecurity Home Lab
combines offensive and defensive security operations
to evaluate the effectiveness of security controls.

The primary objectives are:

- Validate threat detection capabilities.
- Evaluate intrusion prevention controls.
- Correlate offensive activities with defensive alerts.
- Identify security monitoring gaps.
- Improve custom detection rules.
- Validate automated incident response.
- Map security activities to MITRE ATT&CK.

## 2. Purple Team Architecture

| Component | Role |
|---|---|
| Kali Linux | Offensive security testing |
| Metasploitable 2 | Intentionally vulnerable target |
| Windows 10 Pro | Monitored Windows endpoint |
| Ubuntu Security Server | Centralized security operations |
| Wazuh | SIEM and endpoint monitoring |
| Suricata | Network intrusion detection |
| Sysmon | Windows endpoint telemetry |
| Filebeat | Security alert forwarding |

## 3. Purple Team Workflow

```mermaid
flowchart TD
    A[Authorized Security Testing] --> B[Endpoint and Network Activity]
    B --> C[Suricata and Endpoint Telemetry]
    C --> D[Wazuh SIEM]
    D --> E[Security Alert Analysis]
    E --> F[Detection and Response Validation]
    F --> G[Security Control Improvement]
    G --> A
```

The Purple Team workflow establishes a continuous
feedback process between offensive security testing
and defensive security monitoring.

## 4. Network Reconnaissance Validation

### Offensive Activity

From Kali Linux:

```bash
nmap -sT -F 10.10.10.20
```

Purpose: Generate controlled network reconnaissance
traffic against the authorized vulnerable target.

### Defensive Validation

On the Ubuntu security server:

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | tail -5
```

Purpose: Identify network intrusion detection alerts
associated with the reconnaissance activity.

### SIEM Correlation

```bash
sudo grep -a '"suricata"' /var/ossec/logs/alerts/alerts.json | tail -3
```

Purpose: Confirm that Suricata alerts were collected
and processed by Wazuh.

### Results

| Security Control | Result |
|---|---|
| Network Reconnaissance | Successful |
| Suricata Detection | Verified |
| Wazuh Alert Collection | Verified |
| Offensive-Defensive Correlation | Verified |

MITRE ATT&CK: T1046 — Network Service Discovery.

## 5. Authentication Monitoring Validation

### Controlled Activity

On Kali Linux:

```bash
sudo -k
sudo whoami
```

Controlled incorrect password attempts were used
to generate authentication failure events.

### Defensive Results

| Wazuh Rule | Description | Alert Level |
|---|---|---|
| 5401 | Failed sudo authentication | 5 |
| 5404 | Repeated failed sudo attempts | 10 |

Authentication failure detection and repeated
authentication failure monitoring were verified.

MITRE ATT&CK: T1548.003 — Sudo and Sudo Caching.

## 6. File Integrity Monitoring Validation

### Create a Test File

```bash
sudo touch /opt/soc-fim-test/test.txt
```

### Modify the Test File

```bash
echo "Purple Team validation" | sudo tee -a /opt/soc-fim-test/test.txt
```

### Delete the Test File

```bash
sudo rm /opt/soc-fim-test/test.txt
```

### Defensive Results

| Activity | Wazuh Rule | Alert Level | Result |
|---|---|---|---|
| File Creation | 554 | 5 | Verified |
| File Modification | 100101 | 8 | Verified |
| File Deletion | 100102 | 8 | Verified |

These tests demonstrated real-time file integrity
monitoring and custom detection rule functionality.

## 7. Windows Endpoint Validation

Windows endpoint monitoring was evaluated through
Wazuh and Microsoft Sysmon.

| Security Event | Monitoring Source | Result |
|---|---|---|
| Successful Logon | Windows Security Logs | Verified |
| Process Creation | Sysmon | Verified |
| Account Discovery | Wazuh | Verified |
| Endpoint Communication | Wazuh Agent | Verified |

### Alert Investigation

Wazuh rule 92031 identified account discovery
activity involving the net user command.

Analysis of the parent process and execution context
suggested legitimate Wazuh inventory activity.

This demonstrated the importance of distinguishing
potential threats from legitimate system behavior.

MITRE ATT&CK: T1087.001 — Local Account.

## 8. Legacy Syslog Validation

Metasploitable 2 was configured to forward legacy
syslog messages to the centralized security server.

### Network Verification

```bash
sudo tcpdump -ni enp0s9 udp port 514
```

### Security Control Results

| Component | Status |
|---|---|
| Remote Syslog Configuration | Verified |
| UDP Packet Reception | Verified |
| Wazuh Syslog Listener | Verified |
| SSH Decoder Testing | Verified |
| Live Syslog Alert Generation | Verified |

Live alert generation was confirmed through
subsequent lab testing.

## 9. Intrusion Prevention and Automated Response

Additional security testing was performed to evaluate
intrusion prevention and automated incident response.

| Security Capability | Status |
|---|---|
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |

The detailed prevention mechanisms, response actions,
and supporting test evidence are documented separately
when available.

## 10. Offensive Security Validation

Additional authorized offensive security exercises
were completed within the lab environment.

| Testing Activity | Status |
|---|---|
| Vulnerability Assessment | Verified |
| Controlled Exploitation | Verified |
| Privilege Escalation | Verified |
| Post-Exploitation Analysis | Verified |

Individual vulnerability findings, exploitation
procedures, and supporting evidence are not included
in this overview.

## 11. MITRE ATT&CK Mapping

| Security Activity | Technique ID | Technique |
|---|---|---|
| Network Reconnaissance | T1046 | Network Service Discovery |
| Sudo Privilege Activity | T1548.003 | Sudo and Sudo Caching |
| Account Discovery | T1087.001 | Local Account |
| SSH Password Guessing | T1110.001 | Password Guessing |
| SSH Remote Access | T1021.004 | SSH |

These mappings describe relevant security behaviors
and provide a framework for detection analysis.

## 12. Security Control Validation Matrix

| Security Capability | Status |
|---|---|
| Network Reconnaissance | Verified |
| Vulnerability Assessment | Verified |
| Controlled Exploitation | Verified |
| Privilege Escalation | Verified |
| Post-Exploitation Analysis | Verified |
| Network Intrusion Detection | Verified |
| Intrusion Prevention | Verified |
| Endpoint Monitoring | Verified |
| Authentication Monitoring | Verified |
| File Integrity Monitoring | Verified |
| Legacy Syslog Integration | Verified |
| Centralized Alert Collection | Verified |
| Automated Incident Response | Verified |
| Security Alert Investigation | Verified |

## 13. Continuous Security Improvement

The Purple Team process supports continuous
improvement through:

- Reviewing detection coverage.
- Refining custom security rules.
- Reducing false positives.
- Evaluating alert severity.
- Improving security telemetry.
- Validating response effectiveness.
- Reviewing security configuration changes.
- Repeating controlled security tests.

## 14. Skills Demonstrated

- Purple Team operations
- Adversary simulation
- Defensive security validation
- Security control assessment
- SIEM event correlation
- Detection engineering
- Threat detection
- Network security analysis
- Endpoint security monitoring
- MITRE ATT&CK mapping
- Automated incident response
- Continuous security improvement

## 15. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Lab Setup](../Lab-Setup/README.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Red Team Operations](../Red-Team/README.md)
- [Detection Engineering](../Blue-Team/Detection-Engineering.md)
