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
 <img width="782" height="244" alt="Det1" src="https://github.com/user-attachments/assets/0642b21a-d6b5-4b8c-9e1c-c8763bf01157" />


### DET-002 — Suspicious PowerShell Execution

- **Objective:** Identify potentially suspicious encoded PowerShell commands.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell execution with encoded command arguments.
- **Validation:** Harmless encoded PowerShell command.
 <img width="773" height="200" alt="Det2" src="https://github.com/user-attachments/assets/b819ebad-29f3-4bfe-8012-8ddc8014dcbe" />


### DET-003 — PowerShell Child Process

- **Objective:** Identify child processes spawned by PowerShell.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell launching another process.
- **Validation:** PowerShell launching another PowerShell process.
 <img width="781" height="245" alt="Det3" src="https://github.com/user-attachments/assets/61803025-fe8f-4aa1-9cf1-3427e8f825ed" />


### DET-004 — PowerShell Script from Temp

- **Objective:** Identify PowerShell scripts executed from temporary directories.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell execution involving a script in a Temp directory.
- **Validation:** Harmless test script executed from Temp.
 <img width="781" height="245" alt="Det4" src="https://github.com/user-attachments/assets/99cf5ecf-bc29-4446-b659-c9bacc4cf047" />


### DET-005 — Network Connection to Splunk Receiver

- **Objective:** Monitor network connections involving the Splunk receiving port.
- **Telemetry:** Sysmon network connection events.
- **Relevant activity:** Connection attempts to TCP port 9997.
- **Validation:** Connectivity test against the Splunk receiver.
 <img width="781" height="245" alt="Det5" src="https://github.com/user-attachments/assets/302fe043-e460-4310-b8ea-a03beb9aff7f" />


### DET-006 — PowerShell DNS Query

- **Objective:** Monitor DNS queries initiated by PowerShell.
- **Telemetry:** Sysmon DNS query events.
- **Relevant activity:** DNS lookup activity associated with PowerShell.
- **Validation:** PowerShell DNS lookup against a test domain.
 <img width="770" height="182" alt="Det6" src="https://github.com/user-attachments/assets/07460a21-8968-4127-b179-adbc8d93b514" />


### DET-007 — PowerShell Launching Command Prompt

- **Objective:** Identify PowerShell launching the Windows command interpreter.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** PowerShell spawning `cmd.exe`.
- **Validation:** Harmless command prompt execution initiated by PowerShell.
 <img width="787" height="281" alt="Det7" src="https://github.com/user-attachments/assets/fa7fd6a8-569c-46eb-ad7d-11f9979196cf" />


### DET-008 — Certutil File Encoding

- **Objective:** Identify file encoding activity involving the Windows certutil utility.
- **Telemetry:** Sysmon process creation events.
- **Relevant activity:** Execution of `certutil` with file encoding arguments.
- **Validation:** Encoding of a harmless text file.
 <img width="779" height="208" alt="Det8" src="https://github.com/user-attachments/assets/9d1a81d9-0b0d-404e-90be-4afd5dd6ba3f" />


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
