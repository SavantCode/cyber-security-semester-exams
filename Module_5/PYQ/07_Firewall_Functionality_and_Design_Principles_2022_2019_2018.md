# PYQ 7: What Is a Firewall? Explain Its Working Principle, Uses & Firewall Design Principles

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exams**:
- **April 2022 — Q.9 (a) [7 Marks]**: *Discuss the firewalls design principles.*
- **April 2019 — Q.9 [7 Marks]**: *What is the use of firewall? Explain firewall design principles.*
- **April 2018 — Q.9 (a) [7 Marks]**: *What is firewall? Explain its working principle.*

---

## Complete Exam Answer

### 1. Definition of a Firewall
> A **Firewall** is a dedicated hardware appliance or software security barrier placed at the perimeter between a **trusted internal network (Private LAN)** and an **untrusted external network (the Public Internet)** that monitors, filters, and controls all incoming and outgoing network packets based on a predefined **Security Policy (Access Control List)**.

---

### 2. Block Diagram & Working Principle of a Firewall

```
+------------------------+            +----------------------+            +-------------------------+
|                        |            |       FIREWALL       |            |                         |
|   UNTRUSTED EXTERNAL   | ===> ====> |  (Perimeter Choke    | ===> ====> |    TRUSTED INTERNAL     |
|        NETWORK         |  Incoming  |        Point)        |  Permitted |        NETWORK          |
|   (Public Internet)    |  Packets   |                      |  Traffic   |  (Corporate LAN / DBs)  |
|                        |            |  [Checks ACL Rules]  |            |                         |
+------------------------+            +----------------------+            +-------------------------+
                                                 |
                                                 | Malicious / Unauthorized Packets
                                                 v
                                       [ DROPPED / BLOCKED ]
                                       (Logged to Security Audit)
```

#### Step-by-Step Working Principle:
1. **Perimeter Choke Point**: The firewall is positioned so that every single packet entering or leaving the internal network must pass through it.
2. **Packet & Session Inspection**: When a packet arrives, the firewall inspects its **Source/Destination IP addresses, TCP/UDP port numbers, connection state, or Layer-7 application payload**.
3. **Rule Matching (ACL Lookup)**: The firewall compares the packet top-down against its **Access Control List (ACL)** rules.
4. **Action Enforcement (`ALLOW` or `DENY`)**:
   - If the packet matches a `PERMIT` rule, it is forwarded to its destination.
   - If the packet matches a `DENY` rule (or hits the final **Default-Deny** rule), the firewall immediately drops the packet and records an entry in the security audit log.

---

### 3. Uses / Functions of a Firewall
1. **Access Control**: Blocks unauthorized external hackers from probing internal servers (such as SQL databases, SSH, or RDP).
2. **Protects Vulnerable Internal Services**: Filters out network worms, port scans, and spoofed packets at the network edge.
3. **Network Address Translation (NAT) & VPN Termination**: Hides private internal IP addresses and terminates encrypted IPsec/SSL VPN tunnels.
4. **Centralized Security Auditing**: Logs all suspicious incoming and outgoing traffic at a single point.

---

### 4. Four Core Firewall Design Principles

*(Directly asked in 2022 Q.9a and 2019 Q.9 — Always write these 4 principles clearly!)*

1. **Principle 1 — All Traffic Must Pass Through the Firewall (Single Choke Point)**:
   - All network traffic from inside to outside, and from outside to inside, **must physically and logically pass through the firewall**.
   - Achieving this requires blocking all unauthorized "backdoors" (such as rogue Wi-Fi access points or direct cellular modems connected to internal PCs).
2. **Principle 2 — Only Traffic Authorized by the Local Security Policy Will Be Allowed to Pass**:
   - The firewall must enforce the organization's formal written security policy. Various types of firewalls (Packet Filter, Stateful, Proxy) are used to inspect headers, states, and payloads to ensure compliance.
3. **Principle 3 — The Firewall Itself Must Be Immune to Penetration**:
   - Because the firewall sits on the network perimeter, attackers will target the firewall first.
   - It must run on a **hardened, minimal Trusted Operating System** with all unnecessary services disabled, strict administrative authentication, and up-to-date patches.
4. **Principle 4 — Default-Deny Security Posture (Least Privilege)**:
   - The firewall policy should follow the principle: *"That which is not expressly permitted is prohibited"*—blocking all ports and protocols by default and opening only those strictly required for business operations.

---

### 5. Advantages, Disadvantages & Applications
- **Advantages**: Centralizes network security management, blocks external reconnaissance, and enforces corporate access policies.
- **Disadvantages**: Cannot stop attacks from malicious insiders already inside the LAN, and cannot stop infected USB drives that bypass the network perimeter.
- **Applications**: Enterprise data centers (Palo Alto, Fortinet, Cisco ASA), Cloud VPC Security Groups, and OS host firewalls.