# Topic 9: Encrypted Tunnels (VPN) and Enterprise Security Architecture (DMZ)

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## Part 1: Encrypted Tunnel (VPN Tunneling)

### 1. Simple Definition
> An **Encrypted Tunnel** (used in **Virtual Private Networks — VPNs**) is a secure, virtual point-to-point communication path created across an untrusted public network (the **Internet**) by **encrypting and encapsulating** private network packets inside outer public IP packets so that eavesdroppers cannot read or tamper with the traffic in transit.

### 2. Easy Real-Life Analogy to Remember
Imagine two branches of a bank (Head Office in **Bhopal** and Branch Office in **Indore**) that need to transport cash across a **public highway** full of highway robbers (the Internet):
- Instead of building a private 200 km underground road (which costs crores), the bank puts the cash inside a **bulletproof, locked Armored Van** and drives it over the public highway.
- **Public Highway** = The Public Internet
- **Locked Armored Van** = **Encrypted Tunnel (IPsec / SSL VPN)**
- **Cash Inside** = Private Corporate LAN Packets

### 3. Diagram of an Encrypted Tunnel Between Two Firewalls

```
+-------------------+     +------------------+                           +------------------+     +-------------------+
| Corporate LAN A   |     | Firewall / VPN   |     PUBLIC INTERNET       | Firewall / VPN   |     | Branch Office B   |
| (Bhopal Office)   | --> | Gateway A        | ========================> | Gateway B        | --> | (Indore Office)   |
| 10.1.0.0/16       |     | (203.0.113.1)    |   ENCRYPTED VPN TUNNEL    | (198.51.100.2)   |     | 10.2.0.0/16       |
+-------------------+     +------------------+   (IPsec ESP / TLS VPN)   +------------------+     +-------------------+
                                   |                                              ^
                                   | Encapsulates & Encrypts:                     | Decrypts & Strips Outer IP:
                                   v [Outer IP Hdr | ESP Hdr | Encrypted Packet]  | Restores [Inner Private Packet]
```

### 4. Step-by-Step Working of an Encrypted Tunnel
1. **Step 1 (Key Negotiation)**: The two endpoint firewalls/VPN gateways authenticate each other and establish a shared symmetric key (e.g., AES-256) using **IKE (Internet Key Exchange)** or **TLS**.
2. **Step 2 (Encryption & Encapsulation at Sender Gateway)**:
   - When Host A (`10.1.1.5`) sends a private IP packet to Host B (`10.2.1.8`), Firewall A **encrypts the entire original IP packet** (including its private IP header and payload).
   - Firewall A wraps the encrypted packet inside a **new Outer IP Header** with Source IP = `203.0.113.1` (Firewall A) and Destination IP = `198.51.100.2` (Firewall B).
3. **Step 3 (Transit Over Public Internet)**:
   - Internet routers only see the **Outer Public IP Header** and route the packet to Firewall B. Hackers on the Internet cannot see the internal IP addresses or read the encrypted data.
4. **Step 4 (Decapsulation & Decryption at Receiver Gateway)**:
   - Firewall B strips off the outer IP header, verifies integrity, decrypts the inner packet using the shared key, and delivers the original packet to Host B (`10.2.1.8`).

---

## Part 2: Enterprise Security Architecture (Bastion Host & DMZ)

In enterprise networks, a company has **two different kinds of servers**:
1. **Public-Facing Servers** (Web Server, Email SMTP Server, Public DNS Server) that **must be accessible** to external customers on the Internet.
2. **Confidential Internal Systems** (Employee PCs, HR/Payroll Servers, Core SQL Databases) that **must NEVER be directly accessible** from the Internet.

To protect both safely, security architects use **Bastion Hosts** and **Demilitarized Zone (DMZ) Architectures**:

---

### 1. Bastion Host (Hardened Server)
- **Definition**: A **Bastion Host** is a specially hardened, heavily monitored computer system placed on the network perimeter that is intentionally exposed to the hostile public Internet to serve as a secure proxy or public server.
- **How a Bastion Host is Hardened**:
  - Runs a minimal, stripped-down operating system.
  - All non-essential services, compilers, and user accounts are removed.
  - Every port except the single required proxy service is closed.
- **Two Configurations of Bastion Hosts**:
  1. **Single-Homed Bastion Host**: Has **1 network interface card (NIC)** connected behind a packet-filtering router.
  2. **Dual-Homed Bastion Host**: Has **2 network interface cards (NICs)**—one connected to the External Internet and one connected to the Internal LAN—with **IP forwarding disabled** in the OS kernel so traffic can only pass through the Layer-7 proxy application!

```
               [ Dual-Homed Bastion Host ]
External Internet ---> [NIC 1]  (IP Routing OFF; Proxy ONLY)  [NIC 2] ---> Internal LAN
```

---

### 2. Screened Subnet Architecture / Demilitarized Zone (DMZ) — *(Gold Standard)*

> A **Demilitarized Zone (DMZ)** (also called a **Screened Subnet Architecture**) is an isolated buffer subnetwork placed **between** an **External Perimeter Firewall** (facing the Internet) and an **Internal Firewall** (protecting the Private Corporate LAN).

#### Architecture Diagram of Screened Subnet (DMZ) Security Architecture

*(Draw this diagram whenever asked about Security Architecture or Firewall Architecture)*

```
                                   +-----------------------------------+
                                   |   DMZ (DEMILITARIZED ZONE)        |
                                   |   "Buffer Perimeter Subnetwork"   |
                                   |                                   |
                                   |  +-------------+  +------------+  |
                                   |  | Public Web  |  | Email/DNS  |  |
                                   |  | Server      |  | Bastion    |  |
                                   |  +-------------+  +------------+  |
                                   +-----------------------------------+
                                                     ^
                                                     |
+-------------------+      +-------------------+     |     +-------------------+      +-------------------+
|                   |      |                   |     |     |                   |      |                   |
|  PUBLIC INTERNET  | ===> | EXTERNAL FIREWALL | ====+===> | INTERNAL FIREWALL | ===> | PRIVATE INTERNAL  |
|   (Untrusted)     |      | (Screening Router)|           | (Strict Choke Pt) |      |   CORPORATE LAN   |
|                   |      |                   |           |                   |      | (Employee PCs &   |
+-------------------+      +-------------------+           +-------------------+      |  Core Databases)  |
                                                                                      +-------------------+
```

#### How the Screened Subnet (DMZ) Architecture Works:
1. **Public Servers Live in the DMZ**: The company's public **Web Server (HTTPS)**, **Mail Server (SMTP)**, and **Public DNS Server** are placed inside the isolated DMZ subnet.
2. **Role of External Firewall (Boundary Router)**:
   - Allows external Internet users to connect **ONLY to the public servers inside the DMZ** (e.g., Port 443 on Web Server).
   - Blocks external Internet users from connecting directly to the Internal LAN.
3. **Role of Internal Firewall**:
   - Sits between the **DMZ** and the **Private Internal Corporate LAN**.
   - Even if an external hacker compromises the public Web Server inside the DMZ, the **Internal Firewall blocks the hacker from moving laterally into the Private Corporate LAN**!
   - Only strictly limited, authenticated database queries are allowed from the DMZ Web Server to the internal database.

---

## 3. Advantages, Disadvantages & Applications

### Advantages of Encrypted Tunnels & DMZ Architecture
1. **Two-Layer Defense-in-Depth (DMZ)**: An attacker must break through **two separate firewalls** (often from two different vendors) to reach internal corporate computers.
2. **Huge Cost Savings (Encrypted Tunnel)**: Replaces expensive leased telecommunication lines (MPLS) with encrypted VPN tunnels over cheap public broadband internet.
3. **Safe Public Hosting**: Allows an organization to host a public website without exposing its internal LAN.

### Disadvantages
1. **Higher Hardware & Management Cost**: A dual-firewall DMZ requires purchasing and maintaining two firewalls plus separate subnet switches.
2. **Encryption Overhead in Tunnels**: IPsec/TLS encapsulation adds extra header bytes (reducing MTU) and CPU encryption latency.

### Real-World Applications
1. **Remote Work (Work-From-Home VPNs)**: Employees connect laptops from home to company servers via SSL/IPsec Encrypted Tunnels.
2. **E-Commerce & Banking Data Centers**: Web servers sit in the DMZ subnet, while customer financial databases sit behind the Internal Firewall.