[README.md](https://github.com/user-attachments/files/28574557/README.md)
# Blue Team CTF Log Analysis Lab

**Author:** Miroslawa Chatys  
**Target roles:** SOC Support Specialist / Junior SOC Analyst  
**Project type:** Blue Team CTF / SOC investigation challenge  
**Focus:** Windows Event Logs, PowerShell activity, suspicious process execution, Event ID 4688, SPL/KQL-style queries, IOC extraction, MITRE ATT&CK mapping, and SOC investigation reporting.

---

## Project Summary

This project is a **Blue Team CTF-style log analysis challenge** created to practise SOC investigation workflows using simulated security logs.

The challenge is designed as a realistic investigation scenario where a suspicious PowerShell alert is triggered on a Windows endpoint. The goal is to analyse the evidence, answer investigation questions, identify indicators of compromise, map the activity to MITRE ATT&CK, and write a clear SOC-style final report.

All data in this project is simulated for learning and portfolio purposes only.

---

## CTF Scenario

You are working as a junior SOC analyst / SOC support specialist.

A suspicious PowerShell activity alert was observed on a Windows endpoint. The activity includes process creation events, command-line indicators, and potentially suspicious execution patterns.

Your task is to investigate the simulated logs and answer the CTF-style questions:

- Which host was affected?
- Which user account was involved?
- What process activity was observed?
- Was PowerShell used in a suspicious way?
- What parent process launched PowerShell?
- Were there any suspicious command-line arguments?
- Are there any indicators of compromise?
- Which MITRE ATT&CK techniques apply?
- Should the case be escalated to SOC?
- What containment or remediation actions should be recommended?

---

## Repository Structure

```text
challenge/       CTF scenario, questions, and answers
data/            Simulated Windows, PowerShell, and network logs
queries/         SPL and KQL-style investigation queries
analysis/        Investigation steps, timeline, and IOC review
reports/         Final CTF report and executive summary
mitre/           MITRE ATT&CK mapping
screenshots/     Portfolio screenshots
docs/            Interview explanation and project notes
```

---

## What This CTF Demonstrates

This project demonstrates:

- Blue Team CTF investigation methodology
- Windows Event Log analysis
- Event ID 4688 process creation review
- Suspicious PowerShell activity triage
- Parent-child process chain analysis
- Command-line analysis
- IOC extraction
- SPL-style investigation queries
- KQL-style investigation queries
- MITRE ATT&CK mapping
- SOC escalation decision-making
- Incident report writing
- Clear technical documentation

---

## CTF Investigation Workflow

The workflow used in this project follows a SOC investigation structure:

1. Read the CTF scenario.
2. Review the simulated log files.
3. Identify the affected host and user.
4. Analyse Windows Event ID 4688 process creation events.
5. Review suspicious PowerShell command-line activity.
6. Identify parent and child process relationships.
7. Extract indicators of compromise.
8. Map the activity to MITRE ATT&CK.
9. Answer the CTF questions.
10. Write the final SOC-style report.
11. Recommend containment and escalation actions.

---

## Example Investigation Logic

A suspicious PowerShell event should be reviewed by checking:

- the affected endpoint,
- the user account,
- Event ID 4688 process creation,
- the parent process,
- the command line,
- encoded or obfuscated commands,
- suspicious download activity,
- related network connections,
- file paths and executable names,
- whether the activity matches authorised IT behaviour.

If the activity is not authorised or contains suspicious indicators, the case should be documented and escalated for deeper SOC review.

---

## Tools and Concepts Used

This CTF-style lab uses simulated data and SOC investigation methodology involving:

- Windows Event ID 4688
- PowerShell activity analysis
- CSV log review
- SPL-style queries
- KQL-style queries
- MITRE ATT&CK
- IOC documentation
- Timeline analysis
- Incident reporting
- GitHub portfolio documentation

A lightweight local lab setup may be used to review the files consistently, but the main focus of this project is **Blue Team CTF log analysis**, not infrastructure engineering.

---

## Interview Explanation

This is a Blue Team CTF-style investigation focused on suspicious Windows endpoint activity and PowerShell execution. I used simulated logs to practise reviewing process creation events, identifying suspicious command-line behaviour, extracting indicators of compromise, mapping activity to MITRE ATT&CK, answering CTF-style investigation questions, and writing a SOC-style final report.

The project demonstrates structured investigation, log analysis, technical curiosity, documentation skills, and clear escalation thinking.

---

## Disclaimer

All logs, screenshots, indicators, questions, answers, and reports in this repository are simulated for educational and portfolio purposes only. No real customer, employer, or production data is included.

