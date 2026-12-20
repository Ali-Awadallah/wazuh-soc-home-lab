# Wazuh SOC Home Lab

## Overview

This project is a personal SOC home lab built to develop practical security monitoring, alert triage and incident investigation skills using Wazuh.

The lab simulates a corporate workstation monitored through a centralized SIEM. Investigations are conducted from a Tier 1 SOC analyst perspective using available security logs and alerts.

## Lab Environment

- VMware Workstation
- Ubuntu Server
- Wazuh Manager, Indexer and Dashboard
- Windows 11 analyst workstation
- Windows 11 Pro corporate endpoint (CORP-WS01)
- Microsoft Sysmon
- Wazuh File Integrity Monitoring
- Dedicated virtual lab network

## Completed Investigations

| ID | Investigation | Outcome |
|---|---|---|
| SOC-001 | Suspicious File Activity | Recommended for Tier 2 escalation |
| SOC-002 | Suspected Brute-Force Attack | Likely benign – closure recommended |

## Skills Practiced

- SIEM deployment and configuration
- Windows security event analysis
- Alert triage
- File integrity monitoring
- Sysmon process analysis
- Event correlation
- Incident classification
- Escalation and closure decisions
- Investigation documentation

## Repository Structure

- `architecture/` – Lab architecture
- `configurations/` – Monitoring configurations
- `detection-rules/` – Detection rules
- `evidence/` – Investigation evidence
- `investigation/` – Investigation notes and queries
- `reports/` – Lab documentation and investigation reports
- `screenshots/` – Lab setup and validation screenshots

## Project Status

In progress. Additional SOC investigations and detection scenarios will be added as the lab develops.

## Disclaimer

All security simulations are performed within a controlled personal lab environment for educational purposes.