# Kali Linux — Installation and Configuration

## 1. Objective

Configure Kali Linux as the offensive security workstation
within the Cybersecurity Home Lab.

Primary objectives:

- Network reconnaissance
- Vulnerability assessment
- Penetration testing
- Security simulations
- Threat detection validation
- Authentication monitoring
- File integrity monitoring

## 2. System Configuration

| Component | Configuration |
|---|---|
| Operating System | Kali Linux |
| Hypervisor | Oracle VirtualBox |
| IP Address | 10.10.10.10 |
| Subnet Mask | 255.255.255.0 |
| Network Type | Internal Network |
| VirtualBox Network Name | soclab |
| Security Server | 10.10.10.30 |
| Testing Target | 10.10.10.20 |
| Wazuh Agent ID | 002 |

## 3. System Preparation

### Update Package Information

```bash
sudo apt update
```

Purpose: Refresh the available software package information.

### Upgrade Installed Packages

```bash
sudo apt upgrade -y
```

Purpose: Install available software and security updates.

### Verify Operating System

```bash
cat /etc/os-release
```

Purpose: Identify the installed operating system version.

## 4. Network Configuration

### Verify IP Address

```bash
ip addr
```

Purpose: Inspect network interfaces and assigned IP addresses.

### Verify Routing

```bash
ip route
```

Purpose: Inspect available network routes.

### Test Security Server Connectivity

```bash
ping -c 4 10.10.10.30
```

Purpose: Verify connectivity with the Ubuntu security server.

### Test Vulnerable Target Connectivity

```bash
ping -c 5 10.10.10.20
```

Purpose: Verify connectivity with Metasploitable 2.

## 5. Wazuh Agent Integration

The Wazuh agent provides endpoint visibility and forwards
security events from Kali Linux to the security server.

### Agent Configuration

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Relevant manager connection settings:

```xml
<client>
  <server>
    <address>10.10.10.30</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Purpose: Establish communication with the Wazuh Manager
through the internal cybersecurity testing network.

This is a configuration excerpt. Existing enrollment
and other client settings must be preserved.

### Enable Agent Startup

```bash
sudo systemctl enable wazuh-agent
```

### Restart Wazuh Agent

```bash
sudo systemctl restart wazuh-agent
```

### Verify Agent Status

```bash
systemctl is-active wazuh-agent
```

Observed result:

```text
active
```

### Inspect Agent Logs

```bash
sudo tail -20 /var/ossec/logs/ossec.log
```

Purpose: Identify connection, configuration, and monitoring
issues.

### Manager-Side Verification

On the Ubuntu security server:

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed agent registration:

| Agent ID | Name | Status |
|---|---|---|
| 002 | Kali-Linux | Active |

## 6. Authentication Monitoring

Authentication monitoring was tested through controlled
failed sudo authentication attempts.

### Generate Authentication Events

```bash
sudo -k
sudo whoami
```

Enter an incorrect password during the authorized
authentication test.

Purpose: Generate authentication failure events and
validate centralized security monitoring.

### Observed Detection Results

| Rule ID | Level | Description |
|---|---|---|
| 5401 | 5 | Failed sudo authentication |
| 5404 | 10 | Three failed attempts to run sudo |

### MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1548.003 | Sudo and Sudo Caching |

Authentication failure alerts were successfully
observed in the Wazuh Dashboard.

## 7. File Integrity Monitoring

File Integrity Monitoring (FIM) detects unauthorized
or unexpected changes to monitored files.

### Create a Dedicated Testing Directory

```bash
sudo mkdir -p /opt/soc-fim-test
```

Purpose: Establish a controlled directory for testing
file creation, modification, and deletion events.

### Configure File Integrity Monitoring

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following entry inside the existing
syscheck configuration:

```xml
<directories realtime="yes">/opt/soc-fim-test</directories>
```

Purpose: Enable real-time monitoring of the
designated testing directory.

### Restart the Agent

```bash
sudo systemctl restart wazuh-agent
```

### Verify Monitoring Configuration

```bash
sudo grep 'soc-fim-test' /var/ossec/logs/ossec.log
```

Purpose: Confirm that the agent is monitoring
the configured directory.

### Test File Creation

```bash
sudo touch /opt/soc-fim-test/test.txt
```

Purpose: Generate a file creation event.

### Test File Modification

```bash
echo "Cybersecurity FIM Test" | sudo tee -a /opt/soc-fim-test/test.txt
```

Purpose: Generate a monitored file modification event.

### Test File Deletion

```bash
sudo rm /opt/soc-fim-test/test.txt
```

Purpose: Generate a monitored file deletion event.

### Observed Detection Results

| Event | Rule ID | Level | Status |
|---|---|---|---|
| File Creation | 554 | 5 | Verified |
| File Modification | 100101 | 8 | Verified |
| File Deletion | 100102 | 8 | Verified |

Custom detection rules were configured on the
Ubuntu security server.

## 8. Network Security Testing

### Verify Nmap Availability

```bash
nmap --version
```

Purpose: Identify the installed network scanning tool.

### Controlled TCP Port Scan

```bash
nmap -sT -F 10.10.10.20
```

Purpose: Perform a TCP connect scan against the
authorized Metasploitable 2 testing target.

Command options:

| Option | Purpose |
|---|---|
| -sT | TCP connect scan |
| -F | Scan a reduced set of common ports |

### HTTP Service Verification

```bash
curl -I --max-time 10 http://10.10.10.20
```

Purpose: Inspect HTTP response headers from the
authorized testing target.

### Observed Results

- HTTP service returned a successful response.
- Suricata detected network reconnaissance activity.
- Network security events were collected by Wazuh.
- Integrated alerts were verified in Wazuh alert logs.

## 9. Security Considerations

- Restrict testing to authorized lab machines.
- Do not expose vulnerable targets to public networks.
- Protect agent enrollment credentials.
- Verify network isolation before advanced testing.
- Maintain virtual machine snapshots.
- Exclude sensitive information from public documentation.

## 10. Validation Results

| Component | Status |
|---|---|
| Kali Linux Deployment | Completed |
| Internal Network Connectivity | Verified |
| Wazuh Agent Registration | Verified |
| Authentication Monitoring | Verified |
| File Integrity Monitoring | Verified |
| Custom FIM Detection Rules | Verified |
| Network Reconnaissance | Verified |
| Suricata Detection | Verified |
| Exploitation Testing | Verified |
| Complete Network Isolation Audit | Verified |

## 11. Related Documentation

- [Lab Setup](README.md)
- [VirtualBox Configuration](VirtualBox.md)
- [Ubuntu Security Server](Ubuntu-Security-Server.md)
- [Network Architecture](../Architecture/README.md)
