# 🛡️ Wazuh Home Lab

![Defensive security · SIEM · Wazuh](Diagrams/lab-badges.svg)

## Overview

I wanted to understand how a SOC analyst investigates an alert from an employee’s computer. For this project, I turned my Windows 11 PC into the workstation and ran a Wazuh server alongside it in VirtualBox.

I collected Windows logs, used Sysmon to see which processes started and followed the alerts in Wazuh. One of the most useful parts of the lab was comparing a PowerShell rule I wrote with the built-in rule that actually raised an alert.

## 📋 Project information

| Category | Details |
| --- | --- |
| **Project type** | Home security operations center (SOC) lab |
| **Focus** | Windows endpoint monitoring and threat detection |
| **Platform** | Oracle VirtualBox |
| **SIEM** | Wazuh |
| **Status** | ✅ Completed |

[Setup and configuration](Configuration/README.md) · [Threat hunting report](Reports/threat-hunting.pdf)

---

## 🎯 Objectives

- Monitor a Windows workstation from an Ubuntu server.
- Collect Windows logs and Sysmon process creation events.
- Trace alerts to the rules that triggered them.
- Detect encoded PowerShell activity and map it to MITRE ATT&CK.
- Export a report for one workstation and a specific time window.

## Technologies I used

- **Oracle VirtualBox** — hosted the two Linux guests.
- **Sysmon** — recorded process creation and command lines.
- **Wazuh agent** — forwarded Windows events to Ubuntu.
- **Wazuh manager, indexer and dashboard** — analyzed, stored and displayed alerts.
- **MITRE ATT&CK** — provided technique IDs for the events I reviewed.

---

## 🖥️ Lab architecture

My Windows PC hosted both Linux VMs. I gave each guest two adapters. I used **Host-only** for communication inside the lab and **NAT Network** for downloads and updates. The Windows agent sent events to the Ubuntu server over the host-only network.

![My Windows 11 workstation sends events to Wazuh on Ubuntu. Ubuntu and Kali Linux both connect to the host-only network and the NAT Network.](Diagrams/lab-architecture.svg)

### Machines and roles

| Machine | Operating system | Role |
| --- | --- | --- |
| **Workstation** | Windows 11 Pro | Physical host and monitored workstation. Runs Sysmon and Wazuh Agent 4.14.12. |
| **SIEM server** | Ubuntu 22.04 | VM running the Wazuh manager, indexer and dashboard. |
| **Simulation VM** | Kali Linux | VM for the simulated attacker role. |

[See how an event reaches the dashboard](Diagrams/README.md)

---

## 📸 Screenshots

### 1. Threat hunting dashboard

I filtered the dashboard to **agent 001**. Three alerts appeared in the selected window. One reached level 12, so I opened the event list.

![Wazuh Threat Hunting dashboard showing three alerts for agent 001](Screenshots/threat-hunting.webp)

### 2. Windows events

The level 12 alert was an **Application Compatibility Database launch** at 20:38:31. I could see the rule ID, `92058`, alongside two lower-level service events.

![Events table with rule 92058 and two level 3 Windows service events](Screenshots/windows-events.webp)

### 3. MITRE ATT&CK events

I widened the time range and filtered for ATT&CK techniques. The database launches mapped to **T1546.011**. A PowerShell alert appeared at 21:46:30.

![Two T1546.011 events and one T1059.001 event on the Windows workstation](Screenshots/mitre-events.webp)

### 4. PowerShell detection

I opened **rule 92057**. It flagged a PowerShell process that started another PowerShell process with an encoded command. Wazuh mapped the alert to [T1059.001](https://attack.mitre.org/techniques/T1059/001/).

![Wazuh rule 92057 showing the parent process, command line and ATT&CK mapping](Screenshots/powershell-rule.webp)

### 5. My custom rule

I added **rule 100100** to the manager’s local rules. It checks the process image and command line in Sysmon Event ID 1. The lower group in the screenshot shows my rule.

![Local rules file showing the custom PowerShell rule 100100 at level 12](Screenshots/local-rule.webp)

[View my rule and the setup steps](Configuration/Custom-Rule.md)

### 6. Vulnerability detection

I also reviewed the workstation’s software inventory. Wazuh listed **35 findings** at the time of capture, with 2 critical, 27 high and 6 medium. I kept these separate from the alerts in the threat hunting report.

![Vulnerability Detection dashboard for the workstation showing the severity breakdown](Screenshots/vulnerability-detection.webp)

---

## 🔎 What I did in Wazuh

- **Configuration and collection.** I enrolled the Windows agent, enabled the Sysmon Operational channel and filtered the dashboard to agent `001`.
- **Event investigation.** I noticed the two database launches occurred almost exactly an hour apart. I would check for a scheduled update before drawing a conclusion about their cause.
- **Rule comparison.** My rule checks the new process. Wazuh’s built-in rule also checks its parent. The report lists `92057`, so I still need a matching alert to verify `100100`.
- **Reporting.** I exported the session from 20:30 to 21:58 on 25 December 2026. Of the **9 alerts** across 4 rules, **3 were level 12** and 6 were level 3.

📄 **[Read the Wazuh threat hunting report](Reports/threat-hunting.pdf)** · Page 4 lists the count for each rule.

## What I learned

Two of my dashboard views showed three results, but only one event was common to both. The first view covered a shorter period. The second covered more time and only included alerts with an ATT&CK mapping. That difference taught me to check the filters before comparing counts.

---

## Project files

- [Configuration](Configuration/README.md) — Ubuntu setup, Windows agent, Sysmon and the custom rule
- [Diagrams](Diagrams/README.md) — Lab layout and event flow
- [Screenshots](Screenshots/) — Six dashboard and rule captures with identifying names hidden
- [Reports](Reports/) — Wazuh’s five-page PDF export with machine names hidden
