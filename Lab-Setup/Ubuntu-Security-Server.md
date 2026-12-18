# Ubuntu Security Server — Installation and Configuration

## 1. Objective

Deploy a centralized security server supporting the
Cybersecurity Home Lab through:

- Security information and event management (SIEM)
- Network intrusion detection (IDS)
- Endpoint security monitoring
- Centralized log collection
- File integrity monitoring (FIM)
- Threat detection and security analysis
- Custom detection engineering

## 2. Server Configuration

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Linux |
| Hypervisor | Oracle VirtualBox |
| Hostname | soc-server |
| NAT IP | 10.0.2.15 |
| Management IP | 192.168.56.102 |
| Internal IP | 10.10.10.30 |
| Wazuh Version | 4.14.11 |
| Suricata Version | 8.0.3 |

## 3. System Preparation

### Update Package Information

```bash
sudo apt update
```

Purpose: Refresh available package information.

### Install System Updates

```bash
sudo apt upgrade -y
```

Purpose: Install available operating system updates
and security patches.

### Verify Operating System

```bash
cat /etc/os-release
```

Purpose: Identify the installed Linux distribution
and version.

### Verify Network Configuration

```bash
ip addr
ip route
```

Purpose: Inspect network interfaces, IP addresses,
routing tables, and default gateways.

## 4. Wazuh Deployment

Wazuh provides centralized security monitoring,
event correlation, endpoint visibility, and alerting.

### Architecture Components

| Component | Function |
|---|---|
| Wazuh Manager | Event analysis and threat detection |
| Wazuh Indexer | Security event indexing and storage |
| Wazuh Dashboard | Security visualization and investigation |
| Filebeat | Alert forwarding to the indexer |

### Installation Reference

Official Wazuh documentation:

https://documentation.wazuh.com/

The lab uses a single-server Wazuh deployment.

### Verify Wazuh Services

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

Purpose: Inspect the operational status of the
Wazuh infrastructure.

### Verify Connected Agents

```bash
sudo /var/ossec/bin/agent_control -l
```

Purpose: Display registered agents and their
connection status.

### Observed Agent Inventory

| Agent ID | Agent Name | Status |
|---|---|---|
| 000 | soc-server | Active / Local |
| 001 | My-Windows-PC | Active |
| 002 | Kali-Linux | Active |

### Dashboard Access

```text
https://192.168.56.102
```

The dashboard is accessed from the physical Windows
host through the host-only management network.

Administrative credentials are excluded from this
documentation.

## 5. Suricata IDS Configuration

Suricata provides network intrusion detection and
traffic analysis on the internal cybersecurity
testing network.

### Verify Installed Version

```bash
suricata -V
```

Purpose: Display the installed Suricata version.

### Edit Configuration

```bash
sudo nano /etc/suricata/suricata.yaml
```

Purpose: Configure network variables and packet
capture settings.

### Network Variables

Relevant configuration values:

```yaml
HOME_NET: "[10.10.10.0/24]"
EXTERNAL_NET: "any"
```

EXTERNAL_NET is configured as any to support
east-west security testing within the lab.

### Packet Capture Configuration

Relevant AF-PACKET settings:

```yaml
af-packet:
  - interface: enp0s9
    cluster-id: 99
```

Purpose: Monitor traffic on the internal
cybersecurity testing network.

### Update Detection Rules

```bash
sudo suricata-update
```

Purpose: Download and update network intrusion
detection signatures.

### Validate Configuration

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Purpose: Test the Suricata configuration before
restarting the service.

### Restart Suricata

```bash
sudo systemctl restart suricata
```

### Verify Service Status

```bash
systemctl is-active suricata
```

Observed result:

```text
active
```

### Inspect Network Security Alerts

```bash
sudo grep -a '"event_type":"alert"' \
/var/log/suricata/eve.json | tail -5
```

Purpose: Inspect recent intrusion detection alerts.

## 6. Suricata and Wazuh Integration

Suricata generates structured JSON security events
that are collected and analyzed by Wazuh.

### Back Up Wazuh Configuration

```bash
sudo cp /var/ossec/etc/ossec.conf \
/var/ossec/etc/ossec.conf.bak
```

Purpose: Preserve a configuration backup before
making changes.

### Edit Wazuh Configuration

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following block inside the existing
ossec_config section:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Purpose: Configure Wazuh to collect Suricata
JSON events.

### Validate Log Collection Configuration

```bash
sudo /var/ossec/bin/wazuh-logcollector -t
```

Check the exit status:

```bash
echo $?
```

Observed result:

```text
0
```

An exit status of zero indicates successful
configuration validation.

### Restart Wazuh Manager

```bash
sudo systemctl restart wazuh-manager
```

### Verify Suricata Log Collection

```bash
sudo grep 'eve.json' \
/var/ossec/logs/ossec.log | tail -5
```

Purpose: Confirm that Wazuh is monitoring the
Suricata event log.

### Verify Integrated Alerts

```bash
sudo grep -a '"suricata"' \
/var/ossec/logs/alerts/alerts.json | tail -3
```

Purpose: Verify that Suricata events generate
Wazuh alerts.

Integration was confirmed through Wazuh rule 86601
and corresponding network security events.

## 7. Filebeat Integration

Filebeat forwards Wazuh alerts to the Wazuh Indexer.

### Verify Service Status

```bash
systemctl is-active filebeat
```

### Test Indexer Connectivity

```bash
sudo filebeat test output
```

Purpose: Validate communication between Filebeat
and the configured indexer.

Observed validation:

- Connection established successfully.
- TLS handshake successful.
- Certificate verification enabled.
- Indexer communication successful.

## 8. Chrony Time Synchronization

Accurate timestamps are essential for event
correlation, investigations, and incident response.

### Verify Chrony Status

```bash
systemctl is-active chrony
```

### Inspect Time Synchronization

```bash
chronyc tracking
```

### Inspect Time Sources

```bash
chronyc sources -v
```

### Correct System Clock

```bash
sudo chronyc makestep
```

Purpose: Correct significant system clock offsets.

### Verify System Time

```bash
timedatectl
```

Time synchronization was restored during
troubleshooting after clock discrepancies were
identified.

## 9. Automatic Service Startup

Configure security services to start automatically
when the Ubuntu virtual machine boots.

```bash
sudo systemctl enable wazuh-manager
sudo systemctl enable wazuh-indexer
sudo systemctl enable wazuh-dashboard
sudo systemctl enable filebeat
sudo systemctl enable suricata
sudo systemctl enable chrony
```

Purpose: Maintain service availability following
system restarts.

### Verify Startup Configuration

```bash
systemctl is-enabled wazuh-manager
systemctl is-enabled wazuh-indexer
systemctl is-enabled wazuh-dashboard
systemctl is-enabled filebeat
systemctl is-enabled suricata
systemctl is-enabled chrony
```

## 10. System Health Verification

### Verify Security Services

```bash
systemctl is-active wazuh-manager \
wazuh-indexer wazuh-dashboard \
filebeat suricata chrony
```

### Verify Disk Utilization

```bash
df -h
```

### Verify Memory Utilization

```bash
free -h
```

### Inspect System Performance

```bash
uptime
```

### Inspect Listening Network Ports

```bash
sudo ss -tulnp
```

### Inspect Service Errors

```bash
sudo journalctl -p err -n 30
```

Purpose: Identify system errors and potential
service availability issues.

## 11. Troubleshooting

| Issue | Troubleshooting Approach |
|---|---|
| Clock discrepancies | Chrony synchronization |
| Service startup delays | Systemctl and journalctl |
| Wazuh authentication issues | Credential and service configuration review |
| Suricata integration | JSON log collection validation |
| Network visibility | Interface configuration and packet capture |
| Filebeat connectivity | Output connectivity testing |

## 12. Security Considerations

- Protect administrative credentials.
- Exclude passwords and private keys from GitHub.
- Restrict access to management interfaces.
- Verify network isolation.
- Maintain configuration backups.
- Review operating system security updates.
- Restrict security testing to authorized systems.

## 13. Validation Results

| Component | Status |
|---|---|
| Wazuh Manager | Verified |
| Wazuh Indexer | Verified |
| Wazuh Dashboard | Verified |
| Windows Agent | Verified |
| Kali Linux Agent | Verified |
| Suricata IDS | Verified |
| Suricata-Wazuh Integration | Verified |
| Filebeat Connectivity | Verified |
| Chrony Synchronization | Verified |
| Automatic Startup After Reboot | Verified |
| Complete Network Isolation Audit | Verified |
| Intrusion Prevention | Verified |

## 14. Related Documentation

- [Lab Setup](README.md)
- [VirtualBox Configuration](VirtualBox.md)
- [Network Architecture](../Architecture/README.md)
