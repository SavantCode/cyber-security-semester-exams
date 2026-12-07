# PYQ 9: What Are Intruders? Explain Benefits That Can Be Provided by Intrusion Detection

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2022 — Q.10 (a) [7 Marks]**: *What are Intruders? Explain benefits that can be provided by intrusion detection?*

---

## Complete Exam Answer

### 1. Definition of Intruders
> In cyber security, an **Intruder** (also known as an **Attacker**, **Hacker**, or **Unauthorized User**) is any person or automated program that attempts to gain unauthorized access to a computer system, read confidential files, modify data, or abuse legitimate system privileges.

---

### 2. Three Classes of Intruders (Anderson's Taxonomy)

In standard security literature (James P. Anderson / William Stallings), intruders are classified into **3 distinct classes**:

```
                        +-------------------------------+
                        |     3 CLASSES OF INTRUDERS    |
                        +-------------------------------+
                                        |
         +------------------------------+------------------------------+
         |                              |                              |
         v                              v                              v
+-----------------------+      +-----------------------+      +-----------------------+
|   1. MASQUERADER      |      |     2. MISFEASOR      |      | 3. CLANDESTINE USER   |
|  (External Outsider)  |      | (Legitimate Insider)  |      | (Stealth Superuser)   |
+-----------------------+      +-----------------------+      +-----------------------+
| Unauthorized outsider |      | Authorized employee   |      | Seizes root/admin     |
| who penetrates access |      | who accesses forbidden|      | control & wipes audit |
| controls to imperson- |      | resources or misuses  |      | logs to evade         |
| ate a valid user ID.  |      | granted privileges.   |      | detection completely. |
+-----------------------+      +-----------------------+      +-----------------------+
```

1. **Masquerader (Outsider Impersonator)**:
   - An individual who is **not authorized** to use the computer system, and who penetrates a system's access controls to **exploit a legitimate user's account** (e.g., an external hacker who steals an employee's login credentials via phishing, keylogging, or password cracking).
2. **Misfeasor (Malicious Insider)**:
   - A **legitimate, authorized user** (such as a company employee) who either accesses data, programs, or resources for which they are not authorized, or who **misuses their authorized privileges** for unauthorized purposes (e.g., an insider selling confidential customer data).
3. **Clandestine User (Stealth Supervisor)**:
   - An individual who seizes **supervisory / administrative (`root`) control** of the system and uses this high privilege to **evade access controls and suppress or delete audit collection logs** so their actions remain invisible.

---

### 3. Common Intruder Behavior Patterns
- **Target Acquisition & Reconnaissance**: Port scanning (`nmap`), WHOIS lookups, and vulnerability scanning.
- **Initial Access**: Password brute-forcing, exploiting buffer overflows or SQL injection.
- **Privilege Escalation & Covering Tracks**: Elevating to `root`/`Administrator`, installing rootkits/backdoors, and clearing `/var/log` files.

---

### 4. Benefits Provided by Intrusion Detection Systems (IDS)

An **Intrusion Detection System (IDS)** monitors network traffic (NIDS) and host audit logs (HIDS) to detect intruders quickly. Its **6 key benefits** are:

1. **Rapid Detection of Security Breaches (Limits Damage)**:
   - If an intruder is detected quickly (within seconds/minutes), the intruder can be identified and ejected from the system **before** any data exfiltration, ransomware encryption, or system damage occurs.
2. **Detects Both External (Masqueraders) and Internal (Misfeasors) Intruders**:
   - While perimeter firewalls only block outside traffic, an Anomaly-based IDS monitors internal user behavior and catches **insider Misfeasors** abusing privileges inside the LAN.
3. **Acts as a Powerful Deterrent**:
   - When employees and potential attackers know that an active Intrusion Detection System is continuously logging and analyzing every action, it **deters** them from attempting unauthorized actions.
4. **Catches Attacks That Bypass the Firewall**:
   - Detects application-layer attacks (like SQL Injection or XSS over open Port 443) and malware spreading laterally across internal computers.
5. **Provides Forensic Evidence &Improves Defenses**:
   - Intrusion detection collects detailed packet captures and audit logs of how the attack happened, enabling administrators to patch the exploited vulnerability and update firewall rules.
6. **Automates Security Monitoring 24×7**:
   - Human administrators cannot manually read millions of log lines per hour; an IDS automatically correlates events and alerts the SOC team in real time.

---

### 5. Real-World Applications
1. **Network IDS (Snort / Suricata)**: Monitoring corporate data center switches for port scans and exploit payloads.
2. **Host IDS (OSSEC / Wazuh)**: Monitoring banking servers for unauthorized file modifications and brute-force SSH logins.