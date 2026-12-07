# Topic 8: Packet-Filtering Firewalls vs. Application-Level Gateways (Proxy Firewalls)

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

*(Note: Both Packet Filters and Application-Level Gateways are explicitly named in the RGPV Module 5 Syllabus and asked repeatedly in 2018, 2022, 2023, and 2024 exams!)*

---

## Part 1: Packet-Filtering Firewall (Filter-Based Firewall)

### 1. Simple Definition
> A **Packet-Filtering Firewall** is a first-generation network security device (typically a screening router) operating at **OSI Layer 3 (Network)** and **Layer 4 (Transport)** that examines the **header** of every incoming and outgoing IP packet and decides whether to **Forward (`PERMIT`)** or **Discard (`DROP`)** it based on a set of programmed rules.

### 2. Diagram of a Packet-Filtering Firewall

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
                     |  5. TCP Flags (SYN, ACK)                |
                     +-----------------------------------------+
```

### 3. Working Mechanism of Packet Filters
1. A packet arrives at the network interface of the screening router/firewall.
2. The packet filter extracts the **Layer 3 IP Header** and **Layer 4 TCP/UDP/ICMP Header** (it **never** looks inside the Layer 7 application data).
3. It compares these header values top-down against its **Access Control List (ACL)** rules.
4. As soon as a matching rule is found, the action (`ALLOW` or `DENY`) is executed. If no rule matches, the **Default Policy** (usually `DENY ALL`) drops the packet.

### 4. Attacks Against Stateless Packet Filters & Countermeasures

| Attack on Packet Filter | How the Attack Works | Countermeasure |
| :--- | :--- | :--- |
| **1. IP Address Spoofing** | An external hacker sends a packet from the Internet with a **fake Source IP address** matching an internal trusted LAN computer (`192.168.1.10`) to trick the packet filter into allowing it. | Configure **Ingress Filtering**: Discard any packet arriving on the *external* interface that claims to have an *internal* Source IP address! |
| **2. Source Routing Attack** | The source station specifies the exact route a packet should take across the Internet to bypass security routers. | Configure the firewall to **discard all packets that use IP Source Routing options**. |
| **3. Tiny Fragment Attack** | The attacker splits the TCP header across two tiny IP fragments so the first fragment only has the IP header (hiding the destination port number `23 Telnet` in the second fragment) to slip past the filter! | Enforce a rule requiring the **first IP fragment to contain the complete TCP header** (minimum fragment offset size). |

---

## Part 2: Application-Level Gateway (Proxy-Based Firewall)

### 1. Simple Definition
> An **Application-Level Gateway** (also called an **Application Proxy Firewall** or **Proxy-Based Firewall**) is a firewall that operates at the **Application Layer (OSI Layer 7)** and acts as a **complete relay (middleman)** for application traffic (such as HTTP, FTP, SMTP, Telnet). It **never allows a direct network connection** between the internal client and the external server.

### 2. Diagram of an Application-Level Gateway (Two-Connection Architecture)

```
+-----------------+                       +---------------------------------+                       +-----------------+
|                 |   TCP Connection #1   |   APPLICATION-LEVEL GATEWAY     |   TCP Connection #2   |                 |
| Internal Client | --------------------> |        (Proxy Firewall)         | --------------------> | External Server |
| (192.168.1.25)  | <-------------------- |         (203.0.113.5)           | <-------------------- |  (Web / FTP)    |
+-----------------+   (Terminates Here!)  +---------------------------------+   (New Connection!)   +-----------------+
                                          | - Authenticates User Identity   |
                                          | - Inspects 100% of App Payload  |
                                          | - Blocks Malicious Commands/SQLi|
                                          | - Hides Internal Client IP      |
                                          +---------------------------------+
```

### 3. Step-by-Step Working of an Application-Level Gateway
1. **Step 1 (Client Connects to Proxy)**: An internal user wants to visit a webpage or FTP server. Instead of connecting to the external server directly, the user's browser connects to the **Application Gateway Proxy** (`TCP Connection #1`).
2. **Step 2 (User Authentication)**: The Gateway can demand strong **User Authentication** (Username + Password / MFA) before allowing access to the Internet.
3. **Step 3 (Deep Payload Inspection)**: The Gateway reassembles the entire Layer 7 application message and inspects the **actual content**:
   - In **HTTP**, it checks the exact URL, blocks banned websites, strips malicious active scripts, and checks for SQL Injection.
   - In **FTP**, it can allow downloading files (`GET` command) while blocking uploading files (`PUT` command).
   - In **SMTP (Email)**, it scans attachments for viruses and blocks spam.
4. **Step 4 (Proxy Initiates Second Connection)**: If the request is clean and authorized, the Gateway opens a **brand-new, separate TCP connection (`TCP Connection #2`)** to the external server using the **Gateway's own IP address**, fetches the response, inspects it again, and forwards it to the internal client.

---

## Part 3: Direct 10-Point Comparison — Filter-Based vs. Proxy-Based Firewalls

*(Directly answers RGPV April 2022 Q.10b: "Explain filter-based and proxy-based firewalls")*

| S.No. | Parameter | Filter-Based Firewall (Packet Filter) | Proxy-Based Firewall (Application-Level Gateway) |
| :--- | :--- | :--- | :--- |
| **1.** | **OSI Layer of Operation** | Operates at **Layer 3 (Network)** and **Layer 4 (Transport)**. | Operates at **Layer 7 (Application Layer)**. |
| **2.** | **What It Inspects** | Inspects **only IP and TCP/UDP headers** (IPs, Ports, Flags). | Inspects the **entire Application Payload** (HTTP URLs, commands, attachments). |
| **3.** | **TCP Connection Path** | Allows a **direct end-to-end TCP connection** between client and server. | **Breaks the connection in two** (Client $\leftrightarrow$ Proxy $\leftrightarrow$ Server). |
| **4.** | **Internal IP Hiding** | Internal IP addresses are visible unless NAT is configured separately. | **Automatically hides all internal IPs** (External server only sees Proxy IP). |
| **5.** | **User Authentication** | Authenticates only IP addresses (cannot authenticate human users). | Supports strong **User-Level Authentication** (Username/Password/MFA). |
| **6.** | **Command-Level Filtering** | Cannot distinguish between `FTP GET` and `FTP PUT` on Port 21. | Can allow `FTP GET` (download) while blocking `FTP PUT` (upload). |
| **7.** | **Processing Speed** | **Extremely Fast** (low latency, minimal CPU overhead). | **Slower** (high CPU/memory overhead from deep inspection and 2 TCP sockets). |
| **8.** | **Protocol Support** | Supports **any TCP/UDP protocol** transparently by port number. | Requires a **separate proxy software module** for each application protocol. |
| **9.** | **Audit Logging Detail** | Logs only IP addresses and port numbers. | Logs detailed application activity (exact URLs visited, files transferred, user IDs). |
| **10.** | **Overall Security Level** | **Basic / Moderate** perimeter filtering. | **Very High Security** against application-layer and payload attacks. |

---

## Part 4: Advantages, Disadvantages & Applications

### Packet-Filtering Firewall
- **Advantages**: Low cost, high throughput, transparent to all applications, built into almost every router.
- **Disadvantages**: Vulnerable to IP spoofing, cannot inspect payload for malware/SQLi, complex rule sets are easy to misconfigure.
- **Applications**: High-speed first line of defense on border routers and cloud subnet ACLs.

### Application-Level Gateway (Proxy Firewall)
- **Advantages**: Complete Layer-7 visibility, hides internal network topology, prevents direct external packets from ever touching internal hosts.
- **Disadvantages**: Can become a performance bottleneck under heavy traffic; newly invented protocols won't work until a proxy daemon is written for them.
- **Applications**: Corporate Web Gateways (Squid, Zscaler), Email Security Gateways, and Web Application Firewalls (WAF).