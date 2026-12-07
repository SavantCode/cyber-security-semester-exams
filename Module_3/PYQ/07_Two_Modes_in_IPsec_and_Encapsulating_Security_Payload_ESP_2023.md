# PYQ 7: What Are the 2 Modes in IPsec? Explain Encapsulating Security Payload (ESP)

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exam**:
- **April 2023 — Q.6 (b) [7 Marks]**: *What are the 2 modes in IPsec? Explain encapsulating security payload (ESP).*

---

## Complete Exam Answer

### Part 1: The Two Modes in IPsec (Transport Mode vs. Tunnel Mode)

IPsec protocols (**AH** and **ESP**) operate in **two basic modes**:

#### 1. Transport Mode (Transfer Mode)
- **Definition**: Protects **only the upper-layer payload** (TCP/UDP segment + application data) while leaving the **Original IP Header intact** at the front of the packet for routing.
- **Used For**: **End-to-End Host-to-Host** communication between two servers/computers that both run IPsec.

#### 2. Tunnel Mode
- **Definition**: Protects and encrypts the **ENTIRE original IP packet** (Original IP Header + TCP/UDP Header + Data) inside the ESP payload, and prepends a **Brand-New Outer IP Header** carrying the IP addresses of the two VPN Gateways.
- **Used For**: **Site-to-Site VPNs (Gateway-to-Gateway)** and **Remote Access VPNs (Host-to-Gateway)**.

```
(A) IPsec ESP IN TRANSPORT MODE:
+--------------------+------------+--------------------+------------+-------------+----------+
| Original IP Header | ESP Header |   TCP/UDP Header   |    Data    | ESP Trailer | ESP Auth |
+--------------------+------------+--------------------+------------+-------------+----------+
                                  |<------------ Encrypted by ESP --------------->|

(B) IPsec ESP IN TUNNEL MODE:
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
| NEW IP Header   | ESP Header | Original IP Header | TCP/UDP Header |    Data    | ESP Trailer | ESP Auth |
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
                               |<----------------------- Encrypted by ESP --------------------->|
```

| Parameter | Transport Mode | Tunnel Mode |
| :--- | :--- | :--- |
| **What Is Encrypted?** | Upper-layer payload only (TCP/UDP + Data). | **Entire original IP packet** (including Original IP Header). |
| **New Outer IP Header** | Not added. | **Added** at the front with VPN Gateway IPs. |
| **Primary Use Case** | Host-to-Host communication. | **Site-to-Site & Remote Access VPNs**. |

---

### Part 2: Encapsulating Security Payload (ESP — IP Protocol 50)

#### 1. Definition of ESP
> **Encapsulating Security Payload (ESP)** (identified by **IP Protocol Number 50**) is the core IPsec protocol that provides **Confidentiality (Encryption)**, **Data Origin Authentication**, **Connectionless Integrity**, and **Anti-Replay Protection** for IP packets.

---

#### 2. ESP Packet Format Diagram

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
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

#### 3. Explanation of ESP Packet Fields
1. **Security Parameters Index (SPI — 32 bits)**: Identifies the **Security Association (SA)** so the receiving router knows which decryption algorithm and secret key to use.
2. **Sequence Number (32 bits)**: Increments by 1 for every packet sent. The receiver uses a sliding window to drop duplicate packets, **preventing Replay Attacks**.
3. **Payload Data (Variable)**: Holds the Initialization Vector (IV) and the encrypted upper-layer segment (Transport Mode) or full inner IP packet (Tunnel Mode).
4. **Padding (0–255 bytes)**:
   - Pads the data to match the block size of the cipher (e.g., 16-byte blocks for AES).
   - Aligns the trailer on a 32-bit word boundary and provides optional traffic-flow length hiding.
5. **Pad Length (8 bits) & Next Header (8 bits)**:
   - `Pad Length` indicates the number of padding bytes added.
   - `Next Header` identifies the protocol inside the payload (`6` = TCP, `17` = UDP, `4` = IPv4).
6. **Integrity Check Value (ICV — Variable)**: A keyed MAC (e.g., `HMAC-SHA256`) computed over the **ESP Header + Payload + ESP Trailer** to verify packet integrity.