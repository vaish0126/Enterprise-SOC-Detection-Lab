# Enterprise SOC & Detection Engineering Lab

A hands-on, enterprise-style security operations lab built with Splunk Enterprise, Windows Sysmon and VMware Workstation to practice endpoint monitoring, detection engineering, alert triage and incident investigation in a controlled environment.

## Project highlights

- Integrated Windows endpoint telemetry with Splunk using the Universal Forwarder.
- Developed five SPL detection searches and a ten-panel SOC monitoring dashboard.
- Mapped detection behaviors to MITRE ATT&CK techniques and assigned provisional severity levels.
- Investigated PowerShell process activity using command lines, parent processes and user context.
- Achieved **97.96% estimated detection candidate-volume reduction** through targeted filtering of expected Splunk forwarder activity while retaining observed interactive and encoded PowerShell test events.

## SOC monitoring dashboard

![SOC dashboard overview](screenshots/10_SOC_Dashboard_Overview.png)

One captured 24-hour dashboard snapshot displayed 2,348 Sysmon events, 576 process creations and 1,274 network connections. These are lab snapshot counts, not lifetime totals.

## Lab architecture

```mermaid
flowchart LR
 A[Windows 10 VM] --> B[Sysmon Operational log]
 B --> C[Splunk Universal Forwarder]
 C -->|TCP 9997| D[Splunk Enterprise on Windows 11 host]
 D --> E[SPL detection searches]
 E --> F[SOC dashboard and analyst review]
```

**Tools:** Splunk Enterprise, Splunk Universal Forwarder, Sysmon, VMware Workstation, Windows 10/11, PowerShell, SPL and MITRE ATT&CK.

**Telemetry:** Sysmon Event ID 1 (process creation), 3 (network connection) and 5 (process termination).

## Detection engineering

| Detection | Sysmon event ID | Severity | ATT&CK mapping |
|---|---:|---|---|
| [PowerShell activity](detections/01_powershell_detection.spl) | 1 | Medium | T1059.001 |
| [Command shell discovery](detections/02_command_shell_discovery.spl) | 1 | Medium | T1059.003 |
| [Script-based network connections](detections/03_script_network_detection.spl) | 3 | Medium | Not assigned |
| [Encoded PowerShell execution](detections/04_encoded_powershell.spl) | 1 | High | T1059.001 |
| [System and network discovery](detections/05_system_network_discovery.spl) | 1 | Medium | T1082, T1016, T1049 |

Severity and technique mappings are configured detection labels, not confirmed incident classifications.

![Dashboard detection panels](screenshots/11_SOC_Dashboard_Detections.png)

## Detection tuning results

The initial PowerShell search captured frequent Splunk Universal Forwarder activity. The tuned search excludes the expected full executable and parent executable path pair rather than excluding all PowerShell activity.

| Metric | Latest measurement |
|---|---:|
| Candidates before tuning | 832 |
| Expected Splunk-related candidates filtered | 815 |
| Candidates retained | 17 |
| Estimated noise reduction | **97.96%** |

![PowerShell detection tuning](screenshots/12_PowerShell_Detection_Tuning.png)

Calculation: 815 / 832 × 100 = 97.96%, rounded. This is a candidate-volume reduction estimate for the captured search interval, not a verified false-positive reduction or detection accuracy measurement. Matching expected paths does not establish benign behavior. Raw telemetry remains available for investigation.

## Investigation and validation

Reviewed process images, command lines, parent processes and user context to distinguish expected forwarder activity from candidates requiring further triage. Interactive and encoded PowerShell events remained visible after tuning. Command shell discovery and script-based network activity were also observed in controlled lab tests.

- [PowerShell alert evidence](screenshots/04_PowerShell_Alert_Triggered.png)
- [PowerShell investigation evidence](screenshots/05_PowerShell_Investigation.png)
- [Encoded PowerShell evidence](screenshots/08_Encoded_PowerShell_Detection.png)

## Repository structure

```text
Enterprise-SOC-Detection-Lab/
├── detections/                         # Five SPL searches
├── documentation/                     # Four technical documents
├── screenshots/                       # Twelve lab evidence images
├── enterprise_soc_monitoring_dashboard.xml
└── README.md
```

## Technical documentation

- [Lab architecture](documentation/01_Lab_Architecture.md)
- [Detection engineering](documentation/02_Detection_Engineering.md)
- [Incident investigation](documentation/03_Incident_Investigation.md)
- [Detection tuning](documentation/04_Detection_Tuning.md)

## Reproduce the lab

1. Configure an authorized Windows test VM with Sysmon and Splunk Universal Forwarder.
2. Enable receiving on Splunk Enterprise and restrict connectivity to the lab network.
3. Verify Sysmon ingestion using `index=main source="*Sysmon*"`.
4. Import the [Classic dashboard XML](enterprise_soc_monitoring_dashboard.xml) into Splunk and adapt paths, index and source as needed.
5. Run the individual SPL searches with an appropriate time range and validate using harmless test activity. Check regex escaping when moving searches between dashboard XML and standalone SPL.

Exact Sysmon and forwarder configuration files are not included. The standalone SPL files require independent execution checks in the target environment.

## Limitations and future improvements

This is a personal learning lab, not a production SOC deployment. Detection coverage and recall have not been exhaustively measured. Future improvements include fixed-window validation with labeled test cases, signature and hash verification of excluded processes, and additional endpoint and network telemetry.
