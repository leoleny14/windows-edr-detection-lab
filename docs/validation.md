# Detection Validation

## 1. Overview

The eight detection rules in this project were validated using controlled activities on the Windows 11 endpoint.

The purpose of validation was to confirm that:

- Sysmon generated the expected telemetry.
- Splunk Universal Forwarder collected and forwarded the events.
- Splunk indexed the events successfully.
- Detection searches identified the relevant activity.
- Configured alerts appeared in Splunk Triggered Alerts.

All validation activities were performed in an isolated lab environment using harmless test commands.

## 2. Validation Results

| ID | Detection Rule | Validation Activity | Result |
|---|---|---|---|
| DET-001 | Local Group Modification | Created a test local group using `net.exe` | Successful |
| DET-002 | Suspicious PowerShell Execution | Executed an encoded PowerShell command | Successful |
| DET-003 | PowerShell Child Process | Used PowerShell to launch another PowerShell process | Successful |
| DET-004 | PowerShell Script from Temp | Executed a harmless test script from the Temp directory | Successful |
| DET-005 | Network Connection to Splunk Receiver | Tested connectivity to the Splunk receiver on TCP port 9997 | Successful |
| DET-006 | PowerShell DNS Query | Performed a DNS lookup for a test domain | Successful |
| DET-007 | PowerShell Launching Command Prompt | Used PowerShell to launch `cmd.exe` | Successful |
| DET-008 | Certutil File Encoding | Encoded a harmless text file using `certutil` | Successful |

## 3. Validation Details

### DET-001 — Local Group Modification

A harmless test local group was created using `net.exe`.

**Purpose:** Validate detection of local group modification activity.

### DET-002 — Suspicious PowerShell Execution

An encoded PowerShell command was executed using a harmless `Start-Sleep` operation.

**Purpose:** Validate detection of encoded PowerShell execution.

### DET-003 — PowerShell Child Process

PowerShell was used to launch another PowerShell process.

**Purpose:** Validate process creation and parent-child process relationships.

### DET-004 — PowerShell Script from Temp

A harmless PowerShell test script was executed from the Windows Temp directory.

**Purpose:** Validate detection of PowerShell scripts executed from temporary locations.

### DET-005 — Network Connection to Splunk Receiver

A connectivity test was performed against the Splunk server on TCP port 9997.

**Purpose:** Validate visibility of network connection activity involving the Splunk receiver.

### DET-006 — PowerShell DNS Query

PowerShell performed a DNS lookup against a test domain.

**Purpose:** Validate visibility of DNS queries initiated by PowerShell.

### DET-007 — PowerShell Launching Command Prompt

PowerShell launched `cmd.exe` to execute a harmless echo command.

**Purpose:** Validate detection of command interpreter execution initiated by PowerShell.

### DET-008 — Certutil File Encoding

A harmless text file was encoded using the Windows `certutil` utility.

**Purpose:** Validate detection of file encoding activity involving certutil.

## 4. Validation Outcome

All eight detection rules were tested, and the corresponding alerts were observed in Splunk during the validation process.

The tests demonstrated that the lab could collect endpoint telemetry, analyze selected behaviors, and generate alerts based on configured detection logic.

## 5. Scope and Limitations

These tests validate the configured detection logic against specific controlled activities. They do not establish that the rules detect every variation of the behaviors described.

Further testing with additional attack simulations, benign activity, and false-positive analysis would improve confidence in the detections.

The validation results represent observations from this lab environment, not a formal security assessment.
