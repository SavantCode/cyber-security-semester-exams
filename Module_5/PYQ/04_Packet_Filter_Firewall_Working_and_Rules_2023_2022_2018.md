# PYQ 4: Write Short Note on Packet Filter Firewall (Working, Rules & Limitations)

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exams**:
- **April 2023 — Q.9 (i) [3.5 Marks]**: *Write short note on: Packet filter.*
- **April 2018 — Q.10 (i) [3.5 Marks]**: *Write short note on: Packet filters.*
- **April 2022 — Q.10 (b) [7 Marks]**: *Explain filter-based and proxy-based firewalls.*

---

## Complete Exam Answer

### 1. Definition of Packet Filter Firewall
> A **Packet Filter** (or **Packet-Filtering Firewall**) is a network security mechanism operating at the **Network Layer (OSI Layer 3)** and **Transport Layer (OSI Layer 4)** that inspects the **headers** of each incoming and outgoing IP packet in isolation and decides whether to **Forward (`ALLOW / PERMIT`)** or **Discard (`DROP / DENY`)** the packet based on a programmed set of Access Control List (ACL) rules.

---

### 2. Block Diagram of a Packet-Filtering Firewall

```
                     +-----------------------------------------+
                     |       PACKET-FILTERING FIREWALL         |
                     |       (OSI Layer 3 & Layer 4)           |
                     |                                         |
  Incoming Packet    |  Inspects ONLY Packet Header Fields:    |    Matches Permit Rule
  [IP Hdr|TCP|Data]  |  1. Source IP Address                   | -----------------------> Forwarded to LAN
 ------------------> |  2. Destination IP Address              |
                     |  3. Source & Destination Port (80, 22)  |    Matches Deny Rule
                     |  4. Protocol (TCP / UDP / ICMP)         | -----------------------> [ DROPPED (X) ]
                     |  5. TCP Flags (SYN, ACK) & Interface    |
                     +-----------------------------------------+
```

---

### 3. Five Header Fields Inspected by a Packet Filter

A stateless packet filter does **not** read the application payload; it makes decisions strictly by checking these **5 header fields**:
1. **Source IP Address**: The IP address of the computer that originated the packet (e.g., `203.0.113.5`).
2. **Destination IP Address**: The IP address of the target computer receiving the packet (e.g., `192.168.1.10`).
3. **Transport Protocol Type**: Whether the packet carries **TCP** (`6`), **UDP** (`17`), or **ICMP** (`1`).
4. **Source and Destination Port Numbers**: Identifies the application service—such as **Port 80 (HTTP)**, **Port 443 (HTTPS)**, **Port 22 (SSH)**, **Port 23 (Telnet)**, or **Port 25 (SMTP)**.
5. **TCP Control Flags & Router Interface**: Checks TCP flags (`SYN`, `ACK`, `FIN`, `RST`) and which physical router interface (inbound vs. outbound) the packet arrived on.

---

### 4. Sample Packet-Filtering Rule Table (ACL)

| Rule # | Source IP | Destination IP | Protocol | Dest Port | Action | Explanation |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `Any` | `192.168.1.50` | TCP | `80, 443` | **ALLOW** | Allow external users to access Web Server |
| **2** | `Any` | `192.168.1.0/24` | TCP | `23` (Telnet)| **DENY** | Block insecure external Telnet logins |
| **3** | `192.168.1.0/24` | `Any` | TCP | `443` | **ALLOW** | Allow internal LAN users to browse HTTPS sites |
| **4** | `Any` | `Any` | Any | `Any` | **DENY** | **Default-Deny Rule** (Drops all other packets) |

---

### 5. Weaknesses / Attacks Against Stateless Packet Filters & Defenses
1. **IP Address Spoofing Attack**:
   - *Attack*: An outside attacker sends packets with a forged Source IP belonging to the internal LAN.
   - *Defense*: Drop any packet arriving on the **external** interface that has an **internal** Source IP address (**Ingress Filtering**).
2. **Tiny Fragment Attack**:
   - *Attack*: Splitting the TCP header across tiny IP fragments so the destination port number is hidden in the second fragment.
   - *Defense*: Enforce a minimum fragment size for the first IP fragment so it must contain the full TCP header.
3. **Lack of State Awareness**:
   - *Weakness*: Cannot tell if an incoming packet is part of an established connection. Solved by upgrading to a **Stateful Inspection Firewall**.

---

### 6. Advantages, Disadvantages & Applications
- **Advantages**:
  1. **Extremely High Speed**: Because it only reads fixed-offset header bytes, it adds almost zero latency.
  2. **Low Cost & Transparent**: Built into standard Cisco/Juniper routers; transparent to end users and applications.
- **Disadvantages**:
  1. **Blind to Application Payload**: Cannot detect SQL Injection, XSS, or viruses hidden inside allowed port 80/443 packets.
  2. **No User Authentication**: Can only filter by IP address, not by human user identity.
- **Applications**:
  1. High-speed ISP border routers, Linux `iptables`, and Cloud Network ACLs (AWS/Azure).