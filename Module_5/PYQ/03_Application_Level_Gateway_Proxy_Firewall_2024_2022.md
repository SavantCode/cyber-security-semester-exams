# PYQ 3: Write a Note on Application-Level Gateway Firewall (Proxy Firewall)

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exams**:
- **April 2024 — Q.5 (c) [7 Marks]**: *Write a note on application level gateways firewall.*
- **April 2022 — Q.10 (b) [7 Marks]**: *What do you mean by Firewalls? Explain filter-based and proxy-based firewalls.*

---

## Complete Exam Answer

### 1. Definition of Application-Level Gateway (Proxy Firewall)
> An **Application-Level Gateway** (also known as an **Application Proxy Firewall**, **Proxy-Based Firewall**, or **Bastion Proxy**) is a firewall that operates at the **Application Layer (Layer 7 of the OSI Model)** and acts as a full middleman (relay) for application-specific traffic such as **HTTP, HTTPS, FTP, SMTP, DNS, and Telnet**.
- Unlike a packet filter, an Application-Level Gateway **never allows a direct end-to-end TCP connection** between an internal client and an external server.

---

### 2. Architectural Diagram of an Application-Level Gateway

```
+-----------------+                       +---------------------------------+                       +-----------------+
|                 |   TCP Connection #1   |   APPLICATION-LEVEL GATEWAY     |   TCP Connection #2   |                 |
| Internal Client | --------------------> |        (Proxy Firewall)         | --------------------> | External Server |
| (192.168.1.25)  | <-------------------- |    [OSI Layer 7 Inspection]     | <-------------------- |  (Web / FTP)    |
+-----------------+   (Terminates Here!)  +---------------------------------+   (New Connection!)   +-----------------+
                                          | 1. Authenticates User Identity  |
                                          | 2. Inspects Full Layer-7 Payload|
                                          | 3. Filters Commands & Malware   |
                                          | 4. Hides Internal IP Addresses  |
                                          +---------------------------------+
```

---

### 3. Step-by-Step Working Mechanism

1. **Step 1 (Client Connects to Gateway)**:
   - When an internal user wants to access an external service (e.g., browsing a website via HTTP or transferring files via FTP), the client establishes **TCP Connection #1** with the **Application-Level Gateway** instead of the remote server.
2. **Step 2 (User Authentication & Policy Check)**:
   - Unlike packet filters (which only see IP addresses), the Application Gateway can prompt the human user for **Username/Password or Multi-Factor Authentication (MFA)** and check if that specific user is permitted to access the requested URL/service.
3. **Step 3 (Deep Layer-7 Payload Inspection)**:
   - The gateway terminates the client's connection, reassembles the application data stream, and inspects the **entire Layer-7 payload**:
     - **HTTP Proxy**: Checks the exact URL, blocks prohibited categories, removes malicious active scripts, and checks for SQL Injection or XSS payloads.
     - **FTP Proxy**: Can permit downloading files (`FTP GET`) while blocking uploading sensitive company files (`FTP PUT`).
     - **SMTP Email Proxy**: Scans email attachments for viruses, worms, and phishing links.
4. **Step 4 (Gateway Opens Second TCP Connection)**:
   - If the payload is safe and allowed by policy, the gateway opens a **separate, brand-new TCP Connection #2** to the external server using the **Gateway's own IP address**, relays the request, inspects the server's response, and sends it back to the internal client.

---

### 4. Key Features of an Application-Level Gateway
1. **Two-Connection Break (Air-Gap for Packets)**: External packets from the Internet never directly touch internal LAN computers.
2. **Complete Internal Network Hiding**: External servers only ever see the public IP address of the Proxy Gateway.
3. **Granular Command-Level Control**: Understands application syntax and commands rather than just port numbers.
4. **Rich Application Audit Logs**: Logs the exact username, URL visited, HTTP method, file name, and timestamp.

---

### 5. Advantages, Disadvantages & Applications

#### Advantages
1. **Highest Level of Security**: Because it inspects 100% of the application payload at Layer 7, it catches application attacks (SQLi, malware, forbidden FTP commands) that slip past Layer-3 packet filters.
2. **Strong User-Level Authentication**: Enforces policies per user identity rather than just per IP address.
3. **Hides Internal Network Topology**: Protects internal hosts from direct reconnaissance and IP scanning.

#### Disadvantages
1. **Lower Throughput / Processing Overhead**: Maintaining two separate TCP connections and inspecting full payloads consumes significant CPU and RAM, making it slower than packet-filtering firewalls.
2. **Requires Protocol-Specific Proxy Daemons**: A separate proxy module must exist for each protocol (HTTP proxy, FTP proxy, SMTP proxy). New or custom applications will not work until a proxy module is supported.

#### Real-World Applications
1. **Corporate Web Filtering Gateways**: **Squid Proxy, Zscaler, BlueCoat** used by enterprises and universities to filter employee/student web access.
2. **Web Application Firewalls (WAF)**: **Cloudflare WAF, AWS WAF, ModSecurity** protecting web servers from OWASP Top 10 attacks.
3. **Secure Email Gateways (SEG)**: Filtering corporate incoming/outgoing SMTP mail.