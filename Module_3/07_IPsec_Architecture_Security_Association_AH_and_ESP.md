# Topic 7: IP Security (IPsec) Overview — Architecture, Security Association (SA), AH & ESP

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition of IPsec

> **IP Security (IPsec)** is a suite of open-standard cryptographic protocols developed by the **IETF** that operates at the **Network Layer (Layer 3 of the OSI Model)** to provide **Confidentiality (Encryption)**, **Data Origin Authentication**, **Connectionless Integrity**, and **Anti-Replay Protection** for IPv4 and IPv6 packets.

### Key Architectural Insight (Why Layer 3 Security Matters)
- Unlike **SSL/TLS** (which operates at Layer 4/7 and only protects specific TCP applications like HTTPS), **IPsec operates at Layer 3 (IP Layer)**.
- This means IPsec automatically protects **ALL traffic** (TCP, UDP, ICMP, VoIP, database traffic) leaving a machine or router transparently, **without modifying any application software**!

---

## 2. Applications and Benefits of IPsec

*(Directly asked in RGPV April 2022 Q.5b: "What are the application and benefits of IP-security? Explain the architecture of IP-security system?")*

### A. Major Applications of IPsec
1. **Site-to-Site Branch Office VPNs**: Securely connecting a company's head office LAN to branch offices over the public Internet.
2. **Remote Access VPNs**: Allowing remote employees working from home or hotels to securely connect their laptops to the corporate intranet.
3. **Securing Extranet Partner Links**: Connecting a manufacturer's network with suppliers and business partners.
4. **Securing Cloud & Data Center Interconnects**: Encrypting traffic between on-premise servers and AWS/Azure/GCP VPCs.

### B. Five Core Benefits of IPsec
1. **Complete Transparency to Applications**: End-user applications (browsers, ERP software, databases) do not need to be reprogrammed because encryption happens down in the OS network stack or router.
2. **Perimeter Firewall Enforcement**: When IPsec is implemented in a router/firewall, all traffic entering or leaving the company perimeter is cryptographically protected.
3. **Blocks IP Spoofing**: Spoofed packets from outside lack a valid IPsec Security Association and are dropped immediately at the perimeter.
4. **Anti-Replay Protection**: Uses a 32-bit/64-bit sliding window **Sequence Number** to reject duplicate replayed packets.
5. **Identity Hiding (in Tunnel Mode)**: Hides internal private IP addresses from internet eavesdroppers.

---

## 3. Complete IPsec Architecture Diagram

*(Draw this architecture diagram whenever asked about IPsec Architecture)*

```
                        +-------------------------------------+
                        |         IPsec ARCHITECTURE          |
                        +-------------------------------------+
                                           |
        +----------------------------------+----------------------------------+
        |                                  |                                  |
        v                                  v                                  v
+-------------------------------+  +-------------------------------+  +-------------------------------+
|   1. SECURITY PROTOCOLS       |  | 2. SECURITY ASSOCIATIONS & DB |  |  3. KEY MANAGEMENT PROTOCOL   |
+-------------------------------+  +-------------------------------+  +-------------------------------+
| - Authentication Header (AH)  |  | - Security Association (SA)   |  | - Internet Key Exchange (IKE) |
|   (IP Protocol 51: Auth/Integ)|  | - Security Policy DB (SPD)    |  |   (ISAKMP + Oakley + DH)      |
| - Encapsulating Security      |  | - Security Assoc. DB (SAD)    |  |   (UDP Port 500 / 4500)       |
|   Payload (ESP) (Protocol 50: |  | - Identified by 3-Tuple:      |  | - Negotiates SAs & Session    |
|   Encryption + Auth/Integrity)|  |   (SPI, Dest IP, AH/ESP ID)   |  |   Keys automatically          |
+-------------------------------+  +-------------------------------+  +-------------------------------+
```

---

## 4. Security Association (SA), SPI, SPD, and SAD

### A. What Is a Security Association (SA)?
> A **Security Association (SA)** is a **one-way (unidirectional) logical connection** between a sender and a receiver that defines the exact cryptographic algorithms, keys, and parameters used to protect IPsec traffic flowing in that direction.
- **Important Note**: Because an SA is **one-way**, a normal two-way communication between Alice and Bob requires **two separate SAs** (one inbound SA and one outbound SA).
- Furthermore, a single SA can use **either AH or ESP, but not both** (if both AH and ESP are needed, two SAs are bundled).

### B. The 3 Parameters That Uniquely Identify an SA
Every Security Association is uniquely identified by a **3-tuple** carried/matched on every packet:
1. **Security Parameters Index (SPI)**: A **32-bit bit string** carried in the AH or ESP header that enables the receiving system to look up the correct SA in its database.
2. **IP Destination Address**: The unicast/multicast IP address of the destination endpoint.
3. **Security Protocol Identifier**: Indicates whether the association is an **AH SA (`Protocol = 51`)** or an **ESP SA (`Protocol = 50`)**.

### C. Two Core IPsec Databases (SPD vs. SAD)
1. **Security Policy Database (SPD)**:
   - Specifies **WHAT** traffic should be protected and **HOW**. For every packet, the SPD decides one of three actions: **DISCARD** (Drop), **BYPASS** (Send without IPsec), or **PROTECT** (Apply IPsec).
2. **Security Association Database (SAD)**:
   - Stores the active parameters for each currently established **SA** (such as the 32-bit SPI, current Sequence Number counter, Anti-Replay Window, AES Encryption Key, HMAC Integrity Key, and SA Lifetime).

---

## 5. Authentication Header (AH) vs. Encapsulating Security Payload (ESP)

IPsec provides two packet-level traffic security protocols:

### A. Authentication Header (AH — IP Protocol Number 51)
- **Purpose**: Provides **Data Integrity**, **Data Origin Authentication**, and **Anti-Replay Protection** for the entire IP packet (including immutable fields of the outer IP header), **but provides NO Confidentiality (NO Encryption)**.
- **Limitation**: Because AH authenticates the outer IP source/destination address fields, **AH breaks when passing through NAT (Network Address Translation)** routers!

---

### B. Encapsulating Security Payload (ESP — IP Protocol Number 50)
*(Directly asked in RGPV April 2023 Q.6b: "Explain encapsulating security payload (ESP).")*

- **Definition**: **Encapsulating Security Payload (ESP)** is the primary IPsec protocol that provides **Confidentiality (Symmetric Encryption)**, **Data Origin Authentication**, **Connectionless Integrity**, and **Anti-Replay Protection**.

#### Detailed ESP Packet Format Diagram (Must Draw in Exam!)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ ----+
|               Security Parameters Index (SPI) [32 bits]       |     | Authenticated
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+     | by ESP ICV
|                      Sequence Number [32 bits]                |     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ ----+----+
|                    Payload Data* (Variable)                   |     |    |
~         (Includes IV + TCP/UDP Segment or Full IP Packet)     ~     |    | Encrypted
|                                                               |     |    | by ESP
+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+     |    | (AES-CBC /
|               |     Padding (0-255 bytes)                     |     |    |  AES-GCM)
+-+-+-+-+-+-+-+-+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+     |    |
|                               |  Pad Length   | Next Header   |     |    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ ----+----+
|         Integrity Check Value - ICV (Variable, HMAC/GMAC)     |
~                                                               ~
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### Explanation of All 6 Fields in an ESP Packet:
1. **Security Parameters Index (SPI — 32 bits)**: Identifies the Security Association (SA) so the receiver knows which decryption and HMAC keys to use.
2. **Sequence Number (32 bits)**: A monotonically increasing counter ($1, 2, 3 \dots$) used with a 64-bit sliding window at the receiver to **prevent Replay Attacks**.
3. **Payload Data (Variable)**: Contains the Initialization Vector (IV) followed by the encrypted transport-layer segment (in Transport Mode) or the entire original IP packet (in Tunnel Mode).
4. **Padding (0–255 bytes)**:
   - Aligns the plaintext to the block size required by the block cipher (e.g., 16-byte boundary for AES).
   - Ensures the `Pad Length` and `Next Header` fields end on a 4-byte boundary.
   - Can also add extra bytes for **Traffic Flow Confidentiality** (hiding the true packet length).
5. **Pad Length (8 bits)** & **Next Header (8 bits)**:
   - `Pad Length` tells the receiver how many padding bytes to strip off after decryption.
   - `Next Header` identifies the type of data carried inside the payload (e.g., `6` for TCP, `17` for UDP, `4` for encapsulated IPv4).
6. **Integrity Check Value (ICV — Variable)**: A cryptographic MAC (such as `HMAC-SHA256` or `AES-GCM` tag) computed over the **ESP Header + Payload + ESP Trailer** to detect any tampering in transit.

---

## 6. Comparison Table: AH vs. ESP

| S.No. | Feature | Authentication Header (AH) | Encapsulating Security Payload (ESP) |
| :--- | :--- | :--- | :--- |
| **1.** | **IP Protocol Number** | **51** | **50** |
| **2.** | **Confidentiality (Encryption)** | **NO** (Payload remains in cleartext!) | **YES** (Encrypts payload using AES / ChaCha20). |
| **3.** | **Data Integrity & Auth** | **YES** | **YES** |
| **4.** | **Anti-Replay Protection** | **YES** (32-bit Sequence Number) | **YES** (32-bit Sequence Number) |
| **5.** | **Outer IP Header Authenticated?** | **YES** (Authenticates immutable outer IP header fields). | **NO** (Only authenticates from the ESP Header to the ESP Trailer). |
| **6.** | **Works Through NAT (NAT-T)?** | **NO** (Breaks when NAT rewrites IP addresses). | **YES** (Works seamlessly with NAT Traversal over UDP Port 4500). |