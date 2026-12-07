# Module 4: Syllabus & Complete Topic Index

**Course Code**: IT-801 (Information and Cyber Security)  
**University**: RGPV, Bhopal (B.Tech VIII Semester)  
**Module Number**: Module 4  

---

## Official RGPV Syllabus for Module 4

> **Module IV — Software Vulnerabilities, Email Security & Malware:**  
> Software vulnerabilities: Phishing Attacks, buffer overflow vulnerability, Format String attack, Cross Site Scripting, SQL injection Attacks, Email security:- Security services of E-mail, Establishing keys, Privacy, Authentication of the source, Message integrity, Non-Repudiation, Viruses, Worms, Malware.

---

## Module 4 — Individual Topic Files (Root Folder)

Every topic in the official syllabus above has its own dedicated, self-contained `.md` file in `Module_4/` with **Simple Definition, Easy Analogy, Neat ASCII Diagram, Detailed Working/Code Examples, Comparison Tables, Advantages/Impacts, and Prevention/Countermeasures**:

1. [`01_Software_Vulnerabilities_Overview_and_Root_Causes.md`](./01_Software_Vulnerabilities_Overview_and_Root_Causes.md) — Vulnerability vs. Exploit vs. Threat, CVE/CVSS, 6 Root Causes of Software Vulnerabilities, and Secure SDLC Defense.
2. [`02_Phishing_Attacks_Types_Signs_and_Prevention.md`](./02_Phishing_Attacks_Types_Signs_and_Prevention.md) — Definition, Why It Is Called "Phishing", 3-Stage Attack Flow, 7 Types (Spear, Whaling, Clone, Vishing, Smishing, Pharming), Warning Signs, and Most Effective Prevention.
3. [`03_Buffer_Overflow_Vulnerability_Stack_Smashing_and_Defenses.md`](./03_Buffer_Overflow_Vulnerability_Stack_Smashing_and_Defenses.md) — Stack vs. Heap Buffer Overflow, Call Stack Memory Layout (Buffer, EBP, Return Address EIP), Shellcode & NOP Sled, and 4 Defenses (Canaries, DEP/NX, ASLR, Safe C Functions).
4. [`04_Format_String_Attack_Call_Stack_Role_and_Prevention.md`](./04_Format_String_Attack_Call_Stack_Role_and_Prevention.md) — Vulnerable `printf(user_input)`, Role of the Call Stack in Format String Attacks, and 4 Attacks (`%x` Memory Leak, `%s` Arbitrary Read, Crash/DoS, `%n` Memory Overwrite).
5. [`05_Cross_Site_Scripting_XSS_Types_Working_and_Prevention.md`](./05_Cross_Site_Scripting_XSS_Types_Working_and_Prevention.md) — Definition, Cookie Theft Working Diagram, 3 Types of XSS (Stored/Persistent, Reflected/Non-Persistent, DOM-Based), and Prevention (Output Encoding, CSP, `HttpOnly`).
6. [`06_SQL_Injection_Attack_Tools_Examples_and_Prevention.md`](./06_SQL_Injection_Attack_Tools_Examples_and_Prevention.md) — Definition, Real-Life Login Bypass (`' OR '1'='1' --`), SQLi Tools (`sqlmap`, Burp Suite, Havij), Types of SQLi, Database Damages, and Prepared Statements Defense.
7. [`07_Email_Security_Services_Establishing_Keys_and_Privacy.md`](./07_Email_Security_Services_Establishing_Keys_and_Privacy.md) — 5 Security Services of Email (Privacy, Authentication of Source, Message Integrity, Non-Repudiation, Proof of Delivery), Establishing Keys (Session Keys, PGP Web of Trust vs. S/MIME X.509 PKI).
8. [`08_PGP_and_SMIME_Authentication_Integrity_and_NonRepudiation.md`](./08_PGP_and_SMIME_Authentication_Integrity_and_NonRepudiation.md) — Pretty Good Privacy (PGP) & S/MIME Architecture, Diagrams for Signing (Authentication/Integrity/Non-Repudiation) and Encryption (Privacy), and PGP vs. S/MIME Comparison.
9. [`09_Computer_Viruses_Phases_Types_and_Worms_Slammer_Worm.md`](./09_Computer_Viruses_Phases_Types_and_Worms_Slammer_Worm.md) — Computer Virus Definition, 4 Lifecycle Phases (Dormant, Propagation, Triggering, Execution), Types of Viruses, Computer Worms, **SQL Slammer Worm (2003)** Case Study, and Virus vs. Worm Comparison Table.
10. [`10_Malware_Taxonomy_Trojans_Ransomware_and_Trap_Doors.md`](./10_Malware_Taxonomy_Trojans_Ransomware_and_Trap_Doors.md) — Complete Malware Taxonomy, Trojans, Ransomware (WannaCry), **Trap Doors (Backdoors)**, Logic Bombs, Rootkits, Spyware, and Botnets.

---

## Module 4 — Previous Year Questions Folder (`PYQ/`)

- [`PYQ/List_of_Questions.md`](./PYQ/List_of_Questions.md) — Complete year-wise list of all RGPV questions from Module 4 (2018–2024 + 2026 Predictions).
- **12 Individual Solved Question Files** inside `Module_4/PYQ/`, each containing the full question, exam year, module number, and a complete 7-mark university exam answer.