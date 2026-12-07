# PYQ 8: What Is Zero-Day Attack in Cyber Security?

**Module**: Module 3 / General Cyber Security  
**Asked in University Exam**:
- **April 2022 — Q.6 (b) [7 Marks]**: *What is zero-day attack in cyber security?*

---

## Complete Exam Answer

### 1. Definition of Zero-Day Attack
> A **Zero-Day Attack** (or **0-Day Attack**) is a severe cyberattack that exploits a previously **unknown software, hardware, or firmware vulnerability** before the software vendor or developer becomes aware of the flaw—meaning the developers have had **"zero days"** to write, test, and release a security patch to fix it.

---

### 2. Three Related Zero-Day Terms
1. **Zero-Day Vulnerability**: The undiscovered security flaw (such as a buffer overflow or remote code execution bug) hiding in the software code that the vendor does not know about yet.
2. **Zero-Day Exploit**: The malicious program, script, or payload created by hackers to take advantage of that unpatched zero-day vulnerability.
3. **Zero-Day Attack**: The actual real-world launch of the zero-day exploit against target computers or networks before a vendor patch exists.

---

### 3. Timeline Diagram of a Zero-Day Attack Lifecycle

```
 [Stage 1: Bug Introduced]       [Stage 2: Attacker Finds Bug]       [Stage 3: Zero-Day Attack!]
 Software released with an  ---> Hacker discovers the secret   --->  Attacker launches Zero-Day
 undiscovered flaw in code       flaw before the vendor does         Exploit against victims!
                                              |                                  |
                                              |<--- "ZERO DAYS" of Protection -->|
                                                                                 v
 [Stage 6: Patch Deployed]       [Stage 5: Patch Released]           [Stage 4: Vendor Detects]
 Admins install update;     <--- Vendor writes & publishes     <---  Security researchers spot
 system is finally safe!         emergency security patch            the attack in the wild
```

---

### 4. Why Zero-Day Attacks Are So Dangerous
1. **No Vendor Patch Exists**: Even the most disciplined system administrator who installs updates daily is vulnerable because no patch has been written yet.
2. **Bypasses Signature-Based Antivirus & IDS**: Traditional antivirus and Signature-Based IDS rely on a database of *known* attack signatures. Since a zero-day exploit is brand new, its signature does not exist in any database!
3. **High Black-Market Value**: Nation-state intelligence agencies and cybercrime syndicates buy and sell zero-day exploits for hundreds of thousands of dollars to target critical infrastructure, banks, and governments.

---

### 5. Famous Real-World Examples of Zero-Day Attacks
1. **Stuxnet Worm (2010)**: Used **four distinct zero-day vulnerabilities** in Microsoft Windows to infiltrate and physically destroy industrial uranium-enrichment centrifuges.
2. **Pegasus Spyware**: Exploited zero-click, zero-day vulnerabilities in iMessage and WhatsApp to infect smartphones without the victim even clicking a link.
3. **Log4Shell (`CVE-2021-44228`) & Microsoft Exchange ProxyLogon (2021)**: Exploited in the wild before organizations could patch their servers.

---

### 6. How to Defend Against Zero-Day Attacks (Countermeasures)
Since no signature or patch exists at the moment of a zero-day attack, organizations use **Defense-in-Depth**:
1. **Anomaly-Based (Behavior/Heuristic) IDS & EDR**: Monitors for abnormal behavior (e.g., a PDF reader suddenly spawning a PowerShell command shell) rather than relying on known file signatures.
2. **OS Memory Protections (ASLR, DEP/NX Bit, Stack Canaries)**: Prevents zero-day buffer overflow exploits from executing shellcode in memory.
3. **Sandboxing**: Runs suspicious email attachments and browser processes inside an isolated virtual container.
4. **Network Segmentation & Zero-Trust Least Privilege**: Ensures that even if one workstation is compromised by a zero-day exploit, the attacker cannot move laterally to database servers.
5. **Web Application Firewalls (WAF) & Virtual Patching**: Blocks malicious input patterns at the perimeter while waiting for the official vendor patch.