# Indicators of Compromise

| Type | Indicator | Notes |
|---|---|---|
| Host | WIN-MKT-024 | Affected endpoint |
| User | marketing_user | Affected user |
| Domain | example-update-security[.]com | Simulated suspicious domain |
| URL | hxxp://example-update-security[.]com/update.dat | Defanged simulated URL |
| IP | 203.0.113.55 | Simulated suspicious IP |
| IP | 198.51.100.77 | Simulated blocked destination |
| File | update.exe | Suspicious executable name |
| Path | C:\Users\marketing_user\AppData\Local\Temp\update.exe | Suspicious execution path |
| Process chain | OUTLOOK.EXE -> powershell.exe -> certutil.exe -> update.exe | Suspicious parent-child relationship |
