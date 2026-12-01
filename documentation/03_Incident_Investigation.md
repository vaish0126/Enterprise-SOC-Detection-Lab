# PowerShell investigation — controlled lab case

## Scope
Review PowerShell process creation candidates in Splunk using Sysmon Event ID 1. This is a simulated investigation and does not represent a confirmed security incident.

## Observations
| Evidence | Interpretation |
|---|---|
| splunk-powershell.exe launched by splunkd.exe under the forwarder installation directory | Expected forwarder-related activity candidate; used for tuning |
| powershell.exe launched by explorer.exe | Consistent with interactive execution; requires context |
| powershell.exe with -EncodedCommand | Encoded execution indicator; retained after tuning |
| powershell.exe launched by CompatTelRunner.exe | Possible Windows compatibility activity; not independently verified as benign |
| PowerShell network connection to lab receiver port 9997 | Lab network activity; not evidence of exfiltration |

## Analyst workflow
1. Identify the event timestamp, host, user, process image, command line and parent image.
2. Compare the image/parent pair with expected software behavior.
3. Review encoded commands safely as text without executing decoded content; correlate with nearby process and network events where possible.
4. Check whether the activity matches authorized lab tests. Escalate unexplained or suspicious behavior for further review in a real environment.
5. Document the rationale, uncertainty and any proposed tuning; avoid broad exclusions of PowerShell.

## Outcome
The observed forwarder pattern was selected for narrow filtering. Interactive and encoded PowerShell events remained visible in the tuned dashboard. Other retained events still require analyst judgment. No compromise, containment action or production incident closure is claimed.

## Evidence and gaps
Refer to the PowerShell detection, alert, investigation, encoded execution and tuning screenshots in `screenshots/`. Exact alert delivery details, a full event-by-event disposition and independent signature/hash verification are not established by the available evidence. The workflow above includes recommended analyst checks, not a claim that every check was performed.
