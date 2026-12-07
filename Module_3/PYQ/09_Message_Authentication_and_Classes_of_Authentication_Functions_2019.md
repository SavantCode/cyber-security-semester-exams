# PYQ 9: What Is Message Authentication? Define the Classes of Message Authentication Function

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exam**:
- **April 2019 — Q.5 (a) [7 Marks]**: *What is message authentication? Define the classes of message authentication function.*

---

## Complete Exam Answer

### 1. Definition of Message Authentication
> **Message Authentication** (also called **Data Origin Authentication**) is a cryptographic security mechanism that verifies two essential properties of a received message:
> 1. **Source Integrity (Authentic Origin)**: The message genuinely came from its claimed sender (and not from an impostor).
> 2. **Content Integrity (No Modification)**: The message content, sequence, and timing were **not altered, tampered with, delayed, or replayed** during transit over the network.

---

### 2. Threats Addressed by Message Authentication
Message Authentication protects against active network attacks:
- **Masquerade**: An attacker sending a fake message claiming to be Alice.
- **Content Modification**: Changing `"Transfer Rs. 1,000"` to `"Transfer Rs. 1,00,000"`.
- **Sequence Modification**: Reordering, deleting, or duplicating packets in a message stream.
- **Timing Modification (Replay Attack)**: Re-sending a previously captured valid message.

---

### 3. The Three Classes of Message Authentication Functions

Any mathematical function used to produce an **Authenticator** (a value used to authenticate a message) falls into one of **three classes**:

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

#### Class 1: Message Encryption
- **Definition**: The entire plaintext message $M$ is encrypted, and the **resulting ciphertext $C$ itself serves as the authenticator**.
- **Two Sub-Cases**:
  1. **Symmetric Encryption ($C = E_K(M)$)**:
     - Sender $A$ and Receiver $B$ share a secret key $K$. Since only $A$ and $B$ know $K$, if $B$ decrypts $C$ and recovers intelligible plaintext (or a valid internal checksum/header), $B$ knows the message came from $A$ and was not altered.
  2. **Public-Key Encryption ($S = E(PR_A, M)$)**:
     - Sender $A$ encrypts the message using **$A$'s Private Key ($PR_A$)**. Receiver $B$ decrypts it using **$A$'s Public Key ($PU_A$)**, proving both origin and integrity.

---

#### Class 2: Message Authentication Code (MAC)
- **Definition**: A **MAC** (or **Cryptographic Checksum**) is a public algorithm that takes a variable-length message $M$ and a **shared secret key $K$** as inputs to produce a fixed-size authentication tag:
  $$\text{MAC} = C_K(M)$$
- **Diagram of MAC**:
```
Sender A:   Message (M) ---> [ MAC Algorithm C_K ] <--- Secret Key (K)
                 |                    |
                 +-----> [ M || MAC ]-+---> Sent to Receiver B (Recomputes C_K(M) & compares)
```
- **Working**: Sender $A$ appends the MAC tag to the plaintext message $M$. Receiver $B$ recomputes $C_K(M)$ using the same shared key $K$ and compares it with the received MAC.
- **Benefit**: Authenticates messages without the CPU overhead of encrypting the entire message when secrecy is not required (e.g., routing broadcasts).

---

#### Class 3: Cryptographic Hash Function
- **Definition**: A one-way mathematical function $h = H(M)$ (such as **SHA-256** or **MD5**) that maps a message $M$ of any length to a **fixed-length Message Digest $h$ without using a secret key** inside $H$.
- **How It Achieves Message Authentication**:
  - Since $H(M)$ is unkeyed, the digest $h$ is combined with a key or signature:
    1. **Digital Signature**: Encrypt only the small digest $h = H(M)$ with the **Sender's Private Key ($PR_A$)**: $M \parallel E(PR_A, H(M))$.
    2. **Symmetric Encryption of Digest**: Encrypt only the digest $h$ with shared key $K$: $M \parallel E_K(H(M))$.
    3. **Keyed Hash (HMAC)**: Mix a shared secret key $K$ directly into the hash calculation ($\text{HMAC-SHA256}$).

---

### 4. Summary Comparison Table

| Class | Uses Key? | Provides Secrecy? | Speed | Main Example |
| :--- | :---: | :---: | :---: | :--- |
| **1. Message Encryption** | Yes | **Yes** | Slowest | AES-GCM, RSA Encryption |
| **2. MAC** | Yes (Shared $K$) | No | Fast | CMAC, CBC-MAC, HMAC |
| **3. Hash Function** | Protected via Key/Sig | No | **Fastest** | SHA-256 + RSA Signature |