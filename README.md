# Enterprise Identity Exposure Analysis

## Executive Summary

Identity is the foundation of enterprise security. As organizations increasingly adopt identity-centric security models, Active Directory has become one of the most targeted assets during modern cyber attacks. Before adversaries deploy malware, exploit vulnerabilities, or establish persistence, they first seek to understand how identities, permissions, and trust relationships can be abused to gain privileged access.

This project documents an enterprise identity exposure assessment performed against a Windows Server 2019 Active Directory environment using BloodHound. The objective was to identify privilege relationships, enumerate authentication paths, analyze high-value assets, and evaluate the organization's identity attack surface from an adversarial perspective.

Rather than focusing on exploitation, this assessment emphasizes visibility, risk identification, and defensive improvement. The findings demonstrate how security teams can proactively discover identity weaknesses before they are leveraged by attackers, strengthening governance, reducing privilege exposure, and improving overall enterprise resilience.

---

# Business Objective

The objective of this assessment was to evaluate Active Directory from the perspective of an attacker while producing actionable intelligence for defenders.

Key objectives included:

* Enumerate Active Directory identities and security principals.
* Identify privileged accounts and administrative relationships.
* Analyze authentication paths that could enable lateral movement.
* Discover potential privilege escalation opportunities.
* Establish a baseline of enterprise identity exposure.
* Provide evidence-based recommendations to reduce the organizational attack surface.

---

# Why This Matters

Modern attackers rarely compromise enterprise environments through software vulnerabilities alone. Identity abuse has become one of the most common methods used to obtain privileged access.

Misconfigured permissions, inherited administrative rights, and excessive privileges often create attack paths that bypass traditional perimeter defenses. By identifying these relationships early, organizations can:

* Reduce identity attack surface.
* Improve privilege management.
* Strengthen Zero Trust initiatives.
* Enhance Active Directory security posture.
* Improve incident response readiness.

Identity exposure analysis enables security teams to shift from reactive detection to proactive risk reduction.

---

# Enterprise Lab Environment

**Platform**

* Windows Server 2019 Domain Controller
* Windows 10 Enterprise Workstation
* Kali Linux
* pfSense Firewall
* Splunk Enterprise
* Sysmon
* Wireshark

**Domain**

```
LAB.LOCAL
```

---

# Assessment Methodology

The assessment followed an adversary emulation workflow commonly used by Red Teams and Purple Teams.

### Phase 1 — Active Directory Enumeration

BloodHound collected directory objects including:

* Users
* Groups
* Organizational Units (OUs)
* Computers
* Group Policy Objects (GPOs)
* Containers

This established a complete inventory of enterprise identity objects.

---

### Phase 2 — Privileged Identity Analysis

The assessment identified privileged accounts and evaluated administrative relationships throughout the domain.

Focus areas included:

* Domain Administrators
* Built-in administrative groups
* Service accounts
* High-value security principals

---

### Phase 3 — Attack Path Analysis

BloodHound visualized authentication and privilege relationships to determine whether non-privileged identities could reach privileged assets through inherited permissions or delegated rights.

Analysis included:

* Group memberships
* Administrative sessions
* Local administrator rights
* Authentication relationships
* Privilege inheritance

---

### Phase 4 — Identity Exposure Review

The environment was evaluated for indicators that commonly increase enterprise risk, including:

* Excessive administrative privileges
* Service account exposure
* Authentication dependencies
* Privileged object relationships
* Identity trust chains

---

# Key Findings

The assessment successfully demonstrated:

* Enterprise Active Directory enumeration.
* Complete visibility into identity objects.
* Privileged account discovery.
* Administrative relationship mapping.
* Attack path visualization.
* Authentication trust analysis.
* Identity-centric attack surface assessment.

These findings establish the foundation for subsequent adversary simulation activities, including Kerberoasting, lateral movement, and Detection Engineering validation.

---

# MITRE ATT&CK Mapping

| Technique | Description                  |
| --------- | ---------------------------- |
| T1087     | Account Discovery            |
| T1069     | Permission Groups Discovery  |
| T1482     | Domain Trust Discovery       |
| T1018     | Remote System Discovery      |
| T1082     | System Information Discovery |

---

# Business Impact

Identity exposure assessments provide organizations with visibility into security weaknesses that often remain undetected by traditional vulnerability scanners.

By understanding identity relationships before an adversary does, security teams can:

* Reduce privilege escalation opportunities.
* Strengthen identity governance.
* Improve Active Directory hardening.
* Support Zero Trust implementation.
* Prioritize remediation based on real attack paths.
* Improve enterprise cyber resilience.

---

# Skills Demonstrated

* Active Directory Security
* Enterprise Identity Security
* BloodHound Analysis
* Attack Path Mapping
* Privilege Analysis
* Identity Governance
* Windows Administration
* MITRE ATT&CK Mapping
* Security Assessment
* Purple Team Operations

---

# Screenshots Included

* BloodHound Enterprise Graph
* User Enumeration
* Group Enumeration
* Computer Enumeration
* Domain Overview
* High-Value Asset Identification
* Attack Path Visualization
* Identity Relationship Mapping

---

# Key Takeaways

Enterprise security is increasingly centered around identity rather than infrastructure. Understanding how users, groups, permissions, and trust relationships interact provides defenders with the visibility needed to disrupt attacker workflows before privilege escalation occurs.

This assessment demonstrates how identity exposure analysis transforms Active Directory from a directory service into a measurable security control, enabling organizations to proactively reduce risk while strengthening enterprise defense.

---

---

# 💻 Tech Stack

<div align="center">

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge\&logo=windows\&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge\&logo=microsoft\&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge\&logo=powershell\&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge\&logo=kalilinux\&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge\&logo=splunk\&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge\&logo=wireshark\&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-008000?style=for-the-badge)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge)

![BloodHound](https://img.shields.io/badge/BloodHound-8B0000?style=for-the-badge)
![BloodHound.py](https://img.shields.io/badge/BloodHound.py-7A0000?style=for-the-badge)
![Impacket](https://img.shields.io/badge/Impacket-444444?style=for-the-badge)
![Evil--WinRM](https://img.shields.io/badge/Evil--WinRM-5E2CA5?style=for-the-badge)
![John the Ripper](https://img.shields.io/badge/John_the_Ripper-990000?style=for-the-badge)

![Nmap](https://img.shields.io/badge/Nmap-00457C?style=for-the-badge)
![Nikto](https://img.shields.io/badge/Nikto-008080?style=for-the-badge)
![SMB](https://img.shields.io/badge/SMB-0067B8?style=for-the-badge)
![Kerberos](https://img.shields.io/badge/Kerberos-005A9C?style=for-the-badge)
![LDAP](https://img.shields.io/badge/LDAP-006699?style=for-the-badge)
![WinRM](https://img.shields.io/badge/WinRM-2F4F4F?style=for-the-badge)
![MITRE ATT\&CK](https://img.shields.io/badge/MITRE_ATT%26CK-CC0000?style=for-the-badge)
![Purple Team](https://img.shields.io/badge/Purple_Team-6A0DAD?style=for-the-badge)
![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-0A9396?style=for-the-badge)

</div>

---

# 📊 GitHub Analytics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=solomonhenry-afk&show_icons=true&theme=chartreuse-dark&hide_border=true"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=solomonhenry-afk&theme=chartreuse-dark&hide_border=true"/>

</div>

<br>

<div align="center">

<img width="80%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=solomonhenry-afk&theme=github_dark"/>

</div>

---

# 📈 Repository Visitors

<div align="center">

![](https://komarev.com/ghpvc/?username=solomonhenry-afk\&style=for-the-badge\&color=brightgreen)

</div>

---

#  Author

## BASSEY SOLOMON HENRY

**Cybersecurity Engineer | SOC Analyst | Detection Engineer | Purple Team | Active Directory Security | Detection Engineering | SIEM | Enterprise Security**

Passionate about building enterprise-scale security laboratories that simulate real-world attack chains, validate defensive controls, strengthen detection engineering capabilities, and bridge offensive security with enterprise defense through hands-on Purple Team operations.

---

# 🤝 Connect With Me

<div align="center">

💼 **LinkedIn**

https://www.linkedin.com/in/bassey-solomon-henry/

🌐 **GitHub**

https://github.com/solomonhenry-afk/Bassey-Solomon-Henry

📧 **Email**

solomon_henry111@outlook.com

</div>

---

# 📜 Personal Philosophy

> **"Security is not measured by preventing every attack. It is measured by understanding systems deeply enough to detect, investigate, and continuously improve against evolving threats."**

### — Solomon Henry

---

<div align="center">

###  Enterprise Security Evolution

*Building modern cybersecurity expertise through enterprise attack simulation, detection engineering, Purple Team validation, and defensive operations.*

**Thank you for visiting this repository. If you found this project useful, consider giving it a ⭐ and following my cybersecurity journey.**

</div>
