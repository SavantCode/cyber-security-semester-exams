# Topic 7: Types of Firewalls — Packet Filter, Stateful Inspection, Circuit-Level & Application-Level Gateway

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Classification of Firewalls by OSI Layer

Firewalls have evolved through multiple generations based on **how deeply into the OSI Model** they inspect network packets:

```
+-------------------------------------------------------------------------+
|                    OSI LAYER MAPPING OF FIREWALL TYPES                  |
+-------------------------------------------------------------------------+
| Layer 7: Application Layer  ---> [4. Application-Level Gateway / Proxy] |
|                                  (Inspects HTTP/FTP/SMTP payload)       |
+-------------------------------------------------------------------------+
| Layer 5: Session Layer      ---> [3. Circuit-Level Gateway (SOCKS)]     |
|                                  (Verifies TCP session handshakes)      |
+-------------------------------------------------------------------------+
| Layer 4: Transport (TCP/UDP)---> [2. Stateful Inspection Firewall]      |
| Layer 3: Network (IP)            (Tracks active connections in State DB)|
|                             ---> [1. Stateless Packet-Filtering Router] |
|                                  (Checks only IP & Port headers)        |
+-------------------------------------------------------------------------+
```

---

## 2. Type 1: Stateless Packet-Filtering Firewall (Layer 3 & Layer 4)

### Definition
> A **Packet-Filtering Firewall** operates at the **Network Layer (Layer 3)** and **Transport Layer (Layer 4)**. It examines each incoming and outgoing IP packet **in isolation** (without remembering previous packets) and either forwards (`ALLOW`) or drops (`DENY`) the packet based strictly on its **header fields**.

### Header Fields Inspected by a Packet Filter:
1. **Source IP Address** (Who sent the packet?)
2. **Destination IP Address** (Where is the packet going?)
3. **Protocol Type** (`TCP`, `UDP`, `ICMP`)
4. **Source & Destination Port Numbers** (e.g., Port `80` HTTP, Port `22` SSH, Port `25` SMTP)
5. **TCP Flags** (`SYN`, `ACK`, `FIN`, `RST`) and Network Interface.

```
[ Incoming IP Packet ] ---> [ Inspects ONLY IP + TCP Header ] ---> Match Rule? ---> ALLOW / DROP
                            (Does NOT open Application Data!)
```

- **Pros**: Extremely **fast**, low CPU usage, and transparent to users.
- **Cons**: **Stateless** (cannot tell if an incoming packet is part of a legitimate reply or a spoofed attack) and **cannot inspect application payload** (blind to SQLi or viruses).

---

## 3. Type 2: Stateful Inspection Firewall (Dynamic Packet Filter — Layer 3 & 4)

### Definition
> A **Stateful Inspection Firewall** improves upon stateless packet filters by maintaining a dynamic **Connection State Table (State Directory)** in memory that tracks every active TCP connection and UDP pseudo-session from start (`SYN`, `SYN-ACK`, `ACK`) to finish (`FIN`).

### How It Works:
1. When an internal user initiates an outbound request (`192.168.1.5:54321 -> 93.184.216.34:443`), the firewall records this session in its **State Table** as `ESTABLISHED`.
2. When the external web server replies back to port `54321`, the firewall checks its State Table:
   - If a matching outbound request exists in the table, the reply packet is **automatically permitted**.
   - If an external hacker sends an unsolicited packet to port `54321` that is **not** in the State Table, the firewall immediately **drops it**!

```
                      +--------------------------------------+
                      |       CONNECTION STATE TABLE         |
                      | Src: 192.168.1.5:54321               |
                      | Dst: 93.184.216.34:443 | ESTABLISHED |
                      +--------------------------------------+
                                         ^
                                         | (Checks State Table!)
[ Incoming Packet ] ---> [ Stateful Inspection Engine ] ---> ALLOW / DROP
```

---

## 4. Type 3: Circuit-Level Gateway (Layer 5 — Session Layer)

### Definition
> A **Circuit-Level Gateway** (such as a **SOCKS Proxy**) operates at the **Session Layer (Layer 5)**. It does not allow a direct end-to-end TCP connection between the internal client and external server; instead, it validates the **TCP 3-way handshake** to ensure the session is legitimate, and then relays bytes back and forth across two separate TCP connections **without inspecting the application content**.

```
[ Internal Client ] <--- TCP Conn 1 ---> [ Circuit-Level Gateway ] <--- TCP Conn 2 ---> [ External Server ]
                                         (Validates TCP Handshake;
                                          Does NOT inspect payload)
```

---

## 5. Type 4: Application-Level Gateway / Proxy Firewall (Layer 7)

### Definition
> An **Application-Level Gateway** (also called an **Application Proxy Firewall** or **Bastion Proxy**) operates at the **Application Layer (Layer 7)** of the OSI model. It acts as a full middleman (proxy) for specific applications (HTTP, FTP, SMTP, DNS), terminating the client's connection and inspecting the **entire application payload** before creating a new connection to the destination server.

```
[ Internal Client ] --(TCP 1)--> [ Application-Level Gateway ] --(TCP 2)--> [ External Server ]
                                 | 1. Authenticates User     |
                                 | 2. Inspects Full Layer-7  |
                                 |    HTTP/FTP Payload       |
                                 | 3. Hides Internal IP      |
```

- **Pros**: Highest security—can block specific application commands (e.g., allow `FTP GET` but block `FTP PUT`), scan for malware, and hide internal IPs completely.
- **Cons**: Slower than packet filters due to maintaining **two TCP connections** per request and performing deep payload analysis.

---

## 6. Bonus: Next-Generation Firewall (NGFW) & Web Application Firewall (WAF)

- **Next-Generation Firewall (NGFW)**: Modern enterprise firewall that combines **Stateful Inspection + Application Awareness (Deep Packet Inspection) + Integrated Intrusion Prevention System (IPS) + TLS Inspection**.
- **Web Application Firewall (WAF)**: A specialized Layer-7 firewall placed in front of web servers specifically to filter HTTP/HTTPS traffic against **SQL Injection (SQLi), Cross-Site Scripting (XSS), and OWASP Top 10 attacks**.

---

## 7. Master Comparison Table of All 4 Firewall Types

| S.No. | Parameter | Stateless Packet Filter | Stateful Inspection Firewall | Circuit-Level Gateway | Application-Level Gateway (Proxy) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.** | **OSI Layer** | Layer 3 & 4 (Network/Transport) | Layer 3 & 4 (Network/Transport) | Layer 5 (Session Layer) | **Layer 7 (Application Layer)** |
| **2.** | **Tracks Connection State?** | **No** (Inspects packets in isolation) | **Yes** (Uses State Table) | **Yes** (Verifies TCP handshakes) | **Yes** (Full session & app state) |
| **3.** | **Inspects App Payload?** | **No** (Headers only) | **No** (Headers + State) | **No** | **Yes (100% Deep Payload Inspection)** |
| **4.** | **Direct Client-Server TCP?** | Yes (Direct packet forwarding) | Yes | **No** (Splits into 2 TCP connections) | **No** (Splits into 2 TCP connections) |
| **5.** | **Processing Speed** | **Fastest** | **Very Fast** | Moderate | **Slowest** (High CPU overhead) |
| **6.** | **Security Level** | Basic / Low | High for Network Layer | Moderate | **Highest Security** |

---

## 8. Advantages, Disadvantages & Applications
- **Advantages**: Combining multiple firewall types provides **Defense-in-Depth** across Layers 3, 4, 5, and 7.
- **Disadvantages**: Deeper inspection (Layer 7) requires more expensive hardware to avoid becoming a network bottleneck.
- **Applications**:
  1. **Packet Filters**: High-speed ISP border routers (Cisco ACLs).
  2. **Stateful Firewalls**: Linux `nftables`/`iptables`, Windows Firewall, AWS Security Groups.
  3. **Application Gateways / Proxies**: Squid HTTP Proxy, Cloudflare WAF, corporate web filtering gateways.