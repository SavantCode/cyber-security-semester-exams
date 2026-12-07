# PYQ 8: Write Short Note on Public Key Cryptography

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2023 (Q.8c)**
- **Marks**: 4.67 / 7 Marks

---

## Complete Exam Answer

### 1. Definition
**Public Key Cryptography** (also known as **Asymmetric Cryptography**), introduced by **Whitfield Diffie and Martin Hellman in 1976**, is a cryptographic system that uses **two distinct but mathematically related keys** for every user:
1. **Public Key ($PU$)**: Shared openly with everyone in the world.
2. **Private Key ($PR$)**: Kept strictly secret by the owner.

Data encrypted with the Public Key can **only** be decrypted with the corresponding Private Key, and data signed with the Private Key can **only** be verified with the corresponding Public Key.

---

### 2. Six Basic Ingredients of a Public Key Cryptosystem
1. **Plaintext ($M$)**: The readable message or data fed into the algorithm as input.
2. **Encryption Algorithm ($E$)**: Performs mathematical transformations on the plaintext.
3. **Public Key ($PU$)**: Used for encryption (in secrecy mode) or signature verification (in authentication mode).
4. **Private Key ($PR$)**: Used for decryption (in secrecy mode) or signature creation (in authentication mode).
5. **Ciphertext ($C$)**: The scrambled message produced as output.
6. **Decryption Algorithm ($D$)**: Produces the original plaintext from the ciphertext and matching key.

---

### 3. Two Modes of Operation (With Diagrams)

#### Mode 1: Confidentiality (Secrecy) Mode
- Sender encrypts using **Receiver's Public Key ($PU_b$)**; Receiver decrypts using **Receiver's Private Key ($PR_b$)**.
  $$C = E(PU_b, M) \implies M = D(PR_b, C)$$

```
                  Receiver's Public               Receiver's Private
                      Key (PU_b)                      Key (PR_b)
                          |                               |
                          v                               v
+-----------+     +---------------+               +---------------+     +-----------+
| Plaintext | --> |  Encryption   | --Ciphertext->|  Decryption   | --> | Plaintext |
|    (M)    |     |  C = E(PUb,M) |      (C)      |  M = D(PRb,C) |     |    (M)    |
+-----------+     +---------------+               +---------------+     +-----------+
```

#### Mode 2: Authentication (Digital Signature) Mode
- Sender signs using **Sender's Private Key ($PR_a$)**; Receiver verifies using **Sender's Public Key ($PU_a$)**.
  $$C = E(PR_a, M) \implies M = D(PU_a, C)$$

```
                  Sender's Private                Sender's Public
                     Key (PR_a)                      Key (PU_a)
                          |                               |
                          v                               v
+-----------+     +---------------+               +---------------+     +-----------+
| Plaintext | --> |    Signing    | --Signed Msg->| Verification  | --> | Plaintext |
|    (M)    |     |  C = E(PRa,M) |      (C)      |  M = D(PUa,C) |     |    (M)    |
+-----------+     +---------------+               +---------------+     +-----------+
```

---

### 4. Major Public Key Algorithms
1. **RSA Algorithm**: Based on Integer Factorization of large primes ($n = p \times q$).
2. **Diffie-Hellman Key Exchange**: Based on Discrete Logarithms ($Y = \alpha^X \bmod q$).
3. **Digital Signature Standard (DSS / DSA)**: Used specifically for digital signatures.
4. **Elliptic Curve Cryptography (ECC)**: Based on algebraic curves $y^2 = x^3 + ax + b \bmod p$.

---

### 5. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Eliminates the need for a secure channel to exchange secret keys.
  2. Scales easily ($2N$ keys for $N$ users) and provides **Non-Repudiation** via Digital Signatures.
- **Disadvantages**:
  1. Computationally slow (100x–1000x slower than AES/DES).
  2. Requires larger key sizes (e.g., 2048-bit RSA) and Digital Certificates (PKI) to prevent MITM spoofing.
- **Applications**:
  1. **HTTPS/SSL/TLS Web Security**, **Digital Signatures**, **PGP Secure Email**, and **Cryptocurrency Wallets**.