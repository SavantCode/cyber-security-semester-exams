# PYQ 10: What Do You Mean by Firewalls? Explain Filter-Based and Proxy-Based Firewalls

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2022 — Q.10 (b) [7 Marks]**: *What do you mean by Firewalls? Explain filter-based and proxy-based firewalls?*

---

## Complete Exam Answer

### 1. What Do You Mean by a Firewall?
> A **Firewall** is a hardware or software network security system positioned at the junction (choke point) between a **trusted internal network (LAN)** and an **untrusted external network (the Internet)**. It inspects all incoming and outgoing network traffic and enforces an **Access Control Policy** to block unauthorized access while permitting legitimate communication.

---

### 2. Part A: Filter-Based Firewall (Packet-Filtering Firewall)

#### Definition
> A **Filter-Based Firewall** (Packet Filter) operates at the **Network Layer (Layer 3)** and **Transport Layer (Layer 4)** of the OSI model. It inspects each IP packet's **header fields** against a table of rules (ACL) and either forwards (`ALLOW`) or drops (`DENY`) the packet.

#### Diagram of a Filter-Based Firewall
```
                     +-----------------------------------------+
  Incoming Packet    |       FILTER-BASED FIREWALL             |    Matches ALLOW Rule
  [IP Hdr|TCP|Data]  |       (OSI Layer 3 & Layer 4)           | -----------------------> Internal LAN
 ------------------> |  Inspects ONLY Header Fields:           |
                     |  - Source & Destination IP Address      |    Matches DENY Rule
                     |  - Source & Destination Port (80, 22)   | -----------------------> [ DROPPED ]
                     |  - Protocol (TCP / UDP / ICMP) & Flags  |
                     +-----------------------------------------+
```

#### Working & Characteristics
- Inspects only **Source IP, Destination IP, Source Port, Destination Port, Protocol Type, and TCP Flags**.
- Does **not** open or read the Layer-7 application payload.
- Allows a **direct packet path** between the external server and internal client.
- Very fast and low cost, but vulnerable to IP spoofing and blind to application-level attacks (like SQLi or malicious attachments).

---

### 3. Part B: Proxy-Based Firewall (Application-Level Gateway)

#### Definition
> A **Proxy-Based Firewall** (Application-Level Gateway) operates at the **Application Layer (Layer 7)** of the OSI model. It acts as a **complete middleman (proxy)** between the internal client and external server, breaking the direct connection into **two separate TCP connections** and inspecting 100% of the application payload.

#### Diagram of a Proxy-Based Firewall
```
+-----------------+                       +---------------------------------+                       +-----------------+
|                 |   TCP Connection #1   |      PROXY-BASED FIREWALL       |   TCP Connection #2   |                 |
| Internal Client | --------------------> |   (Application-Level Gateway)   | --------------------> | External Server |
| (192.168.1.25)  | <-------------------- |    [OSI Layer 7 Inspection]     | <-------------------- |  (Web / FTP)    |
+-----------------+   (Terminates Here!)  +---------------------------------+   (New Connection!)   +-----------------+
                                          | - Authenticates Human User      |
                                          | - Inspects Full App Payload     |
                                          | - Hides Internal Client IPs     |
                                          +---------------------------------+
```

#### Working & Characteristics
1. The internal client connects to the **Proxy Firewall** (`TCP Connection #1`).
2. The Proxy authenticates the user and inspects the **entire Layer-7 payload** (e.g., checking HTTP URLs, blocking `FTP PUT` commands, or scanning SMTP emails for malware).
3. If permitted, the Proxy opens a **second, separate connection (`TCP Connection #2`)** to the external server on the client's behalf, completely hiding the internal client's IP address.

---

### 4. Detailed Comparison Table: Filter-Based vs. Proxy-Based Firewalls

| S.No. | Parameter | Filter-Based Firewall (Packet Filter) | Proxy-Based Firewall (Application Gateway) |
| :--- | :--- | :--- | :--- |
| **1.** | **OSI Layer** | **Layer 3 (Network)** & **Layer 4 (Transport)**. | **Layer 7 (Application Layer)**. |
| **2.** | **Data Inspected** | Inspects **only IP & TCP/UDP headers**. | Inspects **100% of the Application Payload**. |
| **3.** | **TCP Connection** | Direct end-to-end connection between client and server. | **Splits into 2 separate TCP connections** at the proxy. |
| **4.** | **Internal IP Hiding** | Internal IPs are exposed unless NAT is added. | **Automatically hides all internal IP addresses**. |
| **5.** | **Authentication** | Authenticates only IP addresses. | Authenticates **individual human users** (Username/Password). |
| **6.** | **Speed & Latency** | **Very Fast** (minimal CPU overhead). | **Slower** (higher CPU overhead due to deep inspection). |
| **7.** | **Command Filtering** | Cannot filter specific application commands. | Can allow `FTP GET` while blocking `FTP PUT`. |
| **8.** | **Security Level** | Basic network-level security. | **Highest application-level security**. |

---

### 5. Applications
- **Filter-Based Firewalls**: High-speed border routers (Cisco ACLs), Linux `iptables`, Cloud Subnet ACLs.
- **Proxy-Based Firewalls**: Corporate Web Gateways (Squid Proxy, Zscaler), Web Application Firewalls (Cloudflare WAF).