# Limitations and Future Work

## 1. Current Limitations

This project is an educational endpoint monitoring and detection engineering lab. It demonstrates practical SIEM capabilities but has limitations.

### Detection Coverage

- The eight detection rules focus on specific behaviors and command patterns.
- They do not cover every possible attack technique or variation.
- Some rules may generate false positives when legitimate administrative activity matches their conditions.
- Detection effectiveness depends on the telemetry collected by Sysmon and the quality of the SPL searches.

### Endpoint Response

- The lab provides monitoring, analysis, and alerting capabilities.
- It does not automatically isolate compromised endpoints.
- It does not implement automated remediation or incident response actions.

### Environment

- Testing was performed using a single Windows 11 endpoint.
- Splunk Enterprise runs in a virtualized environment.
- The lab does not represent a production enterprise network.

## 2. Future Improvements

The following improvements could extend the project's capabilities:

| Area | Planned Improvement |
|---|---|
| Detection Engineering | Expand detection coverage with additional Sysmon events and SPL searches |
| MITRE ATT&CK | Map detection rules to relevant ATT&CK techniques |
| Alert Tuning | Reduce false positives and improve detection precision |
| Threat Simulation | Perform additional controlled attack simulations |
| Investigation | Create detailed incident investigation reports |
| Dashboard | Add more visualizations and investigation-focused panels |
| Endpoint Coverage | Integrate additional monitored endpoints |
| Response | Explore safe, controlled incident response workflows |

## 3. Learning Outcomes

Building this lab provided practical experience with:

- Windows endpoint telemetry collection.
- Sysmon configuration and event analysis.
- Splunk Enterprise administration.
- Splunk Universal Forwarder configuration.
- SPL search development.
- Scheduled detection alerts.
- Security dashboard creation.
- Detection validation and troubleshooting.

## 4. Conclusion

This project represents an ongoing practical exercise in security monitoring and detection engineering.

Future development will focus on improving detection quality, expanding telemetry coverage, documenting investigations, and exploring additional security monitoring techniques.
