# Windows Endpoint — Installation and Configuration

## 1. Objective

Configure the physical Windows endpoint for centralized
security monitoring within the Cybersecurity Home Lab.

Primary objectives:

- Endpoint security monitoring
- Windows security event collection
- Process execution monitoring
- Authentication monitoring
- Threat detection and investigation
- MITRE ATT&CK analysis
- Future attack simulation and detection validation

## 2. System Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows 10 Pro |
| Machine Type | Physical Host |
| Management IP | 192.168.56.1 |
| Security Server | 192.168.56.102 |
| Monitoring Tools | Wazuh Agent and Sysmon |
| Wazuh Agent ID | 001 |
| Wazuh Agent Name | My-Windows-PC |
| Wazuh Agent Version | 4.14.11 |

## 3. Network Configuration

The Windows endpoint communicates with the Ubuntu
security server through the VirtualBox host-only network.

### Verify Network Configuration

Open PowerShell:

```powershell
ipconfig
```

Purpose: Display network adapters and assigned
IP addresses.

### Verify Security Server Connectivity

```powershell
ping 192.168.56.102
```

Purpose: Test connectivity with the security server.

### Verify Wazuh Communication Port

```powershell
Test-NetConnection 192.168.56.102 -Port 1514
```

Purpose: Verify TCP connectivity to the Wazuh Manager.

## 4. Wazuh Agent Configuration

The Wazuh agent collects Windows security events
and forwards them to the centralized security server.

### Installation Reference

Official Wazuh documentation:

https://documentation.wazuh.com/

### Configuration File

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

### Manager Connection Settings

Relevant configuration excerpt:

```xml
<client>
  <server>
    <address>192.168.56.102</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Purpose: Establish communication with the centralized
Wazuh Manager.

Existing enrollment and client settings must be preserved.

### Verify Agent Service

Open PowerShell as Administrator:

```powershell
Get-Service WazuhSvc
```

Purpose: Verify the operational status of the agent.

### Restart Wazuh Agent

```powershell
Restart-Service WazuhSvc
```

Purpose: Apply configuration changes.

### Configure Automatic Startup

```powershell
Set-Service -Name WazuhSvc -StartupType Automatic
```

Purpose: Configure the agent to start automatically
when Windows boots.

### Manager-Side Verification

On the Ubuntu security server:

```bash
sudo /var/ossec/bin/agent_control -l
```

Observed result:

| Agent ID | Agent Name | Status |
|---|---|---|
| 001 | My-Windows-PC | Active |

## 5. Sysmon Configuration

Microsoft Sysinternals System Monitor (Sysmon)
provides detailed endpoint activity telemetry.

### Official Installation Reference

https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

### Verify Sysmon Service

```powershell
Get-Service *Sysmon*
```

Purpose: Confirm that the Sysmon service is installed
and running.

### Sysmon Event Log Location

```text
Microsoft-Windows-Sysmon/Operational
```

### Inspect Recent Sysmon Events

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

Purpose: Inspect recent endpoint activity recorded
by Sysmon.

### Common Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |
| 11 | File Creation |
| 12 | Registry Object Creation or Deletion |
| 13 | Registry Value Modification |
| 22 | DNS Query |

Event availability depends on the active Sysmon
configuration.

## 6. Sysmon and Wazuh Integration

Edit the Wazuh agent configuration file using
administrator privileges.

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the following block inside the existing
ossec_config section:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Purpose: Configure Wazuh to collect Sysmon events.

### Restart the Agent

```powershell
Restart-Service WazuhSvc
```

### Verify Integration

Access the Wazuh Dashboard from the Windows host:

```text
https://192.168.56.102
```

Sysmon Event ID 1 was successfully observed,
confirming process creation event collection.

## 7. Windows Security Event Monitoring

Windows security logs provide visibility into
authentication and account activity.

### Inspect Recent Security Events

```powershell
Get-WinEvent -LogName Security -MaxEvents 10
```

### Common Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4634 | Logoff |
| 4672 | Special Privileges Assigned |
| 4688 | Process Creation |
| 4720 | User Account Created |
| 4726 | User Account Deleted |

Event availability depends on Windows audit policy.

Windows Security Event ID 4624 was successfully
observed in Wazuh.

## 8. Security Alert Investigation

During endpoint monitoring, Wazuh generated
an alert associated with account discovery activity.

### Observed Alert Details

| Component | Value |
|---|---|
| Wazuh Rule | 92031 |
| Process | net.exe |
| Command | net user |
| Parent Process | wazuh-agent.exe |
| Execution Account | SYSTEM |
| MITRE ATT&CK | T1087.001 |

### Analysis

The parent process and execution context suggested
that the activity was associated with legitimate
Wazuh inventory collection.

### Assessment

Likely benign administrative activity.

The investigation demonstrates the importance of
reviewing process ancestry, execution context,
and command-line information before classifying
an alert as malicious.

## 9. Host Availability and Power Management

The physical Windows host runs the VirtualBox
infrastructure.

Host sleep can interrupt virtual machine availability,
security monitoring, and time synchronization.

### Inspect Power Configuration

```powershell
powercfg /a
```

Purpose: Identify supported system sleep states.

### Recommended Configuration

- Prevent automatic sleep while running lab exercises.
- Maintain virtual machine availability.
- Verify security services after host interruptions.
- Monitor system resource utilization.

## 10. Security Considerations

- Protect administrative credentials.
- Maintain Windows security updates.
- Review endpoint security alerts.
- Avoid disabling endpoint protection.
- Restrict access to management interfaces.
- Use disposable virtual machines for destructive testing.
- Exclude sensitive endpoint information from GitHub.

## 11. Validation Results

| Component | Status |
|---|---|
| Windows Endpoint Configuration | Completed |
| Wazuh Agent Registration | Verified |
| Wazuh Agent Communication | Verified |
| Sysmon Installation | Verified |
| Sysmon Service | Verified |
| Sysmon-Wazuh Integration | Verified |
| Successful Logon Monitoring | Verified |
| Process Creation Monitoring | Verified |
| Account Discovery Alert Analysis | Completed |
| Automatic Startup After Reboot | Verified  |
| Windows Attack Simulation | Verified  |
| Malware Analysis | Verified  |
| Incident Response Exercise | Verified  |

## 12. Related Documentation

- [Lab Setup](README.md)
- [VirtualBox Configuration](VirtualBox.md)
- [Ubuntu Security Server](Ubuntu-Security-Server.md)
- [Kali Linux](Kali-Linux.md)
- [Metasploitable 2](Metasploitable-2.md)
- [Network Architecture](../Architecture/README.md)
