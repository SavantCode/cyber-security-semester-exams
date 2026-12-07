# Module V — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

Every question below has both a quick summary here and its own **100% standalone, full-length 7-mark answer file** inside `Module_5/PYQ/` (see [`List_of_Questions.md`](./List_of_Questions.md)).

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.5 (a) What are the security weaknesses in HTTP protocol? *(7 Marks)*
- **Standalone Answer File**: [`01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md`](./01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md)
- **Key Points**:
  1. **Cleartext Transmission (No Confidentiality)**: Passwords, cookies, and form data travel in unencrypted plain text over TCP Port 80 (vulnerable to Wireshark sniffing).
  2. **Lack of Data Integrity**: No cryptographic MAC/checksum; MITM attackers can inject malicious `<script>` tags or alter content in transit.
  3. **Lack of Server Authentication**: No certificates in plain HTTP; vulnerable to DNS spoofing and masqueraded phishing sites.
  4. **Statelessness & Session Hijacking**: Cleartext `Cookie` headers can be sniffed and replayed to hijack accounts.
  5. **Header Manipulation & DoS**: Vulnerable to CRLF Response Splitting and Slowloris DoS attacks. Fixed by **HTTPS (HTTP over TLS on Port 443)**.

---

### Q.5 (b) Explain penetration testing methodology with all its phases. *(7 Marks)*
- **Standalone Answer File**: [`02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md`](./02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md)
- **Key Points**:
  - **Types**: Black-Box (Zero prior info), White-Box (Full source code & docs), Grey-Box (Partial user access).
  - **All 5 Phases**:
    1. **Phase 1: Planning & Reconnaissance** (Scope definition, Passive/Active OSINT, WHOIS, DNS).
    2. **Phase 2: Scanning & Enumeration** (Port scanning via `Nmap`, vulnerability scanning via `Nessus`/`Nikto`/`OWASP ZAP`).
    3. **Phase 3: Gaining Access / Exploitation** (Exploiting SQLi, XSS, or Buffer Overflows using `Metasploit`, `sqlmap`, `Burp Suite`).
    4. **Phase 4: Maintaining Access** (Privilege escalation to Root/Admin, lateral movement, persistence testing).
    5. **Phase 5: Covering Tracks (Cleanup) & Reporting** (Removing test artifacts and delivering the remediation report).

---

### Q.5 (c) Write a note on application level gateways firewall. *(7 Marks)*
- **Standalone Answer File**: [`03_Application_Level_Gateway_Proxy_Firewall_2024_2022.md`](./03_Application_Level_Gateway_Proxy_Firewall_2024_2022.md)
- **Key Points**:
  - Operates at **OSI Layer 7 (Application Layer)** as a proxy relay.
  - Breaks the direct connection into **two separate TCP connections** (Client $\leftrightarrow$ Proxy Gateway $\leftrightarrow$ External Server).
  - Authenticates human users, inspects 100% of the application payload (HTTP, FTP, SMTP), filters specific commands (`FTP GET` vs `PUT`), and hides internal IP addresses.

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.9 (i) & (iv) Write short notes on: (i) Packet filter (iv) Uniform Resource Identifier (URI)
- **Standalone Answer Files**:
  - [`04_Packet_Filter_Firewall_Working_and_Rules_2023_2022_2018.md`](./04_Packet_Filter_Firewall_Working_and_Rules_2023_2022_2018.md)
  - [`05_Uniform_Resource_Identifier_URI_and_URL_2023.md`](./05_Uniform_Resource_Identifier_URI_and_URL_2023.md)

### Q.10 Write short notes on: (i) Cookies and cache (ii) Uniform Resource Locators (URL) (iii) Penetration testing (iv) HTTP
- **Standalone Answer Files**:
  - [`06_Cookies_and_Web_Cache_Security_2023.md`](./06_Cookies_and_Web_Cache_Security_2023.md)
  - [`05_Uniform_Resource_Identifier_URI_and_URL_2023.md`](./05_Uniform_Resource_Identifier_URI_and_URL_2023.md)
  - [`02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md`](./02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md)
  - [`01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md`](./01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md)

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.9 (a) Discuss the firewalls design principles. *(7 Marks)*
- **Standalone Answer File**: [`07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md`](./07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md)

### Q.9 (b) What are the web security problems? Also explain Internet security problems. *(7 Marks)*
- **Standalone Answer File**: [`08_Web_Security_Problems_and_Internet_Security_Problems_2022.md`](./08_Web_Security_Problems_and_Internet_Security_Problems_2022.md)

### Q.10 (a) What are Intruders? Explain benefits that can be provided by intrusion detection. *(7 Marks)*
- **Standalone Answer File**: [`09_Intruders_Classes_and_Benefits_of_Intrusion_Detection_2022.md`](./09_Intruders_Classes_and_Benefits_of_Intrusion_Detection_2022.md)

### Q.10 (b) What do you mean by Firewalls? Explain filter-based and proxy-based firewalls. *(7 Marks)*
- **Standalone Answer File**: [`10_Filter_Based_vs_Proxy_Based_Firewalls_Comparison_2022.md`](./10_Filter_Based_vs_Proxy_Based_Firewalls_Comparison_2022.md)

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.9 What is the use of firewall? Explain firewall design principles. *(7 Marks)*
- **Standalone Answer File**: [`07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md`](./07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md)

### Q.10 (a) Explain intrusion detection system (IDS) and its applications. *(7 Marks)*
- **Standalone Answer File**: [`11_Intrusion_Detection_System_IDS_Types_and_Applications_2019.md`](./11_Intrusion_Detection_System_IDS_Types_and_Applications_2019.md)

### Q.10 (b) What is penetration testing? *(7 Marks)*
- **Standalone Answer File**: [`02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md`](./02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md)

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.9 (a) What is firewall? Explain its working principle. *(7 Marks)*
- **Standalone Answer File**: [`07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md`](./07_Firewall_Functionality_and_Design_Principles_2022_2019_2018.md)

### Q.9 (b) What is honey pot? How does it work? *(7 Marks)*
- **Standalone Answer File**: [`12_Honeypot_Definition_Working_and_Types_2018.md`](./12_Honeypot_Definition_Working_and_Types_2018.md)

### Q.10 Write short note on: (i) Packet filters (ii) HTTP (iii) Penetration testing *(7 Marks)*
- **Standalone Answer Files**:
  - [`04_Packet_Filter_Firewall_Working_and_Rules_2023_2022_2018.md`](./04_Packet_Filter_Firewall_Working_and_Rules_2023_2022_2018.md)
  - [`01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md`](./01_Security_Weaknesses_in_HTTP_Protocol_2024_2023_2018.md)
  - [`02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md`](./02_Penetration_Testing_Methodology_and_All_Phases_2024_2023_2019_2018.md)

---

## 2026 High-Probability Predicted Question

### Predicted Q.1: Explain Firewall Policies & Access Control, Encrypted Tunnels, and DMZ Security Architecture. *(7 Marks)*
- **Standalone Answer File**: [`13_Firewall_Policies_Access_Control_and_Encrypted_Tunnel_DMZ_2026.md`](./13_Firewall_Policies_Access_Control_and_Encrypted_Tunnel_DMZ_2026.md)