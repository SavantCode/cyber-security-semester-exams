# Topic 4: Web Security Problems and Internet Security Problems

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definitions

### A. What is the Web Security Problem?
> **Web Security Problems** refer to the vulnerabilities and threats that arise at the **Application Layer (HTTP/HTTPS, Web Browsers, Web Servers, and Backend Databases)** when users interact with websites and web applications.

### B. What is the Internet Security Problem?
> **Internet Security Problems** refer to the broader **Network and Transport Layer (TCP/IP, DNS, Routing, and Wireless/Wired Links)** threats that affect packets traveling across the global public Internet between clients and servers.

### Why the Web and Internet Are Difficult to Secure
1. **Open Global Access**: A public web server must accept connections from millions of unknown, untrusted users worldwide 24×7.
2. **Complex Software Stack**: A single webpage runs HTML, JavaScript, Web Server (Nginx/Apache), Application Code (PHP/Node/Python/Java), and a SQL Database—a single bug in **any** layer compromises the whole system.
3. **Two-Way Threat**: Users can attack the server, **and** malicious servers can attack the user's browser!

---

## 2. End-to-End Architecture Diagram of Web & Internet Security Problems

*(Draw this 3-Zone diagram in the exam to score full marks)*

```
+-------------------------+      +-------------------------+      +-------------------------+
|   ZONE 1: CLIENT SIDE   |      | ZONE 2: INTERNET TRANSIT|      |   ZONE 3: SERVER SIDE   |
|     (Web Browser)       | <==> |   (TCP/IP, DNS, Wi-Fi)  | <==> | (Web App + SQL Database)|
+-------------------------+      +-------------------------+      +-------------------------+
| Threats:                |      | Threats:                |      | Threats:                |
| 1. Cross-Site Scripting |      | 1. Packet Sniffing      |      | 1. SQL Injection (SQLi) |
|    (XSS)                |      | 2. Man-in-the-Middle    |      | 2. Broken Authentication|
| 2. CSRF Attack          |      |    (MITM) Tampering     |      | 3. Buffer Overflow      |
| 3. Clickjacking         |      | 3. DNS Spoofing/Poison  |      | 4. Directory Traversal  |
| 4. Malicious Browser    |      | 4. IP Spoofing & DDoS   |      | 5. Security Misconfig   |
|    Plugins / Drive-by   |      | 5. Session Hijacking    |      | 6. OS Command Injection |
+-------------------------+      +-------------------------+      +-------------------------+
```

---

## 3. Detailed Classification of Web Security Problems

Web security problems are divided into **Server-Side Threats** (attacking the website) and **Client-Side Threats** (attacking the user's browser):

### Part A: Server-Side Web Security Problems (Threats to the Website)
1. **SQL Injection (SQLi)**:
   - Attackers inject malicious SQL commands (like `' OR '1'='1' --`) into login boxes or URL parameters to bypass authentication, steal the entire customer database, or delete tables.
2. **Broken Authentication & Session Management**:
   - Weak passwords, predictable Session IDs, missing session timeouts, or credential stuffing allow attackers to hijack user or admin accounts.
3. **Cross-Site Scripting (XSS)**:
   - Attackers inject malicious `<script>` code into comments or URLs that executes inside other users' browsers to steal cookies or deface the website.
4. **Broken Access Control & Directory Traversal (`../`)**:
   - Users bypassing authorization checks to view other users' private records (Insecure Direct Object References — IDOR) or reading `/etc/passwd` using `../../`.
5. **Remote Code Execution (RCE) & Malicious File Upload**:
   - Uploading a malicious `.php` or `.jsp` web shell disguised as a profile picture (`avatar.jpg.php`) to take full control of the web server.
6. **Security Misconfiguration & Unpatched Components**:
   - Leaving default admin passwords (`admin/admin`), verbose stack traces enabled, or outdated libraries (like unpatched Log4j or Apache Struts).

---

### Part B: Client-Side Web Security Problems (Threats to the User)
1. **Cross-Site Request Forgery (CSRF)**:
   - Forcing a logged-in user's browser to unknowingly submit an unauthorized transaction (like changing their email or transferring funds) to a trusted web server.
2. **Phishing & Masqueraded Websites**:
   - Fake look-alike login pages (`secure-sbi-update.com`) that harvest user passwords, credit cards, and OTPs.
3. **Clickjacking (UI Redressing)**:
   - Loading a legitimate bank/social page inside an **invisible `<iframe>`** on top of a fake *"Win an iPhone"* button so the user unknowingly clicks *"Delete Account"* or *"Approve Payment"*.
4. **Drive-By Downloads & Malvertising**:
   - Visiting a compromised website or advertisement that silently exploits a browser vulnerability to install Ransomware, Spyware, or Keyloggers on the user's PC.
5. **Privacy Tracking via Third-Party Cookies & Fingerprinting**:
   - Tracking a user's browsing history across thousands of websites without consent.

---

## 4. Detailed Classification of Internet (Network-Level) Security Problems

*(Directly answers the second half of RGPV April 2022 Q.9b)*

Because the Internet is built on the **TCP/IP protocol suite**, which was originally designed for trust rather than security, it suffers from **6 core Internet Security Problems**:

1. **Packet Sniffing & Passive Eavesdropping**:
   - Unencrypted Internet traffic (HTTP, Telnet, FTP, SMTP) passes through dozens of routers and switches where attackers can capture cleartext packets.
2. **Man-in-the-Middle (MITM) & Active Wiretapping**:
   - An attacker intercepts communication between client and server (via **ARP Spoofing** on a LAN or rogue Wi-Fi hotspots) to read and modify packets in real time.
3. **DNS Spoofing / DNS Cache Poisoning**:
   - Corrupting a DNS resolver's cache so that a domain name (e.g., `www.icicibank.com`) resolves to the **attacker's IP address** instead of the real server.
4. **IP Address Spoofing**:
   - Forging the **Source IP Address** in IP packet headers to hide the attacker's identity, bypass IP-based access control lists, or launch amplification attacks.
5. **Denial of Service (DoS) & Distributed DoS (DDoS) Attacks**:
   - Flooding a server or router with millions of **TCP SYN packets (SYN Flood)**, **UDP Floods**, or **HTTP requests** from a botnet of infected computers so legitimate users cannot connect.
6. **TCP Session Hijacking & Sequence Number Prediction**:
   - Guessing or sniffing the 32-bit TCP Sequence Number of an active connection and injecting forged packets into the stream.

---

## 5. Summary Table: Web Security Threats vs. Countermeasures

| Layer | Security Problem / Attack | Security Countermeasure / Defense |
| :--- | :--- | :--- |
| **Client Browser** | XSS, Clickjacking, Cookie Theft | `HttpOnly` Cookies, Content Security Policy (CSP), `X-Frame-Options: DENY` |
| **Client Browser** | CSRF (Cross-Site Request Forgery) | Anti-CSRF Tokens, `SameSite=Strict` Cookie Attribute |
| **Internet Transit** | Packet Sniffing, MITM, Session Hijacking | **HTTPS (TLS 1.3)**, **IPsec VPNs**, HSTS Header |
| **Internet Transit** | DNS Spoofing / Cache Poisoning | **DNSSEC** (Cryptographically signed DNS records) |
| **Internet Transit** | DDoS / SYN Flood / Port Scanning | **Firewalls**, **IDS/IPS**, Rate Limiting, CDN DDoS Protection |
| **Web Server / DB** | SQL Injection (SQLi) | **Parameterized Queries (Prepared Statements)**, Input Validation, WAF |

---

## 6. Advantages, Disadvantages & Applications of Web Security Controls

- **Advantages**:
  1. Protects confidential customer records, financial transactions, and intellectual property from data breaches.
  2. Maintains 24×7 availability and public trust in e-commerce and banking portals.
- **Disadvantages**:
  1. Deploying Web Application Firewalls (WAF), TLS encryption, and strict multi-factor authentication adds latency and maintenance cost.
- **Applications**:
  1. **OWASP Top 10 Compliance**: Used by every software company to audit web apps before deployment.
  2. **Online Banking, UPI, E-Governance (DigiLocker/Aadhaar), and Cloud SaaS Platforms**.