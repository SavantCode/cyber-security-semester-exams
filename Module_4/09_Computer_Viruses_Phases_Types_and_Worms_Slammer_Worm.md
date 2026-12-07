# Topic 9: Computer Viruses (4 Phases & Types), Worms & SQL Slammer Worm

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Part A: Computer Virus

### 1. Simple Definition
> A **Computer Virus** is a piece of malicious code that **attaches (inserts) itself into a legitimate host program or file** (such as an `.exe` executable, boot sector, or Word document) and replicates itself into other files **when the infected host program is executed by a user**.
> - **Key Rule**: Just like a biological virus needs a living host cell to survive, a computer virus **requires a host file** and **human action** (such as clicking/running the infected file) to spread.

---

### 2. The Four Phases of a Virus Lifecycle (Must Write in Exam!)

```
+--------------------+     +--------------------+     +--------------------+     +--------------------+
|  1. DORMANT PHASE  | --> | 2. PROPAGATION     | --> | 3. TRIGGERING      | --> | 4. EXECUTION       |
|  (Idle; waits for  |     |    PHASE           |     |    PHASE           |     |    PHASE           |
|   activation condition)| | (Copies itself to  |     | (Activated by date,|     | (Runs payload:     |
|                    |     |  other `.exe` files)|    |  event, or count)  |     |  deletes files!)   |
+--------------------+     +--------------------+     +--------------------+     +--------------------+
```

During its lifetime, a computer virus goes through **4 distinct phases**:
1. **Dormant Phase**:
   - The virus is present on the victim's computer but remains completely **idle (inactive)**, hiding quietly so the user does not suspect anything. *(Not all viruses have this phase).*
2. **Propagation Phase (Replication)**:
   - The virus places an identical copy of itself into other uninfected executable programs (`.exe`, `.com`, `.dll`) or system areas on the disk. Each infected program can now infect even more programs.
3. **Triggering Phase**:
   - The virus is **activated** to perform its intended malicious action. The trigger can be a specific calendar date (like the famous *Friday the 13th* or *Chernobyl CIH* virus), a system boot counter, or opening a specific file.
4. **Execution Phase (Payload Delivery)**:
   - The malicious function (**payload**) is executed. This can range from harmless pranks (displaying a message on screen) to catastrophic destruction (corrupting the hard drive or deleting files).

---

### 3. Major Types of Computer Viruses

1. **Parasitic (File Infector) Virus**: Attaches itself to executable files (`.exe`, `.com`) and runs whenever the program is launched.
2. **Boot Sector Virus**: Infects the **Master Boot Record (MBR)** of hard disks or USB drives and loads into memory before the Operating System even starts.
3. **Macro Virus**: Written in scripting languages like **VBA (Visual Basic for Applications)** embedded inside Microsoft Word (`.docm`) or Excel (`.xlsm`) documents. Platform-independent!
4. **Stealth Virus**: Explicitly designed to hide itself from Antivirus scanners by intercepting OS disk-read interrupts and showing the clean, original file size.
5. **Polymorphic Virus**: Encrypts its body with a **different random key** every time it infects a new file, changing its byte signature on every infection to evade signature-based Antivirus.
6. **Metamorphic Virus**: Completely **rewrites its own assembly instructions** (swapping instructions, inserting junk code) on every replication so neither its signature nor its decryption routine looks the same twice!

---

## 2. Part B: Computer Worms

### 1. Simple Definition
> A **Computer Worm** is a **standalone, self-replicating malicious program** that spreads automatically across computer networks by exploiting software vulnerabilities or weak network configurations **without needing any host file or human intervention**.

### 2. How a Network Worm Spreads Automatically
1. **Target Discovery (Scanning)**: The worm scans random IP addresses across the LAN or Internet looking for vulnerable open ports (e.g., Port 445 SMB or Port 1434 SQL).
2. **Remote Exploitation**: It sends an exploit packet (such as a buffer overflow) over the network to the remote machine.
3. **Self-Replication**: Once inside the new machine, the worm copies itself into memory and immediately starts scanning and infecting thousands more computers exponentially!

---

## 3. Part C: Case Study — The SQL Slammer Worm (Asked in RGPV April 2024 Q.4c)

### 1. What Was the Slammer Worm?
The **SQL Slammer Worm** (also known as **Sapphire**), unleashed on **January 25, 2003**, is one of the fastest-spreading computer worms in internet history.
- It infected **more than 75,000 servers worldwide within just 10 minutes**, doubling its number of infected hosts every **8.5 seconds**!

### 2. Technical Mechanism of the Slammer Worm (Memorize These 4 Facts!)

```
+-----------------------+    Single 376-Byte UDP Packet    +------------------------------+
| Infected SQL Server   | -------------------------------> | Vulnerable MS SQL Server 2000|
| (Generates Random IPs)|    Sent to UDP Port 1434         | (Buffer Overflow in SQL      |
+-----------------------+    (No TCP Handshake Needed!)    |  Resolution Service!)        |
                                                           +------------------------------+
                                                                          |
                                                                          v
                                                           [Resides 100% in RAM Memory &  ]
                                                           [Floods Network with New Scans!]
```

1. **Vulnerability Exploited**:
   - Exploited a **Stack Buffer Overflow vulnerability** (`CVE-2002-0649`) in the **Microsoft SQL Server 2000** and **MSDE (Microsoft Desktop Engine)** Resolution Service listening on **UDP Port 1434**.
   - *(Ironically, Microsoft had released a security patch 6 months earlier, but thousands of administrators had failed to install it!)*
2. **Tiny 376-Byte Single UDP Packet**:
   - The entire worm—including the buffer overflow exploit, shellcode, and random IP generator—fit inside a **single 376-byte UDP packet** (404 bytes with IP+UDP headers)!
3. **Why It Spread So Fast (Connectionless UDP)**:
   - Unlike older worms (like Code Red) that used **TCP** and had to wait for a 3-way handshake (`SYN`, `SYN-ACK`, `ACK`) on every IP scan, Slammer used **connectionless UDP**. It simply fired 376-byte UDP packets at random IP addresses as fast as the network card could transmit!
4. **Memory-Resident (Fileless)**:
   - Slammer never wrote any file to the hard disk; it lived **entirely in RAM memory** (so rebooting cleaned the machine, though it would get re-infected immediately if Port 1434 wasn'tfirewalled).
5. **Impact**:
   - Caused massive global **Denial of Service (DoS)**: Bank of America ATMs went offline, 911 emergency systems failed, continental airline flights were delayed, and whole regions of South Korea lost internet connectivity due to router congestion.

---

## 4. Complete Comparison Table: Computer Virus vs. Computer Worm

*(Asked in RGPV April 2023 Q.9iii, April 2022 Q.8a, April 2019 Q.7b)*

| S.No. | Parameter | Computer Virus | Computer Worm |
| :--- | :--- | :--- | :--- |
| **1.** | **Host File Required?** | **Yes**, requires a host program/file (`.exe`, `.doc`) to attach to. | **No**, it is an independent, standalone program. |
| **2.** | **Human Action Needed?** | **Yes**, requires a user to run/open the infected file. | **No**, replicates automatically over the network without human clicks. |
| **3.** | **Method of Spreading** | Spreads via infected files, USB drives, or email attachments. | Spreads across networks by exploiting open ports and OS vulnerabilities. |
| **4.** | **Speed of Propagation** | Relatively **slow** (depends on users sharing/opening files). | **Extremely fast** (exponential network scanning; e.g., Slammer took 10 mins). |
| **5.** | **Primary Damage** | Corrupts or modifies local files and boot sectors on the host PC. | Consumes **network bandwidth** and CPU, causing widespread **DoS**. |
| **6.** | **File Modification** | Modifies existing executable files on disk. | Usually does not modify existing files (often runs in RAM or as its own process). |
| **7.** | **Examples** | **ILOVEYOU, Melissa, CIH (Chernobyl), Brain**. | **SQL Slammer, Morris Worm, WannaCry, Conficker, Code Red**. |