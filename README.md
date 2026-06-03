[README.md](https://github.com/user-attachments/files/28574557/README.md)
# Blue Team Log Analysis Lab

**Author:** Miroslawa Chatys  
**Target roles:** SOC Support Specialist / Junior SOC Analyst  
**Project type:** Blue Team / SOC log analysis lab  
**Focus:** Windows Event Logs, PowerShell activity, suspicious process execution, SPL/KQL-style queries, IOC extraction, MITRE ATT&CK mapping, and SOC investigation documentation.

---

## Project Summary

This project is a Blue Team log analysis lab created to practise SOC investigation workflows using simulated security logs.

The lab focuses on suspicious Windows endpoint activity involving PowerShell, process creation events, and possible malicious execution. The goal is to demonstrate how a junior SOC analyst or SOC support specialist can review logs, identify suspicious behaviour, extract indicators of compromise, document findings, and recommend escalation or containment actions.

All data in this project is simulated for learning and portfolio purposes only.

---

## Scenario

A suspicious PowerShell activity alert was observed on a Windows endpoint. The activity includes process creation events, command-line indicators, and potentially suspicious execution patterns.

The investigation focuses on answering the following questions:

- Which host was affected?
- Which user account was involved?
- What process activity was observed?
- Was PowerShell used in a suspicious way?
- Are there any indicators of compromise?
- Which MITRE ATT&CK techniques apply?
- What containment or escalation actions should be recommended?

---

## Repository Structure

```text
data/            Simulated security logs
queries/         SPL and KQL-style investigation queries
analysis/        Investigation notes, timeline, and IOC review
reports/         Final report and executive summary
mitre/           MITRE ATT&CK mapping
screenshots/     Portfolio screenshots
docs/            Interview explanation and project notes
```

---

## Skills Demonstrated

This project demonstrates:

- Windows Event Log analysis
- Event ID 4688 process creation review
- Suspicious PowerShell activity triage
- Parent-child process chain analysis
- IOC extraction
- SPL-style investigation queries
- KQL-style investigation queries
- MITRE ATT&CK mapping
- SOC-style documentation
- Incident report writing
- Clear escalation and containment thinking

---

## Investigation Workflow

The workflow used in this project follows a simple SOC investigation structure:

1. Review the alert and identify the affected host.
2. Review the affected user account.
3. Analyse process creation events.
4. Review suspicious PowerShell command-line activity.
5. Identify related network or file indicators.
6. Extract indicators of compromise.
7. Map the behaviour to MITRE ATT&CK.
8. Recommend containment and escalation actions.
9. Document findings in a clear final report.

---

## Example Investigation Logic

A suspicious PowerShell event should be reviewed by checking:

- the process name,
- the parent process,
- the command line,
- the user account,
- the endpoint name,
- the file path,
- any encoded or obfuscated command,
- related network activity,
- whether the activity matches authorised IT behaviour.

If the activity is not authorised or contains suspicious indicators, the case should be documented and escalated for deeper SOC review.

---

## Tools and Concepts Used

This lab uses simulated data and SOC-style methodology involving:

- Windows Event ID 4688
- PowerShell activity analysis
- CSV log review
- SPL-style queries
- KQL-style queries
- MITRE ATT&CK
- IOC documentation
- Incident reporting
- GitHub portfolio documentation

A lightweight local lab setup may be used to review the files consistently, but the main focus of this project is Blue Team log analysis, not infrastructure engineering.

---

## Interview Explanation

This is a Blue Team log analysis lab focused on suspicious Windows endpoint activity and PowerShell investigation. I used simulated logs to practise reviewing process creation events, identifying suspicious command-line behaviour, extracting IOCs, mapping activity to MITRE ATT&CK, and writing a clear SOC-style report.

The project demonstrates structured investigation, technical curiosity, documentation skills, and the ability to explain security findings clearly.

---

## Disclaimer

All logs, screenshots, indicators, and reports in this repository are simulated for educational and portfolio purposes only. No real customer, employer, or production data is included.
