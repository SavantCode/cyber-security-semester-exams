# Topic 6: Kerberos Authentication Protocol — Requirements, Entities & 6-Step Working

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **Kerberos** is a centralized, symmetric-key network authentication protocol developed at **MIT (Project Athena)** that uses a trusted third-party **Key Distribution Center (KDC)** and encrypted **Tickets** to provide **Mutual Authentication** and **Single Sign-On (SSO)** for client/server applications over an insecure network.

- **Why is it named "Kerberos"?**
  - Named after **Cerberus (Kerberos)**, the giant **three-headed watchdog** from Greek mythology that guarded the gates of Hades—representing the **3 entities** involved in the protocol (**Client**, **KDC [AS + TGS]**, and **Application Server**).

---

## 2. Why Do We Need Kerberos? & Where Is It Used?

*(Directly asked in RGPV April 2023 Q.5b: "Where is Kerberos authentication used? Why do we need Kerberos authentication?")*

### A. Why We Need Kerberos (4 Key Reasons)
1. **Never Sends Passwords Over the Network**: Even if hackers sniff the LAN/Wi-Fi with Wireshark, no plaintext password is ever transmitted over the wire.
2. **Provides True Single Sign-On (SSO)**: A user logs in **only once** in the morning, gets a **Ticket-Granting Ticket (TGT)**, and seamlessly accesses file servers, print servers, email, and databases all day without re-entering their password.
3. **Provides Mutual Authentication**: Proves the client's identity to the server AND the server's identity to the client.
4. **Solves the $N \times M$ Key Management Problem**: Application servers do not need to store user passwords; each server only shares **one secret key** with the central KDC.

### B. Where Kerberos Is Used in Real Life
1. **Microsoft Windows Active Directory Domains**: Default authentication protocol in all Windows Server corporate networks since Windows 2000.
2. **Linux / UNIX / macOS Enterprise Environments**: Used for authenticating SSH, NFS (Network File System), and PAM logins.
3. **Big Data & Cloud Clusters**: Used to secure **Apache Hadoop**, **Kafka**, and enterprise intranet web apps (SPNEGO).

---

## 3. The Four Requirements Defined by Kerberos

*(Directly asked in RGPV April 2019 Q.5b: "What four requirements were defined by Kerberos?")*

In its official MIT design specification, Kerberos defined **4 core requirements**:
1. **Secure**: A network eavesdropper should not be able to obtain the necessary information to impersonate another user. Kerberos must be strong enough that a potential opponent does not find it to be the weakest link.
2. **Reliable**: For all services that rely on Kerberos for access control, lack of availability of the Kerberos service means lack of availability of the supported services. Hence, Kerberos must be highly reliable and support a distributed server architecture with backup servers.
3. **Transparent**: Ideally, the user should not be aware that authentication is taking place beyond the requirement to enter a password **once** at the beginning of a session (**Single Sign-On**).
4. **Scalable**: The system must be capable of supporting huge numbers of clients and servers using a modular, distributed architecture (Kerberos Realms).

---

## 4. The Three Core Server Entities in Kerberos

Inside the Kerberos **Key Distribution Center (KDC)**, there are two logical servers, plus the target Application Server:
1. **Authentication Server (AS)**:
   - Verifies the user's initial login identity and issues a temporary **Ticket-Granting Ticket (TGT)**.
2. **Ticket-Granting Server (TGS)**:
   - Accepts a valid TGT from the client and issues specific **Service Tickets** for requested application servers (File server, Mail server, etc.).
3. **Application Server ($V$ — Verifier / Service Server)**:
   - The actual target server (e.g., File Server or Print Server) that provides the service to the client after verifying the Service Ticket.

---

## 5. Complete 6-Step Working Diagram of Kerberos

*(Draw this 6-step diagram in every Kerberos exam question to score full 7/7 marks!)*

```
                  +---------------------------------------------------+
                  |           KEY DISTRIBUTION CENTER (KDC)           |
                  |  +-----------------------+  +------------------+  |
                  |  | Authentication Server |  | Ticket-Granting  |  |
                  |  |         (AS)          |  |   Server (TGS)   |  |
                  |  +-----------------------+  +------------------+  |
                  +---------------------------------------------------+
                         ^        |                   ^        |
    1. Request TGT       |        | 2. Returns TGT    |        | 4. Returns Service
    (ID_C, ID_TGS, TS1)  |        | + Session Key     |        |    Ticket (Ticket_V)
                         |        |   K_C,TGS         |        |    + Key K_C,V
                         |        v                   |        v
                  +-----------------------------------+        |
                  |                                   | -------+
                  |        CLIENT WORKSTATION         |   3. Request Service Ticket
                  |              (User C)             |   (ID_V, Ticket_TGT, Auth_C)
                  +-----------------------------------+
                            |               ^
                            |               |
       5. Present Ticket_V  |               |  6. Server Mutual Auth
          + Authenticator   |               |     Returns E(K_C,V, [TS_2 + 1])
                            v               |
                  +-----------------------------------+
                  |      APPLICATION SERVER (V)       |
                  |   (File / Print / Mail Server)    |
                  +-----------------------------------+
```

---

## 6. Step-by-Step Explanation of the 6 Kerberos Messages

### Phase 1: Getting the Ticket-Granting Ticket (Once per Login Session)

1. **Step 1 — Client $\to$ AS (Request for TGT)**:
   - The user sits at Client workstation $C$ and types their username and password.
   - Client $C$ sends a message to the **Authentication Server (AS)** containing Client's ID ($\text{ID}_C$), the ID of the TGS ($\text{ID}_{\text{TGS}}$), and current timestamp $TS_1$:
     $$C \to \text{AS}: \quad \text{ID}_C \parallel \text{ID}_{\text{TGS}} \parallel TS_1$$

2. **Step 2 — AS $\to$ Client (AS Returns TGT + Session Key $K_{C,\text{TGS}}$)**:
   - The AS looks up the user in its database, derives the user's secret key $K_C$ from the user's password hash, and sends back a message encrypted with **$K_C$** containing:
     - A fresh **Session Key ($K_{C,\text{TGS}}$)** for talking to the TGS.
     - The **Ticket-Granting Ticket ($\text{Ticket}_{\text{TGS}}$)**, which is encrypted with the TGS's secret key ($K_{\text{TGS}}$) so the client cannot tamper with it:
       $$\text{AS} \to C: \quad E_{K_C}\left[ K_{C,\text{TGS}} \parallel \text{ID}_{\text{TGS}} \parallel TS_2 \parallel \text{Lifetime}_2 \parallel \text{Ticket}_{\text{TGS}} \right]$$
       $$\text{where } \text{Ticket}_{\text{TGS}} = E_{K_{\text{TGS}}}\left[ K_{C,\text{TGS}} \parallel \text{ID}_C \parallel \text{AD}_C \parallel \text{ID}_{\text{TGS}} \parallel TS_2 \parallel \text{Lifetime}_2 \right]$$
   - The client workstation uses the user's typed password to derive $K_C$, decrypts the message, saves $K_{C,\text{TGS}}$ and $\text{Ticket}_{\text{TGS}}$ in memory, and **immediately erases the user's password from RAM**!

---

### Phase 2: Getting a Service-Granting Ticket (Once per Service Type)

3. **Step 3 — Client $\to$ TGS (Request for Service Ticket)**:
   - When the user wants to access Application Server $V$ (e.g., File Server), Client $C$ sends to the **TGS**:
     - The ID of Server $V$ ($\text{ID}_V$),
     - The $\text{Ticket}_{\text{TGS}}$ obtained in Step 2, and
     - A fresh **Authenticator ($\text{Auth}_C = E_{K_{C,\text{TGS}}}[\text{ID}_C \parallel \text{AD}_C \parallel TS_3]$)** proving the client knows the session key $K_{C,\text{TGS}}$:
       $$C \to \text{TGS}: \quad \text{ID}_V \parallel \text{Ticket}_{\text{TGS}} \parallel \text{Auth}_C$$

4. **Step 4 — TGS $\to$ Client (TGS Returns Service Ticket $\text{Ticket}_V$ + Key $K_{C,V}$)**:
   - The TGS decrypts $\text{Ticket}_{\text{TGS}}$ using $K_{\text{TGS}}$, extracts $K_{C,\text{TGS}}$, and uses it to verify the Authenticator $\text{Auth}_C$.
   - The TGS then generates a fresh **Client-Server Session Key ($K_{C,V}$)** and a **Service Ticket ($\text{Ticket}_V$)** encrypted with Server $V$'s secret key ($K_V$):
     $$\text{TGS} \to C: \quad E_{K_{C,\text{TGS}}}\left[ K_{C,V} \parallel \text{ID}_V \parallel TS_4 \parallel \text{Ticket}_V \right]$$
     $$\text{where } \text{Ticket}_V = E_{K_V}\left[ K_{C,V} \parallel \text{ID}_C \parallel \text{AD}_C \parallel \text{ID}_V \parallel TS_4 \parallel \text{Lifetime}_4 \right]$$

---

### Phase 3: Client-Server AuthenticationExchange (Accessing the Service)

5. **Step 5 — Client $\to$ Server $V$ (Presenting Service Ticket)**:
   - Client $C$ sends the Service Ticket $\text{Ticket}_V$ and a new Authenticator ($\text{Auth}'_C = E_{K_{C,V}}[\text{ID}_C \parallel \text{AD}_C \parallel TS_5]$) to Application Server $V$:
     $$C \to V: \quad \text{Ticket}_V \parallel \text{Auth}'_C$$

6. **Step 6 — Server $V \to$ Client (Mutual Authentication Confirmation)**:
   - Server $V$ decrypts $\text{Ticket}_V$ using its own key $K_V$, gets the session key $K_{C,V}$, and decrypts $\text{Auth}'_C$ to verify the client.
   - To prove its own identity back to the client (**Mutual Authentication**), Server $V$ increments the timestamp ($TS_5 + 1$), encrypts it with $K_{C,V}$, and sends it to Client $C$:
     $$V \to C: \quad E_{K_{C,V}}\left[ TS_5 + 1 \right]$$

---

## 7. Advantages & Disadvantages of Kerberos

- **Advantages**:
  1. Passwords never cross the network; immune to passive packet sniffing.
  2. Seamless **Single Sign-On (SSO)** user experience and **Mutual Authentication**.
  3. Tickets are cached and reusable until their lifetime expires (typically 8–10 hours).
- **Disadvantages**:
  1. **Single Point of Failure**: If the KDC goes down and no replica KDC is online, no new logins or tickets can be issued.
  2. **Strict Clock Synchronization Required**: All clients and servers must have clocks synchronized within ~5 minutes (via NTP) to prevent replay attacks on timestamps.
  3. Vulnerable to **Pass-the-Ticket / Golden Ticket Attacks** if an attacker compromises the KDC's `krbtgt` hash.