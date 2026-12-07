# Topic 2: HTTP Protocol and Its Security Weaknesses

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **HTTP (Hypertext Transfer Protocol)** is an application-layer (OSI Layer 7), **stateless**, client-server request-response protocol founded by **Tim Berners-Lee** that forms the foundation of data communication on the World Wide Web over **TCP Port 80**.

### Easy Real-Life Analogy to Remember
Think of **HTTP** as sending a **Postcard** through the mail:
1. You write your message on an open postcard and mail it (**HTTP Request**).
2. The shopkeeper reads it and mails back another open postcard (**HTTP Response**).
3. **Why is it insecure?** Because anyone handling the postcard along the way (the postman, sorting clerk, or a thief) can **read everything written on it**, **erase and change the words**, or **send a fake postcard pretending to be the shopkeeper**!
- **HTTPS (HTTP over TLS)** puts that postcard inside an **armored, locked steel briefcase** before sending it.

---

## 2. Architecture & Working of HTTP (Request-Response Cycle)

HTTP works on a simple **Client-Server Request-Response Model**:
1. **Step 1 (TCP Handshake)**: The Web Browser (Client) opens a TCP connection to the Web Server on **Port 80**.
2. **Step 2 (HTTP Request)**: The Browser sends a plain-text **HTTP Request** containing:
   - **Request Line**: Method (`GET`, `POST`, `PUT`, `DELETE`), URL Path (`/login.php`), and HTTP Version (`HTTP/1.1`).
   - **Request Headers**: `Host`, `User-Agent`, `Accept`, `Cookie`.
   - **Optional Request Body**: Form data or JSON payload.
3. **Step 3 (HTTP Response)**: The Web Server processes the request and replies with an **HTTP Response** containing:
   - **Status Line**: HTTP Version + Status Code (`200 OK`, `301 Moved`, `403 Forbidden`, `404 Not Found`, `500 Server Error`).
   - **Response Headers**: `Content-Type`, `Set-Cookie`, `Server`.
   - **Response Body**: The requested HTML page, image, or JSON data.

### Block Diagram of HTTP Request-Response (And Attacker Interception)

```
+----------------+         1. HTTP Request (Plaintext over TCP Port 80)        +----------------+
|                |   "POST /login HTTP/1.1 | user=admin&pass=Secret123"        |                |
|   Web Client   | ----------------------------------------------------------> |   Web Server   |
|   (Browser)    |                                                             |  (Apache/Nginx)|
|                | <---------------------------------------------------------- |                |
+----------------+         2. HTTP Response (Plaintext HTML + Cookies)         +----------------+
                                "HTTP/1.1 200 OK | Set-Cookie: sid=9981"
                                              |
                                              | (Intercepts / Sniffs / Modifies
                                              v  Cleartext Packets on Wire!)
                                   +---------------------+
                                   | Attacker / Sniffer  |
                                   | (Wireshark / MITM)  |
                                   +---------------------+
```

---

## 3. Five Major Security Weaknesses in HTTP Protocol

*(Directly asked in RGPV April 2024 Q.5a, April 2023 Q.10iv, and April 2018 Q.10ii)*

Because original HTTP (`HTTP/1.0` and `HTTP/1.1`) was designed in the early 1990s purely for sharing public research documents, **security was not built into the protocol**. Its **5 core security weaknesses** are:

### 1. Cleartext Transmission (Lack of Confidentiality / Eavesdropping)
- **Weakness**: HTTP transmits every single byte—including **usernames, passwords, credit card numbers, personal messages, and session cookies**—in **unencrypted plain text** across the network.
- **Impact**: Any attacker on the same Wi-Fi network, LAN switch, ISP router, or public hotspot using a packet sniffer (like **Wireshark** or **tcpdump**) can read the victim's passwords and private data in real time.

### 2. Lack of Data Integrity (Vulnerable to Content Tampering / MITM)
- **Weakness**: HTTP provides **no cryptographic checksum, MAC, or digital signature** to verify whether the message sent by the server is the exact same message received by the browser.
- **Impact**: A **Man-in-the-Middle (MITM)** attacker can intercept an HTTP response in transit and inject malicious JavaScript (XSS), replace a legitimate software download `.exe` with **malware**, or alter bank account numbers on the page without the user knowing.

### 3. Lack of Server & Client Authentication (Vulnerable to Spoofing)
- **Weakness**: Plain HTTP has no built-in cryptographic certificate mechanism to prove the identity of the web server.
- **Impact**: Using **DNS Spoofing** or **ARP Poisoning**, an attacker can redirect a user typing `http://www.mybank.com` to a fake masqueraded server controlled by the hacker (**Phishing / Pharming**).

### 4. Statelessness Leading to Session Hijacking (Cookie Theft)
- **Weakness**: HTTP is a **stateless protocol**—each HTTP request is independent, and the server immediately forgets who the client is after sending the response.
- **Impact**: To remember logged-in users, web applications attach a **Session ID Cookie** to every HTTP request. Since HTTP sends this cookie in cleartext, an attacker can sniff the `Cookie: PHPSESSID=...` header and **hijack the user's logged-in account** without even needing their password (**Sidejacking / Session Hijacking**).

### 5. Vulnerability to HTTP Header Manipulation & DoS Attacks
- **Weakness**: HTTP headers (`Host`, `Referer`, `User-Agent`, `X-Forwarded-For`) are plain text strings controlled entirely by the client and trusted by poorly written servers.
- **Impact**:
  - **HTTP Response Splitting / CRLF Injection**: Injecting `\r\n` (Carriage Return + Line Feed) into headers to inject fake HTTP responses.
  - **Slowloris Denial of Service (DoS) Attack**: Opening hundreds of partial HTTP connections and sending headers extremely slowly to exhaust all web server threads.

---

## 4. How HTTPS (HTTP Secure) Solves HTTP Weaknesses

To fix all weaknesses of HTTP, **HTTPS** wraps HTTP inside an encrypted **SSL / TLS (Transport Layer Security)** tunnel over **TCP Port 443**:

```
   +-----------------------------------+
   |      HTTP Application Data        |  (Layer 7)
   +-----------------------------------+
   |   TLS / SSL Security Layer        |  <-- Adds Encryption (AES), Integrity (HMAC),
   |   (Confidentiality + Certs)       |      and Authentication (X.509 Certificate)
   +-----------------------------------+
   |          TCP (Port 443)           |  (Layer 4)
   +-----------------------------------+
```

### Comparison Table: HTTP vs. HTTPS

| S.No. | Feature | HTTP (Hypertext Transfer Protocol) | HTTPS (HTTP Secure) |
| :--- | :--- | :--- | :--- |
| **1.** | **Default TCP Port** | **Port 80** | **Port 443** |
| **2.** | **URL Prefix** | `http://` | `https://` (Displays Padlock icon in browser) |
| **3.** | **Data Encryption** | **None** (100% Cleartext). | **Encrypted** using TLS (AES-GCM / ChaCha20). |
| **4.** | **Data Integrity** | **None** (Packets can be modified in transit). | **Protected** by cryptographic MAC / AEAD tags. |
| **5.** | **Server Authentication** | **None** (Easy to spoof via DNS poisoning). | **Verified** via X.509 Digital Certificate signed by CA. |
| **6.** | **Vulnerability to Sniffing** | Extremely vulnerable (Wireshark sees passwords). | Immune to passive packet sniffing. |

---

## 5. Advantages & Disadvantages of HTTP

### Advantages of HTTP
1. **Simple & Human-Readable**: Plain-text headers (`GET /index.html`) are easy for developers to debug.
2. **Low CPU Overhead**: Because plain HTTP does not perform TLS handshakes or encryption, it uses minimal CPU/memory on microcontrollers.
3. **Stateless Scalability**: Because servers do not hold open state between requests, load balancers can distribute HTTP requests across thousands of servers easily.

### Disadvantages of HTTP
1. **Zero Built-in Security**: Lacks Confidentiality, Integrity, and Authentication.
2. **Unusable for Modern Commerce**: Cannot safely transmit login passwords, session cookies, or payment details without TLS (HTTPS).

---

## 6. Real-World Applications

1. **World Wide Web Browsing**: Fetching HTML pages, CSS stylesheets, JavaScript, and images.
2. **REST & GraphQL APIs**: Backend communication between mobile apps (Android/iOS) and cloud servers (over HTTPS).
3. **Video Streaming (HLS / DASH)**: Delivering chunked video streams on YouTube and Netflix over HTTP/2 and HTTP/3.