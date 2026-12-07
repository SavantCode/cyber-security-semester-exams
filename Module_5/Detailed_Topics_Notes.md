# Module V — Detailed Syllabus Topics (Exam-Ready Notes)

---

## 1. Uniform Resource Identifier (URI) and Uniform Resource Locator (URL)

### Definitions (Asked in 2023 Q.9iv & Q.10ii)
* **Uniform Resource Identifier (URI):** A compact sequence of characters that uniquely **identifies** an abstract or physical resource on the web (either by its location, its name, or both).
* **Uniform Resource Locator (URL):** A specific subset of URI that not only identifies a resource, but also specifies **how and where to locate/fetch it** on a network (by specifying the network protocol `http://` or `https://` and domain/path).
* **Uniform Resource Name (URN):** Identifies a resource by a persistent, location-independent **name** (e.g., `urn:isbn:978-0133354690` for a book).
* **Memory Rule:** *Every URL is a URI, but not every URI is a URL!*

### Diagram: Relationship Between URI, URL, and URN + URL Anatomy
```
  +-----------------------------------------------------------+
  |            URI (Uniform Resource Identifier)              |
  |  +--------------------------+  +-----------------------+  |
  |  | URL (Locator - Where/How)|  | URN (Name - What)     |  |
  |  | https://rgpv.ac.in/exam  |  | urn:isbn:0-486-27557  |  |
  |  +--------------------------+  +-----------------------+  |
  +-----------------------------------------------------------+

ANATOMY OF A URL:
  https://student.rgpv.ac.in:443/results/view.php?roll=101&sem=8#marks
  \___/   \________________/ \_/ \______________/ \____________/ \___/
    |             |           |         |               |          |
  Scheme        Host        Port      Path         Query String  Fragment
(Protocol)    (Domain)
```

### Security Issues with URLs
1. **Sensitive Data in URL Query Strings:** Putting passwords or session tokens in a `GET` URL (`?token=secret123`) exposes them in browser history, server logs, and `Referer` headers.
2. **Directory (Path) Traversal Attack:** Manipulating file paths in URLs (`?file=../../../../etc/passwd`) to read unauthorized server files.
3. **URL Spoofing / Typosquatting / Homograph Attacks:** Using look-alike characters to trick users in phishing links.

---

## 2. HTTP Protocol and Its Security Weaknesses

### What is HTTP? (Asked in 2018 Q.10ii, 2023 Q.10iv, 2024 Q.5a)
**Hypertext Transfer Protocol (HTTP)** is an Application-Layer (Layer 7), **stateless**, client-server request-response protocol running over **TCP Port 80** used to transfer hypermedia documents (HTML, JSON, images) on the World Wide Web.
* Common HTTP Methods: `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`.

### Major Security Weaknesses in the HTTP Protocol (Asked in 2024 Q.5a)
1. **No Confidentiality (Cleartext Transmission):**
   * Standard HTTP transmits all headers, URLs, form inputs, passwords, credit card numbers, and cookies in **plain, unencrypted text**. Anyone running Wireshark on the same Wi-Fi or router can read everything (**Eavesdropping**).
2. **No Data Integrity Verification:**
   * HTTP includes no cryptographic MAC or hash check. An attacker in the middle (**Man-in-the-Middle**) can modify the HTML page in transit (e.g., injecting malware or changing bank account numbers) without the browser knowing.
3. **Lack of Built-in Server Authentication:**
   * HTTP does not use digital certificates, making it easy for an attacker to spoof a web server via DNS poisoning or ARP spoofing.
4. **Statelessness & Fragile Session Management:**
   * Because HTTP is stateless, websites rely on **Cookies** or URL tokens to track logged-in users. If an attacker sniffs the `Cookie` header over HTTP, they immediately hijack the user's account (**Session Hijacking / Sidejacking**).
5. **Vulnerability to Header Injection & DoS (Slowloris):**
   * Unvalidated headers allow **HTTP Response Splitting (CRLF Injection)**, and keeping half-open HTTP connections exhausts server threads (**Slowloris DoS**).

* **How to Fix HTTP Weaknesses:** Use **HTTPS (HTTP over TLS on Port 443)**, which encrypts the entire HTTP message inside TLS!

---

## 3. Cookies and Web Cache

### 1. HTTP Cookies (Asked in 2023 Q.10i)
* **Definition:** A **Cookie** is a small piece of key-value text data (maximum **4 KB**) sent by a web server in the `Set-Cookie` HTTP response header and stored by the user's web browser. The browser automatically sends the cookie back to the server in the `Cookie:` header on every subsequent request to maintain state.
* **Uses of Cookies:**
  1. **Session Management:** Remembering logged-in users and shopping carts.
  2. **Personalization:** Saving dark/light theme and language preferences.
  3. **Tracking & Analytics:** Recording user browsing behavior across ads.
* **Two Types of Cookies:**
  1. **Session Cookies:** Stored temporarily in RAM; deleted immediately when the browser is closed.
  2. **Persistent Cookies:** Stored on the hard disk until their `Expires` or `Max-Age` timestamp passes.
* **Security Problems with Cookies & How to Secure Them:**
  * **XSS Cookie Theft:** Mitigated by adding the **`HttpOnly`** flag (blocks JavaScript `document.cookie` access).
  * **Network Eavesdropping:** Mitigated by adding the **`Secure`** flag (only transmits cookie over HTTPS).
  * **Cross-Site Request Forgery (CSRF):** Mitigated by adding **`SameSite=Strict`** or **`SameSite=Lax`**.

### 2. Web Cache
* **Definition:** **Web Cache** (Browser Cache, Proxy Cache, or CDN Cache) temporarily stores copies of frequently requested static web resources (images, CSS, JS, HTML) closer to the user to reduce bandwidth and speed up page loads.
* **Security Problems with Web Cache:**
  1. **Sensitive Data Exposure on Shared Computers:** If banking pages are cached on a public cybercafe PC, the next user can press the "Back" button or inspect the disk cache to view private financial records (prevented using `Cache-Control: no-store, no-cache`).
  2. **Web Cache Poisoning:** An attacker tricks a shared CDN/Proxy cache into storing a malicious response and serving it to all subsequent visitors.

---

## 4. Web Security Problems & Internet Security Problems (Asked in 2022 Q.9b)

### Classification of Web & Internet Security Threats

| Threat Location | Major Security Problems | Countermeasures |
| :--- | :--- | :--- |
| **1. Client-Side (Browser) Threats** | Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), Malicious Browser Extensions, Clickjacking, Cookie Theft, Drive-By Downloads. | Content Security Policy (CSP), `HttpOnly`/`SameSite` Cookies, Browser Sandboxing. |
| **2. Network Transit (Internet) Threats** | Eavesdropping (Packet Sniffing), Man-in-the-Middle (MitM), DNS Spoofing / Pharming, TCP SYN Flood / DDoS, BGP Hijacking. | HTTPS (TLS 1.3), IPsec VPN, DNSSEC, Anti-DDoS Scrubbing. |
| **3. Server-Side (Web App & DB) Threats** | SQL Injection (SQLi), Buffer Overflow, Broken Authentication, Directory Traversal, Remote Code Execution (RCE), Misconfiguration. | Prepared Statements, WAF, Firewalls, Input Validation, Regular Patching. |

---

## 5. Penetration Testing Methodology & Phases

### Definition (Asked in 2018 Q.10iii, 2019 Q.10b, 2023 Q.10iii, 2024 Q.5b)
**Penetration Testing (Pen Testing)** is an **authorized, simulated cyberattack** performed by ethical security professionals ("White-Hat Hackers") on a computer system, network, or web application to identify and safely exploit security vulnerabilities **before** malicious hackers can abuse them.

### Types of Penetration Testing
1. **Black-Box Testing:** The pen tester is given **zero prior internal knowledge** (only the company name/URL), simulating an external hacker.
2. **White-Box (Crystal-Box) Testing:** The pen tester is given **full internal knowledge** (source code, network diagrams, admin credentials) for a deep security audit.
3. **Grey-Box Testing:** The pen tester is given **partial knowledge** (e.g., a standard user login account), simulating an insider threat or compromised user.

### Diagram: The 5 Phases of Penetration Testing Methodology (Must Draw in Exam!)
```
+-------------------------------------------------------------------+
| Phase 1: Planning & Reconnaissance (Information Gathering)        |
|          (Passive OSINT, WHOIS, DNS, Google Dorking)              |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Phase 2: Scanning & Enumeration (Vulnerability Discovery)         |
|          (Port Scanning with Nmap, Vulnerability Scan with Nessus)|
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Phase 3: Gaining Access (Exploitation)                            |
|          (Metasploit, SQL Injection, XSS, Buffer Overflow)        |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Phase 4: Maintaining Access & Privilege Escalation                |
|          (Post-Exploitation, Pivoting, Persistence Check)         |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| Phase 5: Analysis, Cleanup & Reporting                            |
|          (Remove test artifacts, Executive & Technical Report)    |
+-------------------------------------------------------------------+
```

### Detailed Explanation of the 5 Phases
1. **Phase 1: Planning and Reconnaissance (Footprinting):**
   * Defines the scope, rules of engagement, and legal authorization.
   * Gathers public information (**OSINT**) about target IP ranges, domain names, employee emails, and tech stack (`whois`, `nslookup`, Shodan).
2. **Phase 2: Scanning and Enumeration:**
   * Actively probes the target network to discover live hosts, open TCP/UDP ports, running service versions, and known CVEs using tools like **Nmap**, **Nessus**, **OpenVAS**, and **Nikto**.
3. **Phase 3: Gaining Access (Exploitation):**
   * Actively exploits discovered vulnerabilities (using **Metasploit**, **sqlmap**, **Burp Suite**, password cracking, or buffer overflows) to bypass authentication and gain a foothold on the system.
4. **Phase 4: Maintaining Access (Post-Exploitation):**
   * Tests whether the vulnerability allows **Privilege Escalation** (from normal user to `root`/`SYSTEM`), lateral movement (pivoting to internal database servers), or persistent backdoors (Advanced Persistent Threat simulation).
5. **Phase 5: Covering Tracks, Cleanup & Reporting:**
   * Removes all test shells, accounts, and files created during testing to restore the system to its clean state.
   * Delivers a comprehensive **Penetration Testing Report** containing:
     * Executive Summary for management
     * Technical list of vulnerabilities ranked by **CVSS severity** (Critical, High, Medium, Low)
     * Step-by-step **Remediation / Patching Recommendations**

---

## 6. Firewalls: Design Principles, Policies, Packet Filters & Proxy Gateways

### Definition (Asked in Every Single Exam: 2018, 2019, 2022, 2023, 2024!)
A **Firewall** is a network security device (hardware appliance, software program, or combination of both) placed at the perimeter between a **trusted internal network (LAN)** and an **untrusted external network (the Internet)** that monitors, filters, and controls incoming and outgoing network traffic based on a predefined set of security rules.

### Diagram: Basic Firewall Placement & Working Principle
```
+-----------------------+              +--------------+              +----------------------+
| Untrusted External    |              |   FIREWALL   |              | Trusted Internal     |
| Network (Internet)    |=== Traffic =>| (Rule Check: |=== Allowed =>| Corporate LAN        |
| (Hackers / Public Web)|              | Allow / Deny)|   Traffic    | (Workstations & DBs) |
+-----------------------+              +--------------+              +----------------------+
                                              |
                                              v
                                     [ Blocked / Dropped ]
```

### Four Fundamental Firewall Design Principles (Asked in 2019 Q.9 & 2022 Q.9a)
According to William Stallings, every firewall architecture is governed by **four design principles**:
1. **All traffic from inside to outside, and vice-versa, MUST pass through the firewall:** Achieved by physically blocking all other network paths so no traffic can bypass the perimeter choke point.
2. **Only authorized traffic, as defined by the local security policy, will be allowed to pass:** Enforced using Access Control Lists (ACLs) and packet inspection.
3. **The firewall itself MUST be immune to penetration:** The firewall must run on a **hardened operating system** with all unnecessary services disabled so attackers cannot compromise the firewall itself.
4. **Default-Deny Posture ("That which is not expressly permitted is prohibited"):** A foolproof firewall blocks everything by default and only opens specific ports/services required for business.

---

### Types of Firewalls (Packet Filter vs. Stateful vs. Application-Level Proxy Gateway)

#### 1. Packet-Filtering Firewall (Stateless Firewall) (Asked in 2018 Q.10i, 2022 Q.10b, 2023 Q.9i)
* **Layer of Operation:** **Network Layer (Layer 3) and Transport Layer (Layer 4)**.
* **How it works:** Inspects the header of **each individual IP packet in isolation** against a table of rules based on:
  * Source IP Address & Destination IP Address
  * Source Port & Destination Port (e.g., Port 80, 443, 22)
  * Protocol Type (TCP, UDP, ICMP)
* **Pros:** **Very fast**, low latency, transparent to users, built into standard routers.
* **Cons:** **Cannot inspect the application payload** (cannot detect malware or SQLi hidden inside Port 80 traffic); vulnerable to IP spoofing and tiny fragment attacks.

#### 2. Stateful Inspection Firewall
* **How it works:** Improves on stateless packet filters by maintaining a **State Table (Connection Directory)** of all active TCP connections (`SYN`, `SYN-ACK`, `ESTABLISHED`). Only allows incoming packets that belong to an already established legitimate connection.

#### 3. Application-Level Gateway (Proxy-Based Firewall) (Asked in 2022 Q.10b & 2024 Q.5c)
* **Layer of Operation:** **Application Layer (Layer 7 of the OSI Model)**.
* **How it works:** Acts as a **middleman (relay/proxy)** between the internal client and the external server. There is **no direct network connection** between the inside user and the outside Internet!
  1. Internal user connects to the **Proxy Firewall**.
  2. The Proxy Firewall inspects the **entire Application Layer payload** (HTTP URLs, commands, email attachments, SQL strings).
  3. If valid, the Proxy Firewall opens a **separate, brand-new TCP connection** to the external server on behalf of the user.

#### Diagram: Packet-Filtering Firewall vs. Application-Level Gateway (Proxy Firewall)
```
1. PACKET-FILTERING FIREWALL (Layer 3/4 - Direct packet forwarding):
   [Internal Host] ====================(Direct Packet Flow)====================> [External Server]
                                              ^
                                    [Packet Filter Router]
                                (Checks IP & Port Headers only)

2. APPLICATION-LEVEL GATEWAY / PROXY FIREWALL (Layer 7 - Two separate connections):
   [Internal Host] ----(TCP Conn 1)----> [Application Proxy] ----(TCP Conn 2)----> [External Server]
                                         (Inspects full HTTP/
                                          FTP/SMTP Payload)
```

#### Comparison Table: Packet-Filtering Firewall vs. Application-Level Proxy Firewall

| Feature | Packet-Filtering Firewall | Application-Level Gateway (Proxy Firewall) |
| :--- | :--- | :--- |
| **OSI Layer** | **Layer 3 (Network) & Layer 4 (Transport)**. | **Layer 7 (Application Layer)**. |
| **What It Inspects** | Only IP/TCP/UDP **headers** (IPs, ports, flags). | Full **application payload** (HTTP requests, commands, files). |
| **Direct Connection?** | **Yes**; packets flow directly between client and server. | **No**; terminates connection and creates a second connection. |
| **Speed & Performance** | **Very fast** (minimal CPU overhead). | **Slower** (high CPU/memory overhead per connection). |
| **Security Level** | Lower (blind to application-level attacks). | **Very High** (blocks malicious commands, hides internal IPs, logs user activity). |

---

### Encrypted Tunnel & Security Architecture (DMZ / Screened Subnet)
* **Encrypted Tunnel:** Encapsulates private network packets inside an encrypted outer packet (using **IPsec Tunnel Mode** or **TLS/SSL VPN**) so two firewalls can exchange confidential traffic across the untrusted Internet.
* **DMZ (Demilitarized Zone) / Screened Subnet Security Architecture:**
  Places public-facing servers (Web Server, Email Server, DNS Server) in an isolated **buffer network (DMZ)** between an **External Firewall** and an **Internal Firewall**. Even if a hacker compromises the public Web Server in the DMZ, the Internal Firewall blocks them from reaching the internal corporate LAN and database!

```
[Internet] ---> [External Firewall] ---> [ DMZ (Public Web/Mail Server) ] ---> [Internal Firewall] ---> [Internal LAN]
```

---

## 7. Intrusion Detection System (IDS), Intruders & Honeypots

### 1. What Are Intruders? (Asked in 2022 Q.10a)
An **Intruder** (Hacker / Cracker) is an unauthorized actor who attempts to gain access to a system or misuse legitimate privileges. Anderson (1980) classified intruders into **three classes**:
1. **Masquerader (External Attacker):** An individual who is **not authorized** to use the computer and penetrates a system's access controls to exploit a legitimate user's account.
2. **Misfeasor (Insider Threat):** A **legitimate internal user** who accesses data/resources they are not authorized to access, or who misuses their authorized privileges.
3. **Clandestine User (Stealth Admin Attacker):** An individual who seizes **supervisory (`root`/admin) control** of the system and uses this control to evade auditing and access controls or to suppress log collection.

---

### 2. Intrusion Detection System (IDS) (Asked in 2019 Q.10a & 2022 Q.10a)
* **Definition:** An **Intrusion Detection System (IDS)** is a security monitoring system (hardware or software) that continuously analyzes network traffic or host system logs for signs of malicious activity, policy violations, or intrusions, and **raises alerts** to security administrators.
*(Note: An **IDS** is passive [detects and alerts], whereas an **IPS — Intrusion Prevention System** is inline and actively drops malicious packets).*

#### Diagram: Classification of Intrusion Detection Systems (IDS)
```
                   Intrusion Detection System (IDS)
                                  |
         +------------------------+------------------------+
         |                                                 |
By Deployment Location                            By Detection Method
1. HIDS (Host-Based IDS)                          1. Signature-Based (Misuse Detection)
   - Monitors a single server's OS logs,             - Matches known attack patterns
     system calls & file integrity.                    (Fast, low false positives,
2. NIDS (Network-Based IDS)                            cannot catch Zero-Day attacks).
   - Monitors raw network packets on              2. Anomaly-Based (Statistical/Heuristic)
     a switch/router segment (e.g., Snort).          - Learns normal baseline behavior and
                                                       flags deviations (Catches Zero-Day
                                                       attacks, higher false positives).
```

#### Benefits & Applications of IDS
1. **Early Detection of Breaches:** Detects port scans, brute-force logins, malware propagation, and insider data theft before major damage occurs.
2. **Detects Zero-Day & Insider Attacks:** Anomaly-based IDS catches insider privilege abuse that perimeter firewalls miss.
3. **Forensic Audit Trail:** Logs detailed packet captures for post-incident investigation and regulatory compliance.
4. **Activating Automated Defenses:** Can dynamically instruct firewalls to block an attacking IP address.

---

### 3. Honeypot (Asked in 2018 Q.9b)
* **Definition:** A **Honeypot** is a **decoy computer system** purposefully designed to look like a real, high-value server (complete with fake files, databases, and apparent vulnerabilities) set up to **lure and trap cyberattackers**.
* **How a Honeypot Works:**
  1. Because a Honeypot has **no legitimate business value or real users**, **100% of traffic entering the Honeypot is by definition suspicious or malicious** (zero false positives!).
  2. When an attacker scans the network and attacks the Honeypot, the Honeypot silently records every keystroke, exploit payload, and IP address used by the hacker.
  3. It diverts the attacker's time and attention away from real production servers while giving defenders early warning and threat intelligence.
* **Diagram: Honeypot Placement in Network**
  ```
  [Internet] ---> [Firewall] --+--> [Real Production Servers (Protected)]
                               |
                               +--> [Honeypot (Decoy Server + Activity Logger)]
                                    (Traps attacker & records their methods)
  ```
* **Two Types of Honeypots:**
  1. **Low-Interaction Honeypot:** Emulates only basic services/ports (e.g., fake SSH/Telnet banner); easy to deploy and low risk.
  2. **High-Interaction Honeypot:** A full, real operating system where attackers can fully interact, used by researchers to study advanced zero-day malware.