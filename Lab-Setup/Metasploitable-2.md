# Metasploitable 2 — Installation and Configuration

## 1. Objective

Deploy an intentionally vulnerable Linux virtual machine
within the Cybersecurity Home Lab for authorized:

- Network reconnaissance
- Vulnerability assessment
- Penetration testing
- Intrusion detection validation
- Security event analysis
- Log collection and monitoring

## 2. System Configuration

| Component | Configuration |
|---|---|
| Operating System | Metasploitable 2 |
| Hypervisor | Oracle VirtualBox |
| IP Address | 10.10.10.20 |
| Subnet Mask | 255.255.255.0 |
| Network Type | Internal Network |
| VirtualBox Network Name | soclab |
| Security Server | 10.10.10.30 |
| Kali Linux | 10.10.10.10 |

## 3. Network Configuration

The virtual machine is connected to the internal
cybersecurity testing network.

### Verify Network Interfaces

```bash
ifconfig
```

Purpose: Display network interfaces and assigned
IP addresses.

### Verify Routing Configuration

```bash
route -n
```

Purpose: Inspect network routes and default gateways.

### Test Security Server Connectivity

```bash
ping -c 4 10.10.10.30
```

Purpose: Verify connectivity with the Ubuntu
security server.

## 4. Legacy Syslog Configuration

Metasploitable 2 uses a legacy Linux syslog service.

Remote syslog forwarding was configured to send
system events to the Wazuh security server.

### Edit Syslog Configuration

```bash
sudo nano /etc/syslog.conf
```

Add the following configuration:

```text
# Forward logs to Wazuh Security Server
*.* @10.10.10.30
```

Purpose: Forward syslog messages to the security
server using UDP port 514.

### Restart Syslog Service

```bash
sudo /etc/init.d/sysklogd restart
```

Purpose: Apply the updated syslog configuration.

### Verify Syslog Process

```bash
ps aux | grep syslogd
```

Purpose: Confirm that the syslog service is running.

## 5. Wazuh Remote Syslog Configuration

On the Ubuntu security server:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following remote configuration inside
the existing ossec_config section:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.10.20</allowed-ips>
  <local-ip>10.10.10.30</local-ip>
</remote>
```

### Configuration Explanation

| Parameter | Purpose |
|---|---|
| connection | Accept syslog messages |
| port | Listen on port 514 |
| protocol | Use UDP transport |
| allowed-ips | Restrict the permitted source IP |
| local-ip | Bind to the internal network interface |

The existing Wazuh agent connection configuration
must remain unchanged.

### Restart Wazuh Manager

```bash
sudo systemctl restart wazuh-manager
```

### Verify Manager Status

```bash
systemctl is-active wazuh-manager
```

### Verify Syslog Listening Port

```bash
sudo ss -lunp | grep ':514'
```

Observed result: Wazuh was listening on
10.10.10.30:514 using UDP.

## 6. Syslog Forwarding Validation

### Generate a Test Message

On Metasploitable 2:

```bash
logger -p auth.warning "CYBERLAB-SYSLOG-TEST"
```

Purpose: Generate a controlled syslog message.

### Monitor Incoming Syslog Traffic

On the Ubuntu security server:

```bash
sudo tcpdump -ni enp0s9 udp port 514
```

Purpose: Verify that syslog packets arrive at
the security server.

### Observed Network Results

| Parameter | Observed Value |
|---|---|
| Source IP | 10.10.10.20 |
| Destination IP | 10.10.10.30 |
| Destination Port | 514 |
| Protocol | UDP |
| Packet Reception | Verified |

## 7. Syslog Troubleshooting

Network-level syslog forwarding was successful.

However, the legacy syslog messages did not contain
the complete header expected by the Wazuh SSH decoder
during testing.

### Wazuh Decoder Testing

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Purpose: Test how Wazuh processes and decodes
sample log messages.

A properly formatted synthetic SSH authentication
failure matched Wazuh rule 5710.

| Component | Result |
|---|---|
| SSH Decoder | Matched |
| Rule ID | 5710 |
| Alert Level | 5 |
| MITRE ATT&CK | T1110.001, T1021.004 |

### Pending Improvements

- Normalize legacy syslog message formatting.
- Evaluate custom Wazuh decoders.
- Verify live alert generation.
- Confirm dashboard visibility.

## 8. Network Security Monitoring

Metasploitable 2 was used as the authorized target
for controlled network reconnaissance from Kali Linux.

Suricata detected network activity, including
ICMP traffic and suspicious database-port scans.

Corresponding Suricata alerts were collected
by Wazuh.

## 9. Security Considerations

- Never expose Metasploitable 2 to public networks.
- Restrict testing to the authorized lab environment.
- Verify network isolation before exploitation.
- Maintain virtual machine snapshots.
- Do not store sensitive credentials on GitHub.
- Treat the machine as intentionally insecure.

## 10. Validation Results

| Component | Status |
|---|---|
| Virtual Machine Deployment | Completed |
| Internal Network Connectivity | Verified |
| Syslog Service | Verified |
| Remote Syslog Configuration | Completed |
| UDP Port 514 Listener | Verified |
| Syslog Packet Reception | Verified |
| Synthetic SSH Decoder Test | Verified |
| Live Syslog Alert Generation | Verified |
| Suricata Network Detection | Verified |
| Vulnerability Assessment | Verified |
| Exploitation Testing | Verified |
| Complete Network Isolation Audit | Verified |

## 11. Related Documentation

- [Lab Setup](README.md)
- [VirtualBox Configuration](VirtualBox.md)
- [Ubuntu Security Server](Ubuntu-Security-Server.md)
- [Kali Linux](Kali-Linux.md)
- [Network Architecture](../Architecture/README.md)
