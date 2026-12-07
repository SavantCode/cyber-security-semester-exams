# Topic 8: Two Modes of IPsec — Transport (Transfer) Mode vs. Tunnel Mode

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Overview of the Two Modes of IPsec

*(Directly asked in RGPV April 2024 Q.3b, April 2023 Q.6b, and April 2018 Q.6a)*

Both **AH** and **ESP** in IPsec can operate in one of **two fundamental modes**:
1. **Transport Mode** *(called "Transfer Mode" in the RGPV syllabus)*
2. **Tunnel Mode**

---

## 2. Mode 1: IPsec Transport Mode (Transfer Mode)

### 1. Simple Definition
> **Transport Mode** protects primarily the **upper-layer protocols (Layer 4 TCP/UDP segment and application data)** while leaving the **original IP header intact and unencrypted** (except for mutable header fields).

### 2. Where Transport Mode Is Used
- Used for **End-to-End Host-to-Host communication** between two individual computers/servers (e.g., an Application Server talking directly to a Database Server inside a data center) where both endpoints implement IPsec themselves.

### 3. How Transport Mode Works
1. The host creates a normal IP packet: `[Original IP Header] + [TCP/UDP Header] + [Data]`.
2. IPsec inserts the **ESP Header** *after* the Original IP Header and *before* the TCP/UDP Header.
3. ESP encrypts the **TCP/UDP Header + Data + ESP Trailer**, and appends the **ESP Auth (ICV)** at the end.
4. Routers along the internet read the **Original IP Header** to route the packet to its destination.

---

## 3. Mode 2: IPsec Tunnel Mode

### 1. Simple Definition
> **Tunnel Mode** protects the **ENTIRE original IP packet** (including the Original IP Header, TCP/UDP Header, and Data). The entire original IP packet is encrypted and encapsulated inside ESP, and a **brand-new Outer IP Header** is placed at the very front of the packet.

### 2. Where Tunnel Mode Is Used
- Used for **Gateway-to-Gateway (Site-to-Site VPN)** and **Host-to-Gateway (Remote Access VPN)** where the security endpoints are **Firewalls or VPN Routers**, not the final end hosts.

### 3. How Tunnel Mode Works
1. Internal PC `10.0.1.5` sends a normal IP packet destined for remote branch PC `10.0.2.8`.
2. When the packet reaches the **Head Office VPN Gateway Router (`203.0.113.1`)**, the gateway takes the **entire original IP packet** (including the original `10.0.1.5 -> 10.0.2.8` IP header) and **encrypts all of it** inside ESP.
3. The gateway prepends a **New Outer IP Header** with Source IP = `203.0.113.1` (Head Office Gateway) and Destination IP = `198.51.100.2` (Branch Office Gateway).
4. Public internet routers only see traffic between the two VPN gateways; the internal private IP addresses are 100% hidden!
5. The Branch Office Gateway strips off the Outer IP Header, decrypts the ESP payload, and forwards the original IP packet to `10.0.2.8`.

---

## 4. Packet Encapsulation Diagrams: Transport Mode vs. Tunnel Mode

*(Draw these 3 packet diagrams stacked vertically in the exam—examiners award full marks immediately!)*

```
(1) ORIGINAL UNPROTECTED IP PACKET:
+--------------------+--------------------+-------------------------+
| Original IP Header |   TCP/UDP Header   |    Application Data     |
+--------------------+--------------------+-------------------------+


(2) IPsec ESP IN TRANSPORT (TRANSFER) MODE:
  (Original IP Header is KEPT at the front; only Upper Layer is encrypted)
+--------------------+------------+--------------------+------------+-------------+----------+
| Original IP Header | ESP Header |   TCP/UDP Header   |    Data    | ESP Trailer | ESP Auth |
+--------------------+------------+--------------------+------------+-------------+----------+
                                  |<------------ Encrypted by ESP --------------->|
                     |<------------------- Authenticated by ESP ----------------->|


(3) IPsec ESP IN TUNNEL MODE:
  (ENTIRE Original IP Packet is encrypted inside; a NEW Outer IP Header is added!)
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
| NEW IP Header   | ESP Header | Original IP Header | TCP/UDP Header |    Data    | ESP Trailer | ESP Auth |
| (Gateway IPs)   |            | (Internal Host IPs)|                |            |             |          |
+-----------------+------------+--------------------+----------------+------------+-------------+----------+
                               |<----------------------- Encrypted by ESP --------------------->|
                  |<-------------------------------- Authenticated by ESP --------------------->|
```

---

## 5. Network Topology Diagram: Host-to-Host Transport vs. Gateway-to-Gateway Tunnel

```
(A) TRANSPORT MODE (End-to-End Host-to-Host):
+------------+                                                  +------------+
|   Host A   | <======== IPsec Transport Mode Tunnel =========> |   Host B   |
| (Runs IPsec|           (Original IP Header Visible)           | (Runs IPsec|
+------------+                                                  +------------+


(B) TUNNEL MODE (Site-to-Site VPN Gateway-to-Gateway):
+--------+     +---------------+                    +---------------+     +--------+
| Host A | --> | VPN Gateway 1 | <== IPsec Tunnel =>| VPN Gateway 2 | --> | Host B |
|10.1.1.5|     | (203.0.113.1) |   Mode (Internet)  | (198.51.100.2)|     |10.2.2.8|
+--------+     +---------------+                    +---------------+     +--------+
(No IPsec needed on Host A)                                    (No IPsec needed on Host B)
```

---

## 6. Complete 10-Point Comparison Table: Transport Mode vs. Tunnel Mode

| S.No. | Parameter | Transport Mode (Transfer Mode) | Tunnel Mode |
| :--- | :--- | :--- | :--- |
| **1.** | **What Is Protected / Encrypted?** | Protects **only the Upper-Layer Payload** (TCP/UDP header + application data). | Protects the **ENTIRE Original IP Packet** (Original IP Header + TCP/UDP + Data). |
| **2.** | **Original IP Header** | Kept in cleartext at the front of the packet for routing. | **Encrypted and hidden** inside the ESP payload. |
| **3.** | **New Outer IP Header Added?** | **No** new IP header is added. | **Yes**, a brand-new Outer IP Header (with VPN Gateway IPs) is prepended. |
| **4.** | **Typical Endpoints** | **Host-to-Host** (Two end computers/servers). | **Gateway-to-Gateway** (Routers/Firewalls) or **Host-to-Gateway**. |
| **5.** | **Packet Size & Bandwidth Overhead** | **Lower overhead** (no extra 20-byte IPv4 / 40-byte IPv6 header). | **Higher overhead** (adds an extra 20-byte or 40-byte Outer IP Header). |
| **6.** | **Protection Against Traffic Analysis** | **Weak**: Eavesdroppers can still see the exact source and destination host IP addresses. | **Strong**: Eavesdroppers only see the public IP addresses of the two VPN Gateways; internal host IPs are hidden. |
| **7.** | **Supports Private IP Routing Over Internet?** | **No** (Cannot route `192.168.x.x` directly over the public internet). | **Yes** (Encapsulates private LAN IPs inside routable public Gateway IPs). |
| **8.** | **IPsec Software Needed on End PCs?** | **Yes**, both end hosts must run IPsec software. | **No**, end PCs send normal IP packets; the VPN Router handles IPsec. |
| **9.** | **Header Placement** | ESP/AH header is inserted **after** the original IP header. | ESP/AH header is inserted **before** the original IP header (after the new outer IP header). |
| **10.** | **Primary Use Case** | Securing direct server-to-server traffic inside a LAN/data center. | **Site-to-Site Corporate VPNs** and Remote Worker VPNs. |