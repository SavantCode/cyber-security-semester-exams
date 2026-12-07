# Topic 1: Software Vulnerabilities — Overview, Terminology & Root Causes

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Software Vulnerability** is an unintended flaw, weakness, bug, or design defect in a software program, operating system, or web application that an attacker can exploit to perform unauthorized actions—such as stealing data, crashing the system, bypassing authentication, or executing malicious code.

### Easy Real-Life Analogy to Remember
Imagine building a heavily guarded bank with thick concrete walls, but the builder accidentally leaves a **broken latch on a back bathroom window**:
- **Broken Window Latch** = **Software Vulnerability** (the weakness in the system).
- **Burglar** = **Threat Actor / Attacker**.
- **Crowbar used to pry open that window** = **Exploit** (the tool/code that takes advantage of the vulnerability).
- **Financial loss from the robbery** = **Risk / Impact**.

---

## 2. Core Security Terms: Vulnerability vs. Exploit vs. Threat vs. Zero-Day

| Term | Simple Definition | Example |
| :--- | :--- | :--- |
| **1. Vulnerability** | A security weakness or bug in software code or configuration. | Using `gets()` in C without checking array length. |
| **2. Exploit** | A piece of code, script, or command written specifically to take advantage of a vulnerability. | Sending 200 bytes of shellcode into a 64-byte buffer. |
| **3. Payload** | The malicious action performed *after* the exploit succeeds. | Opening a reverse root shell or encrypting files. |
| **4. Threat** | Any potential danger or actor capable of exploiting a vulnerability. | Cybercriminals, worms, or insider attackers. |
| **5. Zero-Day (0-Day)** | A newly discovered vulnerability that the software vendor does **not know about yet** (0 days to write a patch). | Stuxnet or Log4Shell on the day it was discovered. |
| **6. CVE & CVSS** | **CVE** (Common Vulnerabilities and Exposures) assigns a unique ID (e.g., `CVE-2021-44228`); **CVSS** scores severity from `0.0` to `10.0`. | CVSS `10.0` = Critical Remote Code Execution. |

---

## 3. Block Diagram: How a Software Vulnerability Attack Works

```
+-------------------------------------------------------------------+
| 1. ROOT CAUSE IN CODE                                             |
|    Developer writes unsafe code (No Input Check / Buffer Flaw)    |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| 2. VULNERABILITY EXISTS IN DEPLOYED SOFTWARE                      |
|    Application runs on Server / PC with the hidden weakness       |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| 3. ATTACKER PROBES & CRAFTS EXPLOIT                               |
|    Attacker sends specially crafted malicious input:              |
|    - Oversized string (Buffer Overflow)                           |
|    - Format specifiers `%x %n` (Format String Attack)             |
|    - `<script>` tag (XSS) or `' OR '1'='1` (SQL Injection)        |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| 4. SECURITY COMPROMISE (CIA TRIAD VIOLATED)                       |
|    - Unauthorized Admin Access / Remote Code Execution (RCE)      |
|    - Database Theft or System Crash (Denial of Service)           |
+-------------------------------------------------------------------+
```

---

## 4. Six Major Root Causes of Software Vulnerabilities

*(Directly asked in RGPV April 2023 Q.8b: "What is software vulnerability attack? Explain the cause of software vulnerability attack?")*

### 1. Lack of Input Validation and Sanitization (Biggest Cause!)
- **Cause**: Programmers blindly trust data entered by users in web forms, URLs, or network packets without checking its length, type, or special characters.
- **Attacks Caused**:
  - **SQL Injection (SQLi)**: User enters SQL commands (`' OR '1'='1' --`) inside a username box.
  - **Cross-Site Scripting (XSS)**: User enters `<script>` tags inside a comment box.
  - **Format String Attack**: User enters `%x %x %n` inside a string printed by `printf()`.

### 2. Unsafe Memory Management (In C / C++ Programs)
- **Cause**: Low-level languages like C and C++ do not automatically check array boundaries. When a program copies more bytes into a fixed-size memory buffer than it can hold, adjacent memory is overwritten.
- **Attacks Caused**:
  - **Stack & Heap Buffer Overflows**
  - **Dangling Pointers / Use-After-Free**
  - **Integer Overflow**

### 3. Broken Authentication & Session Management
- **Cause**: Storing passwords in cleartext, allowing weak passwords without rate-limiting, or exposing session IDs in URLs/cookies without `HttpOnly` and `Secure` flags.
- **Attacks Caused**: Account takeover, brute-force credential stuffing, and session hijacking.

### 4. Race Conditions (TOCTOU — Time-of-Check to Time-of-Use)
- **Cause**: When two threads or processes access shared files/memory simultaneously, and a security permission check happens slightly *before* the file is actually used, allowing an attacker to swap the file in that tiny microsecond gap.
- **Attacks Caused**: Local Privilege Escalation (gaining `root` or `SYSTEM` access).

### 5. Security Misconfigurations & Hardcoded Secrets
- **Cause**: Leaving default admin passwords (`admin/admin`), enabling debug mode in production servers, leaving directory listing open, or hardcoding API keys/backdoors in source code.
- **Attacks Caused**: Unauthorized admin panel takeover and data leaks.

### 6. Using Outdated Third-Party Libraries & Unpatched Software
- **Cause**: Modern applications rely on hundreds of open-source libraries (npm, PyPI, Maven). If even one library has a known CVE and is not updated, the whole application becomes vulnerable.

---

## 5. Major Categories of Software Vulnerabilities in Module 4

```
               +-----------------------------------------+
               |     SOFTWARE VULNERABILITY TAXONOMY     |
               +-----------------------------------------+
                                    |
         +--------------------------+--------------------------+
         |                                                     |
         v                                                     v
+----------------------------------+         +----------------------------------+
| A. MEMORY-CORRUPTION FLAWS       |         | B. WEB & SOCIAL-ENGINEERING FLAWS|
|    (System / C / C++ Binaries)   |         |    (Web Apps, Browsers & Humans) |
+----------------------------------+         +----------------------------------+
| 1. Buffer Overflow Vulnerability |         | 1. SQL Injection (SQLi)          |
| 2. Format String Vulnerability   |         | 2. Cross-Site Scripting (XSS)    |
| 3. Integer Overflow              |         | 3. Phishing Attacks (Social Eng) |
+----------------------------------+         +----------------------------------+
```

---

## 6. How to Prevent Software Vulnerabilities (Defense Mechanisms)

1. **Strict Input Validation & Parameterized Queries**: Never concatenate raw user input into SQL queries or HTML pages; use Prepared Statements and output encoding.
2. **Memory-Safe Programming & Compiler Protections**:
   - Replace unsafe C functions (`gets`, `strcpy`, `sprintf`) with safe bounded versions (`fgets`, `strncpy`, `snprintf`) or memory-safe languages (Rust, Java, Go, Python).
   - Enable **Stack Canaries**, **ASLR (Address Space Layout Randomization)**, and **DEP/NX (Data Execution Prevention)**.
3. **Static & Dynamic Code Analysis (SAST / DAST)**: Scan source code automatically during CI/CD builds to catch bugs before release.
4. **Regular Patch Management**: Apply OS and library security updates promptly to close known CVEs.
5. **Principle of Least Privilege**: Run web servers and databases with the minimum required OS permissions so a vulnerability cannot compromise the entire server.