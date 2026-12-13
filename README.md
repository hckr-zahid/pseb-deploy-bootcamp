# <H1 align="center">🛡️ SC-500 | PSEB DEPLOY AI BootCamps<H1>
### <H3 align="center">Cybersecurity Training • Practical Labs • Security Assessments • Technical Research<H3>

<p align="center">
  <img src="https://img.shields.io/badge/PROGRAM-PSEB%20DEPLOY-1F4B99?style=for-the-badge" alt="PSEB DEPLOY">
  <img src="https://img.shields.io/badge/TRACK-SC--500-0078D4?style=for-the-badge" alt="SC-500">
  <img src="https://img.shields.io/badge/DURATION-3%20MONTHS-444444?style=for-the-badge" alt="Three Months">
  <img src="https://img.shields.io/badge/STATUS-IN%20PROGRESS-D97706?style=for-the-badge" alt="In Progress">
</p>

<p align="center">
  <strong>A documented journey of practical cybersecurity learning, technical investigation, and professional development.</strong>
</p>

<p align="center">
  <a href="https://github.com/hckr-zahid/pseb-deploy-bootcamp">📂 Repository</a>
  &nbsp; • &nbsp;
  <a href="https://pseb.org.pk/">🏛️ PSEB</a>
  &nbsp; • &nbsp;
  <a href="https://nvd.nist.gov/">🔎 NVD</a>
  &nbsp; • &nbsp;
  <a href="https://www.first.org/cvss/">📊 CVSS</a>
</p>

---

## 📌 About This Repository

This repository documents my three-month training journey under the **SC-500 program**, conducted through the **Pakistan Software Export Board (PSEB) DEPLOY AI BootCamps Initiative**.

It serves as a centralized technical portfolio of:

- Cybersecurity concepts and practical exercises.
- Network discovery and vulnerability assessments.
- Penetration testing methodologies.
- Security research and technical analysis.
- Hands-on laboratory environments.
- Professional security reports and project documentation.

The objective is to demonstrate practical knowledge through reproducible exercises, technical evidence, structured reporting, and continuous learning.

---

## 🎯 Program Overview

| Attribute | Details |
|---|---|
| **Program** | PSEB DEPLOY AI BootCamps Initiative |
| **Organization** | Pakistan Software Export Board (PSEB) |
| **Training Track** | SC-500 |
| **Duration** | Three Months |
| **Primary Domain** | Cybersecurity |
| **Repository Type** | Technical Learning & Practical Documentation |
| **Current Status** | 🟠 In Progress |

## 🧭 Learning Objectives

The program focuses on developing practical cybersecurity capabilities through structured learning and hands-on implementation.

| Area | Learning Objectives |
|---|---|
| 🔍 Reconnaissance | Network discovery, scanning, enumeration |
| 🛡️ Vulnerability Assessment | Identify weaknesses and evaluate security risks |
| ⚔️ Penetration Testing | Understand and demonstrate exploitation in authorized labs |
| 📊 Risk Assessment | CVE research, CVSS scoring, vulnerability classification |
| 🌐 Web Security | Web application testing and reconnaissance |
| 🖥️ System Security | Analyze operating systems and security configurations |
| 📝 Technical Reporting | Produce professional security reports |
| 🔬 Practical Research | Investigate vulnerabilities and security incidents |

---

## 📈 Training Progress

The repository is organized by individual training sessions. Each session contains its own documentation, scripts, and supporting evidence.

| Session | Topic | Status | Documentation |
|---|---|---|---|
| S01 | To be updated | ✅ Completed | — |
| S02 | To be updated | ✅ Completed | — |
| S03 | To be updated | ✅ Completed | — |
| S04 | To be updated | ✅ Completed | — |
| S05 | To be updated | ✅ Completed | — |
| S06 | Network Scanning & Vulnerability Assessment | ✅ Completed | [View Lab](s06-scanning/README.md) |
| S07 | Vulnerability Assessment to Exploitation & Reporting | ✅ Completed | [View Lab](s07-VAPT_Report/README.md) |
| S08 | Client-Side Attacks, Payloads & Post-Exploitation | ✅ Completed | [View Lab](s08-client-side/README.md) |
| S09 – Day 5 | Web Application Pentesting & Reconnaissance | ✅ Completed | [View Lab](s09-web-pentest/README.md) |
| S09 – Day 6 | Recon Workflow & File Upload Exploitation | ✅ Completed | [View Lab](s09-recon-and-upload/README.md) |
| S10 onwards | Upcoming Training Sessions | 🔵 Upcoming | — |

*Session topics and progress will be updated as the training continues.*

---

# 🧪 Completed Practical Work

## 🔹 S06 — Network Scanning & Vulnerability Assessment

<p>
  <img src="https://img.shields.io/badge/SESSION-S06-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=flat-square">
</p>

Focused on network discovery, service enumeration, vulnerability identification, and security assessment using Kali Linux and Metasploitable 2.

### Laboratory Environment

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | `192.168.199.128` | Assessment Machine |
| Metasploitable 2 | `192.168.199.129` | Vulnerable Target |

### Tools & Technologies

`Kali Linux` `Nmap` `FTP` `cURL` `Linux Terminal`

### Key Activities

1. Verified connectivity between laboratory machines.
2. Performed network scanning using Nmap.
3. Identified running services and service versions.
4. Investigated the vsftpd 2.3.4 backdoor vulnerability.
5. Examined PHP information disclosure.
6. Tested anonymous FTP authentication.
7. Collected screenshots, logs, and scan outputs.
8. Researched CVSS scoring and the historical vsftpd supply-chain incident.

### Security Findings

| Finding | Description | Preliminary Assessment |
|---|---|---|
| vsftpd 2.3.4 Backdoor | Known backdoor vulnerability, CVE-2011-2523 | Critical |
| PHP Information Disclosure | Publicly accessible PHP information page | Medium |
| Anonymous FTP Access | Anonymous FTP authentication accepted | Misconfiguration |

### Evidence & Analysis

**Initial Network Scan**

<p align="center">
  <img src="s06-scanning/evidence/initial-nmap-scan.png" alt="Initial Nmap Scan" width="90%">
</p>

**vsftpd Backdoor Detection**

<p align="center">
  <img src="s06-scanning/evidence/vsftpd-backdoor.png" alt="vsftpd Backdoor Detection" width="90%">
</p>

**PHP Information Disclosure**

<p align="center">
  <img src="s06-scanning/evidence/phpinfo-page.png" alt="PHP Information Disclosure" width="90%">
</p>

**Anonymous FTP Authentication**

<p align="center">
  <img src="s06-scanning/evidence/anonymous-ftp.png" alt="Anonymous FTP Authentication" width="90%">
</p>

### Supporting Documentation

| Evidence | Description |
|---|---|
| [Initial Nmap Results](s06-scanning/evidence/initial-nmap.nmap) | Human-readable scan results |
| [Nmap XML Output](s06-scanning/evidence/initial-nmap.xml) | Structured scan output |
| [Nmap Grepable Output](s06-scanning/evidence/initial-nmap.gnmap) | Grepable scan output |
| [vsftpd Backdoor Check](s06-scanning/evidence/vsftpd-backdoor-check.txt) | Vulnerability detection output |
| [PHP Response Headers](s06-scanning/evidence/phpinfo-headers.txt) | HTTP response headers |
| [PHP Information Page](s06-scanning/evidence/phpinfo.html) | Captured PHP information |
| [Anonymous FTP Session](s06-scanning/evidence/anonymous-ftp-session.txt) | FTP session evidence |
| [CVSS Analysis](s06-scanning/evidence/task-b3-cvss-notes.md) | Vulnerability severity analysis |
| [Supply-Chain Research](s06-scanning/evidence/task-b6-vsftpd-supply-chain.md) | Historical incident research |

<p align="center">
  <a href="s06-scanning/README.md"><strong>📖 VIEW COMPLETE S06 DOCUMENTATION →</strong></a>
</p>

---

## 🔹 S07 — Vulnerability Assessment, Exploitation & Reporting

<p>
  <img src="https://img.shields.io/badge/SESSION-S07-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=flat-square">
  <img src="https://img.shields.io/badge/DELIVERABLE-PDF%20REPORT-B91C1C?style=flat-square">
</p>

This practical laboratory focused on transitioning from automated vulnerability scanning to controlled exploitation, post-exploitation validation, GVM/OpenVAS analysis, and professional client reporting.

### Laboratory Environment

| Machine | IP Address | Role |
|---|---|---|
| Kali Linux | `10.50.20.10` | Assessment Machine |
| Metasploitable 2 | `10.50.20.30` | Vulnerable Target |

### Tools & Technologies

`Kali Linux Rolling` `GVM/OpenVAS 28.3.0` `Metasploit 6.4` `Nmap` `OpenSSH` `Netcat` `Python ReportLab`

### Key Activities

1. Verified host-only laboratory isolation.
2. Performed TCP service enumeration and OS detection using Nmap.
3. Initialized GVM/OpenVAS and resolved PostgreSQL collation dependencies.
4. Compared automated vulnerability scanning with manual testing.
5. Validated the vsftpd 2.3.4 backdoor vulnerability.
6. Examined weak default credentials and sudo privilege escalation.
7. Investigated an unauthenticated bindshell service.
8. Tested the Samba 3.0.20 usermap_script vulnerability.
9. Demonstrated controlled post-exploitation activities and cleanup.
10. Generated an eight-page VA/PT client deliverable in PDF format.

### Security Findings Summary

| Finding | Vulnerability Identifier | CVSS v3.1 | Assessment |
|---|---|---:|---|
| vsftpd 2.3.4 Backdoor | CVE-2011-2523 | 9.8 | Critical |
| Samba 3.0.20 usermap_script | CVE-2007-2447 | 9.8 | Critical |
| Unauthenticated Bindshell | CWE-287 / Insecure Service | 9.8* | Critical |
| Weak Credentials & Sudo Abuse | CWE-1392 / CWE-250 | 8.1* | High |

*CVSS values marked with an asterisk are preliminary laboratory assessments rather than independently validated official scores.*

### Deliverables

- [Complete S07 Lab Documentation](s07-VAPT_Report/README.md)
- [Download Formal VA/PT Report (PDF)](s07-VAPT_Report/S07_Vulnerability_Assessment_and_Penetration_Testing_Report.pdf)

<p align="center">
  <a href="s07-VAPT_Report/README.md"><strong>📖 VIEW COMPLETE S07 DOCUMENTATION →</strong></a>
</p>

---

## 🔹 S08 — Client-Side Attacks, Payloads & Post-Exploitation

<p>
  <img src="https://img.shields.io/badge/SESSION-S08-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=flat-square">
  <img src="https://img.shields.io/badge/DELIVERABLE-DOCX%20%26%20PDF-B91C1C?style=flat-square">
</p>

The S08 practical laboratory focused on client-side offensive security, malware taxonomy, staged versus inline payloads, Windows Access Token mechanics, and post-exploitation privilege elevation using Named Pipe Impersonation in a pfSense-segmented testbed.

### Laboratory Environment

| Machine | IP Address | Subnet / Role |
|---|---|---|
| pfSense 2.6.0 Gateway | `10.50.20.1 / 10.50.10.1` | Virtual Firewall & Router |
| Kali Linux 2024.x | `10.50.20.10` | Offensive Zone |
| Windows 10 Pro | `10.50.10.21` | Enterprise LAN Target |

### Core Objectives & Assessment Areas

1. **Malware Taxonomy:** Classification of nine malware families, including viruses, worms, Trojans, ransomware, spyware, adware, rootkits, botnets, and fileless malware.
2. **User Interaction & LOLBins:** Examined user interaction and Living-off-the-Land Binaries in Windows environments.
3. **Payload Engineering:** Studied staged and inline payload generation, delivery, and listener configuration.
4. **Execution Telemetry & Token Elevation:** Observed process activity, session establishment, and Windows privilege mechanisms.
5. **Delivery Concepts & Governance:** Studied archive delivery, tunneling concepts, and legal boundaries under Pakistan's PECA 2016.
6. **Career Development:** Reviewed cybersecurity career pathways and a 90-day professional development roadmap.

### Deliverables

- [Complete S08 Lab Documentation](s08-client-side/README.md)
- [Formal Report (PDF)](s08-client-side/S08_Client_Side_Attacks_Report.pdf)
- [Formal Report (DOCX)](s08-client-side/S08_Client_Side_Attacks_Report.docx)

<p align="center">
  <a href="s08-client-side/README.md"><strong>📖 VIEW COMPLETE S08 DOCUMENTATION →</strong></a>
</p>

---

## 🔹 S09 — Web Application Penetration Testing & Reconnaissance

<p>
  <img src="https://img.shields.io/badge/SESSION-S09-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=flat-square">
  <img src="https://img.shields.io/badge/DELIVERABLE-DOCX%20%26%20PDF-B91C1C?style=flat-square">
</p>

The S09 Day 5 practical assessment covered web application penetration testing and multi-source reconnaissance against the `nuexus.com` enterprise surface, including the four graded curriculum mandates.

### Target & Assessment Environment

| Component | Asset / Technology | Purpose |
|---|---|---|
| Target Surface | `*.nuexus.com` | Enterprise target domain |
| Kali Linux 2026.3 | Linux | Reconnaissance and testing |
| Burp Suite | Web Proxy | HTTP inspection and testing |
| OWASP ZAP | DAST Scanner | Automated web assessment |

### Core Objectives & Assessment Areas

1. **Scope & Rules of Engagement:** Defined assessment boundaries, exclusions, and authorization requirements.
2. **Google Dorking:** Investigated indexed information and potential information exposure.
3. **Subdomain Reconnaissance:** Compared Subfinder, Assetfinder, and theHarvester results.
4. **Automated Scanner Analysis:** Compared Burp Suite and OWASP ZAP findings, including potential DOM-based issues.

### Deliverables

- [Complete S09 Day 5 Documentation](s09-web-pentest/README.md)
- [Formal Report (PDF)](s09-web-pentest/S09_Web_Pentest_Recon_Report.pdf)
- [Formal Report (DOCX)](s09-web-pentest/S09_Web_Pentest_Recon_Report.docx)

<p align="center">
  <a href="s09-web-pentest/README.md"><strong>📖 VIEW COMPLETE S09 DAY 5 DOCUMENTATION →</strong></a>
</p>

---

## 🔹 S09 — Day 6: Reconnaissance Workflow & File Upload Exploitation

<p>
  <img src="https://img.shields.io/badge/SESSION-S09%20DAY%206-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-238636?style=flat-square">
</p>

Focused on reconnaissance workflows and file upload security assessment.

- [View Complete Session Documentation](s09-recon-and-upload/README.md)

---

## 📁 Repository Structure

Each training session follows a consistent structure to keep documentation, scripts, and evidence organized.

```text
pseb-deploy-bootcamp/
│
├── README.md
│
├── s01/
│   ├── Scripts/
│   ├── README.md
│   └── evidence/
│
├── s02/
│   ├── Scripts/
│   ├── README.md
│   └── evidence/
│
├── s03/
│   ├── Scripts/
│   ├── README.md
│   └── evidence/
│
├── s04/
│   ├── Scripts/
│   ├── README.md
│   └── evidence/
│
├── s05/
│   ├── Scripts/
│   ├── README.md
│   └── evidence/
│
├── s06-scanning/
│   ├── README.md
│   ├── Scripts/
│   └── evidence/
│
├── s07-VAPT_Report/
│   ├── README.md
│   └── Reports/
│
├── s08-client-side/
│   ├── README.md
│   └── Reports/
│
├── s09-web-pentest/
│   ├── README.md
│   └── Reports/
│
└── s09-recon-and-upload/
    └── README.md
```

### Directory Guidelines

| Directory / File | Purpose |
|---|---|
| `Scripts/` | Scripts, commands, configurations, and automation |
| `README.md` | Session objectives, methodology, findings, and conclusions |
| `evidence/` | Screenshots, logs, scan outputs, and supporting evidence |
| `Reports/` | Formal PDF and DOCX deliverables |

---

## 🧰 Tools & Technologies

The following technologies are used or may be introduced throughout the training program.

| Category | Tools & Technologies |
|---|---|
| Operating Systems | Kali Linux, Linux, Windows |
| Network Scanning | Nmap |
| Network Utilities | Ping, FTP, cURL |
| Vulnerability Assessment | Nmap NSE, GVM/OpenVAS |
| Web Security | Burp Suite, OWASP ZAP |
| Exploitation Frameworks | Metasploit |
| Virtualization | VMware, VirtualBox |
| Security Research | CVE, CVSS, NVD |
| Documentation | Markdown, Git, GitHub |
| Programming & Automation | Python, Shell |

---

## 📑 Documentation Standards

Each session follows a consistent documentation approach to ensure clarity, reproducibility, and professional presentation.

| Component | Description |
|---|---|
| 🎯 Objectives | Purpose and expected learning outcomes |
| 🖥️ Environment | Systems, tools, and configurations |
| ⚙️ Methodology | Procedures and testing approach |
| 💻 Scripts & Commands | Relevant commands and automation |
| 🔍 Findings | Observed results and identified weaknesses |
| 📸 Evidence | Screenshots, logs, and supporting files |
| 📊 Analysis | Technical explanations and risk assessments |
| 🛡️ Recommendations | Mitigation and remediation measures |
| 📚 References | Official and reliable technical sources |

---

## ⚖️ Responsible Use & Disclaimer

All practical security exercises documented in this repository are intended for educational purposes and authorized environments.

- Testing is limited to systems owned by me or systems for which explicit authorization has been granted.
- Vulnerable machines are used in controlled laboratory environments.
- No unauthorized access or testing against third-party systems is intended.
- Findings are documented for educational analysis and defensive improvement.
- Legal and ethical boundaries are considered throughout practical work.

The techniques documented here must never be used against systems without proper authorization.

---

## 🚀 Learning Journey

This repository will continue to evolve throughout the three-month training program.

Each session contributes to a growing collection of:

- Practical cybersecurity exercises.
- Technical scripts and automation.
- Vulnerability research and security analysis.
- Penetration testing reports.
- Supporting evidence and reproducible laboratory work.
- Professional development projects.

**The goal is not simply to complete training sessions, but to build demonstrable technical capability through practice, investigation, and documentation.**

---

## 🔗 References & Learning Resources

| Resource | Purpose |
|---|---|
| [PSEB DEPLOY BootCamp Repository](https://github.com/hckr-zahid/pseb-deploy-bootcamp) | Training documentation |
| [Pakistan Software Export Board](https://pseb.org.pk/) | Official organization |
| [National Vulnerability Database](https://nvd.nist.gov/) | Vulnerability intelligence |
| [Nmap Documentation](https://nmap.org/book/man.html) | Network scanning reference |
| [FIRST CVSS Documentation](https://www.first.org/cvss/) | Vulnerability scoring |
| [GitHub Markdown Guide](https://docs.github.com/en/get-started/writing-on-github) | Repository documentation |

---

<p align="center">
  <strong>SC-500 | PSEB DEPLOY AI BootCamps</strong>
  <br>
  Cybersecurity Training & Practical Documentation
  <br><br>
  <sub>Learning through practice. Building through projects. Improving through documentation.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/BUILT%20WITH-DEDICATION-0078D4?style=flat-square">
  <img src="https://img.shields.io/badge/FOCUS-CYBERSECURITY-238636?style=flat-square">
  <img src="https://img.shields.io/badge/APPROACH-HANDS--ON-8B5CF6?style=flat-square">
</p>
