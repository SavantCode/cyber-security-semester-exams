# Module IV — Syllabus: Software Vulnerabilities, Phishing, Buffer Overflow, Format String, XSS, SQLi, Email Security & Malware

**Subject:** Information and Cyber Security (`IT-801`)  
**Module Number:** Module IV

---

## Official RGPV Syllabus Text

> **Module IV:**  
> Software vulnerabilities: Phishing Attacks, buffer overflow vulnerability, Format String attack, Cross Site Scripting, SQL injection Attacks, Email security:- Security services of E-mail, Establishing keys, Privacy, Authentication of the source, Message integrity, Non-Repudiation, Viruses, Worms, Malware.

---

## Detailed Topic & Sub-Topic Checklist

1. **Software Vulnerabilities Overview**
   - Definition & Root Causes of Software Vulnerabilities (lack of input validation, memory management flaws, race conditions, misconfigurations)
2. **Phishing Attacks**
   - Definition & Why it is called "Phishing"
   - Types of Phishing: Spear Phishing, Whaling, Clone Phishing, Vishing, Smishing, Pharming
   - Warning Signs of Phishing Attacks
   - Phishing Prevention Techniques & Which Technique is Most Effective
3. **Buffer Overflow Vulnerability**
   - Stack-based vs. Heap-based Buffer Overflow
   - Call Stack memory layout (Buffer, Saved Frame Pointer EBP, Return Address EIP)
   - How an attacker overwrites the Return Address to execute shellcode
   - Prevention (Stack Canaries, ASLR, DEP/NX bit, safe functions like `fgets`/`strncpy`)
4. **Format String Attack**
   - Vulnerable C functions (`printf(user_input)` instead of `printf("%s", user_input)`)
   - Role of the Call Stack in Format String Vulnerability
   - Various Attacks using Format Strings: Reading Stack Memory (`%x`, `%s`), Crashing the Program (`%s%s%s%s`), Overwriting Arbitrary Memory (`%n`)
5. **Cross-Site Scripting (XSS)**
   - Definition & Working Diagram
   - 3 Types of XSS: Stored (Persistent) XSS, Reflected (Non-Persistent) XSS, DOM-Based XSS
   - Prevention (Output Encoding, Content Security Policy [CSP], `HttpOnly` Cookies)
6. **SQL Injection (SQLi) Attack**
   - Definition & Real-Life Example (`' OR '1'='1' --`)
   - Tools used for SQL Injection (`sqlmap`, Havij, Burp Suite)
   - Types of SQLi (In-band, Blind, Out-of-band) & Impact on Databases
   - Prevention (Parameterized Queries / Prepared Statements, Input Validation)
7. **Email Security (PGP & S/MIME)**
   - 5 Security Services of Email: Privacy (Confidentiality), Authentication of the Source, Message Integrity, Non-Repudiation of Origin, Proof of Delivery
   - Establishing Keys (PGP Web of Trust vs. S/MIME X.509 CA Hierarchy)
   - How S/MIME and PGP achieve Authentication, Integrity, and Privacy
8. **Malware Taxonomy: Viruses, Worms, Trojans, Ransomware & Trap Doors**
   - Malware overview
   - Computer Virus (Phases: Dormant, Propagation, Triggering, Execution; Types of Viruses)
   - Worms (Self-replicating network propagation; **Slammer Worm** case study)
   - Virus vs. Worm Comparison Table
   - Ransomware, Trojans, and **Trap Doors (Backdoors)**