# Cybersecurity Home Lab — Lab Setup

## 1. Overview

This lab provides a controlled environment for hands-on
cybersecurity training, including:

- Blue Team operations
- Red Team operations
- Penetration testing
- Vulnerability assessment
- Threat detection
- Security analysis
- Incident response
- Security monitoring

## 2. Physical Infrastructure

| Component | Configuration |
|---|---|
| Host Operating System | Windows 10 Pro |
| Hypervisor | Oracle VirtualBox |
| Virtual Machines | Ubuntu, Kali Linux, Metasploitable 2 |
| Endpoint Monitoring | Windows physical host |

## 3. Virtual Machines

| Machine | Purpose |
|---|---|
| Ubuntu Security Server | Centralized security monitoring and analysis |
| Kali Linux | Offensive security and penetration testing |
| Metasploitable 2 | Intentionally vulnerable testing target |
| Windows 10 Pro | Endpoint monitoring and security analysis |

## 4. Network Configuration

| Network | Subnet | Purpose |
|---|---|---|
| NAT | 10.0.2.0/24 | Security server internet access |
| Host-Only | 192.168.56.0/24 | Management and endpoint monitoring |
| Internal | 10.10.10.0/24 | Controlled cybersecurity testing |

For the complete network topology, see the
[Network Architecture](../Architecture/README.md).

## 5. Security Technologies

| Technology | Purpose |
|---|---|
| Wazuh | SIEM and endpoint security monitoring |
| Suricata | Network intrusion detection |
| Sysmon | Windows endpoint telemetry |
| Filebeat | Security alert forwarding |
| Chrony | Time synchronization |
| Nmap | Network discovery and security assessment |
| VirtualBox | Virtual infrastructure |

## 6. Installation and Configuration Documentation

Detailed documentation will cover:

- VirtualBox configuration
- Virtual machine deployment
- Network adapter configuration
- Ubuntu security server configuration
- Kali Linux configuration
- Metasploitable 2 configuration
- Windows endpoint configuration
- Security tool installation
- Service validation and troubleshooting

Each configuration guide will include commands,
explanations, configuration details, and verification results.

## 7. Security Considerations

- Use private IP addressing.
- Restrict testing to authorized lab systems.
- Protect credentials and sensitive information.
- Verify network isolation before penetration testing.
- Maintain separation from production environments.

## 8. Project Status

Core security infrastructure has been deployed.
Endpoint monitoring, file integrity monitoring, and
network intrusion detection have been tested.

Additional penetration testing, incident response,
detection engineering, and security validation exercises
will be documented as the project progresses.
