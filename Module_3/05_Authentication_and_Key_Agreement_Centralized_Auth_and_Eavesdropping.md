# Topic 5: Authentication and Key Agreement (AKA), Centralized Authentication & Eavesdropping

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Part A: Authentication and Key Agreement (AKA)

### 1. Simple Definition
> **Authentication and Key Agreement (AKA)** is a combined cryptographic protocol that performs **two critical tasks at the exact same time** during connection setup:
> 1. **Mutual Entity Authentication**: Verifies the identities of both Client $A$ and Server $B$.
> 2. **Session Key Agreement**: Establishes a fresh, temporary **Symmetric Session Key ($K_S$)** known only to $A$ and $B$ for encrypting and authenticating all subsequent data packets in that session.

---

### 2. Why Authentication Alone Is Useless Without Key Agreement!

Imagine Alice completes a 3-step authentication handshake with Server Bob, and then sends her subsequent commands in **unencrypted cleartext** over the same TCP connection:
- An attacker sitting on the network simply waits until Alice finishes Step 3 ("Login Successful"), **hijacks the TCP connection**, and injects malicious commands!
- Therefore, every real-world authentication protocol (**Kerberos, TLS, IPsec IKE, 4G/5G LTE AKA**) binds authentication directly to a fresh **Session Key ($K_S$)**.

### 3. Diagram of Authentication and Key Agreement (AKA)

```
  CLIENT ALICE                                                 SERVER BOB
+------------------------+                                  +------------------------+
| Long-Term Credential   | <=== Phase 1: Mutual Auth =====> | Long-Term Credential   |
| (Private Key / Master  |      & Key Agreement (AKA)       | (Cert / Master Key)    |
|  Key / SIM Key)        |                                  |                        |
+------------------------+                                  +------------------------+
            |                                                           |
            v                                                           v
+------------------------+                                  +------------------------+
| Derives Fresh Ephemeral| <=== Phase 2: High-Speed ======> | Derives Same Ephemeral |
| Session Key (K_S)      |      Encrypted Session Traffic   | Session Key (K_S)      |
|                        |      Using AES-GCM(K_S, Data)    |                        |
+------------------------+                                  +------------------------+
```

### 4. Three Benefits of Using a Fresh Session Key ($K_S$)
1. **Protects Long-Term Master Keys**: The long-term key (or RSA key pair) is used only once during the initial handshake, minimizing exposure to cryptanalysis.
2. **High Speed**: Asymmetric authentication (RSA/ECDSA) is slow, whereas the agreed symmetric Session Key $K_S$ encrypts gigabytes of session data at high speed using AES.
3. **Perfect Forward Secrecy (PFS)**: When Ephemeral Diffie-Hellman (DHE/ECDHE) is used for Key Agreement, even if the server's long-term private key is stolen years later, past recorded sessions cannot be decrypted because $K_S$ is destroyed as soon as the session ends.

---

## 2. Part B: Centralized Authentication

### 1. Why Decentralized Authentication Fails in Enterprises
In a large company or university with **1,000 users** and **50 different servers** (Email server, File server, Database server, Print server, Payroll server):
- **Decentralized Approach**: Every user must maintain 50 separate accounts and passwords across 50 servers ($1000 \times 50 = 50,000$ password entries!). If an employee leaves the company, the admin must manually delete their account from all 50 servers.
- **Solution — Centralized Authentication**: All user identities and credentials are stored and verified by **one central trusted authentication server**.

---

### 2. Architecture Diagram of Centralized Authentication

```
                                +-----------------------------------+
                                | CENTRALIZED AUTHENTICATION SERVER |
                                | (Kerberos KDC / RADIUS / LDAP AD) |
                                | - Single Central User Database    |
                                | - Issues Session Tickets / Tokens |
                                +-----------------------------------+
                                           ^              ^
                        1. Authenticate    |              |  2. Verify User / Ticket
                           Once (SSO)      |              |
                                           v              v
                                +------------+          +--------------------+
                                |  User PC   | -------> | Application Server |
                                | (Client A) | 3. Access| (File / Mail / DB) |
                                +------------+          +--------------------+
```

---

### 3. Major Centralized Authentication Protocols
1. **Key Distribution Center (KDC) & Kerberos**:
   - A trusted central server that shares a unique master key with every registered user and service, issuing temporary encrypted **Tickets** and **Session Keys** (**Single Sign-On — SSO**).
2. **RADIUS (Remote Authentication Dial-In User Service)**:
   - Client-server protocol (UDP Ports 1812/1813) used by Wi-Fi Access Points, VPN concentrators, and ISPs to authenticate users against a central database (**AAA: Authentication, Authorization, and Accounting**).
3. **TACACS+ (Terminal Access Controller Access-Control System Plus)**:
   - Cisco-developed AAA protocol over **TCP Port 49** that encrypts the **entire packet body** (unlike RADIUS, which only encrypts the password attribute).
4. **LDAP / Microsoft Active Directory & SAML / OAuth 2.0 (OIDC)**:
   - Modern enterprise directory and web Single Sign-On (SSO) standards ("Sign in with Google/Microsoft").

---

## 3. Part C: Eavesdropping in Authentication Protocols

### 1. Simple Definition
> **Eavesdropping** (also called **Passive Wiretapping** or **Packet Sniffing**) is a passive network attack in which an unauthorized third party silently intercepts and records authentication traffic passing over a wired or wireless network.

### 2. Two Ways Eavesdroppers Attack Authentication
1. **Direct Credential Capture (Against Cleartext Protocols)**:
   - If a protocol (like Telnet, FTP, or HTTP) transmits the password in cleartext, the eavesdropper directly reads the password.
2. **Offline Dictionary Cracking (Against Challenge-Response Protocols)**:
   - Even if the password is not sent in cleartext—for example, the server sends a random challenge $R$ and the client replies with $\text{Hash}(\text{Password} \parallel R)$—an eavesdropper records both $R$ and the response!
   - The eavesdropper then goes home and tests millions of candidate passwords offline until $\text{Hash}(\text{Guess} \parallel R)$ matches the captured packet.

### 3. How to Defeat Eavesdropping During Authentication
1. **Establish an Encrypted Tunnel First (TLS / IPSec)**: Wrap the entire authentication exchange inside an encrypted Diffie-Hellman tunnel so the eavesdropper cannot see the challenge or response.
2. **Zero-Knowledge / PAKE Protocols (SRP — Secure Remote Password)** or **Kerberos Pre-Authentication**.
3. **Use High-Entropy Cryptographic Keys (Certificates / Smart Cards)** instead of weak human-chosen passwords that can be guessed offline.