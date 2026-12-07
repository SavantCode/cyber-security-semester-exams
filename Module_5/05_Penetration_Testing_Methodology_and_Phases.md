# Topic 5: Penetration Testing (Pen Testing) — Types, Methodology & All 5 Phases

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **Penetration Testing** (commonly called **Pen Testing** or **Ethical Hacking**) is an authorized, simulated cyberattack performed on a computer system, network, or web application to actively **find and exploit security vulnerabilities** before real malicious hackers can abuse them.

### Easy Real-Life Analogy to Remember
Imagine a **Bank Manager** who just installed new locks, CCTV cameras, and alarm systems in a bank vault. How does the manager know if a thief can still break in?
- The manager hires a **professional security expert** to try to break into the bank at night using real lock-picking tools, without hurting anyone, and then write a detailed report on **which window was left unlocked** and **how to fix it**.
- That authorized break-in test is **Penetration Testing**!

---

## 2. Three Types of Penetration Testing (Box Testing Models)

Depending on **how much prior internal information** is given to the penetration tester before starting the test, Pen Testing is classified into **3 types**:

```
   +-----------------------+     +-----------------------+     +-----------------------+
   |  1. BLACK-BOX TEST    |     |  2. WHITE-BOX TEST    |     |  3. GREY-BOX TEST     |
   |  (Zero Knowledge)     |     |  (Full Knowledge)     |     |  (Partial Knowledge)  |
   +-----------------------+     +-----------------------+     +-----------------------+
   | Tester knows ONLY the |     | Tester is given full  |     | Tester is given a     |
   | company name/URL.     |     | source code, network  |     | standard user login   |
   | Simulates an external |     | diagrams & admin      |     | or limited architecture|
   | hacker on the Internet|     | credentials.          |     | docs (Insider threat).|
   +-----------------------+     +-----------------------+     +-----------------------+
```

### Comparison Table: Black-Box vs. White-Box vs. Grey-Box Pen Testing

| S.No. | Parameter | Black-Box Pen Testing | White-Box (Clear-Box) Pen Testing | Grey-Box Pen Testing |
| :--- | :--- | :--- | :--- | :--- |
| **1.** | **Information Given to Tester** | **Zero internal info** (only target URL or IP range). | **100% full info** (source code, architecture diagrams, credentials). | **Partial info** (standard user account or API documentation). |
| **2.** | **Who It Simulates** | An **external hacker** attacking from outside. | An **internal security audit / developer review**. | A **compromised user account** or **malicious insider**. |
| **3.** | **Time Required** | Slowest (lots of time spent on blind reconnaissance). | Thorough and systematic (covers every code path). | Fast and focused (skips blind reconnaissance). |
| **4.** | **Depth of Vulnerabilities Found** | Finds perimeter/external flaws; may miss deep internal bugs. | Finds deep source-code logic flaws and hidden backdoors. | Balanced coverage of both external and privilege-escalation flaws. |

---

## 3. Flowchart Diagram of the 5 Phases of Penetration Testing Methodology

*(Asked in RGPV April 2024 Q.5b, April 2023 Q.10iii, April 2019 Q.10b, and April 2018 Q.10iii — Always draw this 5-phase diagram!)*

```
+-----------------------------------------------------------------------+
| PHASE 1: PLANNING & RECONNAISSANCE (Information Gathering)            |
|  - Define scope & rules of engagement                                 |
|  - Passive/Active OSINT (WHOIS, DNS records, Google Dorks, Shodan)    |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 2: SCANNING & ENUMERATION (Vulnerability Discovery)             |
|  - Port Scanning & OS Fingerprinting (Nmap)                           |
|  - Automated Vulnerability Scanning (Nessus, OpenVAS, Nikto, OWASP)   |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 3: GAINING ACCESS / EXPLOITATION (Launching the Attack)         |
|  - Exploit discovered flaws (Metasploit, SQLmap, Burp Suite)          |
|  - SQL Injection, XSS, Buffer Overflow, Password Cracking             |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 4: MAINTAINING ACCESS & POST-EXPLOITATION (Persistence)         |
|  - Privilege Escalation (Normal User -> Root / Administrator)         |
|  - Lateral movement & testing Advanced Persistent Threat (APT) impact |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| PHASE 5: COVERING TRACKS (CLEANUP) & REPORTING (Remediation)          |
|  - Remove test shells/artifacts & restore system to clean state       |
|  - Deliver Executive Summary + Technical Vulnerability Fix Report     |
+-----------------------------------------------------------------------+
```

---

## 4. Detailed Step-by-Step Explanation of All 5 Phases

### Phase 1: Planning and Reconnaissance (Footprinting / Information Gathering)
- **Planning & Scope Definition**: Before touching any system, the tester and client sign a legal authorization contract (**Rules of Engagement**) defining which IP addresses/URLs are in scope and when testing is allowed.
- **Passive Reconnaissance**: Gathering publicly available information (**OSINT**) without directly touching the target servers (e.g., WHOIS domain lookup, LinkedIn employee names, Google Dorking, DNS records).
- **Active Reconnaissance**: Directly probing the target network to discover live hosts and subdomains.

---

### Phase 2: Scanning and Enumeration
In this phase, the tester uses technical tools to examine how the target application and network respond to probes:
1. **Network & Port Scanning**: Using **`Nmap`** to find live IP addresses, open TCP/UDP ports (e.g., Port 22 SSH, Port 80 HTTP, Port 3306 MySQL), and running services.
2. **OS & Service Version Fingerprinting**: Identifying the exact operating system and software version (e.g., `Apache 2.4.49`) to check if known CVEs exist.
3. **Vulnerability Scanning**: Running automated scanners like **Nessus, OpenVAS, Nikto, or OWASP ZAP** to list potential security holes.

---

### Phase 3: Gaining Access (Exploitation)
This is the core phase where the tester **actively exploits** the vulnerabilities found in Phase 2 to prove they are real and assess their impact:
- **Web Application Attacks**: Launching **SQL Injection** (via `sqlmap`), **Cross-Site Scripting (XSS)**, **CSRF**, orauthentication bypasses (via **Burp Suite**).
- **System/Network Exploitation**: Using the **Metasploit Framework** to exploit buffer overflows, unpatched services, or weak SMB/RDP configurations to gain a command shell on the server.
- **Password Attacks**: Brute-forcing or cracking leaked password hashes using **John the Ripper** or **Hashcat**.

---

### Phase 4: Maintaining Access (Post-Exploitation & Persistence)
Once inside the target server, the tester checks whether an attacker could achieve **long-term persistence** (like an **Advanced Persistent Threat — APT**) and move deeper into the network:
1. **Privilege Escalation**: Elevating access from a low-privilege web user (`www-data`) to **Root / Administrator (`SYSTEM`)**.
2. **Lateral Movement / Pivoting**: Using the compromised web server as a stepping stone to access internal database servers or Active Directory controllers.
3. **Persistence Testing**: Demonstrating how backdoors, scheduled cron jobs, or web shells could keep access open even after a system reboot.

---

### Phase 5: Covering Tracks (Cleanup) and Reporting
1. **Cleanup & Restoration**: The ethical hacker safely deletes all uploaded test files, temporary user accounts, and test shells so the client's system is restored to its exact original state.
2. **Comprehensive Penetration Testing Report**: The tester delivers a formal report containing:
   - **Executive Summary**: High-level risk rating for company management.
   - **Technical Vulnerability Walkthrough**: Step-by-step proof-of-concept (screenshots, CVSS severity scores: Critical/High/Medium/Low).
   - **Remediation Recommendations**: Exact code fixes, patches, and firewall rules needed to close every vulnerability.

---

## 5. Popular Penetration Testing Tools (Good to Mention in Exam)
- **Operating System**: Kali Linux, Parrot Security OS.
- **Port & Network Scanners**: **Nmap**, Masscan, Wireshark.
- **Vulnerability Scanners**: **Nessus**, OpenVAS, Nikto.
- **Web App Testing**: **Burp Suite**, **OWASP ZAP**, **sqlmap**.
- **Exploitation Framework**: **Metasploit Framework**.

---

## 6. Advantages, Disadvantages & Applications

### Advantages of Penetration Testing
1. **Proactive Defense**: Discovers real-world exploitable security holes *before* cybercriminals find them.
2. **Validates Security Controls**: Tests whether existing Firewalls, WAFs, and IDS alerts actually detect and block an active attack.
3. **Regulatory Compliance**: Mandatory for standards like **PCI-DSS** (for credit card processing), **ISO 27001**, **RBI Cyber Security Framework**, and **HIPAA**.

### Disadvantages / Limitations
1. **Risk of Accidental Disruption**: Aggressive scanning or exploitation can accidentally crash a production server or corrupt a database if not done carefully.
2. **Point-in-Time Snapshot**: A pen test only proves security for the week it was run; new code pushed next month may introduce fresh bugs.
3. **High Cost**: Skilled human penetration testers are expensive.

### Real-World Applications
1. **Pre-Launch Security Audit**: Testing a new mobile banking app or e-commerce portal before public release.
2. **Red Team / Blue Team Exercises**: Simulating real cyberattacks to train a company's Security Operations Center (SOC) team.