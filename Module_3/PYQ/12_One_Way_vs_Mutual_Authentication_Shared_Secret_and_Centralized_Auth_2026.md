# PYQ 12: Explain One-Way vs. Mutual Authentication, Password vs. Shared Secret Authentication, Centralized Authentication & Eavesdropping

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Exam Status**: **High-Probability 2026 Exam Question (Covers All Core Authentication Syllabus Items in Module 3)**

---

## Complete Exam Answer

### 1. One-Way Authentication vs. Mutual Authentication

#### A. One-Way Authentication
- **Definition**: Only **one party** proves its identity to the other party.
- *Example*: Standard HTTPS web browsing where the web server proves its identity to the browser using an SSL certificate, while the client remains anonymous.

#### B. Mutual (Two-Way) Authentication
- **Definition**: **Both communicating parties** (Client $A$ and Server $B$) cryptographically verify each other's identity before exchanging data.
- **Working via Challenge-Response Nonces ($R_A, R_B$)**:
  1. Client $A$ sends a random challenge nonce $R_A$ to Server $B$.
  2. Server $B$ encrypts/signs $R_A$ (proving $B$'s identity to $A$) and sends its own random challenge nonce $R_B$ to $A$.
  3. Client $A$ encrypts/signs $R_B$ (proving $A$'s identity to $B$).

```
+----------+                                             +----------+
| Client A | <======= 1. Challenge Nonce (R_B) ========= | Server B |
|          | ======== 2. Resp(R_B) + Nonce(R_A) =======> | (Verifies|
|(Verifies | <======= 3. Resp(R_A) ===================== |  Client) |
| Server)  |                                             +----------+
+----------+
```

| Parameter | One-Way Authentication | Mutual Authentication |
| :--- | :--- | :--- |
| **Parties Verified** | Only 1 party (Client OR Server). | Both parties (Client AND Server). |
| **Rogue Server Protection** | Vulnerable if only client authenticates. | **Immune** to rogue server spoofing. |
| **Examples** | Basic password login, standard HTTPS. | **Kerberos**, **IPsec IKE**, **Mutual TLS (mTLS)**. |

---

### 2. Password-Based vs. Shared Secret-Based Authentication

#### A. Password-Based Authentication
- The user proves identity by supplying a human-memorized secret password.
- **Security Rule**: Servers must **never** store cleartext passwords; they must store **Salted Hashes**:
  $$\text{Stored Value} = \text{Hash}(\text{Password} \parallel \text{Random Salt})$$
  Adding a unique random **Salt** defeats pre-computed **Rainbow Table Attacks**.

#### B. Shared Secret-Based (Symmetric) Authentication
- Both Client $A$ and Server $B$ possess a high-entropy symmetric secret key **$K_{AB}$**.
- Instead of sending the key over the network, Server $B$ sends a random challenge nonce **$R_B$**, and Client $A$ replies with **$E_{K_{AB}}(R_B)$** or **$\text{HMAC}_{K_{AB}}(R_B)$**.

---

### 3. Authentication and Key Agreement (AKA) & Centralized Authentication

#### A. Authentication and Key Agreement (AKA)
- A protocol that performs **Mutual Authentication** and simultaneously establishes a fresh, temporary **Symmetric Session Key ($K_S$)** so all subsequent packets in that session are encrypted and integrity-protected.

#### B. Centralized Authentication
- Instead of storing user passwords separately on 50 different application servers, a **Centralized Authentication Server** (**Kerberos KDC**, **RADIUS**, **TACACS+**, or **Active Directory / LDAP**) authenticates users centrally and issues temporary session tickets/tokens (**Single Sign-On — SSO**).

```
+----------+    1. Authenticate Once    +----------------------------------+
| User PC  | -------------------------> | Centralized Auth Server (KDC/AD) |
+----------+ <------------------------- +----------------------------------+
     |          2. Session Ticket / Token
     +------- 3. Access Mail / File / DB Servers seamlessly (SSO) --------->
```

---

### 4. Eavesdropping & Countermeasures
- **Definition**: Passive interception of network packets to steal cleartext passwords or capture challenge-response hashes for offline dictionary cracking.
- **Countermeasures**:
  1. Never send cleartext passwords; wrap logins inside **TLS / IPsec encrypted tunnels**.
  2. Use **Nonces / Timestamps** to prevent **Replay Attacks** of captured packets.