# DC-1 Drupalgeddon2 Security Assessment Lab

> **Academic cybersecurity project by Sidhant Chaurasiya**  
> A controlled lab investigation of the DC-1 vulnerable virtual machine, demonstrating how an exposed Drupal 7 application can lead to remote code execution, credential discovery, account manipulation, and Linux privilege escalation.

---

## Repository Name Suggestions

Recommended repo name:

**`dc1-drupalgeddon2-attack-chain`**

Other good options:

- `dc1-vulnhub-security-assessment`
- `drupalgeddon2-lab-walkthrough`
- `dc1-full-attack-chain-analysis`
- `vulnhub-dc1-penetration-test-report`
- `dc1-mitre-attack-defense-mapping`

---

## Project Overview

This project documents a full security assessment of the **DC-1 VulnHub machine** in an isolated lab environment. The assessment focuses on a vulnerable **Drupal 7** web application affected by **Drupalgeddon2 / CVE-2018-7600**, showing how one exposed public-facing application can become the starting point for a complete compromise chain.

The project includes:

- Reconnaissance and host discovery
- Service enumeration
- Drupal vulnerability identification
- Remote code execution analysis
- Credential discovery from application configuration
- Database-level authentication bypass/account manipulation
- Privilege escalation through misconfigured SUID binaries
- MITRE ATT&CK mapping
- Defensive recommendations and mitigation strategies

> **Ethical Notice:** This project was completed only in a controlled, isolated, host-only lab environment for academic learning. No real-world systems were targeted.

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

## How to Use This Repository

This repository is intended for:

- Academic cybersecurity coursework
- Portfolio demonstration
- Ethical hacking lab documentation
- MITRE ATT&CK learning
- Defensive security analysis practice

Suggested repository structure:

```text
dc1-drupalgeddon2-attack-chain/
├── README.md
├── sid_report.pdf
├── DC-1_Full_Attack_Chain.pptx
└── evidence/
    └── screenshots/
```

> If screenshots are added later, place them inside `evidence/screenshots/` and reference them from the report or README.

---

## Disclaimer

This project is for **educational and authorized lab use only**. The techniques discussed are documented to improve understanding of security weaknesses and defensive controls. Do not attempt to test, exploit, or access systems without explicit permission.

---

## Author

**Sidhant Chaurasiya**  
Student — Secure Computer Network / Applied Security Investigation
