# PYQ 13: What Is a Cryptographic Hash Function? Explain Its Properties and Applications

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2018 (Q.3b)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Cryptographic Hash Function
A **Cryptographic Hash Function $H(M)$** is a deterministic, one-way mathematical algorithm that accepts a variable-length block of data **$M$** as input and produces a **fixed-size bit string** called a **Hash Value**, **Message Digest**, or **Digital Fingerprint**:
$$h = H(M)$$
Even a **1-bit change** in the input message $M$ causes roughly **50% of the output bits** in $h$ to flip randomly (known as the **Avalanche Effect**).

---

### 2. Block Diagram of a Cryptographic Hash Function

```
+--------------------------------------------+
|   Variable-Length Input Message (M)        |
|   (Any size: from 1 byte to several GBs)   |
+--------------------------------------------+
                      |
                      v
        +---------------------------+
        | Cryptographic Hash        |
        | Function  h = H(M)        |
        | (MD5 / SHA-1 / SHA-256)   |
        +---------------------------+
                      |
                      v
+--------------------------------------------+
|   Fixed-Length Message Digest (h)          |
|   (e.g., 128-bit, 160-bit, or 256-bit)     |
+--------------------------------------------+
```

---

### 3. Six Essential Properties of a Cryptographic Hash Function

1. **Variable Input Size**:
   - $H$ can be applied to a block of data of **any size**.
2. **Fixed Output Size**:
   - $H$ always produces an output of a **fixed bit length** (e.g., 128 bits in MD5, 160 bits in SHA-1, 256 bits in SHA-256).
3. **Efficiency (Ease of Computation)**:
   - $H(M)$ is relatively easy and fast to compute for any given message $M$, making both hardware and software implementations practical.
4. **Pre-Image Resistance (One-Way Property)**:
   - For any given hash value $h$, it is **computationally infeasible to find $M$** such that $H(M) = h$. That is, a hash function cannot be reversed or decrypted.
5. **Second Pre-Image Resistance (Weak Collision Resistance)**:
   - For any given message $M_1$, it is **computationally infeasible to find a second message $M_2 \neq M_1$** such that:
     $$H(M_1) = H(M_2)$$
   - This prevents an attacker from substituting a forged message for a legitimate signed message.
6. **Strong Collision Resistance**:
   - It is **computationally infeasible to find ANY pair of distinct messages $(M_1, M_2)$** anywhere such that:
     $$H(M_1) = H(M_2)$$
   - Strong collision resistance protects against the **Birthday Attack**, which requires $2^{m/2}$ operations for an $m$-bit hash digest.

---

### 4. Major Examples of Cryptographic Hash Algorithms

| Algorithm | Output Digest Size | Block Size | Rounds / Steps | Security Status |
| :--- | :---: | :---: | :---: | :--- |
| **MD5** | 128 bits | 512 bits | 4 Rounds (64 steps) | Broken (Collisions found) |
| **SHA-1** | 160 bits | 512 bits | 4 Rounds (80 steps) | Deprecated |
| **SHA-256** | 256 bits | 512 bits | 64 Rounds | **Secure & Standard** |
| **SHA-512** | 512 bits | 1024 bits | 80 Rounds | **Secure & Standard** |

---

### 5. Applications of Cryptographic Hash Functions
1. **Digital Signatures**: Instead of signing a large document directly with slow RSA/DSA, the document is hashed first and only the compact Message Digest is signed.
2. **Password Verification**: Operating systems (Linux `/etc/shadow`) and web databases never store plaintext passwords; they store `Hash(Password + Salt)`.
3. **Message Integrity & File Checksums**: Verifying that downloaded software ISOs or updates have not been tampered with or corrupted.
4. **Message Authentication Codes (HMAC)**: Combining a hash function with a secret key $K$ to authenticate network packets in IPsec and TLS.
5. **Blockchain & Cryptocurrency**: Linking blocks in Bitcoin using SHA-256 Merkle trees and Proof-of-Work.