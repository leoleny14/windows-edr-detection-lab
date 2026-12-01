# Lab Architecture

## 1. Overview

This project uses Splunk Enterprise and Sysmon to collect, monitor, and analyze Windows endpoint activity in a virtualized lab environment.

The lab was built using Oracle VirtualBox and consists of three main components:

- **Kali Linux:** Host machine used to manage the virtual environment.
- **Ubuntu Server 24.04:** Runs Splunk Enterprise and receives endpoint telemetry.
- **Windows 11:** Monitored endpoint running Sysmon and Splunk Universal Forwarder.

## 2. Network Architecture

The virtual environment uses two network connections:

- **Host-only network:** Allows communication between the host and the virtual machines.
- **NAT:** Provides internet access to the virtual machines when required.

Lab network addresses observed during setup:

| Component | Network Role |
|---|---|
| Kali Linux host-only interface | `Virtualization host` |
| Ubuntu Splunk server | `Splunk Enterprise server` |
| Windows 11 endpoint | `Monitored endpoint` |

The Windows endpoint address may change depending on the virtual network configuration.

## 3. Data Collection and Forwarding

The telemetry pipeline works as follows:

1. Sysmon monitors activity on the Windows 11 endpoint.
2. Sysmon writes events to the Windows Event Log channel:
   `Microsoft-Windows-Sysmon/Operational`.
3. Splunk Universal Forwarder collects the Sysmon events.
4. The Universal Forwarder sends the events to Splunk Enterprise over TCP port `9997`.
5. Splunk Enterprise indexes the events in the `main` index.
6. SPL searches analyze the collected telemetry and support detection alerts and dashboard panels.

## 4. Network Ports

| Port | Component | Purpose |
|---|---|---|
| TCP 9997 | Splunk Receiving | Receives forwarded endpoint events |
| TCP 8000 | Splunk Web | Web interface for searches, alerts, and dashboards |

## 5. Monitoring and Detection

Collected Sysmon telemetry is analyzed using Splunk Processing Language (SPL).

The project includes:

- Eight scheduled detection rules.
- A Windows endpoint detection overview dashboard.
- Detection validation using controlled and harmless test activities.
- Event analysis covering process execution, PowerShell activity, network connections, DNS queries, and other endpoint behaviors.

## 6. Architecture Diagram

```text
                 Kali Linux Host
                 Oracle VirtualBox
                         |
             Host-only Network / NAT
                         |
             +-----------+-----------+
             |                       |
      Ubuntu Server 24.04       Windows 11
      Splunk Enterprise         Monitored Endpoint
             |                       |
             |                 Sysmon
             |                       |
             |             Windows Event Log
             |                       |
             |             Splunk Universal
             |                Forwarder
             |                       |
             +<------ TCP 9997 ------+
             |
       Splunk Index: main
             |
       SPL Detection Searches
             |
       Scheduled Alerts
             |
       Detection Dashboard
```

## 7. Scope and Limitations

This is a lab-based endpoint monitoring and detection engineering project built with Splunk Enterprise and Sysmon.

It demonstrates endpoint telemetry collection, centralized log analysis, SPL-based detection logic, alert configuration, and dashboard development.

It is not a standalone commercial EDR product and does not implement automated endpoint isolation or response.
