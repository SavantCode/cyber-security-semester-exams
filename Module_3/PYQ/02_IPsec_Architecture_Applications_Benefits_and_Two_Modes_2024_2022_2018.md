# PYQ 2: IPsec Architecture, Applications, Benefits & Its Two Basic Modes (Transport vs. Tunnel Mode)

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exams**:
- **April 2024 — Q.3 (b) [7 Marks]**: *Explain IPsec architecture along with its two basic modes through which it can be used.*
- **April 2022 — Q.5 (b) [7 Marks]**: *What are the application and benefits of IP-security? Explain the architecture of IP-security system?*
- **April 2018 — Q.6 (a) [7 Marks]**: *Explain tunnel & transfer (transport) modes of IP security.*

---

## Complete Exam Answer

### 1. Definition of IPsec (IP Security)
> **IP Security (IPsec)** is an open-standard suite of cryptographic protocols defined by the IETF that operates at the **Network Layer (Layer 3 of the OSI Model)** to provide **Confidentiality (Encryption)**, **Data Origin Authentication**, **Connectionless Integrity**, and **Anti-Replay Protection** for IPv4 and IPv6 packets.

---

### 2. Applications and Benefits of IPsec

#### A. Applications of IPsec
1. **Site-to-Site Branch Office VPNs**: Securely linking a company's head office LAN with branch offices over the public internet.
2. **Remote Access Worker VPNs**: Allowing employees working from home to securely access the corporate intranet.
3. **Securing Extranet Partner Networks**: Encrypting communication between a company and its suppliers/partners.

#### B. Benefits of IPsec
1. **Transparent to Applications**: Because IPsec operates at Layer 3 (IP Layer), upper-layer TCP/UDP applications (browsers, databases, VoIP) require **zero modification**.
2. **Blocks IP Spoofing at the Perimeter**: Packets from outside lacking a valid IPsec signature are dropped immediately at the firewall.
3. **Anti-Replay Protection**: Uses a 32-bit Sequence Number to block duplicate replayed packets.

---

### 3. Complete Architecture of IPsec System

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
|   Payload (ESP) (Protocol 50: |  | - Uniquely identified by:     |  | - Dynamically negotiates SAs  |
|   Encryption + Auth/Integrity)|  |   (SPI, Dest IP, AH/ESP ID)   |  |   and session keys            |
+-------------------------------+  +-------------------------------+  +-------------------------------+
```

#### Core Components of IPsec Architecture:
1. **Authentication Header (AH — Protocol 51)**: Provides **Data Integrity**, **Source Authentication**, and **Anti-Replay** for the entire IP packet, **but NO Encryption**.
2. **Encapsulating Security Payload (ESP — Protocol 50)**: Provides **Confidentiality (Encryption using AES)**, **Integrity**, **Source Authentication**, and **Anti-Replay**.
3. **Security Association (SA)**: A **one-way logical connection** between sender and receiver uniquely identified by 3 parameters:
   - **Security Parameters Index (SPI)** (32-bit ID),
   - **Destination IP Address**, and
   - **Security Protocol ID** (`AH` or `ESP`).
4. **SPD (Security Policy Database) & SAD (Security Association Database)**:
   - **SPD** defines which packets must be *Protected*, *Bypassed*, or *Discarded*.
   - **SAD** stores the active keys, SPIs, and encryption algorithms for each active SA.
5. **Internet Key Exchange (IKE)**: Automates mutual authentication and Diffie-Hellman key agreement on UDP Port 500.

---

### 4. Two Basic Modes of IPsec: Transport Mode vs. Tunnel Mode

#### Mode 1: Transport Mode (Transfer Mode)
- **Working**: Protects and encrypts **only the upper-layer payload** (TCP/UDP header + application data), while keeping the **Original IP Header intact** at the front for routing.
- **Used For**: **End-to-End Host-to-Host communication** between two individual servers/PCs.

#### Mode 2: Tunnel Mode
- **Working**: Protects and encrypts the **ENTIRE original IP packet** (including the Original IP Header + TCP/UDP Header + Data) inside ESP, and prepends a **Brand-New Outer IP Header** containing the IP addresses of the VPN Gateways.
- **Used For**: **Gateway-to-Gateway (Site-to-Site VPN)** and **Host-to-Gateway (Remote Access VPN)**.

```
(A) IPsec ESP IN TRANSPORT (TRANSFER) MODE:
+--------------------+------------+--------------------+------------+-------------+----------+
| Original IP Header | ESP Header |   TCP/UDP Header   |    Data    | ESP Trailer | ESP Auth |
+--------------------+------------+--------------------+------------+-------------+----------+
                                  |<------------ Encrypted by ESP --------------->|
                     |<------------------- Authenticated by ESP ----------------->|


(B) IPsec ESP IN TUNNEL MODE:
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
| NEW IP Header   | ESP Header | Original IP Header | TCP/UDP Header |    Data    | ESP Trailer | ESP Auth |
| (Gateway IPs)   |            | (Internal Host IPs)|                |            |             |          |
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
                               |<----------------------- Encrypted by ESP --------------------->|
                  |<-------------------------------- Authenticated by ESP --------------------->|
```

---

### 5. Comparison Table: Transport Mode vs. Tunnel Mode

| S.No. | Parameter | Transport (Transfer) Mode | Tunnel Mode |
| :--- | :--- | :--- | :--- |
| **1.** | **What Is Encrypted?** | Only **Upper-Layer Payload** (TCP/UDP + Data). | **Entire Original IP Packet** (Original IP Header + TCP/UDP + Data). |
| **2.** | **Original IP Header** | Kept visible in cleartext at the front. | Encrypted and hidden inside the ESP payload. |
| **3.** | **New Outer IP Header** | Not added. | **Added** at the front (carries VPN Gateway IP addresses). |
| **4.** | **Typical Endpoints** | **Host-to-Host** (End server to end server). | **Gateway-to-Gateway** (Router/Firewall VPNs). |
| **5.** | **Bandwidth Overhead** | Less overhead. | More overhead (due to extra 20/40-byte Outer IP Header). |