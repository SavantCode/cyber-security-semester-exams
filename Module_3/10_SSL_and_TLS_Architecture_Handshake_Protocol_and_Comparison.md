# Topic 10: Secure Socket Layer (SSL) & Transport Layer Security (TLS)

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definitions

*(Directly asked in RGPV April 2024 Q.3c, April 2023 Q.6a, April 2022 Q.6a, and April 2019 Q.6)*

### A. Secure Socket Layer (SSL)
> **Secure Socket Layer (SSL)** is a cryptographic security protocol originally developed by **Netscape in 1994** (SSL v2.0 and SSL v3.0) to provide **Confidentiality**, **Message Integrity**, and **Server/Client Authentication** between web browsers and web servers over TCP/IP networks.

### B. Transport Layer Security (TLS)
> **Transport Layer Security (TLS)** is the standardized, more secure **IETF successor to SSL** (first published as **TLS 1.0 in RFC 2246 in 1999**, followed by TLS 1.1, **TLS 1.2**, and **TLS 1.3**). All modern **`https://`** websites today actually use **TLS**, even though people still colloquially call them "SSL certificates."

---

## 2. Why Is It Called "Transport Layer Security"?

*(Directly asked in RGPV April 2023 Q.6a: "What is the importance of transport level security? Why is it called Transport Layer Security?")*

### Why It Is Called Transport Layer Security:
1. **Architectural Position in the TCP/IP Stack**: TLS sits **directly on top of the Transport Layer (TCP)** and **just below the Application Layer** (HTTP, SMTP, IMAP, FTP).
2. **Secures the Transport Socket Pipe**: Instead of modifying every single application protocol one by one, TLS wraps the underlying **TCP transport byte-stream socket** in encryption and authentication.
3. Any Application Layer protocol can simply plug into the **TLS Socket** instead of a raw TCP Socket (for example: `HTTP + TLS = HTTPS` on Port 443; `SMTP + TLS = SMTPS` on Port 465; `FTP + TLS = FTPS`).

---

## 3. SSL / TLS Two-Layer Protocol Stack Architecture

*(Always draw this Protocol Stack diagram in any SSL/TLS question!)*

```
+-------------------------------------------------------------------+
|                   APPLICATION LAYER PROTOCOLS                     |
|              (HTTP, SMTP, IMAP, POP3, FTP, Telnet)                |
+-------------------+-----------------------+-----------------------+
|     SSL / TLS     |       SSL / TLS       |       SSL / TLS       |  <-- Upper Layer
|     Handshake     |  Change Cipher Spec   |        Alert          |      (3 Management
|     Protocol      |       Protocol        |       Protocol        |       Protocols)
+-------------------+-----------------------+-----------------------+
|                 SSL / TLS RECORD PROTOCOL                         |  <-- Lower Layer
|    (Fragmentation -> Compression -> MAC -> Symmetric Encryption)  |
+-------------------------------------------------------------------+
|                 TRANSPORT LAYER (TCP — Reliable)                  |
+-------------------------------------------------------------------+
|                     NETWORK LAYER (IP)                            |
+-------------------------------------------------------------------+
```

### Detailed Explanation of the 4 Core Protocols in SSL/TLS:

#### 1. SSL/TLS Record Protocol (Lower Layer — Data Plane)
Every byte of data (including handshake messages and HTTP application data) passes through the **Record Protocol**, which performs **4 sequential steps**:

```
Application Data
       |
       v
[ 1. Fragmentation ]  --> Breaks data into blocks of <= 16,384 bytes (2^14 bytes)
       |
       v
[ 2. Compression   ]  --> Optional lossless compression (Disabled in TLS 1.3 to stop CRIME attack)
       |
       v
[ 3. Add MAC / Tag ]  --> Computes HMAC / AEAD Integrity Tag using Shared MAC Secret + Sequence No.
       |
       v
[ 4. Encryption    ]  --> Encrypts Data + MAC using Symmetric Session Key (AES-128/256 or ChaCha20)
       |
       v
[ 5. Record Header ]  --> Prepends 5-Byte SSL/TLS Record Header (Content Type, Version, Length)
```

#### 2. SSL/TLS Handshake Protocol (Upper Layer)
- The most complex part of SSL/TLS. Before any application data is transmitted, the **Handshake Protocol** allows the Client and Server to:
  1. Agree on the **Protocol Version** (e.g., TLS 1.2 / TLS 1.3) and **Cipher Suite** (e.g., `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`).
  2. Authenticate each other using **X.509 Digital Certificates**.
  3. Exchange cryptographic parameters (via RSA or Ephemeral Diffie-Hellman) to generate shared **Symmetric Session Keys**.

#### 3. Change Cipher Spec Protocol (Upper Layer)
- Consists of a **single 1-byte message** (with value `1`).
- Its sole job is to signal the receiver: *"From the very next message onward, switch from the pending state to the newly negotiated Cipher Suite and Session Keys!"*

#### 4. Alert Protocol (Upper Layer)
- Conveys SSL/TLS-related warnings and fatal errors to the peer (2 bytes: Byte 1 = `Warning(1)` or `Fatal(2)`; Byte 2 = Alert Code such as `close_notify`, `unexpected_message`, `bad_record_mac`, `certificate_expired`, or `handshake_failure`).
- If the alert level is **Fatal**, both sides immediately terminate the connection and invalidate the session ID.

---

## 4. Complete 4-Phase SSL/TLS Handshake Diagram

*(Draw this 4-phase diagram for 7-mark SSL/TLS questions)*

```
  CLIENT (Web Browser)                                          SERVER (https://bank.com)
+-----------------------+                                     +-----------------------+
|                       | --- 1. ClientHello ---------------> |                       |
| PHASE 1:              |     (Version, ClientRandom R_C,     |                       |
| Establish Security    |      Session ID, CipherSuites)      |                       |
| Capabilities          | <-- 2. ServerHello ---------------- |                       |
|                       |     (Chosen Version, ServerRandom   |                       |
|                       |      R_S, Chosen CipherSuite)       |                       |
+-----------------------+-------------------------------------+-----------------------+
|                       | <-- 3. Certificate ---------------- |                       |
| PHASE 2:              |     (Server's X.509 Cert with PU_S) |                       |
| Server Authentication | <-- 4. [ServerKeyExchange] (if DH)  |                       |
| & Key Exchange        | <-- 5. [CertificateRequest]         |                       |
|                       | <-- 6. ServerHelloDone ------------ |                       |
+-----------------------+-------------------------------------+-----------------------+
|                       | --- 7. [Client Certificate] ------> |                       |
| PHASE 3:              | --- 8. ClientKeyExchange ---------> |                       |
| Client Authentication |     (Pre-Master Secret encrypted    |                       |
| & Key Exchange        |      with PU_S, or Client DH value) |                       |
|                       | --- 9. [CertificateVerify] -------> |                       |
+-----------------------+-------------------------------------+-----------------------+
|                       | --- 10. ChangeCipherSpec ---------> | (Switches to new keys)|
| PHASE 4:              | --- 11. Finished -----------------> |                       |
| Finish & Activate     | <-- 12. ChangeCipherSpec ---------- | (Switches to new keys)|
| Encrypted Session     | <-- 13. Finished ------------------ |                       |
+-----------------------+=====================================+-----------------------+
|                       | <=== Encrypted HTTPS Application => |                       |
|                       |      Data (AES-GCM / ChaCha20)      |                       |
+-----------------------+-------------------------------------+-----------------------+
```

### How Keys Are Derived During the Handshake:
1. Both sides exchange two 32-byte random nonces: **`ClientRandom` ($R_C$)** and **`ServerRandom` ($R_S$)** in Phase 1.
2. In Phase 3, the Client sends a 48-byte **`Pre-Master Secret`** encrypted with the Server's Public Key $PU_S$ (or both sides compute it via Diffie-Hellman).
3. Both Client and Server feed $(\text{Pre-Master Secret} + R_C + R_S)$ into a Pseudorandom Function (PRF) to derive the 48-byte **`Master Secret`**, which is then expanded into **4 operational session keys**:
   - Client Write Encryption Key & Server Write Encryption Key
   - Client Write MAC Key & Server Write MAC Key

---

## 5. Comparison Table: SSL vs. TLS

| S.No. | Parameter | Secure Socket Layer (SSL) | Transport Layer Security (TLS) |
| :--- | :--- | :--- | :--- |
| **1.** | **Developed By** | **Netscape Communications** (1994–1996). | **IETF (Internet Engineering Task Force)** (1999–Present). |
| **2.** | **Versions** | SSL 1.0 (unreleased), SSL 2.0, **SSL 3.0**. | TLS 1.0, TLS 1.1, **TLS 1.2 (2008)**, **TLS 1.3 (2018)**. |
| **3.** | **Security Status** | **Deprecated & Broken** (Vulnerable to POODLE, DROWN, BEAST attacks). | **Current Global Security Standard** (TLS 1.2 and TLS 1.3 are secure). |
| **4.** | **Message Authentication** | Uses an older ad-hoc MAC construction. | Uses standard, mathematically proven **HMAC** (RFC 2104) or **AEAD**. |
| **5.** | **Encryption Ciphers** | Supported weak ciphers (RC4, DES, Export-grade 40-bit keys). | Uses modern **AES-GCM (128/256-bit)** and **ChaCha20-Poly1305**. |
| **6.** | **Handshake Speed** | Requires 2 full Round-Trip Times (2-RTT). | **TLS 1.3** completes the handshake in **1-RTT** (and supports **0-RTT** resumption). |
| **7.** | **Alert Messages** | Only 12 basic alert codes; unencrypted alerts. | Over 25 detailed alert codes; encrypted alerts in TLS 1.3. |
| **8.** | **Certificate Verification** | `CertificateVerify` hashes the Master Secret directly. | `CertificateVerify` hashes only the handshake messages exchanged so far. |

---

## 6. Advantages, Disadvantages & Applications

- **Advantages**:
  1. Built natively into every web browser, mobile OS, and web server in the world (zero client software installation needed).
  2. Combines the convenience of Asymmetric PKI (for authentication and key exchange) with the speed of Symmetric AES (for bulk data encryption).
- **Disadvantages**:
  1. Only protects TCP/QUIC application streams (unlike IPsec, which protects all IP packets including ICMP).
  2. Relies on external Certificate Authorities (CAs); users may ignore browser certificate warnings.
- **Applications**:
  1. **HTTPS Web Browsing & E-Commerce** (Port 443), **Secure Email (SMTPS / IMAPS)**, **REST APIs & Microservices**, and **SSL/TLS VPNs (OpenVPN)**.