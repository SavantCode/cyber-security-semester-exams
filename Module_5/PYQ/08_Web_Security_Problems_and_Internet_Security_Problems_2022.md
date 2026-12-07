# PYQ 8: What Are the Web Security Problems? Also Explain Internet Security Problems

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2022 — Q.9 (b) [7 Marks]**: *What are the web security problems? Also explain Internet security problems.*

---

## Complete Exam Answer

### 1. Introduction
Modern online systems face two closely related categories of security threats:
1. **Web Security Problems**: Application-layer threats targeting **Web Browsers, Web Servers, HTTP/HTTPS sessions, and Backend Databases**.
2. **Internet Security Problems**: Network and Transport-layer threats targeting **TCP/IP packets, DNS, routers, and communication links** across the public Internet.

---

### 2. Architecture Diagram: Web & Internet Security Threat Landscape

```
+-------------------------+      +-------------------------+      +-------------------------+
|   CLIENT SIDE (Browser) |      |    INTERNET TRANSIT     |      |  SERVER SIDE (Web/DB)   |
|  (Web Security Problem) | <==> | (Internet Sec. Problem) | <==> |  (Web Security Problem) |
+-------------------------+      +-------------------------+      +-------------------------+
| - XSS Script Execution  |      | - Packet Sniffing       |      | - SQL Injection (SQLi)  |
| - CSRF Attacks          |      | - Man-in-the-Middle     |      | - Broken Authentication |
| - Clickjacking          |      | - DNS Spoofing/Poisoning|      | - Directory Traversal   |
| - Cookie Theft          |      | - IP Spoofing & DDoS    |      | - Remote Code Execution |
+-------------------------+      +-------------------------+      +-------------------------+
```

---

### 3. Part A: Web Security Problems (Application-Layer Threats)

#### I. Threats Against the Web Server & Database
1. **SQL Injection (SQLi)**:
   - Attackers inject malicious SQL queries (`' OR '1'='1' --`) into web forms or URL parameters to bypass login screens and steal or delete database records.
2. **Cross-Site Scripting (XSS)**:
   - Attackers inject malicious client-side scripts (`<script>`) into web pages viewed by other users to steal session cookies (`document.cookie`) or deface pages.
3. **Broken Authentication & Session Hijacking**:
   - Stealing or predicting Session IDs, brute-forcing weak passwords, or exploiting missing session timeouts to take over user accounts.
4. **Directory (Path) Traversal (`../`)**:
   - Manipulating file path parameters in URLs to read confidential server files like `/etc/passwd`.
5. **Security Misconfiguration & Unpatched Software**:
   - Default admin credentials, exposed `.git` folders, or outdated web frameworks.

#### II. Threats Against the Web Client (User's Browser)
1. **Cross-Site Request Forgery (CSRF)**:
   - Tricking a logged-in user's browser into sending an forged request (e.g., transferring money) to a web application where they are currently authenticated.
2. **Phishing & Masqueraded Websites**:
   - Cloned fake login websites designed to harvest user credentials and OTPs.
3. **Clickjacking & Drive-By Downloads**:
   - Tricking users into clicking hidden `<iframe>` buttons or silently downloading malware through browser exploits.

---

### 4. Part B: Internet Security Problems (Network & TCP/IP Threats)

Because the underlying **TCP/IP protocol suite** was originally designed without built-in encryption or authentication, packets traveling across the Internet face **5 major problems**:

1. **Passive Eavesdropping & Packet Sniffing**:
   - Unencrypted packets (HTTP, FTP, Telnet) pass through many untrusted routers and Wi-Fi links where attackers can capture passwords and sensitive data using **Wireshark**.
2. **Man-in-the-Middle (MITM) & Active Tampering**:
   - An attacker intercepts traffic between two parties (e.g., via ARP spoofing or rogue Wi-Fi) to read, alter, or inject malicious packets into the data stream.
3. **DNS Spoofing / DNS Cache Poisoning**:
   - Corrupting DNS server caches so that typing a genuine domain name (`www.sbi.co.in`) redirects the user to the attacker's IP address.
4. **IP Address Spoofing**:
   - Forging the **Source IP Address** in IP packet headers to impersonate a trusted host or launch reflection attacks.
5. **Denial of Service (DoS) & Distributed DoS (DDoS) Attacks**:
   - Flooding a target server or router with millions of fake TCP SYN requests (**SYN Flood**) or UDP packets from a botnet so legitimate users are denied service.

---

### 5. Summary Countermeasures Table

| Problem Category | Specific Threat | Defense Mechanism |
| :--- | :--- | :--- |
| **Web Security** | SQL Injection (SQLi) | Parameterized Queries (Prepared Statements), WAF |
| **Web Security** | XSS & Cookie Theft | Output Encoding, CSP Header, `HttpOnly` & `Secure` Cookies |
| **Web Security** | CSRF | Anti-CSRF Tokens, `SameSite=Strict` Cookies |
| **Internet Security** | Sniffing & MITM | **HTTPS (TLS 1.3)** and **IPsec Encrypted Tunnels** |
| **Internet Security** | IP Spoofing & DDoS | **Firewalls**, Ingress Filtering, **IDS/IPS**, Rate Limiting |