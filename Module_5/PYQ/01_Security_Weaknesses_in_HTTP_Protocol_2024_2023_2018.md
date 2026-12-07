# PYQ 1: What Are the Security Weaknesses in HTTP Protocol? (And Short Note on HTTP)

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exams**:
- **April 2024 — Q.5 (a) [7 Marks]**: *What are the security weaknesses in HTTP protocol?*
- **April 2023 — Q.10 (iv) [3.5 Marks]**: *Write short note on: HTTP.*
- **April 2018 — Q.10 (ii) [3.5 Marks]**: *Write short note on: HTTP.*

---

## Complete Exam Answer

### 1. Definition of HTTP
> **HTTP (Hypertext Transfer Protocol)** is an application-layer (OSI Layer 7), **stateless**, client-server request-response protocol that operates over **TCP Port 80** to transfer hypertext documents (HTML, images, scripts, APIs) across the World Wide Web.
- In HTTP, a **Web Browser (Client)** sends an HTTP Request (`GET`, `POST`, `PUT`, `DELETE`) and the **Web Server** returns an HTTP Response (`200 OK`, `404 Not Found`) along with the webpage content.

---

### 2. Block Diagram of HTTP Communication & Security Vulnerability

```
+----------------+         1. HTTP Request (Plaintext over TCP Port 80)        +----------------+
|                |   "POST /login HTTP/1.1 | user=rahul&pass=Secret123"        |                |
|   Web Client   | ----------------------------------------------------------> |   Web Server   |
|   (Browser)    |                                                             |  (Port 80)     |
|                | <---------------------------------------------------------- |                |
+----------------+         2. HTTP Response (Plaintext HTML + Cookies)         +----------------+
                                "HTTP/1.1 200 OK | Set-Cookie: sid=9981"
                                              |
                                              | (Intercepts, Reads & Alters
                                              v  Unencrypted Packets on Wire!)
                                   +---------------------+
                                   | Attacker / Sniffer  |
                                   | (Wireshark / MITM)  |
                                   +---------------------+
```

---

### 3. Five Major Security Weaknesses in HTTP Protocol

Because standard HTTP was designed purely for fast document retrieval without built-in cryptographic security, it suffers from **5 major security weaknesses**:

#### 1. Cleartext Data Transmission (No Confidentiality)
- **Weakness**: HTTP transmits all headers, URLs, form submissions, **login passwords, credit card numbers, and session cookies in 100% unencrypted plain text**.
- **Risk**: Any passive attacker on the same Wi-Fi hotspot, LAN switch, or ISP router running a packet sniffer (like **Wireshark**) can read confidential passwords and personal messages directly off the wire (**Eavesdropping**).

#### 2. Lack of Message Integrity (Vulnerable to Tampering)
- **Weakness**: HTTP does not attach any cryptographic hash, MAC, or digital signature to verify whether data was modified in transit.
- **Risk**: A **Man-in-the-Middle (MITM)** attacker sitting between the client and server can silently modify HTTP responses—such as injecting malicious JavaScript (`<script>`), replacing a bank account number, or injecting malware into a file download—without the browser detecting any tampering.

#### 3. Lack of Server Authentication (Vulnerable to Phishing & DNS Spoofing)
- **Weakness**: Plain HTTP has no digital certificate mechanism to verify that the server at the other end is genuinely who it claims to be.
- **Risk**: Using **DNS Cache Poisoning** or **ARP Spoofing**, an attacker can redirect users visiting `http://mybank.com` to a fake masqueraded server controlled by the attacker.

#### 4. Statelessness Leading to Session Hijacking (Cookie Theft)
- **Weakness**: HTTP is a **stateless protocol** (it forgets the user after every request). To keep users logged in, websites attach a **Session Cookie (`Cookie: session_id=...`)** to every HTTP request.
- **Risk**: Because this cookie travels in cleartext over HTTP, an attacker can sniff the session cookie and replay it to **hijack the victim's logged-in account** without knowing their password.

#### 5. Vulnerability to HTTP Header Manipulation & Denial of Service (DoS)
- **Weakness**: Plain-text HTTP headers (`Host`, `Referer`, `User-Agent`) can be forged or injected with Carriage Return/Line Feed (`\r\n`) characters (**HTTP Response Splitting**).
- **Risk**: Attackers can also launch **Slowloris DoS attacks** by sending partial HTTP headers very slowly to tie up all web server connection threads.

---

### 4. How HTTPS (HTTP over TLS) Fixes HTTP Weaknesses

To overcome all security weaknesses of HTTP, modern websites use **HTTPS (HTTP Secure)** over **TCP Port 443**, which encapsulates HTTP inside an encrypted **TLS (Transport Layer Security)** tunnel:

| Security Weakness in HTTP (Port 80) | How HTTPS (Port 443) Fixes It |
| :--- | :--- |
| **1. Cleartext Eavesdropping** | Encrypts all traffic using symmetric ciphers (**AES-GCM / ChaCha20**). |
| **2. Packet Tampering in Transit** | Protects every record with a cryptographic **MAC / AEAD Integrity Tag**. |
| **3. Server Impersonation / Spoofing** | Authenticates the server using an **X.509 Digital Certificate** signed by a trusted CA. |
| **4. Cleartext Cookie Sniffing** | Encrypts all HTTP headers + enforces the `Secure` cookie flag and **HSTS**. |

---

### 5. Advantages, Disadvantages & Applications of HTTP
- **Advantages**: Simple human-readable text format, fast stateless architecture, low CPU overhead.
- **Disadvantages**: Completely insecure for transmitting passwords, financial data, or private sessions unless upgraded to HTTPS.
- **Applications**: Loading web pages, RESTful APIs, and multimedia streaming across the World Wide Web.