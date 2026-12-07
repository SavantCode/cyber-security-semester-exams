# PYQ 2: Which Cryptography Provides Ease of Authentication and How?

**Module**: Module 1  
**Asked in University Exam**:
- **April 2024 — Q.1 (b) [7 Marks]**: *Which cryptography provides ease of authentication and how?*

---

## Complete Exam Answer

### 1. Direct Answer & Definition
> **Public Key Cryptography (Asymmetric Key Cryptography)** provides the **greatest ease of authentication** (as well as Digital Signatures and Non-Repudiation).

**Definition**:  
In **Public Key Cryptography**, every user owns a mathematically linked **pair of two keys**:
1. **Private Key ($PR_A$)**: Kept 100% secret by the owner (Sender Alice). Nobody else in the world has this key.
2. **Public Key ($PU_A$)**: Published openly to everyone in the world.

Because **only Alice possesses her Private Key ($PR_A$)**, any message or hash encrypted using $PR_A$ could **only have come from Alice**. Anyone in the world can verify it instantly using Alice's openly available Public Key ($PU_A$).

---

### 2. Why Secret Key (Symmetric) Cryptography Fails at Easy Authentication

Before explaining how Public Key works, point out why Symmetric Cryptography is difficult for authentication:
1. **Shared Key Ambiguity**: In Secret Key Cryptography, both Sender (Alice) and Receiver (Bob) share the **exact same key ($K$)**. If Bob receives a message encrypted with $K$, Bob cannot prove to a third-party judge that Alice sent it—because Bob himself has the same key $K$ and could have forged the message!
2. **$N(N-1)/2$ Key Management Nightmare**: To authenticate 1,000 users to each other using symmetric keys, the system must distribute and manage $\frac{1000 \times 999}{2} = 4,99,500$ secret keys.

---

### 3. Block Diagram: How Public Key Cryptography Provides Authentication

*(Draw both diagrams below to get full 7/7 marks)*

#### Case A: Direct Public-Key Authentication (Encrypting with Sender's Private Key)

```
       Sender's Private Key (PR_A)             Sender's Public Key (PU_A)
        (Known ONLY to Sender A)                 (Known to Everyone)
                   |                                      |
                   v                                      v
+-----------+    +------------+    Signed     +------------+    +-----------+
| Plaintext |--->| Encryption |-------------->| Decryption |--->| Plaintext |
|    (M)    |    | E(PR_A, M) |  Ciphertext   | D(PU_A, C) |    |    (M)    |
+-----------+    +------------+      (C)      +------------+    +-----------+
  Sender (A)                                                     Receiver (B)
                                                         (Verifies it came from A!)
```

#### Case B: Fast Authentication via Digital Signature (Signing the Hash)

```
+-----------+     +---------------+     +---------------+
| Message M | --> | Hash Function | --> | Encrypt with  | --> Digital Signature (S)
+-----------+     |   H(M) = h    |     | Private PR_A  |             |
      |           +---------------+     +---------------+             |
      +------------------------------------+--------------------------+
                                           | (Sent over Internet)
                                           v
                                  +-----------------+
                                  |  Receiver (Bob) |
                                  | Decrypts S with |
                                  | Public Key PU_A |
                                  | Checks h == H(M)|
                                  +-----------------+
```

---

### 4. Step-by-Step Working: How It Provides Ease of Authentication

1. **Key Pair Generation**:
   - Sender Alice generates her key pair: **Private Key ($PR_A$)** (kept secret) and **Public Key ($PU_A$)** (published in a public directory).
2. **Signing / Authenticating by Sender (Alice)**:
   - When Alice wants to send an authenticated message $M$, she encrypts the message (or its cryptographic hash $H(M)$) using her **own Private Key ($PR_A$)**:
     $$S = E(PR_A, M) \quad \text{or} \quad S = E(PR_A, H(M))$$
3. **Transmission**:
   - Alice sends the signed message to Receiver Bob over the open network.
4. **Easy Verification by Any Receiver (Bob)**:
   - Bob does not need any secret key! He simply takes Alice's publicly known **Public Key ($PU_A$)** and decrypts the signature:
     $$M = D(PU_A, S)$$
5. **Proof of Identity**:
   - Since a message encrypted with $PR_A$ can **only** be decrypted by $PU_A$, successful decryption proves beyond doubt that **Alice is the true sender**.

---

### 5. Four Key Reasons Why Public Key Authentication is "Easy"

| S.No. | Feature | How Public Key Cryptography Makes Authentication Easy |
| :--- | :--- | :--- |
| **1.** | **No Secret Key Exchange Needed** | The verifier only needs the sender's **Public Key**, which can be downloaded openly without a secure channel. |
| **2.** | **One Signature Verifiable by Millions** | Alice signs a software update **once** with $PR_A$, and millions of users worldwide can verify its authenticity with $PU_A$. |
| **3.** | **Linear Key Scalability ($2N$)** | For $N$ users, only $N$ public keys need to be listed in a public directory (instead of $N(N-1)/2$ keys). |
| **4.** | **Automatic Non-Repudiation** | Alice cannot deny sending the message later because nobody else on Earth has her Private Key $PR_A$. |

---

### 6. Advantages & Disadvantages

### Advantages
1. **Strong Sender Authentication & Non-Repudiation**: Legally binding proof of origin (Digital Signatures).
2. **Zero Risk During Verification**: Sharing the verification key ($PU_A$) openly carries zero risk of someone forging signatures.
3. **Detects Tampering**: If an attacker modifies 1 bit of the message in transit, decryption/hash verification fails immediately.

### Disadvantages
1. **Computational Speed**: Asymmetric operations (like RSA) are slower than symmetric hashing, which is why we sign the *Hash* of the message rather than the whole message.
2. **Need for PKI / Certificates**: Requires a Certificate Authority (CA) to confirm that a Public Key really belongs to Alice.

---

### 7. Real-Life Applications
1. **SSL/TLS Website Authentication (HTTPS)**: Your browser verifies that `sbi.co.in` is the real bank website using RSA/ECC public key certificates.
2. **SSH Passwordless Login**: Developers log into Linux cloud servers using an SSH Private/Public key pair.
3. **UPI & Aadhar e-Sign**: Digitally signing financial transactions and government PDF documents.