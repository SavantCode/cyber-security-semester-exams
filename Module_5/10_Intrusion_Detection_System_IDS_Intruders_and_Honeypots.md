# Topic 10: Intrusion Detection System (IDS), Intruders & Honeypots

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## Part 1: Intruders and Classes of Intruders

### 1. Definition of an Intruder
> An **Intruder** (also called an **Attacker**, **Hacker**, or **Cracker**) is an unauthorized individual or malicious program that attempts to gain unauthorized access to a computer system, steal confidential data, or misuse system privileges.

### 2. Three Classes of Intruders (Anderson's Classic 1980 Taxonomy)
*(Directly asked in RGPV April 2022 Q.10a)*

James P. Anderson classified all computer intruders into **3 standard categories**:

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
| who breaks in by      |      | who abuses their own  |      | control & wipes audit |
| stealing/cracking a   |      | privileges or accesses|      | logs to operate below |
| legitimate user's ID. |      | forbidden files.      |      | detection radar.      |
+-----------------------+      +-----------------------+      +-----------------------+
```

1. **Masquerader (Outsider Impersonator)**:
   - An individual who is **not authorized** to use the computer system, and who penetrates the system's access controls to **impersonate (masquerade as) a legitimate user** (e.g., an external hacker who steals an employee's password via phishing or brute-force).
2. **Misfeasor (Malicious Insider)**:
   - A **legitimate, authorized user** (such as an employee or contractor) who either accesses data/programs they are not authorized to touch, or **misuses the privileges** they have been legitimately granted (e.g., a bank clerk secretly looking up celebrity bank balances or selling customer records).
3. **Clandestine User (Stealth Supervisor / Rootkit Attacker)**:
   - An individual (internal or external) who seizes **supervisory / administrative (`root`) control** of the system and uses that power to **evade auditing and access controls** or **delete security logs** so their presence remains completely invisible.

---

## Part 2: Intrusion Detection System (IDS)

### 1. Simple Definition of IDS
> An **Intrusion Detection System (IDS)** is a hardware device or software application that continuously **monitors network traffic or host system activities** for malicious attacks, policy violations, or suspicious behavior, and immediately **generates alerts** to security administrators (or a SIEM dashboard).

### Easy Real-Life Analogy: Firewall vs. IDS
- **Firewall = The Locked Front Door & Guard**: Stops strangers at the entrance.
- **IDS = The Burglar Alarm & Motion Sensor Cameras Inside the Building**: If a thief picks the lock or climbs through a window and starts opening drawers inside the building, the **IDS detects the suspicious movement and rings the alarm bell**!

---

### 2. Architecture Diagram of an Intrusion Detection System (IDS)

```
                             +-------------------------+
                             |   External Internet     |
                             +-------------------------+
                                          |
                                          v
                             +-------------------------+
                             |    Perimeter Firewall   |
                             +-------------------------+
                                          |
                                          +-----------------------> [ Network Switch (SPAN/Mirror Port) ]
                                          |                                         |
                                          v                                         v (Passive Copy of Packets)
                             +-------------------------+             +-------------------------------+
                             |  Internal Servers / PCs |             |  1. IDS SENSORS (NIDS/HIDS)   |
                             |  (With HIDS Agent)      | ----------> |     Collects Packets & Logs   |
                             +-------------------------+             +-------------------------------+
                                                                                    |
                                                                                    v
                                                                     +-------------------------------+
                                                                     |  2. IDS ANALYZER ENGINE       |
                                                                     |  - Signature Database Match   |
                                                                     |  - Anomaly Baseline Check     |
                                                                     +-------------------------------+
                                                                                    |
                                                                                    v
                                                                     +-------------------------------+
                                                                     |  3. ADMIN CONSOLE / ALERT     |
                                                                     |  "ALERT: SQLi Attack Detected"|
                                                                     +-------------------------------+
```

### Three Core Components of Every IDS:
1. **Sensors**: Collect raw data (network packets, OS system calls, audit logs).
2. **Analyzers (Detection Engine)**: Analyze data from sensors using signature rules or behavioral models to determine if an intrusion is occurring.
3. **User Interface / Alert Console**: Displays real-time security alerts and logs to the Security Operations Center (SOC) team.

---

### 3. Classification of IDS

#### A. Based on Where Sensors Are Placed (Deployment Location):
1. **Network-Based IDS (NIDS)**:
   - Placed at strategic points on the network (connected to a switch's **SPAN / Port Mirroring** port) to passively inspect all packets flowing across the subnet.
   - *Examples*: **Snort**, **Suricata**, **Zeek (Bro)**.
2. **Host-Based IDS (HIDS)**:
   - Installed as a software agent directly on an **individual server or computer**.
   - Monitors OS system calls, `/var/log/auth.log` login attempts, Windows Registry changes, and **File Integrity Monitoring (FIM)** (detecting if a hacker modifies `/etc/passwd` or system binaries).
   - *Examples*: **OSSEC**, **Wazuh**, **Tripwire**.

#### B. Based on Detection Methodology (How It Finds Attacks):
1. **Signature-Based Detection (Misuse / Knowledge-Based Detection)**:
   - Compares incoming network traffic or files against a database of **known attack signatures** (byte patterns, malicious payloads, known exploit strings like `' OR 1=1`).
   - **Pros**: Extremely fast and has a **very low False Positive rate**.
   - **Cons**: Completely **blind to Zero-Day (unknown/new) attacks** whose signature is not yet in the database!
2. **Anomaly-Based Detection (Heuristic / Behavior-Based Detection)**:
   - First learns a statistical model (baseline) of **"Normal Behavior"** over several weeks (normal login hours, normal CPU usage, normal bandwidth).
   - Raises an alert whenever current activity **deviates significantly from the normal baseline** (e.g., an accountant logging in at 3:00 AM and downloading 50 GB of files).
   - **Pros**: **Can detect Zero-Day attacks** and insider Misfeasors!
   - **Cons**: Higher **False Positive rate** (legitimate unusual work may trigger an alarm).

---

### 4. Comparison Table: NIDS vs. HIDS & Signature vs. Anomaly IDS

| Feature | Network-Based IDS (NIDS) | Host-Based IDS (HIDS) |
| :--- | :--- | :--- |
| **Deployment** | Single sensor monitors an entire network segment/subnet. | Installed individually on every critical server/endpoint. |
| **Data Inspected** | Network packet headers and payloads (IP, TCP, HTTP). | OS logs, system calls, running processes, file checksums. |
| **Encrypted Traffic** | **Cannot** read inside encrypted TLS/IPsec packets easily. | **Can** inspect data *after* the host OS decrypts it! |
| **Examples** | Snort, Suricata, Zeek. | OSSEC, Wazuh, Tripwire. |

*(Note: An **Intrusion Prevention System [IPS]** sits **in-line** in the traffic path and actively **drops/blocks** malicious packets immediately, whereas a classic **IDS** sits out-of-band and **detects/alerts**).*

---

### 5. Benefits and Applications of Intrusion Detection (Asked in 2022 Q.10a & 2019 Q.10a)
1. **Detects Attacks That Bypass the Firewall**: Catches SQL Injection, XSS, insider abuse (Misfeasors), and lateral malware movement inside the LAN.
2. **Early Warning of Reconnaissance**: Detects port scans and brute-force password sweeps before the attacker succeeds.
3. **Forensic Evidence Collection**: Records packet captures (PCAPs) and logs to help investigators understand how a breach occurred.
4. **Deterrence**: Knowing an IDS monitors audit trails discourages insiders from abusing privileges.

---

## Part 3: Honeypots (Decoy Systems)

*(Directly asked in RGPV April 2018 Q.9b: "What is honey pot? How does it work?")*

### 1. Simple Definition of a Honeypot
> A **Honeypot** is a closely monitored **decoy computer system** designed to look like a valuable, vulnerable real server (containing fake files and fake databases) specifically to **lure attackers in**, divert them away from real production servers, and study their attack techniques in real time.

### 2. Network Diagram of a Honeypot Deployment

```
                           +--------------------+
                           |  External Internet |
                           +--------------------+
                                     |
                                     v
                           +--------------------+
                           | Perimeter Firewall |
                           +--------------------+
                                     |
              +----------------------+----------------------+
              | (Attacker Lured Here!)                      | (Protected!)
              v                                             v
+----------------------------------+          +----------------------------------+
|        HONEYPOT SYSTEM           |          |    REAL PRODUCTION SERVERS       |
|  (Decoy Server with Fake Data)   |          |  (Actual Bank DB & App Servers)  |
|  - Zero legitimate user traffic  |          +----------------------------------+
|  - Every packet is 100% malicious|
|  - Logs attacker keystrokes & IPs|
+----------------------------------+
```

### 3. How a Honeypot Works
1. **No Legitimate Value**: A Honeypot has **no authorized business function**. Therefore, legitimate employees and customers never connect to it.
2. **Zero False Positives**: Because no legitimate traffic ever goes to a Honeypot, **any connection attempt to the Honeypot is by definition 100% unauthorized/malicious**!
3. **Trapping & Intelligence Gathering**: When an attacker scans the network and breaks into the Honeypot, the Honeypot secretly records every command, exploit script, malware binary, and IP address used by the hacker, while alerting the security team.
4. *(Multiple honeypots connected together to simulate an entire fake corporate network are called a **Honeynet**).*

### 4. Types of Honeypots
1. **Low-Interaction Honeypot**:
   - Simulates only fake network services/ports (e.g., a Python script pretending to be an SSH or FTP login banner) without giving a real operating system shell.
   - *Pros*: Very safe, easy to deploy (e.g., **Cowrie**, **Honeyd**).
2. **High-Interaction Honeypot**:
   - Runs a complete, real Operating System and applications inside an isolated Virtual Machine so attackers can fully interact with it, allowing researchers to capture advanced Zero-Day exploits.
   - *Cons*: Riskier if the attacker escapes the VM sandbox.