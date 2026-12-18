# VirtualBox Installation and Configuration

## 1. Objective

Deploy a virtual cybersecurity environment supporting
defensive security, offensive security, penetration
testing, and security analysis.

## 2. Virtualization Environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Physical Host | Windows 10 Pro |
| Security Server | Ubuntu Linux |
| Offensive Security | Kali Linux |
| Vulnerable Target | Metasploitable 2 |

## 3. Ubuntu Security Server

The Ubuntu server provides centralized security monitoring,
network traffic analysis, log collection, and threat detection.

### Network Adapter Configuration

| Setting | Adapter 1 | Adapter 2 | Adapter 3 |
|---|---|---|---|
| Attached To | NAT | Host-Only | Internal Network |
| Interface | enp0s3 | enp0s8 | enp0s9 |
| IP Address | 10.0.2.15 | 192.168.56.102 | 10.10.10.30 |
| Purpose | Internet | Management | Security Testing |

### Adapter 1 — NAT

Provides internet connectivity for software installation,
package updates, and security rule updates.

### Adapter 2 — Host-Only

Provides communication between the physical Windows host
and the Ubuntu security server.

Used for:

- Wazuh Dashboard access
- Windows endpoint monitoring
- Security server management

### Adapter 3 — Internal Network

| Setting | Value |
|---|---|
| Network Name | soclab |
| Subnet | 10.10.10.0/24 |
| Promiscuous Mode | Allow VMs |
| Cable Connected | Enabled |

Provides a dedicated network for cybersecurity testing
and network traffic monitoring through Suricata.

## 4. Kali Linux

Kali Linux serves as the offensive security workstation.

| Setting | Value |
|---|---|
| Network Type | Internal Network |
| Network Name | soclab |
| IP Address | 10.10.10.10 |
| Subnet Mask | 255.255.255.0 |

Primary use cases:

- Network reconnaissance
- Vulnerability assessment
- Penetration testing
- Detection validation
- Security simulations

## 5. Metasploitable 2

Metasploitable 2 provides an intentionally vulnerable
environment for authorized cybersecurity testing.

| Setting | Value |
|---|---|
| Network Type | Internal Network |
| Network Name | soclab |
| IP Address | 10.10.10.20 |
| Subnet Mask | 255.255.255.0 |

The vulnerable machine is intended to remain separated
from external and production networks.

## 6. Network Verification

### Display Network Interfaces

```bash
ip addr
```

Purpose: Identify network interfaces and verify
assigned IP addresses.

### Display Routing Table

```bash
ip route
```

Purpose: Inspect network routes and default gateways.

### Verify Internal Network Connectivity

From Kali Linux:

```bash
ping -c 5 10.10.10.20
```

Purpose: Test connectivity between Kali Linux and
Metasploitable 2.

### Verify Network Traffic Visibility

From the Ubuntu security server:

```bash
sudo tcpdump -ni enp0s9
```

Purpose: Observe network traffic on the internal
cybersecurity testing network.

## 7. Security Considerations

- Use private IP addresses.
- Avoid exposing vulnerable machines to public networks.
- Restrict penetration testing to authorized targets.
- Verify network isolation and port-forwarding settings.
- Protect administrative credentials.
- Use virtual machine snapshots before high-risk exercises.

## 8. Validation Status

| Component | Status |
|---|---|
| Virtual Machine Deployment | Completed |
| Internal Network Configuration | Completed |
| Host-Only Communication | Verified |
| Internal Network Traffic Visibility | Verified |
| Suricata Network Monitoring | Verified |
| Complete Network Isolation Audit | Verified |

## 9. Network Architecture

See the complete
[Cybersecurity Home Lab Architecture](../Architecture/README.md).
