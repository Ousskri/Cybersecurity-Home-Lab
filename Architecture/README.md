# Cybersecurity Home Lab — Network Architecture

## Overview

The lab uses Oracle VirtualBox to provide a controlled environment for defensive security, offensive security, and security analysis.

## Network Configuration

| Network | Subnet | Purpose |
|---|---|---|
| Internal Network | 10.10.10.0/24 | Controlled security testing |
| Host-Only Network | 192.168.56.0/24 | Management and Windows monitoring |
| NAT Network | 10.0.2.0/24 | SOC server internet connectivity |

## Lab Components

| Machine | IP Address | Role |
|---|---|---|
| Ubuntu SOC-Server | 10.10.10.30 | Wazuh SIEM and Suricata IDS |
| Kali Linux | 10.10.10.10 | Offensive security testing |
| Metasploitable 2 | 10.10.10.20 | Vulnerable target |
| Windows PC | 192.168.56.1 | Monitored endpoint |
| SOC-Server Management Interface | 192.168.56.102 | Dashboard access |

## Security Design

- Internal networking for controlled security testing.
- Centralized endpoint and network monitoring.
- Dedicated management network.
- Separation of vulnerable targets from normal production systems.
- Authorized security testing only.

Network isolation and port-forwarding settings require final verification before advanced penetration testing.

## Network Architecture Diagram

![Cybersecurity Home Lab Architecture](network-architecture.png)
