# PYQ 2: Explain Penetration Testing Methodology With All Its Phases

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exams**:
- **April 2024 — Q.5 (b) [7 Marks]**: *Explain penetration testing methodology with all its phases.*
- **April 2023 — Q.10 (iii) [3.5 Marks]**: *Write short note on: Penetration testing.*
- **April 2019 — Q.10 (b) [7 Marks]**: *What is penetration testing?*
- **April 2018 — Q.10 (iii) [3.5 Marks]**: *Write short note on: Penetration testing.*

---

## Complete Exam Answer

### 1. Definition of Penetration Testing
> **Penetration Testing** (also called **Pen Testing** or **Ethical Hacking**) is an authorized, simulated cyberattack conducted on a computer system, network, or web application to proactively identify, test, and safely exploit security vulnerabilities before malicious hackers can discover and exploit them.

---

### 2. Three Approaches / Types of Penetration Testing

| Type of Pen Test | Prior Information Given to Tester | What It Simulates |
| :--- | :--- | :--- |
| **1. Black-Box Testing** | **Zero internal knowledge** (only target company name/URL). | External hacker attacking from the public Internet. |
| **2. White-Box Testing** | **Full internal knowledge** (source code, network diagrams, admin credentials). | Comprehensive internal security audit & code review. |
| **3. Grey-Box Testing** | **Partial knowledge** (standard user login or API docs). | Compromised user account or malicious insider threat. |

---

### 3. Flowchart of the 5-Phase Penetration Testing Methodology

```
+-----------------------------------------------------------------------+
| PHASE 1: PLANNING & RECONNAISSANCE (Information Gathering)            |
|  - Define scope, legal authorization & rules of engagement            |
|  - Passive & Active OSINT (WHOIS, DNS records, Google Dorks)          |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 2: SCANNING & ENUMERATION (Vulnerability Discovery)             |
|  - Port Scanning & Service/OS Fingerprinting (Nmap)                   |
|  - Automated Vulnerability Scanning (Nessus, OpenVAS, Nikto, ZAP)     |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 3: GAINING ACCESS / EXPLOITATION (Launching the Attack)         |
|  - Actively exploit vulnerabilities (Metasploit, SQLmap, Burp Suite)  |
|  - SQL Injection, XSS, Buffer Overflows, Password Cracking            |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 4: MAINTAINING ACCESS (Post-Exploitation & Persistence)         |
|  - Privilege Escalation (Normal User -> Root / Administrator)         |
|  - Lateral movement & testing Advanced Persistent Threat (APT) impact |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 5: COVERING TRACKS (CLEANUP) & REPORTING (Remediation)          |
|  - Remove test shells/artifacts & restore system to clean state       |
|  - Deliver Executive Summary + Technical Remediation Report           |
+-----------------------------------------------------------------------+
```

---

### 4. Detailed Explanation of All 5 Phases

#### Phase 1: Planning and Reconnaissance (Footprinting)
1. **Planning & Scoping**: The client and penetration testing team sign a legal contract (**Rules of Engagement**) defining which IP addresses, applications, and time windows are authorized for testing.
2. **Passive Reconnaissance**: Collecting publicly available information (**OSINT**) about the target without sending packets to it (e.g., WHOIS lookup, DNS records, employee emails on LinkedIn, Google Dorking).
3. **Active Reconnaissance**: Probing the target network to identify live hosts and web subdomains.

---

#### Phase 2: Scanning and Enumeration
The tester uses technical tools to inspect how the target responds to network and application probes:
1. **Port & Network Scanning**: Using **`Nmap`** to discover open TCP/UDP ports (e.g., Port 22 SSH, Port 80/443 Web, Port 3306 MySQL).
2. **OS & Version Fingerprinting**: Determining the exact operating system and software version (e.g., `Apache 2.4.49`, `Windows Server 2019`) to match against known CVEs.
3. **Vulnerability Scanning**: Using automated scanners (**Nessus, OpenVAS, Nikto, OWASP ZAP**) to map potential security weaknesses.

---

#### Phase 3: Gaining Access (Exploitation)
In this phase, the penetration tester **actively exploits** the discovered vulnerabilities to verify whether they are truly exploitable:
1. **Web Application Exploitation**: Launching **SQL Injection** (`sqlmap`), **Cross-Site Scripting (XSS)**, **CSRF**, or authentication bypasses using **Burp Suite**.
2. **Network & System Exploitation**: Using the **Metasploit Framework** to exploit buffer overflows, unpatched services, or misconfigurations to obtain a remote shell on the target server.
3. **Password Attacks**: Cracking weak or leaked password hashes using **Hashcat** or **John the Ripper**.

---

#### Phase 4: Maintaining Access (Post-Exploitation)
Once initial access is gained, the tester evaluates how much deeper an attacker could go (**APT Simulation**):
1. **Privilege Escalation**: Elevating privileges from a restricted service account (`www-data`) to full **Root / Administrator** control.
2. **Lateral Movement / Pivoting**: Using the compromised server to reach internal database servers or domain controllers behind the firewall.
3. **Persistence Verification**: Checking if backdoors or scheduled tasks could allow an attacker to retain access across reboots.

---

#### Phase 5: Covering Tracks (Cleanup) and Reporting
1. **System Cleanup**: Removing all test accounts, uploaded web shells, and temporary artifacts created during the test so production systems remain clean and safe.
2. **Final Penetration Testing Report**: Preparing a detailed report containing:
   - **Executive Summary** for management.
   - **Vulnerability List with CVSS Severity Scores** (Critical, High, Medium, Low) and Proof-of-Concept screenshots.
   - **Remediation Steps** (exact code fixes, patches, and firewall configurations).

---

### 5. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Uncovers real-world exploitable security flaws before cybercriminals do.
  2. Verifies whether Firewalls, WAFs, and IDS alerts actually work under real attack conditions.
  3. Satisfies mandatory compliance standards (**PCI-DSS, ISO 27001, RBI Guidelines**).
- **Disadvantages**:
  1. Risk of accidentally crashing live servers during aggressive exploitation.
  2. Only reflects security at a single point in time.
- **Applications**:
  1. Auditing online banking portals, e-commerce apps, cloud infrastructure, and corporate enterprise networks.