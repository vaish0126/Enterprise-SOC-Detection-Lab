# Lab architecture

## Objective
Build an isolated, enterprise-style SOC learning environment for endpoint telemetry collection, SPL detection development, dashboard monitoring and investigation. This is a personal lab, not a production deployment.

## Environment
| Component | Role |
|---|---|
| Windows 11 host | Splunk Enterprise search and visualization |
| VMware Workstation / Windows 10 guest | Endpoint and controlled test activity |
| Windows Sysmon | Process creation, network connection and process termination telemetry |
| Splunk Universal Forwarder | Endpoint log forwarding |
| VMware NAT (VMnet8) | Lab connectivity |

## Data flow
```mermaid
flowchart LR
 A[Windows 10 test activity] --> B[Sysmon Operational log]
 B --> C[Splunk Universal Forwarder]
 C -->|TCP 9997| D[Splunk Enterprise on host]
 D --> E[SPL searches]
 E --> F[SOC dashboard and analyst review]
```

The lab uses `index=main source="*Sysmon*"`. Sysmon Event IDs 1, 3 and 5 represent process creation, network connection and process termination respectively. The host receiver uses TCP 9997; the Splunk web interface is accessed locally on port 8000. Lab-specific network addresses are omitted for portability.

## Dashboard
The exported Classic dashboard has ten panels: three counters, an hourly event trend, an event-ID distribution and five detection tables. Overview searches use `-24h@h` to `now`; detection tables use `-7d@h` to `now`.

## Reproduction and checks
Install and configure Sysmon on an authorized test endpoint, configure the forwarder to collect its Operational log, enable the Splunk receiver and restrict the host firewall rule to the lab network. Verify ingestion with a harmless process launch and confirm Event ID 1 in Splunk. Import the dashboard XML into a Classic dashboard and adapt index/source and paths to the environment. The exact Sysmon configuration and forwarder configuration are not included in this documentation; these must be supplied by the operator.

## Evidence
See the repository's `screenshots/` folder for process creation, ingestion and dashboard captures. One dashboard snapshot showed 2,348 Sysmon events, 576 process creations and 1,274 network connections; these are time-window-specific counts, not lifetime totals.
