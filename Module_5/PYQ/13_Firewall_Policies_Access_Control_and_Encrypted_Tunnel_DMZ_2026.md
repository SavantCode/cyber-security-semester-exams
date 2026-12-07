# PYQ 13: Explain Firewall Policies & Access Control, Encrypted Tunnels, and DMZ Security Architecture

**Module**: Module 5 (Web Security & Firewalls)  
**Exam Status**: **High-Probability 2026 Predicted Question (Explicitly Listed in Module 5 Syllabus: Policies and Access Control, Encrypted Tunnel, Security Architecture)**

---

## Complete Exam Answer

---

### Part A: Firewall Policies and Access Control

#### 1. Definition
A **Firewall Policy** defines how a firewall enforces **Access Control** over incoming (Inbound) and outgoing (Outbound) network packets using a top-down table of rules called an **Access Control List (ACL)**.

#### 2. Two Fundamental Firewall Policy Postures
1. **Default-Deny Policy (Whitelisting / Restrictive Posture)**:
   - *Rule*: **"Everything not explicitly permitted is denied."**
   - All ports and services are blocked by default; administrators open only essential business ports (such as Port 443 HTTPS). This is the **gold standard for enterprise security**.
2. **Default-Allow Policy (Blacklisting / Permissive Posture)**:
   - *Rule*: **"Everything not explicitly denied is permitted."**
   - All traffic is allowed by default except known dangerous ports. Convenient for users, but insecure against new threats.

#### 3. Sample Firewall Access Control List (ACL) Table
| Rule # | Direction | Source IP | Destination IP | Protocol | Port | Action |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | Inbound | `Any` | `203.0.113.10` (Web) | TCP | `443` | **ALLOW** |
| **2** | Inbound | `Any` | `192.168.1.0/24` (LAN)| TCP | `22` (SSH) | **DENY** |
| **3** | Both | `Any` | `Any` | Any | `Any` | **DENY (Default)** |

---

### Part B: Encrypted Tunnel (VPN Tunneling)

#### 1. Definition
An **Encrypted Tunnel** is a virtual point-to-point secure channel established across an untrusted public network (the **Internet**) by **encrypting and encapsulating** private IP packets inside outer public IP packets (using **IPsec ESP** or **SSL/TLS**).

#### 2. Diagram of an Encrypted Tunnel Between Two Firewalls
```
+-------------------+     +------------------+                           +------------------+     +-------------------+
| Corporate LAN A   |     | Firewall / VPN   |      PUBLIC INTERNET      | Firewall / VPN   |     | Branch Office B   |
| (10.1.0.0/16)     | --> | Gateway A        | ========================> | Gateway B        | --> | (10.2.0.0/16)     |
+-------------------+     +------------------+   ENCRYPTED VPN TUNNEL    +------------------+     +-------------------+
                                   |                                              ^
                                   v [Outer IP | ESP Hdr | Encrypted Inner IP]    | Decrypts & Restores Inner Packet
```

#### 3. Working Steps
1. Gateway A and Gateway B authenticate each other and negotiate a shared session key (AES-256).
2. Gateway A encrypts the entire private LAN packet and wraps it inside an **Outer Public IP Header**.
3. The encapsulated packet travels securely across the Internet; Gateway B strips the outer header, decrypts the inner packet, and delivers it to Branch B.

---

### Part C: Enterprise Security Architecture (Screened Subnet / DMZ)

#### 1. Definition
A **Demilitarized Zone (DMZ)** (or **Screened Subnet Architecture**) is a multi-layered network security architecture that places public-facing servers (Web, Email, DNS) inside an isolated buffer subnet positioned **between** an **External Firewall** and an **Internal Firewall**.

#### 2. Diagram of DMZ Security Architecture
```
                                   +-----------------------------------+
                                   |   DMZ (DEMILITARIZED ZONE)        |
                                   |  [Public Web Server] [Mail Server]|
                                   +-----------------------------------+
                                                     ^
                                                     |
+-------------------+      +-------------------+     |     +-------------------+      +-------------------+
|  PUBLIC INTERNET  | ===> | EXTERNAL FIREWALL | ====+===> | INTERNAL FIREWALL | ===> | PRIVATE INTERNAL  |
|   (Untrusted)     |      | (Perimeter Filter)|           | (Strict Choke Pt) |      |   CORPORATE LAN   |
+-------------------+      +-------------------+           +-------------------+      +-------------------+
```

#### 3. Why DMZ Architecture Is Used
- **External Users** can access the public Web Server inside the DMZ through the External Firewall, but can **never** directly reach the Private Internal LAN.
- Even if a hacker compromises the public Web Server inside the DMZ, the **Internal Firewall blocks the hacker from moving into the Private Corporate LAN** where confidential employee PCs and databases reside!