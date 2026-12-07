# PYQ 6: Secret Key Cryptography and Public Key Cryptography in Detail

**Module**: Module 1  
**Asked in University Exams**:
- **April 2022 — Q.1 (b) [7 Marks]**: *Explain Secret key cryptography and Public key cryptography in detail.*
- **April 2018 — Q.1 (a) [7 Marks]**: *What do you mean by Cryptography? Explain Symmetric key and Public key cryptography.*

---

## Complete Exam Answer

### 1. Definition of Cryptography
> **Cryptography** is the science of securing information by transforming readable **Plaintext ($P$)** into unreadable **Ciphertext ($C$)** using mathematical algorithms and keys so that only authorized recipients can read it.

Based on the number of keys used, modern cryptography is divided into **two main types**:
1. **Secret Key (Symmetric) Cryptography**
2. **Public Key (Asymmetric) Cryptography**

---

### 2. Part A: Secret Key Cryptography (Symmetric Key Cryptography)

#### Definition
> **Secret Key Cryptography** is an encryption system in which the **sender and receiver share the exact same single secret key ($K$)** for both encrypting the plaintext and decrypting the ciphertext.

#### Block Diagram of Secret Key Cryptography
```
                        UNSECURE CHANNEL
                               |
+-----------+    +------------+ v  +------------+    +-----------+
| Plaintext |--->| Encryption |--->| Decryption |--->| Plaintext |
|    (P)    |    |  C = E(K,P)| C  |  P = D(K,C)|    |    (P)    |
+-----------+    +------------+    +------------+    +-----------+
  Sender (A)           ^                 ^            Receiver (B)
                       |                 |
                       +---[ SAME KEY ]--+
                          Shared Key (K)
```

#### Working & Characteristics
1. Before communicating, Sender (A) and Receiver (B) exchange a secret key ($K$) over a secure channel.
2. Sender encrypts Plaintext $P$ using $K$: $C = E_K(P)$.
3. Receiver decrypts Ciphertext $C$ using the **same key $K$**: $P = D_K(C)$.
4. **Examples**: DES, 3DES, AES, Blowfish, RC4.

---

### 3. Part B: Public Key Cryptography (Asymmetric Key Cryptography)

#### Definition
> **Public Key Cryptography** (invented by Diffie and Hellman in 1976) is an encryption system in which every user possesses a **pair of two different, mathematically related keys**:
> 1. **Public Key ($PU$)**: Known openly to everyone in the world.
> 2. **Private Key ($PR$)**: Kept strictly secret by its owner.

#### Block Diagram of Public Key Cryptography
```
                    Receiver's Public Key (PU_B)
                      (Known to Everyone)
                              |
                              v
+-----------+    +------------+    +------------+    +-----------+
| Plaintext |--->| Encryption |--->| Decryption |--->| Plaintext |
|    (P)    |    | C=E(PU_B,P)| C  | P=D(PR_B,C)|    |    (P)    |
+-----------+    +------------+    +------------+    +-----------+
  Sender (A)                             ^            Receiver (B)
                                         |
                             Receiver's Private Key (PR_B)
                              (Known ONLY to Receiver B)
```

#### Working & Characteristics
1. To send a confidential message to Bob, Alice encrypts the plaintext using **Bob's Public Key ($PU_B$)**: $C = E(PU_B, P)$.
2. Only Bob can decrypt the ciphertext using **Bob's Private Key ($PR_B$)**: $P = D(PR_B, C)$.
3. To create a **Digital Signature**, Alice encrypts with her own Private Key ($PR_A$), and anyone verifies it with her Public Key ($PU_A$).
4. **Examples**: RSA, Diffie-Hellman, ECC, ElGamal, DSS.

---

### 4. Detailed Comparison Table (Secret Key vs. Public Key)

| S.No. | Feature | Secret Key (Symmetric) Cryptography | Public Key (Asymmetric) Cryptography |
| :--- | :--- | :--- | :--- |
| **1.** | **Keys Used** | Uses **1 single shared key** for both encryption and decryption. | Uses **2 different keys** (Public Key + Private Key). |
| **2.** | **Key Exchange** | Secret key must be shared privately beforehand (risky). | Public key is shared openly; Private key is never transmitted. |
| **3.** | **Keys Needed for $N$ Users** | $\frac{N(N-1)}{2}$ keys (e.g., 1000 users need 4,99,500 keys). | Only $2N$ keys (e.g., 1000 users need 2000 keys). |
| **4.** | **Speed** | **Very Fast** (ideal for big files and databases). | **Slow** (ideal for small data like session keys and signatures). |
| **5.** | **Key Size** | Smaller keys (56-bit DES, 128/256-bit AES). | Larger keys (2048-bit to 4096-bit RSA). |
| **6.** | **Non-Repudiation** | Does **not** provide non-repudiation. | Provides strong **non-repudiation** via Digital Signatures. |
| **7.** | **Examples** | DES, 3DES, AES, Blowfish. | RSA, Diffie-Hellman, ECC, DSA. |

---

### 5. Advantages, Disadvantages & Applications

- **Secret Key Advantages/Disadvantages**: Extremely fast for bulk data, but suffers from the key distribution problem.
- **Public Key Advantages/Disadvantages**: Solves key distribution and enables Digital Signatures, but is computationally slow.
- **Real-Life Application (HTTPS/TLS)**: Web browsers use **Public Key (RSA/ECC)** to safely exchange a temporary session key, and then switch to **Secret Key (AES)** to encrypt the actual web traffic at high speed.