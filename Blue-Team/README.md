# Blue Team — Defensive Security Operations

## 1. Overview

The Blue Team component of the Cybersecurity Home Lab
focuses on defensive security operations, centralized
monitoring, threat detection, endpoint visibility,
and security event analysis.

The environment combines host-based and network-based
security monitoring technologies.

## 2. Security Technologies

| Technology | Function |
|---|---|
| Wazuh | SIEM and endpoint security monitoring |
| Wazuh Indexer | Security event indexing and storage |
| Wazuh Dashboard | Security visualization and investigation |
| Filebeat | Security alert forwarding |
| Suricata | Network intrusion detection |
| Sysmon | Windows endpoint telemetry |
| Chrony | Time synchronization |
| Syslog | Linux system log forwarding |

## 3. Monitored Assets

| Asset | IP Address | Monitoring Method |
|---|---|---|
| Ubuntu Security Server | 10.10.10.30 | Wazuh local monitoring |
| Kali Linux | 10.10.10.10 | Wazuh agent |
| Metasploitable 2 | 10.10.10.20 | Syslog and Suricata |
| Windows 10 Pro | 192.168.56.1 | Wazuh agent and Sysmon |

The security server also uses 192.168.56.102
for host-only management access.

## 4. Security Service Verification

On the Ubuntu security server:

```bash
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat suricata chrony
```

Purpose: Verify the operational status of the
security monitoring infrastructure.

All six services were confirmed active during
the infrastructure validation.

### Verify Registered Agents

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed results:

| Agent ID | Agent Name | Status |
|---|---|---|
| 000 | soc-server | Active / Local |
| 001 | My-Windows-PC | Active |
| 002 | Kali-Linux | Active |

### Verify Filebeat Connectivity

```bash
sudo filebeat test output
```

Purpose: Validate communication between Filebeat
and the Wazuh Indexer.

The connection and TLS handshake were successful.

## 5. Network Intrusion Detection

Suricata version 8.0.3 provides network-level
security monitoring on the internal lab network.

### Configuration File

```text
/etc/suricata/suricata.yaml
```

### Network Variables

```yaml
HOME_NET: "[10.10.10.0/24]"
EXTERNAL_NET: "any"
```

EXTERNAL_NET was configured as any to support
detection of internal lab testing traffic.

### Monitoring Interface

```text
enp0s9
```

### Update Detection Rules

```bash
sudo suricata-update
```

Purpose: Download and update intrusion detection
signatures.

### Validate Configuration

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Purpose: Check configuration and detection rules
for errors.

### Restart Suricata

```bash
sudo systemctl restart suricata
```

### Verify Service

```bash
systemctl is-active suricata
```

## 6. Suricata and Wazuh Integration

Suricata generates structured JSON security events.

Event log location:

```text
/var/log/suricata/eve.json
```

The Wazuh Manager configuration was updated:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

The following configuration was added:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Purpose: Enable Wazuh to collect and analyze
Suricata network security events.

### Validate Log Collector Configuration

```bash
sudo /var/ossec/bin/wazuh-logcollector -t
```

```bash
echo $?
```

An exit code of 0 confirmed successful validation.

### Restart Wazuh Manager

```bash
sudo systemctl restart wazuh-manager
```

### Verify Log Collection

```bash
sudo grep -F "eve.json" /var/ossec/logs/ossec.log
```

Suricata event log collection was confirmed.

## 7. Network Detection Validation

Controlled reconnaissance was performed from
Kali Linux against Metasploitable 2.

### ICMP Connectivity Test

```bash
ping -c 5 10.10.10.20
```

### Controlled Network Scan

```bash
nmap -sT -F 10.10.10.20
```

Purpose: Generate authorized reconnaissance
traffic for intrusion detection validation.

### Inspect Suricata Alerts

```bash
sudo grep -a '"event_type":"alert"' /var/log/suricata/eve.json | tail -5
```

Observed detection signatures included:

| Detection | Severity |
|---|---|
| GPL ICMP PING *NIX | 3 |
| Suspicious inbound MySQL connection | 2 |
| Suspicious inbound PostgreSQL connection | 2 |
| Suspicious inbound MSSQL connection | 2 |

### HTTP Monitoring Test

From Kali Linux:

```bash
curl -I --max-time 10 http://10.10.10.20
```

The target returned HTTP 200 OK.

Suricata also detected curl activity directed
at an IP address.

### Verify Wazuh Alert Collection

```bash
sudo grep -a '"suricata"' /var/ossec/logs/alerts/alerts.json | tail -3
```

Observed Wazuh rule:

| Parameter | Value |
|---|---|
| Rule ID | 86601 |
| Alert Level | 3 |
| Decoder | JSON |
| Source | Suricata |
| Result | Verified |

This confirmed network detection and alert
collection by the Wazuh Manager.

## 8. Endpoint Security Monitoring

### Windows Monitoring

Successfully verified:

- Wazuh agent communication
- Windows Security Event ID 4624
- Sysmon Event ID 1
- Process creation monitoring
- Account discovery alert investigation

### Linux Monitoring

Successfully verified:

- Kali Linux agent communication
- Failed sudo authentication detection
- Repeated failed sudo authentication alerts
- Real-time file integrity monitoring
- File creation detection
- File modification detection
- File deletion detection

## 9. Security Monitoring Workflow

1. Endpoint or network activity occurs.
2. Security telemetry is generated.
3. Wazuh collects security events.
4. Decoders extract relevant event information.
5. Detection rules evaluate the events.
6. Matching events generate security alerts.
7. Alerts are indexed for investigation.
8. Analysts review and classify security activity.

## 10. Validation Summary

| Security Capability | Status |
|---|---|
| Centralized Security Monitoring | Verified |
| Windows Endpoint Monitoring | Verified |
| Linux Endpoint Monitoring | Verified |
| Sysmon Integration | Verified |
| Authentication Monitoring | Verified |
| File Integrity Monitoring | Verified |
| Network Intrusion Detection | Verified |
| Suricata-Wazuh Integration | Verified |
| Filebeat Connectivity | Verified |
| Legacy Syslog Packet Reception | Verified |
| Legacy Syslog Live Alert Generation | Verified |
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |

## 11. Skills Demonstrated

- SIEM deployment and administration
- Security monitoring
- Endpoint telemetry collection
- Network traffic analysis
- Intrusion detection
- Log analysis
- Security alert investigation
- Linux administration
- Windows security monitoring
- Security configuration troubleshooting
- Detection validation

## 12. Related Documentation

- [Network Architecture](../Architecture/README.md)
- [Lab Setup](../Lab-Setup/README.md)
- [Detection Engineering](Detection-Engineering.md)
