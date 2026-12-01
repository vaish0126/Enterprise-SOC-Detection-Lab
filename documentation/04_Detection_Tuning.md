# PowerShell detection tuning

## Problem and change
The broad PowerShell executable-suffix search included frequent Splunk Universal Forwarder activity. The tuned rule filters only events whose lowercased image and parent image both match the expected full forwarder installation paths (`splunk-powershell.exe` and `splunkd.exe` respectively). Other matching PowerShell events remain available for review.

## Measured results
| Metric | Initial measurement | Latest measurement |
|---|---:|---:|
| Before tuning | 802 | 832 |
| Expected Splunk events | 785 | 815 |
| After tuning | 17 | 17 |
| Estimated noise reduction | 97.88% | 97.96% |

The latest screenshot shows a search interval of November 23, 2026, 8:00 PM through November 30, 2026, 8:58:52 PM, as displayed in Splunk. The earlier measurement used an earlier end time. The later search used exact lowercased path equality; the earlier measurement used regex matching. Counts are therefore snapshots, not a controlled comparison between identical search windows.

Calculation: `(815 / 832) × 100 = 97.96%` (rounded). The 17 remaining candidates represent approximately 2.04% of the latest baseline.

## Validation
The tuned dashboard retained interactive PowerShell launches and encoded PowerShell executions from the lab. The screenshots demonstrate retained examples, not exhaustive recall testing. The latest measurement is an estimated candidate-volume reduction based on expected process paths, not a verified false-positive reduction or accuracy metric.

## Risk and future validation
A legitimate-looking path and parent process do not prove benign behavior. In a production environment, validate publisher signatures, hashes, command-line behavior and software inventory before approving exclusions. Retain raw telemetry and periodically review excluded events. Repeat tests with fixed time bounds, labeled benign and simulated suspicious cases, and document any missed detections.

## Evidence
See `screenshots/12_PowerShell_Detection_Tuning.png` (latest statistics capture; verify filename case against the repository) and the dashboard detection captures.
