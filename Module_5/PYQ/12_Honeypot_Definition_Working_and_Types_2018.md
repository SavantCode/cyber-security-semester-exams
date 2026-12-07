# PYQ 12: What Is a Honeypot? How Does It Work?

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2018 — Q.9 (b) [7 Marks]**: *What is honey pot? How does it work?*

---

## Complete Exam Answer

### 1. Definition of a Honeypot
> A **Honeypot** is a closely monitored **decoy computer system** (or virtual server) filled with fake files and simulated vulnerabilities that is intentionally exposed on a network to **lure cyberattackers in**, divert them away from real production servers, and study their tools and attack methods.

### Easy Analogy
Just as a **pot of honey** attracts flies and traps them away from your dinner plate, a **Honeypot server** looks like a juicy, poorly protected database server that attracts hackers away from the company's real servers!

---

### 2. Network Placement Diagram of a Honeypot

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

---

### 3. Step-by-Step Working Principle of a Honeypot

1. **Step 1 (Appearing as a Valuable Target)**:
   - The Honeypot is configured with open ports (such as SSH Port 22, Telnet Port 23, MySQL Port 3306, or an admin web portal) and realistic-looking **fake files** (`passwords_backup.xlsx`, `customer_db.sql`) so hackers think they have found a critical server.
2. **Step 2 (Zero Legitimate Traffic Rule)**:
   - The Honeypot has **no real business value** and is never used by legitimate employees or customers.
   - Therefore, **100% of traffic entering the Honeypot is guaranteed to be unauthorized/malicious** (Zero False Positives!).
3. **Step 3 (Trapping & Monitoring the Attacker)**:
   - As soon as an intruder connects to the Honeypot, hidden monitoring sensors record **every packet, login attempt, keystroke, uploaded malware binary, and attacker IP address**.
4. **Step 4 (Alerting & Outbound Containment)**:
   - An immediate high-priority alert is sent to the Security Operations Center (SOC), while an outbound firewall rule prevents the attacker from using the Honeypot to attack other real computers.

---

### 4. Types of Honeypots (Based on Level of Interaction)

| Type | How It Works | Advantages & Examples |
| :--- | :--- | :--- |
| **1. Low-Interaction Honeypot** | Emulates only fake network services/ports (e.g., a script pretending to be an SSH/FTP login prompt) without running a full OS. | **Very safe**, easy to deploy, cannot be hijacked (e.g., **Cowrie, Honeyd**). |
| **2. High-Interaction Honeypot** | Provides a **real, full Operating System and applications** inside an isolated sandboxed VM for the attacker to interact with. | Captures advanced **Zero-Day exploits** and full attacker behavior, though higher risk to maintain. |

*(Note: When multiple honeypots are networked together to simulate an entire fake enterprise subnet, it is called a **Honeynet**).*

---

### 5. Advantages, Disadvantages & Applications

#### Advantages
1. **Zero False Positives**: Unlike a noisy IDS, every single alert from a Honeypot is a real attack or scan.
2. **Wastes Attacker Time**: Keeps hackers busy attacking fake decoy data while defenders block their IP at the firewall.
3. **Captures Zero-Day Malware**: Allows security researchers to capture brand-new worms and ransomware samples in the wild.

#### Disadvantages
1. **Limited Field of View**: A Honeypot only detects attacks that directly touch the Honeypot IP address.
2. **Takeover Risk**: If a High-Interaction Honeypot is not properly isolated, a skilled hacker might use it as a pivot point.

#### Applications
1. **Enterprise Early-Warning Sensor**: Placed inside the DMZ or internal LAN to immediately detect if an intruder is scanning the network.
2. **Cyber Threat Intelligence & Malware Research**: Used by CERT teams and antivirus companies to study botnets and worms.