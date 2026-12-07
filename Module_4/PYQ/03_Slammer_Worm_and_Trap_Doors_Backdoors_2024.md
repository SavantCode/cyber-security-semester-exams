# PYQ 3: Write a Note on Slammer Worm and Trap Doors

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Asked in University Exam**:
- **April 2024 — Q.4 (c) [7 Marks]**: *Write a note on Slammer worm and Trap Doors.*

---

## Complete Exam Answer

---

### Part A: Note on SQL Slammer Worm

#### 1. Definition & Overview
> The **SQL Slammer Worm** (also known as **Sapphire**), released on **January 25, 2003**, was a lightning-fast, memory-resident network worm that exploited a buffer overflow vulnerability in **Microsoft SQL Server 2000** and **MSDE (Microsoft Desktop Engine)**.
> - It infected **over 75,000 servers worldwide within just 10 minutes**, doubling its infected population every **8.5 seconds**.

#### 2. Diagram of Slammer Worm Propagation

```
+-------------------------+     Single 376-Byte UDP Packet     +------------------------------+
|  Infected SQL Server    | ---------------------------------> | Vulnerable MS SQL Server 2000|
|  (Generates Random IPs) |     Sent to UDP Port 1434          | (Stack Buffer Overflow in    |
+-------------------------+     (Connectionless — No Handshake)|  SQL Resolution Service)     |
                                                               +------------------------------+
                                                                              |
                                                                              v
                                                               [Runs 100% in RAM Memory &     ]
                                                               [Immediately Floods More Hosts!]
```

#### 3. Key Technical Characteristics of Slammer Worm
1. **Vulnerability Exploited**:
   - Exploited a **Stack Buffer Overflow** (`CVE-2002-0649`) in the SQL Server Resolution Service listening on **UDP Port 1434**.
2. **Tiny 376-Byte Single UDP Packet**:
   - The entire worm fit inside a **single 376-byte UDP payload** (404 bytes including IP and UDP headers).
3. **Why It Spread So Fast (Bandwidth-Limited UDP Flooding)**:
   - Unlike TCP-based worms that had to wait for a 3-way TCP handshake (`SYN`, `SYN-ACK`, `ACK`) on every scan, Slammer used **connectionless UDP**. Each infected server blasted 376-byte packets to random IP addresses as fast as its network card allowed.
4. **Fileless (RAM-Only)**:
   - Slammer never wrote a file to the hard disk; it resided purely in **system RAM**.
5. **Impact & Prevention**:
   - Caused massive global **Denial of Service (DoS)**, knocking out Bank of America ATMs, 911 emergency systems, and airline ticketing.
   - **Prevention**: Blocking inbound **UDP Port 1434** at the firewall and applying Microsoft's `MS02-039` patch.

---

### Part B: Note on Trap Doors (Backdoors)

#### 1. Definition
> A **Trap Door** (also called a **Backdoor**) is a **secret, undocumented entry point** into a software program, operating system, or network device that allows someone aware of its existence to **bypass normal authentication and access control procedures** and gain privileged access.

#### 2. Diagram of a Trap Door

```
Normal User -----> [ Standard Login & Password Check ] -----> [ Protected System ]
                                                                       ^
Attacker /   -----> [ SECRET TRAP DOOR (BACKDOOR)     ] ----------------+
Developer           (Bypasses Password & 2FA Checks!)
```

#### 3. Two Main Origins of Trap Doors
1. **Developer Debugging Hooks Left in Production**:
   - Programmers often build a secret master login or command bypass during development to test software quickly. If the programmer forgets to remove this code before shipping (or intentionally leaves it), anyone who discovers the secret input gains instant admin access.
2. **Attacker-Installed Backdoors**:
   - After compromising a machine, hackers or Trojans install a persistent backdoor (such as a hidden TCP listener port, Web Shell, or rootkit) so they can re-enter the system anytime even if the administrator changes the system password.

#### 4. Controls & Defenses Against Trap Doors
1. **Strict Source Code Review & Static Analysis (SAST)** before software release.
2. **File Integrity Monitoring (FIM)** and **Host-Based IDS** to detect unauthorized system binary modifications.
3. **Firewall Outbound/Inbound Port Filtering** to block hidden backdoor ports.