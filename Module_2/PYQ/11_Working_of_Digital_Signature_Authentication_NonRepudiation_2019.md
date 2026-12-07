# PYQ 11: Explain Working of Digital Signature & How It Achieves Authentication and Non-Repudiation

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2019 (Q.3a)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Digital Signature
A **Digital Signature** is an asymmetric cryptographic mechanism that attaches an electronic code (generated using a **Cryptographic Hash Function** and the **Sender's Private Key**) to a digital document.
- It serves as the digital equivalent of a handwritten signature, proving **who sent the message**, **that the message was not altered**, and **preventing the sender from denying it later**.

---

### 2. Step-by-Step Working Diagram of Digital Signature

```
  SENDER (ALICE)                                                RECEIVER (BOB)
+------------------------+                                    +------------------------+
|  Original Message (M)  | ---------------------------------> |  Received Message (M') |
+------------------------+                                    +------------------------+
            |                                                             |
            v                                                             v
+------------------------+                                    +------------------------+
|  Hash Function H(M)    |                                    |  Hash Function H(M')   |
|  (e.g., SHA-256)       |                                    |  (e.g., SHA-256)       |
+------------------------+                                    +------------------------+
            |                                                             |
            v                                                             v
    Message Digest (h)                                            Computed Digest (h')
            |                                                             |
            v                                                             |
+------------------------+                                                |
|  Sign (Encrypt Digest) | <-- Alice's                                    |
|  Using Alice's PRIVATE |     Private Key                                |
|  Key (PR_a)            |     (PR_a)                                     |
+------------------------+                                                |
            |                                                             v
            v                  Sent over Network              +------------------------+
+------------------------+ ---------------------------------> | Verify (Decrypt Sig)   | <-- Alice's
| Digital Signature (S)  |                                    | Using Alice's PUBLIC   |     Public Key
+------------------------+                                    | Key (PU_a) -> Gets (h) |     (PU_a)
                                                              +------------------------+
                                                                          |
                                                                          v
                                                              +------------------------+
                                                              |   Compare: Is h == h'? |
                                                              |   YES -> Authentic!    |
                                                              |   NO  -> Rejected!     |
                                                              +------------------------+
```

---

### 3. Detailed Working Steps

#### Phase A: Signature Generation (At Sender Alice)
1. **Step 1 (Hashing)**: Alice feeds the original plaintext message $M$ into a cryptographic hash function (like SHA-256) to generate a fixed-size **Message Digest**:
   $$h = H(M)$$
2. **Step 2 (Signing)**: Alice encrypts the Message Digest $h$ using **Alice's own Private Key ($PR_a$)** to produce the **Digital Signature ($S$)**:
   $$S = E(PR_a, h)$$
3. **Step 3 (Transmission)**: Alice appends the Digital Signature $S$ to the original message $M$ and sends $(M, S)$ to Bob.

#### Phase B: Signature Verification (At Receiver Bob)
1. **Step 4 (Hash Recalculation)**: Bob takes the received message $M'$ and passes it through the **exact same hash function $H$** to calculate a new digest:
   $$h' = H(M')$$
2. **Step 5 (Signature Decryption)**: Bob decrypts the received signature $S$ using **Alice's Public Key ($PU_a$)** to recover the original signed digest $h$:
   $$h = D(PU_a, S)$$
3. **Step 6 (Comparison)**: Bob compares $h$ and $h'$:
   - If **$h = h'$**, the signature is **Valid**.
   - If **$h \neq h'$**, either the message was modified in transit or the signature was forged.

---

### 4. How Digital Signature Achieves Security Goals

1. **How It Achieves Source Authentication**:
   - In asymmetric cryptography, a signature encrypted with **Alice's Private Key ($PR_a$)** can **only** be decrypted successfully by **Alice's Public Key ($PU_a$)**.
   - Since Alice is the only person in the world who possesses $PR_a$, a successful verification with $PU_a$ mathematically proves that Alice created the signature.

2. **How It Achieves Data Integrity**:
   - If an attacker modifies even a single character in message $M$ during transmission, the recalculated hash $h' = H(M')$ at Bob's side will change completely (due to the avalanche effect) and will **not match** the decrypted hash $h$.

3. **How It Achieves Non-Repudiation**:
   - **Non-Repudiation** means the sender cannot later deny having sent the message.
   - In symmetric key systems (MAC), both Alice and Bob share the same key $K$, so Bob could forge a message and blame Alice.
   - In a **Digital Signature**, Bob **only knows Alice's Public Key ($PU_a$)**—Bob does **not** have Alice's Private Key ($PR_a$). Therefore, Bob cannot forge Alice's signature, and Alice cannot deny her signature in front of a judge!

---

### 5. Advantages, Disadvantages & Applications
- **Advantages**: Provides authentication, integrity, and legally binding non-repudiation simultaneously.
- **Disadvantages**: Requires a trusted Certificate Authority (CA / PKI) to verify that $PU_a$ genuinely belongs to Alice.
- **Applications**: e-Governance, Income Tax e-Filing, software updates signing, and banking transactions.