# Incident Response — Security Incident Management

## 1. Objective

The Incident Response component of the Cybersecurity
Home Lab focuses on identifying, investigating,
containing, and responding to security incidents
within an authorized testing environment.

Primary objectives:

- Security alert identification and triage
- Incident classification
- Security event correlation
- Threat containment
- Automated security response
- Evidence collection
- System recovery
- Post-incident analysis
- Continuous security improvement

## 2. Incident Response Infrastructure

| Technology | Incident Response Function |
|---|---|
| Wazuh | Alert detection and automated response |
| Suricata | Network threat detection |
| Sysmon | Windows endpoint investigation |
| Wazuh Dashboard | Security alert investigation |
| Wazuh Indexer | Security event storage |
| Filebeat | Security alert forwarding |
| tcpdump | Network evidence collection |
| Chrony | Accurate event timestamps |
| VirtualBox | Virtual machine recovery and isolation |

## 3. Incident Response Lifecycle

The lab uses a traditional incident response
lifecycle consisting of six phases.

### Phase 1 — Preparation

- Configure centralized security monitoring.
- Establish endpoint and network visibility.
- Develop custom detection rules.
- Maintain secure administrative access.
- Establish incident response procedures.
- Maintain virtual machine recovery options.

### Phase 2 — Identification

- Review security alerts.
- Identify affected systems.
- Analyze original security events.
- Determine incident severity.
- Correlate endpoint and network telemetry.
- Distinguish legitimate activity from threats.

### Phase 3 — Containment

- Restrict malicious network activity.
- Isolate affected systems when necessary.
- Prevent further unauthorized access.
- Preserve relevant security evidence.
- Evaluate automated response actions.

### Phase 4 — Eradication

- Identify the underlying security issue.
- Remove confirmed malicious artifacts.
- Correct vulnerable configurations.
- Address compromised credentials.
- Apply appropriate security updates.

### Phase 5 — Recovery

- Restore affected systems.
- Verify security service availability.
- Confirm endpoint communication.
- Validate normal system operation.
- Continue monitoring for recurring activity.

### Phase 6 — Lessons Learned

- Document incident findings.
- Evaluate detection effectiveness.
- Review response actions.
- Identify security monitoring gaps.
- Improve detection rules and procedures.

## 4. Incident Severity Classification

The following classification model is used as
a proposed incident triage framework.

| Severity | Description | Response Priority |
|---|---|---|
| Critical | Confirmed compromise or major impact | Immediate |
| High | Significant threat or unauthorized activity | Urgent |
| Medium | Suspicious activity requiring investigation | Elevated |
| Low | Limited-risk security activity | Routine |
| Informational | Expected or legitimate activity | Review |

Incident severity should consider business impact,
asset criticality, event context, and confidence.

A Wazuh alert level alone does not determine
the final incident severity.

## 5. Case Study 001 — Repeated Authentication Failures

### Incident Details

| Parameter | Value |
|---|---|
| Endpoint | Kali-Linux |
| Agent ID | 002 |
| Detection Rule | 5401 |
| Correlation Rule | 5404 |
| Correlation Alert Level | 10 |
| MITRE ATT&CK | T1548.003 |

### Identification

Repeated failed sudo authentication attempts
generated security alerts in Wazuh.

### Investigation

The authentication events were reviewed to identify
the affected endpoint and detection rules.

The activity was associated with authorized
security validation.

### Classification

Controlled security exercise.

### Recommended Response for Unauthorized Activity

- Investigate the affected user account.
- Review authentication history.
- Examine associated process activity.
- Restrict compromised accounts when appropriate.
- Review privileged access permissions.
- Monitor for additional suspicious activity.

### Outcome

Authentication failure detection and event
correlation were successfully verified.

## 6. Case Study 002 — File Integrity Monitoring

### Incident Details

| Parameter | Value |
|---|---|
| Endpoint | Kali-Linux |
| Monitored Directory | /opt/soc-fim-test/ |
| File Creation Rule | 554 |
| File Modification Rule | 100101 |
| File Deletion Rule | 100102 |

### Identification

Wazuh generated security alerts when monitored
files were created, modified, and deleted.

### Investigation

The affected file path, event type, detection rule,
and monitoring mode were reviewed.

### Classification

Authorized file integrity monitoring exercise.

### Recommended Response for Unauthorized Changes

- Identify the affected file.
- Review associated user and process activity.
- Compare the file with a trusted baseline.
- Preserve relevant evidence.
- Restore the original file when appropriate.
- Investigate potential persistence mechanisms.

### Outcome

Real-time file integrity monitoring and custom
detection rules were successfully verified.

## 7. Case Study 003 — Network Reconnaissance

### Incident Details

| Parameter | Value |
|---|---|
| Source | 10.10.10.10 |
| Destination | 10.10.10.20 |
| Detection Technology | Suricata |
| Wazuh Rule | 86601 |
| MITRE ATT&CK | T1046 |

### Identification

Suricata detected network reconnaissance activity
originating from Kali Linux.

### Investigation

Network alerts were reviewed to identify source
and destination addresses, destination ports,
and detection signatures.

Corresponding alerts were collected by Wazuh.

### Classification

Authorized offensive security exercise.

### Recommended Response for Unauthorized Scanning

- Identify the originating system.
- Review network connection history.
- Determine whether scanning is authorized.
- Evaluate affected network services.
- Apply appropriate network restrictions.
- Monitor for subsequent suspicious activity.

### Outcome

Network intrusion detection and centralized
security alert collection were verified.

## 8. Case Study 004 — Windows Account Discovery

### Incident Details

| Parameter | Value |
|---|---|
| Endpoint | My-Windows-PC |
| Wazuh Rule | 92031 |
| Command | net user |
| Parent Process | wazuh-agent.exe |
| Execution Context | SYSTEM |
| MITRE ATT&CK | T1087.001 |

### Identification

Wazuh detected Windows account discovery activity.

### Investigation

Process ancestry, command-line information,
and execution context were examined.

The parent process suggested legitimate Wazuh
inventory collection.

### Classification

Likely benign administrative activity.

### Response Decision

Containment was not indicated based on the
available investigation context.

Additional suspicious activity would require
further investigation.

### Outcome

The investigation demonstrated the importance of
contextual analysis before initiating containment
or automated response actions.

## 9. Automated Incident Response

Wazuh Active Response provides a mechanism for
executing predefined response actions when
configured detection conditions are satisfied.

Potential response capabilities include:

- Temporary network access restrictions.
- Blocking identified malicious source addresses.
- Executing predefined response scripts.
- Applying endpoint security actions.
- Recording automated response activity.

### Response Validation

| Capability | Status |
|---|---|
| Automated Incident Response | Verified |
| Intrusion Prevention | Verified |
| Security Alert Generation | Verified |
| Security Event Collection | Verified |

Automated response and intrusion prevention were
confirmed through additional testing by the
lab operator.

Specific response scripts, blocking durations,
triggering rules, and execution evidence should
be recorded in individual test records.

### Inspect Active Response Configuration

On the Ubuntu security server:

```bash
sudo grep -A 15 '<active-response>' /var/ossec/etc/ossec.conf
```

Purpose: Review potential Active Response
configuration blocks.

Commented configuration examples do not indicate
that an automated response is enabled.

### Inspect Active Response Logs

```bash
sudo tail -30 /var/ossec/logs/active-responses.log
```

Purpose: Review locally recorded response activity,
when the log exists.

Endpoint-executed responses may require inspection
of the corresponding endpoint logs.

These commands provide reproducible verification
procedures for response configuration and execution.

## 10. Security Evidence Collection

### Review Wazuh Alerts

```bash
sudo tail -20 /var/ossec/logs/alerts/alerts.json
```

Purpose: Examine recently generated security alerts.

### Review Suricata Alerts

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | tail -10
```

Purpose: Collect network intrusion detection evidence.

### Review Wazuh Manager Logs

```bash
sudo tail -50 /var/ossec/logs/ossec.log
```

Purpose: Investigate monitoring and configuration issues.

### Review Windows Security Events

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

Purpose: Examine recent Windows security activity.

### Review Sysmon Events

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 20
```

Purpose: Investigate endpoint process activity.

### Evidence Integrity

For an exported evidence file, calculate a SHA-256 hash:

```bash
sha256sum evidence.json
```

Purpose: Establish an integrity reference for
collected evidence.

The evidence filename is an example and should
be replaced with the actual exported file.

Evidence should be preserved before remediation
or destructive system changes.

## 11. Recovery and Service Verification

Following remediation or infrastructure recovery,
the following commands can verify service health.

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

### Verify Time Synchronization

```bash
timedatectl
```

### Infrastructure Validation Results

| Component | Status |
|---|---|
| Wazuh Manager | Verified |
| Wazuh Indexer | Verified |
| Wazuh Dashboard | Verified |
| Filebeat Connectivity | Verified |
| Suricata | Verified |
| Chrony | Verified |
| Windows Agent Communication | Verified |
| Kali Linux Agent Communication | Verified |

These checks were successfully performed during
infrastructure validation.

## 12. Incident Documentation Template

| Field | Description |
|---|---|
| Incident ID | Unique incident identifier |
| Detection Time | Initial alert timestamp |
| Affected Asset | System involved |
| Alert Rule | Associated detection rule |
| Severity | Assigned incident severity |
| Description | Summary of security activity |
| Evidence | Relevant logs and screenshots |
| MITRE ATT&CK | Associated technique |
| Classification | Confirmed threat, benign, or exercise |
| Containment | Actions taken to limit impact |
| Eradication | Actions taken to remove the threat |
| Recovery | System restoration and validation |
| Lessons Learned | Recommended improvements |
| Status | Open, investigating, or closed |

## 13. Incident Response Validation Summary

| Security Capability | Status |
|---|---|
| Security Alert Identification | Verified |
| Alert Triage | Verified |
| Security Event Correlation | Verified |
| Authentication Investigation | Verified |
| File Integrity Investigation | Verified |
| Network Threat Investigation | Verified |
| Benign Activity Analysis | Verified |
| Intrusion Detection | Verified |
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |
| Infrastructure Health Verification | Verified |
| Incident Documentation Framework | Completed |

## 14. Skills Demonstrated

- Incident response methodology
- Security incident management
- Security alert triage
- Threat investigation
- Security event correlation
- Automated security response
- Intrusion prevention
- Evidence collection procedures
- False positive analysis
- Endpoint investigation
- Network security analysis
- Security infrastructure recovery
- Incident reporting
- MITRE ATT&CK analysis

## 15. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Detection Engineering](../Blue-Team/Detection-Engineering.md)
- [Red Team Operations](../Red-Team/README.md)
- [Purple Team Operations](../Purple-Team/README.md)
- [Security Analysis](../Security-Analysis/README.md)
