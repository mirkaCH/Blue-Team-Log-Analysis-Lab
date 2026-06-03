# Blue Team Log Analysis Lab

**Author:** Miroslawa Chatys  
**Target roles:** SOC Support Specialist / Junior SOC Analyst  
**Project type:** Blue Team / SOC lab  
**Focus:** Windows Event Logs, suspicious PowerShell, Event ID 4688, endpoint triage, log analysis, SPL/KQL-style queries, IOC extraction, MITRE ATT&CK mapping, and incident documentation.

## Project Summary

This project is a Blue Team log analysis lab that demonstrates how to review simulated endpoint security logs and identify suspicious PowerShell activity.

The focus is SOC analysis, not infrastructure engineering. The project includes an optional lightweight local lab setup so the analysis can be repeated consistently.

## Scenario

A security alert identifies suspicious PowerShell execution on a Windows endpoint. The affected user opened an email attachment in Outlook. Shortly afterward, PowerShell was launched with suspicious command-line arguments, followed by download activity and execution of a file from the user's Temp directory.

## What This Project Demonstrates

- Windows Event ID 4688 process creation analysis
- Suspicious PowerShell triage
- Parent-child process chain review
- Endpoint alert investigation
- IOC extraction
- SPL and KQL-style investigation queries
- MITRE ATT&CK mapping
- Ticket-style documentation and SOC escalation reasoning
- Repeatable local lab practice using a simple container-based setup

## Repository Structure

```text
data/          Simulated CSV logs
scripts/       Simple Python log analysis script
queries/       SPL and KQL-style investigation queries
analysis/      Investigation steps, timeline, and IOC notes
reports/       Final report and executive summary
mitre/         MITRE ATT&CK mapping
screenshots/   Portfolio screenshots
lab/           Optional local lab setup files
docs/          Interview explanation and project notes
```

## How to Run the Lab Locally

### Option 1 - Run with Python

```bash
python scripts/analyze_logs.py
```

### Option 2 - Run with a container-based setup

```bash
docker compose up --build
```

The main purpose is to practise repeatable log analysis using simulated data.

## Key Finding

The most suspicious activity is the process chain:

```text
OUTLOOK.EXE -> powershell.exe -> certutil.exe -> update.exe
```

This is suspicious because email applications should not normally launch PowerShell to download or execute files.

## Interview Explanation

This project shows how I would analyse a suspicious endpoint alert using simulated Windows logs. I reviewed Event ID 4688 process creation events, identified a suspicious parent-child process chain, extracted indicators of compromise, mapped the behaviour to MITRE ATT&CK, and documented recommended containment and escalation steps.

## Disclaimer

All data is simulated for learning and portfolio purposes only. No real customer, employer, or production data is included.
