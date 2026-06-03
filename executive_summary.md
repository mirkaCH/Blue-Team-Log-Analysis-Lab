# Final Report - Blue Team Log Analysis Lab

## Incident Title

Suspicious PowerShell Execution on Windows Endpoint

## Analyst

Miroslawa Chatys

## Executive Summary

A suspicious PowerShell execution was identified on endpoint `WIN-MKT-024` under the `marketing_user` account. The process chain shows that `OUTLOOK.EXE` launched `powershell.exe`, followed by download activity using `certutil.exe` and execution of `update.exe` from the user's Temp directory.

The activity is suspicious and consistent with phishing-led endpoint compromise. The case should be escalated to SOC for deeper investigation.

## Key Findings

- Affected endpoint: `WIN-MKT-024`
- Affected user: `marketing_user`
- Main Windows Event ID: `4688`
- Suspicious parent process: `OUTLOOK.EXE`
- Suspicious process: `powershell.exe`
- Suspicious arguments: `-EncodedCommand`, `-ExecutionPolicy Bypass`
- Download utility observed: `certutil.exe`
- Suspicious executable: `update.exe`
- Suspicious execution path: `C:\Users\marketing_user\AppData\Local\Temp\update.exe`

## Recommended Actions

1. Preserve endpoint logs and related artifacts.
2. Confirm whether any authorised IT activity occurred.
3. Review related network connections.
4. Collect file hash if available.
5. Isolate the endpoint if active compromise is suspected.
6. Reset user credentials if phishing interaction is confirmed.
7. Escalate to SOC for deeper investigation.

## Conclusion

The activity should not be closed as benign without further review. The suspicious process chain and command-line indicators justify escalation to SOC.
