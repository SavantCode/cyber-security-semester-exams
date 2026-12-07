# Module V — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.5 (a) What are the security weaknesses in HTTP protocol?
**Answer:**
*(Refer to Section 2 of `Module_5/Detailed_Topics_Notes.md` for complete explanation of HTTP and its 5 core security weaknesses: **1. Cleartext Transmission [No Confidentiality], 2. No Data Integrity Verification, 3. Lack of Built-in Server Authentication, 4. Statelessness & Cookie Session Hijacking, and 5. Header Injection / Slowloris DoS**, plus how HTTPS [HTTP over TLS on port 443] fixes them).*

---

### Q.5 (b) Explain penetration testing methodology with all its phases.
**Answer:**
*(Refer to Section 5 of `Module_5/Detailed_Topics_Notes.md` for Penetration Testing definition, Black-Box / White-Box / Grey-Box comparison, the 5-Phase Methodology Flowchart diagram, and detailed explanation of **Phase 1: Planning & Reconnaissance, Phase 2: Scanning & Enumeration, Phase 3: Gaining Access [Exploitation], Phase 4: Maintaining Access, and Phase 5: Cleanup & Reporting**).*

---

### Q.5 (c) Write a note on application level gateways firewall.
**Answer:**

#### 1. Definition
An **Application-Level Gateway** (also called a **Proxy Firewall** or **Bastion Host Proxy**) is a firewall that operates at the **Application Layer (Layer 7 of the OSI Model)** and acts as an intermediary relay of application-level traffic (such as HTTP, FTP, SMTP, Telnet) between internal users and external servers.

#### 2. Diagram: Working of an Application-Level Gateway
```
+---------------+     TCP Connection 1     +-------------------------+     TCP Connection 2     +-----------------+
| Internal User |------------------------->| Application-Level       |------------------------->| External Web    |
| (Client PC)   |                          | Gateway (Proxy Firewall)|                          | Server          |
+---------------+                          | - Inspects full payload |                          +-----------------+
                                           | - Authenticates user    |
                                           | - Hides internal IPs    |
                                           +-------------------------+
```

#### 3. How It Works
1. The internal user contacts the **Application Gateway** using a TCP/IP application (such as an HTTP browser or FTP client).
2. The gateway asks the user for authentication (username/password) and checks whether the user is allowed to access the requested remote host/URL.
3. Unlike a packet filter, the gateway **terminates the client's TCP connection** at the firewall, inspects the entire Layer 7 payload (checking for forbidden commands, malware, or SQL injection), and establishes a **second, separate TCP connection** to the external server on the client's behalf.

#### 4. Advantages
* **Higher Security than Packet Filters:** Inspects the full application payload, not just IP/Port headers.
* **Hides Internal Network Topology:** External servers only ever see the IP address of the Proxy Gateway.
* **Granular Filtering & Logging:** Can allow specific commands (e.g., `FTP GET` allowed, `FTP PUT` blocked) and logs every application request.

#### 5. Disadvantages
* **Processing Overhead:** Because each connection requires two TCP connections and deep payload inspection, it is slower than packet-filtering firewalls.
* Requires a dedicated proxy daemon/module for each supported application protocol.

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.9 Write short notes on: (i) Packet filter (ii) Ransomware attack (iii) Viruses and worms (iv) Uniform Resource Identifier (URI) `[CO5]`
**Answer:**
* **(i) Packet Filter:** *(Refer to Section 6 of `Module_5/Detailed_Topics_Notes.md` — Stateless Layer 3/4 firewall inspecting Source/Dest IP, Source/Dest Port, and Protocol Type).*
* **(ii) Ransomware Attack:** *(Refer to Section 8.4 of `Module_4/Detailed_Topics_Notes.md` — Extortion malware encrypting victim files with RSA/AES and demanding Bitcoin ransom, e.g., WannaCry).*
* **(iii) Viruses and Worms:** *(Refer to Section 8.2 & 8.3 of `Module_4/Detailed_Topics_Notes.md` — Definitions, 4 phases of virus, and the Virus vs. Worm comparison table).*
* **(iv) Uniform Resource Identifier (URI):** *(Refer to Section 1 of `Module_5/Detailed_Topics_Notes.md` — Definition of URI, relationship between URI, URL, and URN, and diagram).*

---

### Q.10 Write short notes on: (i) Cookies and cache (ii) Uniform Resource Locators (URL) (iii) Penetration testing (iv) HTTP `[CO5]`
**Answer:**
* **(i) Cookies and Cache:** *(Refer to Section 3 of `Module_5/Detailed_Topics_Notes.md` — Session vs. Persistent cookies, `HttpOnly`/`Secure`/`SameSite` flags, Web Cache, and cache poisoning).*
* **(ii) Uniform Resource Locators (URL):** *(Refer to Section 1 of `Module_5/Detailed_Topics_Notes.md` — URL syntax diagram `scheme://host:port/path?query#fragment` and URL security risks).*
* **(iii) Penetration Testing:** *(Refer to Section 5 of `Module_5/Detailed_Topics_Notes.md` — Definition, types, and 5 phases).*
* **(iv) HTTP:** *(Refer to Section 2 of `Module_5/Detailed_Topics_Notes.md` — Definition, stateless request-response over TCP Port 80, security weaknesses, and HTTPS).*

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.9 (a) Discuss the firewalls design principles? `[CO4]`
**Answer:** *(Refer to Section 6 of `Module_5/Detailed_Topics_Notes.md` for the 4 core Firewall Design Principles: 1. All traffic must pass through the firewall, 2. Only policy-authorized traffic is allowed, 3. The firewall itself must be immune to penetration, and 4. Default-deny security posture).*

### Q.9 (b) What are the web security problems? Also explain Internet security problems? `[CO4]`
**Answer:** *(Refer to Section 4 of `Module_5/Detailed_Topics_Notes.md` for Client-Side, Network Transit [Internet], and Server-Side security problems and countermeasures).*

### Q.10 (a) What are Intruders? Explain benefits that can be provided by intrusion detection? `[CO3]`
**Answer:** *(Refer to Section 7.1 & 7.2 of `Module_5/Detailed_Topics_Notes.md` for the 3 classes of Intruders [Masquerader, Misfeasor, Clandestine User] and the benefits of Intrusion Detection Systems).*

### Q.10 (b) What do you mean by Firewalls? Explain filter-based and proxy-based firewalls? `[CO4]`
**Answer:** *(Refer to Section 6 of `Module_5/Detailed_Topics_Notes.md` for Firewall definition, diagrams, and the detailed comparison of Packet-Filtering Firewalls vs. Proxy-Based [Application-Level Gateway] Firewalls).*

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.9 What is the use of firewall? Explain firewall design principles. `[CO3]`
**Answer:** *(Refer to Section 6 of `Module_5/Detailed_Topics_Notes.md`).*

### Q.10 (a) Explain intrusion detection system (IDS) and its applications. `[CO3]`
**Answer:** *(Refer to Section 7.2 of `Module_5/Detailed_Topics_Notes.md` for IDS definition, HIDS vs. NIDS, Signature-Based vs. Anomaly-Based detection diagram, and applications).*

### Q.10 (b) What is penetration testing? `[CO4]`
**Answer:** *(Refer to Section 5 of `Module_5/Detailed_Topics_Notes.md`).*

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.9 (a) What is firewall? Explain its working principle.
**Answer:** *(Refer to Section 6 of `Module_5/Detailed_Topics_Notes.md`).*

### Q.9 (b) What is honey pot? How does it work?
**Answer:** *(Refer to Section 7.3 of `Module_5/Detailed_Topics_Notes.md` for Honeypot definition, network placement diagram, working principle, and Low-Interaction vs. High-Interaction Honeypots).*

### Q.10 Write short note on: (i) Packet filters (ii) HTTP (iii) Penetration testing
**Answer:** *(Refer to Section 6, Section 2, and Section 5 of `Module_5/Detailed_Topics_Notes.md`).*