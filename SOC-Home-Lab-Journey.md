# SOC Home Lab Project – Splunk & Windows Telemetry Setup

## Objective

Build a Security Operations Center (SOC) home lab capable of collecting, analyzing, and investigating Windows endpoint telemetry using Splunk Enterprise, Sysmon, and Splunk Universal Forwarder.

## Lab Architecture

### Components

| System                     | Purpose                        |
| -------------------------- | ------------------------------ |
| Ubuntu Server              | Splunk Enterprise SIEM         |
| Windows Enterprise VM      | Endpoint telemetry source      |
| Sysmon                     | Enhanced Windows event logging |
| Splunk Universal Forwarder | Log forwarding agent           |

### Network Layout

Ubuntu Splunk Server:

* IP Address: 10.0.2.15

Windows Enterprise Endpoint:

* Sysmon Installed
* Splunk Universal Forwarder Installed

## Environment Specifications

### Host Machine

* 32 GB RAM
* Windows Host Operating System
* VirtualBox Hypervisor

### Ubuntu Splunk Server

* Ubuntu Server
* Splunk Enterprise Installed
* Splunk Web Interface Accessible
* Port 8000 Enabled

### Windows Endpoint

* Windows Enterprise Evaluation
* Sysmon Installed
* Universal Forwarder Installed

## Implementation Steps

### 1. Ubuntu Server Deployment

* Created Ubuntu virtual machine
* Enabled UEFI firmware
* Installed Ubuntu Server
* Updated system packages
* Installed Splunk Enterprise
* Configured Splunk Web Interface

Verification:

```bash
hostname -I
```

Result:

```text
10.0.2.15
```

### 2. Splunk Enterprise Configuration

* Accessed Splunk Web Interface
* Created administrator account
* Verified web access on port 8000
* Prepared receiving configuration for forwarders

### 3. Windows Endpoint Deployment

* Installed Windows Enterprise Evaluation
* Verified network connectivity
* Confirmed communication with Splunk server

Connectivity Test:

```cmd
ping 10.0.2.15
```

Result:

* Successful ICMP communication between endpoint and Splunk server

### 4. Sysmon Deployment

Downloaded:

* Sysmon
* SwiftOnSecurity Sysmon Configuration

Installation Command:

```powershell
.\sysmon64.exe -accepteula -i .\sysmonconfig-export.xml
```

Outcome:

* Sysmon service installed successfully
* Enhanced endpoint telemetry enabled

### 5. Splunk Universal Forwarder Installation

* Installed Universal Forwarder
* Configured for on-premises Splunk deployment
* Prepared forwarding configuration

### 6. Log Collection Configuration

Configured inputs.conf to collect:

```ini
[WinEventLog://Application]
disabled = 0

[WinEventLog://Security]
disabled = 0

[WinEventLog://System]
disabled = 0

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
```

## Skills Demonstrated

* Virtualization
* Ubuntu Administration
* Splunk Enterprise Deployment
* Windows Event Logging
* Sysmon Configuration
* Log Forwarding
* Network Troubleshooting
* Security Monitoring Fundamentals

## Lessons Learned

* Configuring a SIEM requires both server-side and endpoint-side configuration.
* Sysmon significantly improves endpoint visibility compared to native Windows logs.
* Network connectivity validation is critical before troubleshooting log ingestion.
* Splunk Universal Forwarder provides lightweight endpoint log collection.

## Next Phase

Planned enhancements:

1. Verify event ingestion into Splunk
2. Configure receiving port 9997
3. Create Splunk dashboards
4. Deploy Kali Linux attack workstation
5. Generate attack telemetry
6. Create SOC detection rules
7. Map detections to MITRE ATT&CK techniques

## Project Status

Current Status: Infrastructure Deployment Complete

Phase:

* Splunk Server: Operational
* Windows Endpoint: Operational
* Sysmon: Operational
* Forwarder Configuration: In Progress

Next Milestone:
Validate successful ingestion of Windows and Sysmon telemetry into Splunk.
