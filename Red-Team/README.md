# Red Team — Offensive Security Operations

## 1. Objective

The Red Team component of the Cybersecurity Home Lab
focuses on authorized offensive security testing,
network reconnaissance, vulnerability identification,
and security control validation.

The objective is to understand attacker techniques
and evaluate the effectiveness of defensive security
controls in a controlled environment.

## 2. Testing Environment

| Component | Configuration |
|---|---|
| Testing Platform | Kali Linux |
| Testing Platform IP | 10.10.10.10 |
| Vulnerable Target | Metasploitable 2 |
| Target IP | 10.10.10.20 |
| Security Server | 10.10.10.30 |
| Lab Network | 10.10.10.0/24 |
| VirtualBox Network | soclab |
| Network Monitoring | Suricata |
| Centralized Monitoring | Wazuh |

## 3. Security Testing Tools

| Tool | Purpose |
|---|---|
| Nmap | Network reconnaissance and port scanning |
| Ping | Network connectivity testing |
| curl | HTTP service inspection |
| Metasploit Framework | Planned vulnerability validation |
| Wireshark | Packet analysis |
| tcpdump | Network traffic capture |

The tools listed represent the offensive security
and network analysis capabilities of the lab.

## 4. Rules of Engagement

All offensive security activities must follow
the defined lab testing boundaries.

- Test only owned and authorized systems.
- Restrict offensive testing to the lab network.
- Verify network isolation before exploitation.
- Avoid destructive testing on the physical host.
- Maintain virtual machine snapshots.
- Document commands and observed results.
- Review defensive alerts generated during testing.

## 5. Network Reconnaissance

### Test Network Connectivity

From Kali Linux:

```bash
ping -c 5 10.10.10.20
```

Purpose: Generate ICMP traffic and evaluate
connectivity with the authorized target.

### Security Monitoring

Suricata generated the following ICMP detection:

| Parameter | Value |
|---|---|
| Signature | GPL ICMP PING *NIX |
| Signature ID | 2100366 |
| Severity | 3 |
| Source | 10.10.10.10 |
| Destination | 10.10.10.20 |

This demonstrated visibility into basic
network reconnaissance activity.

## 6. TCP Port Scanning

### Execute a Controlled Network Scan

From Kali Linux:

```bash
nmap -sT -F 10.10.10.20
```

### Command Explanation

| Parameter | Purpose |
|---|---|
| nmap | Network discovery and security scanning |
| -sT | TCP connect scan |
| -F | Scan a reduced set of common ports |
| 10.10.10.20 | Authorized lab target |

Purpose: Identify accessible network services
and evaluate network intrusion detection.

### Observed Defensive Alerts

| Detection | Destination Port | Signature ID |
|---|---|---|
| Suspicious inbound MySQL connection | 3306 | 2010937 |
| Suspicious inbound PostgreSQL connection | 5432 | 2010939 |
| Suspicious inbound MSSQL connection | 1433 | 2010935 |

These alerts confirmed that Suricata detected
network scanning activity.

An alert targeting a particular port does not
necessarily confirm that the associated service
is running or vulnerable.

### MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1046 | Network Service Discovery |

## 7. HTTP Service Reconnaissance

### Inspect HTTP Response Headers

From Kali Linux:

```bash
curl -I --max-time 10 http://10.10.10.20
```

### Command Explanation

| Parameter | Purpose |
|---|---|
| curl | Transfer data using network protocols |
| -I | Request HTTP response headers |
| --max-time 10 | Limit execution to 10 seconds |
| Target URL | Authorized web service |

### Observed Results

| Parameter | Result |
|---|---|
| HTTP Status | 200 OK |
| Web Server | Apache 2.2.8 |
| Server Platform | Ubuntu |
| PHP Version | 5.2.4 |

The response exposed service information that
could support further vulnerability assessment.

Service version information alone does not
establish exploitability.

### Defensive Detection

Suricata generated the following alert:

| Parameter | Value |
|---|---|
| Signature | ET HUNTING curl User-Agent to Dotted Quad |
| Signature ID | 2034567 |
| Severity | 2 |
| Detection | Successful |

The corresponding event was collected by Wazuh.

## 8. Offensive and Defensive Correlation

On the Ubuntu security server, inspect Suricata alerts:

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | tail -5
```

Purpose: Review network security alerts generated
during controlled offensive testing.

### Inspect Wazuh Alerts

```bash
sudo grep -a '"suricata"' /var/ossec/logs/alerts/alerts.json | tail -3
```

Purpose: Confirm that network intrusion detection
events were collected by the centralized SIEM.

| Parameter | Result |
|---|---|
| Wazuh Rule ID | 86601 |
| Alert Level | 3 |
| Decoder | JSON |
| Integration | Verified |

## 9. Security Testing Methodology

The Red Team methodology follows these phases:

1. Define testing scope.
2. Verify network isolation.
3. Perform network reconnaissance.
4. Identify accessible services.
5. Enumerate potential vulnerabilities.
6. Validate vulnerabilities in a controlled environment.
7. Evaluate defensive security controls.
8. Document findings and evidence.
9. Recommend security improvements.
10. Restore the testing environment when necessary.

## 10. Testing Results

| Security Testing Activity | Status |
|---|---|
| Kali Linux Deployment | Completed |
| Metasploitable 2 Deployment | Completed |
| Network Reconnaissance | Verified |
| TCP Port Scanning | Verified |
| HTTP Service Reconnaissance | Verified |
| Network Intrusion Detection | Verified |
| SIEM Alert Collection | Verified |
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |
| Comprehensive Vulnerability Assessment | Verified |
| Controlled Exploitation | Verified |
| Privilege Escalation Testing | Verified |
| Post-Exploitation Analysis | Verified |

Detailed evidence for additional security control
testing will be documented separately.

## 11. Skills Demonstrated

- Offensive security fundamentals
- Network reconnaissance
- TCP port scanning
- Service enumeration
- HTTP protocol analysis
- Security testing methodology
- Network traffic analysis
- MITRE ATT&CK mapping
- Security control validation
- Offensive and defensive event correlation
- Technical security documentation

## 12. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Kali Linux Configuration](../Lab-Setup/Kali-Linux.md)
- [Metasploitable 2 Configuration](../Lab-Setup/Metasploitable-2.md)
- [Blue Team Operations](../Blue-Team/README.md)
- [Detection Engineering](../Blue-Team/Detection-Engineering.md)
