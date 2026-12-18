# Security Analysis — Alert Investigation and Troubleshooting

## 1. Objective

Perform security event analysis, investigate suspicious
activity, identify monitoring issues, and evaluate
security control effectiveness within the Cybersecurity
Home Lab.

## 2. Analysis Methodology

The security analysis process includes:

1. Identify the security alert.
2. Determine the affected asset.
3. Examine the original event.
4. Review the detection rule and severity.
5. Analyze execution and network context.
6. Correlate related security events.
7. Determine potential security impact.
8. Classify the activity.
9. Recommend corrective actions.
10. Document findings.

## 3. Investigation 001 — Windows Account Discovery

### Alert Details

| Parameter | Value |
|---|---|
| Endpoint | My-Windows-PC |
| Wazuh Agent ID | 001 |
| Wazuh Rule ID | 92031 |
| Command | net user |
| Parent Process | wazuh-agent.exe |
| Execution Account | SYSTEM |
| MITRE ATT&CK | T1087.001 |
| Technique | Local Account Discovery |

### Investigation

The alert identified Windows account enumeration
activity.

Account discovery can be associated with malicious
reconnaissance, but it can also occur during
legitimate administrative operations.

Process ancestry, command-line arguments, and
execution context were reviewed.

The parent process was identified as the Wazuh
agent, suggesting legitimate inventory collection.

### Classification

Likely benign administrative activity.

### Recommendation

- Review process ancestry before escalating alerts.
- Correlate account discovery with other activity.
- Avoid suppressing discovery alerts globally.
- Consider narrowly scoped detection tuning when
  legitimate activity is consistently confirmed.

## 4. Investigation 002 — Repeated Sudo Authentication Failures

### Alert Details

| Parameter | Value |
|---|---|
| Endpoint | Kali-Linux |
| Agent ID | 002 |
| Initial Rule | 5401 |
| Initial Alert Level | 5 |
| Correlation Rule | 5404 |
| Correlation Alert Level | 10 |
| MITRE ATT&CK | T1548.003 |

### Investigation

Controlled incorrect sudo password attempts
generated authentication failure events.

Wazuh detected individual authentication failures
and repeated failed authentication attempts.

### Security Impact

Repeated authentication failures may indicate:

- Unauthorized privilege escalation attempts.
- Password guessing.
- Incorrect administrative credentials.
- Legitimate user authentication errors.

### Classification

Expected security alert generated during
authorized testing.

### Result

Authentication monitoring was successfully verified.

## 5. Investigation 003 — File Integrity Monitoring

### Monitored Directory

```text
/opt/soc-fim-test/
```

### Observed Security Events

| Activity | Rule ID | Alert Level |
|---|---|---|
| File Creation | 554 | 5 |
| File Modification | 100101 | 8 |
| File Deletion | 100102 | 8 |

### Investigation

Controlled file creation, modification, and deletion
activities were performed on Kali Linux.

Wazuh generated corresponding security alerts
through real-time file integrity monitoring.

### Security Impact

Unexpected file changes may indicate:

- Unauthorized configuration modification.
- Malware activity.
- Persistence mechanisms.
- Accidental administrative changes.
- Destruction of security-relevant information.

### Classification

Expected security alerts generated during
authorized testing.

### Result

Real-time file integrity monitoring and custom
file modification and deletion rules were verified.

## 6. Investigation 004 — Network Reconnaissance

### Network Activity

| Parameter | Value |
|---|---|
| Source | 10.10.10.10 |
| Destination | 10.10.10.20 |
| Source System | Kali Linux |
| Destination System | Metasploitable 2 |
| Detection Technology | Suricata |
| MITRE ATT&CK | T1046 |

### Observed Detection Signatures

| Signature | Severity |
|---|---|
| GPL ICMP PING *NIX | 3 |
| Suspicious inbound MySQL connection | 2 |
| Suspicious inbound PostgreSQL connection | 2 |
| Suspicious inbound MSSQL connection | 2 |

### Inspect Network Security Events

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | tail -5
```

Purpose: Review recent network intrusion alerts.

### Correlate With Wazuh

```bash
sudo grep -a '"suricata"' /var/ossec/logs/alerts/alerts.json | tail -3
```

Purpose: Verify centralized security alert collection.

### Classification

Authorized network reconnaissance.

### Result

Network intrusion detection and centralized
alert collection were successfully verified.

## 7. Investigation 005 — Legacy Syslog Integration

### Initial Issue

Metasploitable 2 successfully transmitted UDP
syslog packets to the security server.

However, the initial legacy syslog messages did
not generate the expected Wazuh SSH alerts.

### Verify Network Traffic

```bash
sudo tcpdump -ni enp0s9 udp port 514
```

Purpose: Determine whether syslog packets reach
the security server.

### Verify Listening Port

```bash
sudo ss -lunp | grep ':514'
```

Purpose: Confirm that Wazuh is listening for
incoming syslog messages.

### Test Wazuh Decoders

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Purpose: Evaluate log formatting, decoder matching,
and security rule evaluation.

### Initial Findings

- Network packet reception was successful.
- Wazuh was listening on UDP port 514.
- Legacy messages lacked the expected syslog header.
- Properly formatted synthetic SSH events matched
  Wazuh rule 5710.

### Final Status

Live syslog alert generation was subsequently
verified through additional lab testing.

## 8. Investigation 006 — Time Synchronization

### Issue

Time synchronization discrepancies were observed
within the Ubuntu security server.

Accurate timestamps are essential for security
event correlation and incident investigation.

### Inspect Time Configuration

```bash
timedatectl
```

Purpose: Review system time, timezone, and
synchronization status.

### Inspect Chrony Synchronization

```bash
chronyc tracking
```

Purpose: Review clock synchronization information.

### Correct System Time

```bash
sudo chronyc makestep
```

Purpose: Apply an immediate clock correction.

### Verify Chrony Service

```bash
systemctl is-active chrony
```

### Findings

Physical host sleep and virtual machine interruptions
were identified as possible contributing factors.

The underlying cause was not conclusively established.

UTC and local timezone differences were also
considered during timestamp analysis.

### Result

System time synchronization was successfully restored.

## 9. Investigation 007 — Security Service Availability

### Verify Security Services

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat suricata chrony
```

### Verify Endpoint Communication

```bash
sudo /var/ossec/bin/agent_control -l
```

### Verify Indexer Connectivity

```bash
sudo filebeat test output
```

### Observed Results

| Component | Result |
|---|---|
| Wazuh Manager | Active |
| Wazuh Indexer | Active |
| Wazuh Dashboard | Active |
| Filebeat | Active |
| Suricata | Active |
| Chrony | Active |
| Windows Agent | Active |
| Kali Linux Agent | Active |
| Filebeat TLS Connectivity | Successful |

Suricata was initially activating during the final
service check and was subsequently confirmed active.

## 10. Security Findings and Recommendations

| Finding | Recommendation |
|---|---|
| Legacy syslog compatibility | Maintain validated log formatting |
| Legitimate account discovery alerts | Review context before escalation |
| Repeated authentication failures | Monitor and correlate related events |
| Unauthorized file change risks | Maintain real-time integrity monitoring |
| Host sleep interruptions | Maintain lab availability during testing |
| Time synchronization discrepancies | Monitor Chrony synchronization |
| Sensitive administrative credentials | Rotate and protect credentials |
| Intentionally vulnerable systems | Maintain strict network isolation |
| Security software vulnerabilities | Apply appropriate security updates |
| Detection coverage gaps | Continuously evaluate and refine rules |

## 11. Security Validation Summary

| Capability | Status |
|---|---|
| Security Alert Investigation | Verified |
| Authentication Analysis | Verified |
| File Integrity Analysis | Verified |
| Network Traffic Analysis | Verified |
| Legacy Syslog Integration | Verified |
| Time Synchronization | Verified |
| Security Service Availability | Verified |
| Vulnerability Assessment | Verified |
| Intrusion Detection | Verified |
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |
| Controlled Exploitation | Verified |
| Privilege Escalation Testing | Verified |
| Post-Exploitation Analysis | Verified |

Additional testing was completed and confirmed by
the lab operator. Detailed evidence for individual
tests is recorded separately when available.

## 12. Skills Demonstrated

- Security alert triage
- Security event correlation
- Threat detection and investigation
- False positive analysis
- Process ancestry analysis
- Network traffic analysis
- Authentication log analysis
- File integrity analysis
- Security infrastructure troubleshooting
- Root cause analysis
- Security risk identification
- Remediation recommendations
- MITRE ATT&CK analysis
- Security control validation

## 13. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Detection Engineering](../Blue-Team/Detection-Engineering.md)
- [Red Team Operations](../Red-Team/README.md)
- [Purple Team Operations](../Purple-Team/README.md)
