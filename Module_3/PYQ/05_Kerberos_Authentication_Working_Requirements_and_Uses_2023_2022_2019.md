# PYQ 5: Kerberos Authentication — Meaning, 4 Requirements, Uses & 6-Step Working Principle

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exams**:
- **April 2023 — Q.5 (b) [7 Marks]**: *Where is Kerberos authentication used? Why do we need Kerberos authentication?*
- **April 2022 — Q.5 (a) [7 Marks]**: *What are Kerberos? Write the working principle of Kerberos?*
- **April 2022 — Q.6 (a) (iii) [2.5 Marks]**: *Write short note on: Kerberos.*
- **April 2019 — Q.5 (b) [7 Marks]**: *What four requirements were defined by Kerberos?*

---

## Complete Exam Answer

### 1. What Is Kerberos?
> **Kerberos** is a centralized, symmetric-key network authentication protocol developed at **MIT (Project Athena)** that uses a trusted third-party **Key Distribution Center (KDC)** and encrypted **Tickets** to provide **Mutual Authentication** and **Single Sign-On (SSO)** for client/server applications over an insecure network.

---

### 2. Why Do We Need Kerberos & Where Is It Used?

#### A. Why We Need Kerberos
1. **No Cleartext Passwords on the Network**: Passwords are never transmitted over the network, defeating packet sniffers.
2. **Single Sign-On (SSO)**: A user enters their password **only once** at login to get a Ticket-Granting Ticket (TGT), which automatically unlocks file, print, and mail servers all day.
3. **Mutual Authentication**: Both the client and the server verify each other's identity.
4. **Centralized Key Management**: Application servers do not store user passwords; each server only shares one secret key with the KDC.

#### B. Where Kerberos Is Used
1. **Microsoft Windows Active Directory Domains** (Default enterprise authentication protocol).
2. **Linux / UNIX / macOS Enterprise SSO, SSH, and NFS**.
3. **Apache Hadoop & Big Data Clusters**.

---

### 3. The Four Requirements Defined by Kerberos (April 2019 Q.5b)
1. **Secure**: An eavesdropper must not be able to capture information to impersonate another user; Kerberos never sends passwords in cleartext.
2. **Reliable**: Since all network services depend on Kerberos for access control, Kerberos supports a distributed architecture with backup replica servers for high availability.
3. **Transparent**: The user is not inconvenienced by repeated logins; authentication happens transparently after a single initial password login (**Single Sign-On**).
4. **Scalable**: Modular enough to support thousands of clients and application servers across multiple administrative **Realms**.

---

### 4. Working Principle of Kerberos (3 Entities & 6-Step Ticket Exchange)

Kerberos relies on **3 core server entities**:
1. **Authentication Server (AS)**: Verifies initial user login and issues a **Ticket-Granting Ticket (TGT)**.
2. **Ticket-Granting Server (TGS)**: Accepts a valid TGT and issues specific **Service Tickets ($\text{Ticket}_V$)**.
3. **Application Server ($V$)**: Provides the requested service (File/Mail/Print) after verifying the Service Ticket.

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
                  |        CLIENT WORKSTATION         | -------+
                  |              (User C)             |   3. Request Service Ticket
                  +-----------------------------------+   (ID_V, Ticket_TGT, Auth_C)
                            |               ^
       5. Present Ticket_V  |               |  6. Server Mutual Auth
          + Authenticator   v               |     Returns E(K_C,V, [TS_5 + 1])
                  +-----------------------------------+
                  |      APPLICATION SERVER (V)       |
                  +-----------------------------------+
```

#### The 6 Steps of Kerberos Working Principle:
1. **Step 1 ($C \to \text{AS}$)**: Client $C$ sends user ID ($\text{ID}_C$) and TGS ID ($\text{ID}_{\text{TGS}}$) to the Authentication Server (AS).
2. **Step 2 ($\text{AS} \to C$)**: AS responds with a message encrypted with the Client's password-derived secret key ($K_C$), containing the **Client-TGS Session Key ($K_{C,\text{TGS}}$)** and the **Ticket-Granting Ticket ($\text{Ticket}_{\text{TGS}}$)** (which is encrypted with the TGS key $K_{\text{TGS}}$).
3. **Step 3 ($C \to \text{TGS}$)**: To access Application Server $V$, Client $C$ sends $\text{ID}_V$, $\text{Ticket}_{\text{TGS}}$, and a timestamped **Authenticator** encrypted with $K_{C,\text{TGS}}$ to the TGS.
4. **Step 4 ($\text{TGS} \to C$)**: TGS verifies the TGT and Authenticator, and returns a **Client-Server Session Key ($K_{C,V}$)** plus a **Service Ticket ($\text{Ticket}_V$)** encrypted with Server $V$'s key ($K_V$).
5. **Step 5 ($C \to V$)**: Client $C$ presents $\text{Ticket}_V$ and a fresh Authenticator encrypted with $K_{C,V}$ to Application Server $V$.
6. **Step 6 ($V \to C$)**: Server $V$ verifies the ticket and returns the incremented timestamp encrypted with $K_{C,V}$ to complete **Mutual Authentication**.