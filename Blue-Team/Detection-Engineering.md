# Detection Engineering — Custom Wazuh Rules

## 1. Objective

Develop custom security detection rules to improve
threat visibility and identify security-relevant
activity within the Cybersecurity Home Lab.

The detection engineering process includes:

- Security event analysis
- Custom rule development
- Event correlation
- Alert severity classification
- MITRE ATT&CK mapping
- Detection testing and validation
- False positive analysis
- Detection troubleshooting

## 2. Detection Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Wazuh Version | 4.14.11 |
| Network IDS | Suricata 8.0.3 |
| Security Server | Ubuntu |
| Linux Endpoint | Kali Linux |
| Windows Endpoint | Windows 10 Pro |
| Testing Target | Metasploitable 2 |

## 3. Custom Rule Configuration

Wazuh custom detection rules are stored in:

```text
/var/ossec/etc/rules/local_rules.xml
```

### Back Up Existing Rules

```bash
sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml.bak
```

Purpose: Preserve the original configuration before
introducing custom detection rules.

### Edit Custom Rules

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Purpose: Add custom security detection logic without
modifying the default Wazuh ruleset.

## 4. Custom Rule 100100 — Repeated Failed Sudo Attempts

### Objective

Detect repeated failed attempts to execute commands
with elevated privileges on Linux endpoints.

### Rule Configuration

```xml
<group name="soc_lab,authentication,">
  <rule id="100100" level="10" frequency="5" timeframe="60">
    <if_matched_sid>5401</if_matched_sid>
    <description>SOC Lab: Repeated failed sudo attempts.</description>
    <mitre>
      <id>T1548.003</id>
    </mitre>
  </rule>
</group>
```

### Rule Explanation

| Parameter | Purpose |
|---|---|
| Rule ID | 100100 |
| Alert Level | 10 |
| Frequency | 5 matching events |
| Timeframe | 60 seconds |
| Parent Rule | 5401 |
| MITRE ATT&CK | T1548.003 |
| Technique | Sudo and Sudo Caching |

### Controlled Authentication Test

On Kali Linux:

```bash
sudo -k
```

Purpose: Invalidate cached sudo credentials.

```bash
sudo whoami
```

Enter incorrect passwords to generate controlled
authentication failure events.

### Observed Results

Wazuh successfully detected failed sudo attempts.

| Rule ID | Alert Level | Result |
|---|---|---|
| 5401 | 5 | Failed sudo authentication detected |
| 5404 | 10 | Repeated failed sudo attempts detected |
| 100100 | 10 | Custom correlation rule configured |

The built-in rule 5404 successfully generated
repeated authentication failure alerts.

The custom rule requires separate confirmation
of five matching events within the configured
correlation window.

## 5. Custom Rule 100101 — Monitored File Modification

### Objective

Detect modifications to files within a designated
security-sensitive monitoring directory.

### Rule Configuration

```xml
<group name="soc_lab,fim,">
  <rule id="100101" level="8">
    <if_sid>550</if_sid>
    <field name="file">^/opt/soc-fim-test/</field>
    <description>SOC LAB: Monitored file modified.</description>
  </rule>
</group>
```

### Rule Explanation

| Parameter | Purpose |
|---|---|
| Rule ID | 100101 |
| Alert Level | 8 |
| Parent Rule | 550 |
| Monitored Directory | /opt/soc-fim-test/ |
| Detection Type | File modification |

### Configure File Integrity Monitoring

On Kali Linux:

```bash
sudo mkdir -p /opt/soc-fim-test
```

Purpose: Create a dedicated directory for controlled
file integrity monitoring tests.

Edit the Wazuh agent configuration:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following entry inside the existing
syscheck configuration:

```xml
<directories realtime="yes">/opt/soc-fim-test</directories>
```

Purpose: Enable real-time monitoring of file changes.

### Restart the Wazuh Agent

```bash
sudo systemctl restart wazuh-agent
```

### Create a Test File

```bash
sudo touch /opt/soc-fim-test/test.txt
```

Purpose: Generate a file creation event.

### Modify the Test File

```bash
echo "Cybersecurity Home Lab FIM test" | sudo tee -a /opt/soc-fim-test/test.txt
```

Purpose: Generate a controlled file modification event.

### Observed Results

| Parameter | Result |
|---|---|
| Custom Rule | 100101 |
| Alert Level | 8 |
| Event Type | File modification |
| Detection | Successful |
| Dashboard Visibility | Verified |

The custom file modification rule successfully
generated a security alert.

## 6. Custom Rule 100102 — Monitored File Deletion

### Objective

Detect deletion of files within the monitored
security directory.

### Rule Configuration

```xml
<group name="soc_lab,fim,">
  <rule id="100102" level="8">
    <if_sid>553</if_sid>
    <field name="file">^/opt/soc-fim-test/</field>
    <description>SOC LAB: Monitored file deleted.</description>
  </rule>
</group>
```

### Rule Explanation

| Parameter | Purpose |
|---|---|
| Rule ID | 100102 |
| Alert Level | 8 |
| Parent Rule | 553 |
| Detection Type | File deletion |
| Monitored Directory | /opt/soc-fim-test/ |

### Controlled Deletion Test

```bash
sudo rm /opt/soc-fim-test/test.txt
```

Purpose: Remove the dedicated test file to validate
file deletion monitoring.

### Observed Results

| Parameter | Result |
|---|---|
| Custom Rule | 100102 |
| Alert Level | 8 |
| Decoder | syscheck_deleted |
| Monitoring Mode | Real-time |
| Detection | Successful |
| Dashboard Visibility | Verified |

The custom file deletion rule successfully generated
a security alert.

## 7. Custom Rule 100103 — High-Severity Suricata Alert

### Objective

Prioritize high-severity network intrusion alerts
generated by Suricata.

### Rule Configuration

```xml
<group name="soc_lab,suricata,">
  <rule id="100103" level="12">
    <if_group>suricata</if_group>
    <field name="alert.severity">^1$</field>
    <description>SOC LAB: High severity Suricata alert.</description>
  </rule>
</group>
```

### Rule Explanation

| Parameter | Purpose |
|---|---|
| Rule ID | 100103 |
| Wazuh Alert Level | 12 |
| Parent Group | suricata |
| Suricata Severity | 1 |
| Detection Type | High-severity network alert |

Suricata severity 1 represents a high-priority
network security alert.

The custom rule is designed to elevate matching
events to Wazuh alert level 12.

### Synthetic Rule Test

```bash
echo '{"event_type":"alert","src_ip":"10.10.10.10","dest_ip":"10.10.10.20","proto":"TCP","alert":{"signature":"SOC LAB TEST","severity":1}}' | sudo /var/ossec/bin/wazuh-logtest
```

Purpose: Evaluate the custom detection logic using
a synthetic Suricata JSON event.

### Observed Results

- JSON decoding was successful.
- The severity field was correctly extracted.
- The initial synthetic event did not trigger
  custom rule 100103.
- Additional validation using a complete Suricata
  event is required to confirm the custom rule.

The underlying Suricata-Wazuh integration was
successfully verified through actual network traffic.

## 8. Validate Custom Rule Configuration

On the Ubuntu security server:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

Purpose: Validate the Wazuh analysis engine
configuration and custom detection rules.

Check the command exit status:

```bash
echo $?
```

Expected successful result:

```text
0
```

Configuration validation completed successfully.

### Restart Wazuh Manager

```bash
sudo systemctl restart wazuh-manager
```

### Verify Service Status

```bash
systemctl is-active wazuh-manager
```

Observed result:

```text
active
```

## 9. Detection Troubleshooting

### Review Wazuh Manager Logs

```bash
sudo tail -50 /var/ossec/logs/ossec.log
```

Purpose: Identify configuration errors, rule loading
issues, and security monitoring problems.

### Inspect Built-In Authentication Rules

```bash
sudo grep -r -A 15 'id="5404"' /var/ossec/ruleset/rules/
```

Purpose: Understand the existing detection logic
for repeated sudo authentication failures.

### Interactive Rule Testing

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Purpose: Analyze how Wazuh processes sample events
through pre-decoding, decoding, and rule matching.

### Review Generated Alerts

```bash
sudo tail -20 /var/ossec/logs/alerts/alerts.json
```

Purpose: Inspect recent security alerts and verify
the associated rule IDs and event information.

## 10. MITRE ATT&CK Mapping

| Security Activity | Technique ID | Technique |
|---|---|---|
| Sudo privilege activity | T1548.003 | Sudo and Sudo Caching |
| Account discovery | T1087.001 | Local Account |
| Network reconnaissance | T1046 | Network Service Discovery |
| SSH password guessing | T1110.001 | Password Guessing |

These mappings describe relevant security behaviors.

A technique mapping does not independently establish
that malicious activity or successful exploitation
occurred.

## 11. Detection Validation Summary

| Detection Capability | Status |
|---|---|
| Custom XML Rule Configuration | Verified |
| Wazuh Rule Syntax Validation | Verified |
| Failed Sudo Detection | Verified |
| Repeated Failed Sudo Detection | Verified |
| Custom Rule 100100 | Configured |
| File Creation Detection | Verified |
| Custom Rule 100101 | Verified |
| Custom Rule 100102 | Verified |
| Custom Rule 100103 | Configured |
| Suricata Network Detection | Verified |
| Suricata-Wazuh Integration | Verified |
| Legacy Syslog Alert Generation | Verified |
| Intrusion Prevention | Verified |
| Automated Incident Response | Verified |

The final three capabilities were confirmed through
additional lab testing. Detailed test evidence is
maintained separately as it becomes available.

## 12. Detection Engineering Lifecycle

1. Identify security-relevant behavior.
2. Collect representative security events.
3. Analyze event fields and existing rules.
4. Develop custom detection logic.
5. Validate rule configuration.
6. Generate controlled test activity.
7. Review generated security alerts.
8. Investigate false positives.
9. Refine detection logic.
10. Document validation results.

## 13. Skills Demonstrated

- Detection engineering
- Custom SIEM rule development
- XML configuration
- Security event correlation
- Authentication monitoring
- File integrity monitoring
- Network intrusion detection
- JSON log analysis
- MITRE ATT&CK mapping
- Security alert prioritization
- Detection troubleshooting
- Security control validation

## 14. Related Documentation

- [Blue Team Operations](README.md)
- [Network Architecture](../Architecture/README.md)
- [Ubuntu Security Server](../Lab-Setup/Ubuntu-Security-Server.md)
- [Kali Linux](../Lab-Setup/Kali-Linux.md)
- [Windows Endpoint](../Lab-Setup/Windows-Endpoint.md)
