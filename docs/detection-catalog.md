# Detection Catalog

## 1. Overview

This catalog documents the eight detection rules implemented in the Windows EDR Detection Lab.

Each rule uses Sysmon telemetry collected from the Windows 11 endpoint and analyzed in Splunk Enterprise using Splunk Processing Language (SPL).

## 2. Detection Rules

| ID | Detection Name | Primary Focus |
|---|---|---|
| DET-001 | Local Group Modification | Changes to local group membership |
| DET-002 | Suspicious PowerShell Execution | Encoded PowerShell commands |
| DET-003 | PowerShell Child Process | PowerShell spawning child processes |
| DET-004 | PowerShell Script from Temp | Scripts executed from temporary directories |
| DET-005 | Network Connection to Splunk Receiver | Connections to the Splunk receiving port |
| DET-006 | PowerShell DNS Query | DNS queries initiated by PowerShell |
| DET-007 | PowerShell Launching Command Prompt | PowerShell launching `cmd.exe` |
| DET-008 | Certutil File Encoding | File encoding activity using certutil |

## 3. Detection Details

### DET-001 — Local Group Modification

- **Objective:** Identify local group membership modification activity.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** Execution of `net.exe` to modify local groups.
- **Validation:** Harmless test local group creation.

### DET-002 — Suspicious PowerShell Execution

- **Objective:** Identify potentially suspicious encoded PowerShell commands.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell execution with encoded command arguments.
- **Validation:** Harmless encoded PowerShell command.

### DET-003 — PowerShell Child Process

- **Objective:** Identify child processes spawned by PowerShell.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell launching another process.
- **Validation:** PowerShell launching another PowerShell process.

### DET-004 — PowerShell Script from Temp

- **Objective:** Identify PowerShell scripts executed from temporary directories.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell execution involving a script in a Temp directory.
- **Validation:** Harmless test script executed from Temp.

### DET-005 — Network Connection to Splunk Receiver

- **Objective:** Monitor network connections involving the Splunk receiving port.
- **Telemetry:** Sysmon network connection events.
- **Relevant activity:** Connection attempts to TCP port 9997.
- **Validation:** Connectivity test against the Splunk receiver.

### DET-006 — PowerShell DNS Query

- **Objective:** Monitor DNS queries initiated by PowerShell.
- **Telemetry:** Sysmon DNS query events.
- **Relevant activity:** DNS lookup activity associated with PowerShell.
- **Validation:** PowerShell DNS lookup against a test domain.

### DET-007 — PowerShell Launching Command Prompt

- **Objective:** Identify PowerShell launching the Windows command interpreter.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell spawning `cmd.exe`.
- **Validation:** Harmless command prompt execution initiated by PowerShell.

### DET-008 — Certutil File Encoding

- **Objective:** Identify file encoding activity involving the Windows certutil utility.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** Execution of `certutil` with file encoding arguments.
- **Validation:** Encoding of a harmless text file.

## 4. Alert Configuration

The detection rules were configured as scheduled Splunk alerts with the following common settings:

| Setting | Configuration |
|---|---|
| Schedule | Every 5 minutes |
| Search window | Last 15 minutes |
| Trigger condition | Number of results greater than 0 |
| Trigger behavior | Once |
| Severity | Medium |
| Status | Enabled |
| Email notifications | Disabled |

## 5. Detection Scope and Limitations

These rules focus on selected endpoint behaviors and provide visibility into specific activities that may be relevant during security investigations.

A detection match does not automatically mean malicious activity occurred. Legitimate administrative actions and normal system behavior may also match some detection conditions.

The rules are intended for educational and portfolio demonstration purposes. Further tuning, additional test cases, and false-positive analysis would be required before using them in a production environment.

## 6. Related Documentation

- [Lab Architecture](architecture.md)
- [Detection Validation](validation.md)
