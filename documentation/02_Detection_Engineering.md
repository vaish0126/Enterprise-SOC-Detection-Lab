# Detection engineering

## Approach
Use Sysmon XML telemetry and SPL `rex` extraction to identify process images, command lines, parent processes, users and network destinations. Rules are hunting and triage candidates, not proof of compromise.

| SPL file | Event ID | Logic | Configured severity | Configured ATT&CK |
|---|---|---|---|---|
| `01_powershell_detection.spl` | 1 | PowerShell executable suffix; exclude expected Splunk forwarder image/parent pair | Medium | T1059.001 |
| `02_command_shell_discovery.spl` | 1 | cmd.exe with discovery-related command keywords | Medium | T1059.003 |
| `03_script_network_detection.spl` | 3 | Network connections from PowerShell, pwsh, wscript, cscript or mshta | Medium | Not assigned |
| `04_encoded_powershell.spl` | 1 | PowerShell/pwsh with encoded-command switches | High | T1059.001 |
| `05_system_network_discovery.spl` | 1 | systeminfo, ipconfig or netstat execution | Medium | T1082, T1016, T1049 respectively |

## Running the rules
Open Splunk Search & Reporting, paste the contents of a file in `detections/`, select Last 7 days (or the appropriate test interval), run the search and inspect Statistics. The dashboard supplies its time bounds separately from the standalone SPL files.

## Validation evidence
Dashboard captures show command shell discovery, encoded PowerShell execution, a script-based connection to the lab receiver and system/network discovery. The tuned PowerShell panel retained interactive and encoded PowerShell activity. These are controlled lab observations; they do not establish detection coverage against all attacks.

## Limitations and improvement opportunities
- Severity labels are provisional and require contextual triage.
- Executable suffix and keyword matching can flag legitimate administration and miss renamed executables or alternative syntax.
- The XML uses doubled dollar signs in several regexes for dashboard token escaping. Standalone SPL should be checked for correct escaping and tested in Splunk; exported files have not been independently executed here.
- The general PowerShell rule does not explicitly include pwsh.exe; the encoded and network rules do.
- Script-based network connections are not necessarily malicious and have no configured ATT&CK mapping.
- No claim of comprehensive detection coverage, production alert performance or measured recall is made.
