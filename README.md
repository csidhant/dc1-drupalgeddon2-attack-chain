# DC-1 Drupalgeddon2 Security Assessment Lab

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Academic Project](https://img.shields.io/badge/Purpose-Academic%20Learning-blue.svg)](README.md)
[![Lab Environment](https://img.shields.io/badge/Environment-Isolated%20Lab-green.svg)](README.md)

> **Academic cybersecurity project by Sidhant Chaurasiya**  
> A controlled lab investigation of the DC-1 vulnerable virtual machine, demonstrating how an exposed Drupal 7 application can lead to remote code execution, credential discovery, account manipulation, and Linux privilege escalation.

---

## Table of Contents

- [Quick Summary](#quick-summary)
- [Project Overview](#project-overview)
- [Project Files](#project-files)
- [Lab Environment](#lab-environment)
- [Assessment Scope](#assessment-scope)
- [Attack Chain](#high-level-attack-chain)
- [Methodology](#methodology)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [Key Findings](#key-findings)
- [Defensive Recommendations](#defensive-recommendations)
- [Learning Outcomes](#learning-outcomes)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use-this-repository)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

## Quick Summary

This repository documents a complete attack chain analysis of the **DC-1 VulnHub machine**, demonstrating how:

1. An **unauthenticated remote code execution vulnerability** (Drupalgeddon2/CVE-2018-7600) in Drupal 7 provides initial access
2. **Configuration file exposure** leads to database credential recovery
3. **Database manipulation** enables authentication bypass and account takeover
4. **Misconfigured SUID binaries** facilitate privilege escalation to root

**Ethical Notice:** All testing was performed only in a controlled, isolated lab environment for academic purposes. No real-world systems were targeted.

---

## Project Overview

This project documents a full security assessment of the **DC-1 VulnHub machine**, a deliberately vulnerable Linux system running Drupal 7. The assessment shows how a single critical vulnerability in a public-facing web application can become the entry point for a complete system compromise chain.

### Key Investigation Areas

- **Reconnaissance & Network Mapping** — Identifying target and exposed services
- **Vulnerability Identification** — CVE-2018-7600 (Drupalgeddon2) analysis
- **Exploitation & Code Execution** — Demonstrating unauthenticated RCE
- **Post-Exploitation** — Credential discovery and lateral movement
- **Privilege Escalation** — Leveraging misconfigured SUID binaries to reach root
- **Defensive Analysis** — MITRE ATT&CK mapping and hardening recommendations


---

## Project Files

| File | Description |
|---|---|
| `sid_report.pdf` | Full written security assessment report covering attack scenario design, technical implementation, evidence, MITRE ATT&CK mapping, and mitigation guidance. |
| `DC-1_Full_Attack_Chain.pptx` | Presentation deck summarizing the DC-1 attack chain and key findings. |
| `README.md` | Repository overview, project structure, methodology, and usage guidance. |

---

## Lab Environment

| System | Role | Description |
|---|---|---|
| Kali Linux | Attacker Machine | Penetration testing environment used for reconnaissance, enumeration, and analysis. |
| DC-1 VulnHub VM | Target Machine | Debian-based vulnerable virtual machine running a Drupal 7 web application. |

Network configuration:

- **Host-only adapter**
- Isolated virtual network
- No real-world/public system interaction

---

## Assessment Scope

The scope of the investigation was limited to the DC-1 vulnerable machine inside a local virtual lab. The goal was to demonstrate how weaknesses in web application security, credential management, and Linux privilege controls can combine into a full attack chain.

### In Scope

- DC-1 vulnerable virtual machine
- Drupal 7 web application
- Local lab network discovery
- Web application exploitation analysis
- Post-exploitation investigation
- Privilege escalation analysis
- Defensive mapping and recommendations

### Out of Scope

- Any public IP address or real organization
- Social engineering
- Persistence on real systems
- Data exfiltration from real users
- Denial-of-service testing

---

## High-Level Attack Chain

```text
Reconnaissance
     ↓
Service Enumeration
     ↓
Drupal 7 Vulnerability Identification
     ↓
Remote Code Execution
     ↓
Credential Discovery
     ↓
Database Access and Account Manipulation
     ↓
Privilege Escalation
     ↓
Root-Level Compromise in Lab Environment
```

---

## Methodology

### 1. Reconnaissance

The lab network was scanned to identify active hosts and locate the DC-1 target machine.

Key objective:

- Identify the target IP address inside the host-only virtual network.

---

### 2. Service Enumeration

Open services were enumerated to understand the target’s exposed attack surface.

Identified services included:

- HTTP service on port `80/tcp`
- Apache web server
- Drupal 7 content management system

---

### 3. Vulnerability Analysis

The web application was identified as a Drupal 7 installation vulnerable to **Drupalgeddon2 / CVE-2018-7600**.

Security issue:

- Insufficient input handling in Drupal’s form/rendering system
- Possibility of unauthenticated remote code execution
- Bypass of normal authentication controls before user login

---

### 4. Remote Code Execution

The vulnerability was used in the lab to demonstrate remote command execution under the web server context.

Impact:

- The attacker could interact with the target through the vulnerable web application layer.
- The web service account became a starting point for post-exploitation activity.

---

### 5. Credential Discovery

Application configuration files were reviewed inside the compromised environment. Database credentials were discovered in Drupal configuration files.

Security weakness:

- Sensitive backend credentials were stored in application configuration.
- Compromise of the web application exposed database access paths.

---

### 6. Database Access and Account Manipulation

Using recovered database credentials, the assessment demonstrated how application-level authentication can be bypassed by interacting with backend data directly.

Impact:

- Authentication integrity was weakened.
- Administrative account control could be manipulated from the database layer.

---

### 7. Privilege Escalation

The investigation identified privilege escalation risk through misconfigured **SUID binaries** on the Linux system.

Security weakness:

- Improper SUID permissions allowed a low-privileged account to execute actions with elevated privileges.

Impact:

- The attack chain resulted in root-level access within the controlled lab target.

---

## MITRE ATT&CK Mapping

| Attack Stage | MITRE ATT&CK Technique |
|---|---|
| Service discovery | Network Service Discovery |
| Exploitation of Drupal | Exploit Public-Facing Application |
| Remote command execution | Command and Scripting Interpreter |
| Credential discovery | Unsecured Credentials / Credentials from Files |
| Database interaction | Account Manipulation |
| Privilege escalation | Abuse Elevation Control Mechanism / SUID abuse |

---

## Key Findings

| Finding | Severity | Description |
|---|---:|---|
| Vulnerable Drupal 7 CMS | Critical | The public-facing CMS was vulnerable to unauthenticated remote code execution. |
| Exposed database credentials | High | Sensitive credentials were recoverable from application configuration files. |
| Weak authentication boundary | High | Database access enabled manipulation of application accounts. |
| Misconfigured SUID permissions | Critical | Linux privilege separation was weakened, enabling root-level escalation. |
| Limited monitoring visibility | Medium | Detection could be difficult without strong web, database, and OS-level logging. |

---

## Defensive Recommendations

### Application Security

- Patch Drupal and all CMS modules regularly.
- Remove unsupported or end-of-life CMS versions.
- Deploy a Web Application Firewall where appropriate.
- Validate and sanitize all user-controlled input.
- Disable unnecessary modules and exposed services.

### Credential Protection

- Restrict access to configuration files.
- Use least-privilege database accounts.
- Rotate exposed or reused credentials.
- Avoid storing sensitive secrets in plain text where possible.

### Database Security

- Limit database access to required users and hosts only.
- Monitor unexpected database logins and administrative changes.
- Separate application and administrative database privileges.

### Linux Hardening

- Audit SUID and SGID binaries regularly.
- Remove unnecessary elevated permissions.
- Apply least privilege to service accounts.
- Monitor privilege escalation attempts.

### Monitoring and Detection

- Enable detailed web server access and error logging.
- Monitor suspicious HTTP POST requests.
- Alert on unexpected command execution from web service accounts.
- Track changes to user accounts and permissions.
- Correlate web, database, and operating system logs.

---

## Learning Outcomes

This project demonstrates:

- How application-layer vulnerabilities can lead to full system compromise.
- Why patch management is critical for public-facing services.
- How exposed configuration files can support post-exploitation.
- Why least privilege matters across web, database, and OS layers.
- How MITRE ATT&CK can be used to map both attacker behavior and defensive controls.

---

## Repository Structure

```
dc1-drupalgeddon2-attack-chain/
├── README.md                           # Project overview and methodology
├── LICENSE                             # MIT License
├── CONTRIBUTING.md                     # Contribution guidelines
├── CODE_OF_CONDUCT.md                  # Community standards
│
├── sid_report.pdf                      # Full security assessment report
├── sid_report.docx                     # Report source (Word format)
├── dc1.docx                            # Additional documentation
├── DC-1_Full_Attack_Chain.pptx         # Presentation deck
│
└── evidence/                           # Artifacts and supporting materials
    └── screenshots/                    # Lab screenshots (to be added)
```

---

---

## How to Use This Repository

### For Students & Researchers

This repository is ideal for:

- **Academic cybersecurity coursework** — Study a real-world penetration test workflow
- **Portfolio demonstration** — Show employers your security investigation skills
- **Lab documentation** — Reference how to document findings professionally
- **MITRE ATT&CK learning** — See practical technique mapping in action
- **Defensive security practice** — Understand attack paths and hardening strategies

### Suggested Workflow

1. Read this **README** for context and the attack chain overview
2. Review the **sid_report.pdf** for the full technical assessment
3. Study the **attack chain diagram** in the presentation (DC-1_Full_Attack_Chain.pptx)
4. Examine the **MITRE ATT&CK mapping** and **defensive recommendations** sections
5. Reference the **evidence/screenshots/** folder for lab artifacts (add your own if reproducing)

---

## Disclaimer

This project is for **educational and authorized lab use only**. The techniques discussed are documented to improve understanding of security weaknesses and defensive controls. Do not attempt to test, exploit, or access systems without explicit permission.

---

## Author

**Sidhant Chaurasiya**  
Student — Secure Computer Network / Applied Security Investigation
