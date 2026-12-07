# PYQ 3: Explain Secure Socket Layer (SSL) and Transport Layer Security (TLS)

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exams**:
- **April 2024 — Q.3 (c) [7 Marks]**: *Write short notes on SSL and TSL (TLS).*
- **April 2022 — Q.6 (a) (i) & (ii) [5 Marks]**: *Write short notes on: (i) Secure Socket Layer (SSL) (ii) Transport Layer Security (TLS).*
- **April 2019 — Q.6 [14 Marks]**: *Explain Secure Socket Layer (SSL) and Transport Layer Security (TLS).*

---

## Complete Exam Answer

### 1. Definitions of SSL and TLS

#### A. Secure Socket Layer (SSL)
> **Secure Socket Layer (SSL)** is a cryptographic protocol developed by **Netscape in 1994** (versions SSL 2.0 and SSL 3.0) that sits between the **Transport Layer (TCP)** and the **Application Layer (HTTP, SMTP, FTP)** to provide **Confidentiality**, **Data Integrity**, and **Server/Client Authentication**.

#### B. Transport Layer Security (TLS)
> **Transport Layer Security (TLS)** is the standardized, stronger **IETF successor to SSL** (published in 1999 as TLS 1.0, and upgraded to **TLS 1.2** and **TLS 1.3**). TLS fixes the cryptographic vulnerabilities of SSL 3.0 and powers all modern **`https://`** websites on TCP Port 443.

---

### 2. SSL / TLS Two-Layer Protocol Stack Architecture

```
+-------------------------------------------------------------------+
|                   APPLICATION LAYER PROTOCOLS                     |
|              (HTTP, SMTP, IMAP, POP3, FTP, Telnet)                |
+-------------------+-----------------------+-----------------------+
|     SSL / TLS     |       SSL / TLS       |       SSL / TLS       |  <-- Upper Layer
|     Handshake     |  Change Cipher Spec   |        Alert          |      (3 Control
|     Protocol      |       Protocol        |       Protocol        |       Protocols)
+-------------------+-----------------------+-----------------------+
|                 SSL / TLS RECORD PROTOCOL                         |  <-- Lower Layer
|    (Fragmentation -> Compression -> MAC -> Symmetric Encryption)  |
+-------------------------------------------------------------------+
|                 TRANSPORT LAYER (TCP — Port 443)                  |
+-------------------------------------------------------------------+
|                     NETWORK LAYER (IP)                            |
+-------------------------------------------------------------------+
```

---

### 3. Explanation of the 4 Sub-Protocols in SSL/TLS

1. **SSL/TLS Record Protocol (Lower Layer)**:
   - Provides **Confidentiality** and **Message Integrity** to all upper-layer messages in 4 steps:
     1. **Fragmentation**: Breaks data into blocks of $\le 16,384\text{ bytes}$ ($2^{14}$ bytes).
     2. **Compression**: Optional lossless compression.
     3. **Add MAC (Message Authentication Code)**: Appends an HMAC/AEAD integrity tag computed with a shared MAC key and sequence number.
     4. **Symmetric Encryption**: Encrypts the data and MAC using **AES** or **ChaCha20** and prepends a 5-byte Record Header.
2. **SSL/TLS Handshake Protocol (Upper Layer)**:
   - Allows the Client and Server to negotiate the TLS version and Cipher Suite, verify the Server's **X.509 Digital Certificate**, and securely generate shared **Session Keys**.
3. **Change Cipher Spec Protocol (Upper Layer)**:
   - A single **1-byte message** that signals both endpoints to switch on encryption using the newly negotiated session keys.
4. **Alert Protocol (Upper Layer)**:
   - Transmits 2-byte **Warning** or **Fatal** error alerts (such as `bad_record_mac`, `certificate_expired`, `handshake_failure`).

---

### 4. The 4-Phase SSL/TLS Handshake Diagram

```
  CLIENT (Web Browser)                                          SERVER (Web Server)
+-----------------------+                                     +-----------------------+
| PHASE 1:              | --- 1. ClientHello ---------------> |                       |
| Capabilities          | <-- 2. ServerHello ---------------- |                       |
+-----------------------+-------------------------------------+-----------------------+
| PHASE 2:              | <-- 3. Server Certificate --------- |                       |
| Server Auth           | <-- 4. [ServerKeyExchange]          |                       |
| & Key Exchange        | <-- 5. ServerHelloDone ------------ |                       |
+-----------------------+-------------------------------------+-----------------------+
| PHASE 3:              | --- 6. ClientKeyExchange ---------> |                       |
| Client Key Exchange   |     (Pre-Master Secret / DH Value)  |                       |
+-----------------------+-------------------------------------+-----------------------+
| PHASE 4:              | --- 7. ChangeCipherSpec ----------> |                       |
| Finish & Activate     | --- 8. Finished ------------------> |                       |
| Encrypted Tunnel      | <-- 9. ChangeCipherSpec ----------- |                       |
|                       | <-- 10. Finished ------------------ |                       |
+-----------------------+=====================================+-----------------------+
```

---

### 5. Comparison Table: SSL vs. TLS

| S.No. | Parameter | Secure Socket Layer (SSL) | Transport Layer Security (TLS) |
| :--- | :--- | :--- | :--- |
| **1.** | **Created By** | Netscape (1994). | IETF Standard (1999–Present). |
| **2.** | **Versions** | SSL 2.0, SSL 3.0. | TLS 1.0, TLS 1.1, **TLS 1.2, TLS 1.3**. |
| **3.** | **MAC Algorithm** | Ad-hoc early MAC construction. | Standard **HMAC (SHA-256)** and **AEAD**. |
| **4.** | **Encryption Strength** | Supported weak RC4 and DES ciphers. | Uses strong **AES-GCM (128/256-bit)** and **ChaCha20**. |
| **5.** | **Security Status** | Deprecated (vulnerable to POODLE attack). | Secure and mandatory for all modern HTTPS web traffic. |

---

### 6. Advantages, Disadvantages & Applications
- **Advantages**: Secures web traffic end-to-end against packet sniffing and Man-in-the-Middle attacks; built into every browser.
- **Disadvantages**: Initial handshake adds 1–2 round trips of latency; relies on external Certificate Authorities (CAs).
- **Applications**: **HTTPS e-commerce & net-banking**, **SMTPS/IMAPS email**, and **REST APIs**.