# Topic 1: Authentication Fundamentals — Entity Authentication, Message Authentication & Classes of Authentication Functions

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition of Authentication

> **Authentication** is the security process of verifying the claimed identity of a user, computer, server, or network device before granting access to system resources, as well as verifying that a received message genuinely came from its stated sender without being altered in transit.

### Difference Between Identification, Authentication, and Authorization

```
+------------------------+     +-------------------------+     +-------------------------+
|   1. IDENTIFICATION    | --> |   2. AUTHENTICATION     | --> |    3. AUTHORIZATION     |
|  "Who do you claim     |     |  "Prove that you really |     |  "What resources are    |
|      to be?"           |     |   are that person!"     |     |   you allowed to use?"  |
|  (e.g., Username/ID)   |     |  (Password/Cert/OTP)    |     |  (Access Control Lists) |
+------------------------+     +-------------------------+     +-------------------------+
```

---

## 2. Two Fundamental Branches of Authentication

In computer security, Authentication is divided into two main types:

| S.No. | Feature | Entity Authentication (User Authentication) | Message Authentication (Data Origin Authentication) |
| :--- | :--- | :--- | :--- |
| **1.** | **Definition** | Verifies the identity of a **live user, client, or server** in real time during login or session establishment. | Verifies that a **specific message or packet** came from the claimed sender and was not modified in transit. |
| **2.** | **Time Binding** | Happens in **real time** (requires the claimant to be actively present right now). | Does **not** require real-time presence (e.g., verifying a signed email received hours later). |
| **3.** | **Main Threat Defeated** | Defeats **Masquerade (Impersonation)** and unauthorized login. | Defeats **Message Tampering, Forgery, and Modification**. |
| **4.** | **Mechanism Used** | Passwords, OTPs, X.509 Certificates, Kerberos, Biometrics. | MAC (HMAC), Cryptographic Hash Functions, Digital Signatures. |

---

## 3. Four Factors of Entity Authentication

To prove identity strongly, systems combine two or more of the following **4 authentication factors** (**Multi-Factor Authentication — MFA**):

1. **Factor 1 — Something You Know (Knowledge Factor)**:
   - Passwords, PINs, secret passphrases, or security questions.
2. **Factor 2 — Something You Have (Possession Factor)**:
   - Smart card, ATM debit card, hardware USB token (YubiKey), mobile OTP authenticator app, or X.509 Digital Certificate.
3. **Factor 3 — Something You Are (Inherence / Biometric Factor)**:
   - Fingerprint scan, Face ID, iris/retina scan, or voiceprint recognition.
4. **Factor 4 — Somewhere You Are / Something You Do (Context Factor)**:
   - GPS location, IP subnet check, or keystroke typing rhythm.

---

## 4. Three Classes of Message Authentication Functions

*(Directly asked in RGPV April 2019 Q.5a: "What is message authentication? Define the classes of message authentication function.")*

Any mathematical function used to produce an authenticator for **Message Authentication** falls into one of **3 fundamental classes**:

```
               +-----------------------------------------------+
               |   3 CLASSES OF MESSAGE AUTHENTICATION         |
               +-----------------------------------------------+
                                       |
         +-----------------------------+-----------------------------+
         |                             |                             |
         v                             v                             v
+-----------------------+   +-----------------------+   +-----------------------+
| 1. Message Encryption |   | 2. Message Auth Code  |   | 3. Cryptographic Hash |
|  Ciphertext itself    |   |    (MAC / HMAC)       |   |    Function H(M)      |
|  acts as authenticator|   |  Tag = C_K(M)         |   |  Digest h = H(M)      |
+-----------------------+   +-----------------------+   +-----------------------+
```

---

### Class 1: Message Encryption
- **Definition**: The entire plaintext message $M$ is encrypted using a symmetric key $K$ or asymmetric key pair, and the **resulting ciphertext $C$ itself serves as the authenticator**.
- **How It Works**:
  1. **Symmetric Encryption ($C = E_K(M)$)**: Since only Sender $A$ and Receiver $B$ know the shared secret key $K$, if $B$ decrypts $C$ and gets meaningful plaintext $M$, $B$ knows that $A$ must have sent it and no bits were altered.
  2. **Asymmetric Encryption ($S = E(PR_A, M)$)**: Sender $A$ encrypts the message with **$A$'s Private Key ($PR_A$)**. Receiver $B$ decrypts it with **$A$'s Public Key ($PU_A$)**, proving it came from $A$.

```
Sender A:  Plaintext (M) ---> [ Encrypt with Key K ] ---> Ciphertext C = E(K, M)
                                                                 |
Receiver B: Authentic M  <--- [ Decrypt with Key K ] <-----------+
```

---

### Class 2: Message Authentication Code (MAC)
- **Definition**: A **MAC** (also called a **Cryptographic Checksum**) is a function that takes a variable-length message $M$ and a **shared secret key $K$** as inputs to produce a fixed-size authentication tag:
  $$\text{MAC} = C_K(M)$$
- **Block Diagram of MAC**:

```
  SENDER A                                                    RECEIVER B
+-------------+                                             +-------------+
| Message (M) | ------------------------------------------> | Message (M) |
+-------------+                                             +-------------+
       |                                                           |
       v                                                           v
+-------------+                                             +-------------+
| MAC Alg C_K | <-- Shared Key (K)       Shared Key (K) --> | MAC Alg C_K |
+-------------+                                             +-------------+
       |                                                           |
       v                                                           v
  [ MAC Tag ] --------------------------------------------> [ Compare == ]
                                                            Match -> Authentic!
```

- **How It Works**:
  1. Sender $A$ computes $\text{MAC} = C_K(M)$ using secret key $K$ and appends the MAC tag to plaintext $M$.
  2. Receiver $B$ receives $(M \parallel \text{MAC})$ and recomputes $C_K(M)$ using the same shared key $K$.
  3. If the recomputed MAC matches the received MAC, the message is **authentic and unmodified**.
- **Advantage over Encryption**: If a message (such as a routing table broadcast) does not need secrecy, MAC authenticates it much faster without encrypting the entire message.

---

### Class 3: Cryptographic Hash Function
- **Definition**: A variation of MAC that accepts a variable-length message $M$ and produces a fixed-size **Message Digest $h = H(M)$ without using any secret key** during the hashing step.
- **How It Is Used for Message Authentication**:
  - Because anyone can compute an unkeyed hash $H(M)$, the hash digest $h$ alone cannot authenticate a message unless it is protected in one of three ways:
    1. **Encrypt the Hash with a Symmetric Key**: $M \parallel E_K(H(M))$.
    2. **Encrypt the Hash with Sender's Private Key (Digital Signature)**: $M \parallel E(PR_A, H(M))$.
    3. **Mix a Secret Key into the Hash (HMAC)**: $\text{HMAC}_K(M) = H[(K^+ \oplus \text{opad}) \parallel H((K^+ \oplus \text{ipad}) \parallel M)]$.

---

## 5. Comparison Table: Three Classes of Message Authentication

| Parameter | 1. Message Encryption | 2. Message Authentication Code (MAC) | 3. Hash Function ($H(M)$) |
| :--- | :--- | :--- | :--- |
| **Secret Key Required?** | Yes ($K$ or $PR_A$) | Yes (Shared key $K$) | No key inside $H(M)$ itself |
| **Provides Confidentiality?** | **Yes** | **No** (Message stays cleartext unless encrypted separately) | **No** |
| **Provides Integrity & Auth?** | Yes | **Yes** | Yes (when combined with key/signature) |
| **Processing Speed** | Slowest (encrypts full message) | Fast | **Fastest** |

---

## 6. Advantages, Disadvantages & Applications

- **Advantages**:
  1. Prevents unauthorized access, identity spoofing, and packet tampering.
  2. Hash and MAC functions verify gigabytes of data in milliseconds.
- **Disadvantages**:
  1. Symmetric MACs do **not** provide Non-Repudiation because both sender and receiver share the same key $K$.
- **Real-World Applications**:
  1. **TLS / HTTPS & IPsec**: Use **HMAC-SHA256** and **AES-GCM** to authenticate every network packet.
  2. **Online Banking & UPI**: Combine Entity Authentication (PIN/Biometric) with Message Authentication (Digital Signatures).