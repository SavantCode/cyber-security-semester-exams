# PYQ 11: Explain Intrusion Detection System (IDS) and Its Applications

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2019 — Q.10 (a) [7 Marks]**: *Explain intrusion detection system (IDS) and its applications.*

---

## Complete Exam Answer

### 1. Definition of Intrusion Detection System (IDS)
> An **Intrusion Detection System (IDS)** is an automated hardware device or software security tool that continuously **monitors network traffic and/or host system logs** for malicious activities, exploit attempts, or security policy violations, and immediately **generates alerts** to system administrators.
- While a **Firewall** acts like a locked front door at the perimeter, an **IDS** acts like an **internal burglar alarm and motion sensor system** that detects if an attacker has slipped inside the network.

---

### 2. Block Diagram of an Intrusion Detection System

```
                             +-------------------------+
                             |    Perimeter Firewall   |
                             +-------------------------+
                                          |
                                          +-----------------------> [ Network Switch (Mirror Port) ]
                                          |                                         |
                                          v                                         v (Passive Packet Copy)
                             +-------------------------+             +-------------------------------+
                             |  Internal Servers / PCs |             |  1. IDS SENSORS (NIDS/HIDS)   |
                             |  (With HIDS Agent)      | ----------> |     Collects Packets & Logs   |
                             +-------------------------+             +-------------------------------+
                                                                                    |
                                                                                    v
                                                                     +-------------------------------+
                                                                     |  2. IDS ANALYZER ENGINE       |
                                                                     |  - Signature Match (Known)    |
                                                                     |  - Anomaly Check (Zero-Day)   |
                                                                     +-------------------------------+
                                                                                    |
                                                                                    v
                                                                     +-------------------------------+
                                                                     |  3. ADMIN CONSOLE / SIEM      |
                                                                     |  "ALERT: Intrusion Detected!" |
                                                                     +-------------------------------+
```

---

### 3. Three Core Architectural Components of an IDS
1. **Sensors**: Collect raw security data (network packets, system calls, OS audit logs).
2. **Analyzers (Detection Engine)**: Process data received from sensors using signature rules or behavioral baselines to identify intrusions.
3. **User Interface / Alert Console**: Displays real-time alarms, severity ratings, and forensic reports to the security team.

---

### 4. Types of Intrusion Detection Systems

#### A. Based on Deployment Location:
1. **Network-Based IDS (NIDS)**:
   - Placed at strategic points on the LAN (attached to a switch's SPAN/mirror port) to inspect all packets traveling across the network segment.
   - *Examples*: **Snort, Suricata, Zeek**.
2. **Host-Based IDS (HIDS)**:
   - Installed as a software agent on an individual server or workstation to monitor OS system calls, login logs, registry edits, and **File Integrity Monitoring (FIM)** (detecting if system files like `/etc/passwd` are modified).
   - *Examples*: **OSSEC, Wazuh, Tripwire**.

#### B. Based on Detection Technique:
1. **Signature-Based IDS (Misuse Detection)**:
   - Matches incoming packets against a database of **known attack signatures** (e.g., known SQLi strings or malware byte patterns).
   - *Pros*: Very fast and low false alarms. *Cons*: Cannot detect new **Zero-Day attacks**.
2. **Anomaly-Based IDS (Behavior / Heuristic Detection)**:
   - Builds a statistical profile of **normal user/network behavior** and triggers an alert whenever activity deviates significantly from the baseline (e.g., an employee downloading 100 GB of database files at 2:00 AM).
   - *Pros*: **Detects Zero-Day attacks and malicious insiders**. *Cons*: Higher false-positive rate.

---

### 5. Applications of Intrusion Detection Systems (IDS)

1. **Detecting Attacks That Bypass the Firewall**: Identifies SQL Injection, Cross-Site Scripting (XSS), and buffer overflow exploits sent over open web ports (Port 80/443).
2. **Detecting Insider Threats (Misfeasors)**: Monitors internal LAN traffic and server file access to catch authorized employees abusing privileges.
3. **Early Detection of Network Reconnaissance**: Alerts administrators when an attacker runs **Nmap port scans** or password brute-force sweeps.
4. **File Integrity Monitoring on Critical Servers**: HIDS agents alert admins immediately if a hacker modifies system binaries, web pages, or configuration files.
5. **Regulatory Compliance & Cyber Forensics**: Provides mandatory security monitoring and audit logs for **Banking (RBI), PCI-DSS, and ISO 27001** compliance.