# White Team — Security Governance and Exercise Oversight

## 1. Objective

The White Team component of the Cybersecurity Home Lab
establishes governance, testing boundaries, security
exercise oversight, and evaluation criteria.

The objectives include:

- Security governance
- Rules of engagement
- Risk management
- Ethical security testing
- Security control assessment
- Exercise coordination
- Evidence integrity
- Performance evaluation
- Continuous security improvement

## 2. White Team Responsibilities

| Responsibility | Description |
|---|---|
| Governance | Establish security policies and testing requirements |
| Authorization | Define permitted security testing activities |
| Risk Management | Identify and evaluate testing risks |
| Exercise Oversight | Coordinate offensive and defensive activities |
| Safety | Prevent unintended damage and unauthorized access |
| Evaluation | Assess security control effectiveness |
| Reporting | Document findings and recommendations |
| Compliance | Promote ethical and responsible security practices |

## 3. Authorized Testing Scope

| Asset | IP Address | Authorized Activity |
|---|---|---|
| Kali Linux | 10.10.10.10 | Offensive security testing |
| Metasploitable 2 | 10.10.10.20 | Controlled vulnerability testing |
| Ubuntu Security Server | 10.10.10.30 | Security monitoring and validation |
| Windows Endpoint | 192.168.56.1 | Non-destructive endpoint security testing |

The internal testing network is 10.10.10.0/24.

The VirtualBox internal network is named soclab.

The physical Windows host must not be subjected
to destructive security testing.

## 4. Rules of Engagement

- Perform testing only against authorized assets.
- Verify network isolation before offensive exercises.
- Do not target external or unauthorized systems.
- Protect administrative credentials.
- Avoid unnecessary disruption of security services.
- Maintain recovery options for vulnerable systems.
- Stop testing if unintended consequences occur.
- Document security findings accurately.
- Protect sensitive information before publication.

## 5. Risk Assessment

The following qualitative risk assessment identifies
potential risks associated with the lab environment.

| Risk | Likelihood | Impact | Risk Level | Mitigation |
|---|---|---|---|---|
| Vulnerable VM exposed externally | Medium | High | High | Network isolation |
| Administrative credential exposure | Medium | High | High | Credential protection and rotation |
| Accidental physical host compromise | Low | High | High | Restrict destructive testing |
| Security monitoring interruption | Medium | Medium | Medium | Service health verification |
| Time synchronization failure | Medium | Medium | Medium | Chrony monitoring |
| Virtual machine data loss | Low | High | High | Snapshots and backups |
| False positive security alerts | Medium | Medium | Medium | Contextual alert analysis |
| Unauthorized network scanning | Low | High | High | Defined testing boundaries |
| Sensitive information disclosure | Medium | High | High | Repository security review |

These ratings are qualitative estimates for lab
governance rather than measured probabilities.

## 6. Security Control Assessment

| Security Control | Technology | Validation Status |
|---|---|---|
| Centralized Monitoring | Wazuh | Verified |
| Network Intrusion Detection | Suricata | Verified |
| Intrusion Prevention | Lab prevention controls | Verified |
| Endpoint Monitoring | Wazuh Agent | Verified |
| Process Monitoring | Sysmon | Verified |
| File Integrity Monitoring | Wazuh FIM | Verified |
| Authentication Monitoring | Wazuh | Verified |
| Automated Incident Response | Lab response controls | Verified |
| Time Synchronization | Chrony | Verified |
| Log Forwarding | Filebeat and Syslog | Verified |
| Vulnerability Assessment | Offensive security testing | Verified |
| Controlled Exploitation | Authorized lab testing | Verified |
| Privilege Escalation | Authorized lab testing | Verified |
| Post-Exploitation Analysis | Authorized lab testing | Verified |

Validation statuses reflect testing confirmed
by the lab operator.

## 7. Security Framework Alignment

The lab incorporates concepts from recognized
cybersecurity frameworks.

### NIST Cybersecurity Framework 2.0

| Function | Lab Application |
|---|---|
| Govern | Policies, testing boundaries, and risk management |
| Identify | Asset identification and vulnerability assessment |
| Protect | Access controls and network isolation |
| Detect | Wazuh, Suricata, and Sysmon monitoring |
| Respond | Alert investigation and automated response |
| Recover | System restoration and service verification |

### NIST SP 800-53

| Control Family | Lab Application |
|---|---|
| AC - Access Control | Administrative access management |
| AU - Audit and Accountability | Centralized security logging |
| CA - Assessment, Authorization, and Monitoring | Security control validation |
| CM - Configuration Management | Security configuration documentation |
| IR - Incident Response | Security incident management |
| RA - Risk Assessment | Vulnerability and risk identification |
| SC - System and Communications Protection | Network security |
| SI - System and Information Integrity | Threat detection and file integrity |

### MITRE ATT&CK

MITRE ATT&CK provides a structured framework for
classifying adversary behaviors and evaluating
security detection coverage.

Framework alignment is educational and does not
represent formal certification or compliance.

## 8. Exercise Evaluation Criteria

| Metric | Evaluation Objective |
|---|---|
| Detection Coverage | Determine whether tested behaviors generate alerts |
| Detection Accuracy | Evaluate correct identification of security activity |
| False Positive Rate | Evaluate unnecessary security alerts |
| Mean Time to Detect | Measure time between activity and detection |
| Mean Time to Respond | Measure time between detection and response |
| Response Effectiveness | Evaluate containment and prevention outcomes |
| Recovery Effectiveness | Evaluate restoration of normal operations |

These metrics establish an evaluation framework.

Numerical performance measurements are not reported
without supporting measurement data.

## 9. Team Coordination

| Team | Function |
|---|---|
| Red Team | Perform authorized offensive security exercises |
| Blue Team | Detect, investigate, and respond to security activity |
| Purple Team | Correlate offensive and defensive results |
| White Team | Establish governance and evaluate exercises |

In this personal home lab, these roles are performed
by a single lab operator rather than separate teams.

## 10. Documentation and Evidence Integrity

- Record actual configurations and testing results.
- Distinguish observed results from recommendations.
- Maintain accurate security event descriptions.
- Protect confidential information.
- Avoid unsupported vulnerability or compliance claims.
- Maintain consistent documentation across all sections.

## 11. Continuous Improvement

The White Team governance process supports:

- Periodic security risk assessments.
- Security control reassessment.
- Detection coverage improvement.
- Incident response procedure refinement.
- Review of security testing boundaries.
- Security configuration reviews.
- Documentation maintenance.
- Lessons learned from security exercises.

## 12. Skills Demonstrated

- Cybersecurity governance
- Governance, Risk, and Compliance (GRC)
- Security risk assessment
- Security control assessment
- Rules of engagement development
- Security exercise planning
- Ethical security testing
- NIST Cybersecurity Framework alignment
- NIST SP 800-53 control mapping
- MITRE ATT&CK analysis
- Security policy development
- Security documentation
- Continuous security improvement

## 13. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Lab Setup](../Lab-Setup/README.md)
- [Red Team Operations](../Red-Team/README.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Purple Team Operations](../Purple-Team/README.md)
- [Security Analysis](../Security-Analysis/README.md)
- [Incident Response](../Incident-Response/README.md)
