# PYQ 6: Discuss About the Following: (i) RSA Algorithm (ii) Message Digest (MD5)

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2023 (Q.4a)** & **April 2018 (Q.3a)**
- **Marks**: 7 Marks (3.5 Marks each)

---

## Complete Exam Answer

---

### Part (i): RSA Algorithm

#### 1. Definition
The **RSA Algorithm** (developed by **Ron Rivest, Adi Shamir, and Leonard Adleman** in 1977) is the most popular **Asymmetric (Public Key) Block Cipher**. It uses a **Public Key $\{e, n\}$** for encryption and a mathematically linked **Private Key $\{d, n\}$** for decryption. Its security is based on the extreme difficulty of **factoring the product of two large prime numbers ($n = p \times q$)**.

#### 2. Step-by-Step RSA Algorithm
1. **Key Generation**:
   - **Step 1**: Choose two large distinct prime numbers **$p$** and **$q$**.
   - **Step 2**: Compute the modulus **$n = p \times q$**.
   - **Step 3**: Compute Euler's Totient function **$\phi(n) = (p - 1)(q - 1)$**.
   - **Step 4**: Select public exponent **$e$** such that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$.
   - **Step 5**: Compute private exponent **$d$** such that $(d \times e) \bmod \phi(n) = 1$.
   - **Public Key**: $PU = \{e, n\}$, **Private Key**: $PR = \{d, n\}$.
2. **Encryption Formula** (for Plaintext $M < n$):
   $$C = M^e \bmod n$$
3. **Decryption Formula** (for Ciphertext $C$):
   $$M = C^d \bmod n$$

#### 3. Quick Numerical Example
Let $p = 3, q = 11$:
- $n = 3 \times 11 = 33$, and $\phi(n) = (3 - 1)(11 - 1) = 20$.
- Choose $e = 7$ ($\gcd(7, 20) = 1$).
- Find $d$: $7 \times d \equiv 1 \pmod{20} \implies d = 3$ (since $7 \times 3 = 21 \equiv 1 \pmod{20}$).
- For Plaintext **$M = 2$**:
  - **Encryption**: $C = 2^7 \bmod 33 = 128 \bmod 33 = \mathbf{29}$
  - **Decryption**: $M = 29^3 \bmod 33 = \mathbf{2}$

#### 4. Advantages, Disadvantages & Applications of RSA
- **Advantages**: Provides both confidentiality and digital signatures; no secure channel needed for key exchange.
- **Disadvantages**: Much slower than symmetric encryption (AES/DES).
- **Applications**: SSL/TLS certificates, SSH login, and PGP email security.

---

### Part (ii): Message Digest (MD5 Algorithm)

#### 1. Definition
**MD5 (Message Digest Algorithm 5)** is a cryptographic hash function designed by **Ron Rivest in 1991 (RFC 1321)**. It takes an input message of **arbitrary length**, processes it in **512-bit blocks**, and produces a fixed **128-bit Message Digest** (32 hex digits).

#### 2. Block Diagram of MD5 Processing

```
Input Message ---> [1. Pad bits to 448 mod 512] ---> [2. Append 64-bit Length]
                                                                |
                                                   Multiple of 512-bit Blocks
                                                                |
                                                                v
[3. Initialize Four 32-bit Registers (A, B, C, D)] ---> [4. Compression Function: ]
                                                        [   4 Rounds x 16 Steps   ]
                                                        [   (Total = 64 Steps)    ]
                                                                |
                                                                v
                                                [5. Output 128-bit Message Digest]
```

#### 3. The 5 Steps of MD5 Algorithm
1. **Step 1 (Append Padding Bits)**:
   - The message is padded with a single `1` bit followed by `0` bits (`1000...0`) so that its length in bits equals **$448 \pmod{512}$**. (Padding is always between 1 and 512 bits).
2. **Step 2 (Append 64-Bit Length)**:
   - A **64-bit representation** of the original message length is appended, making the total length an exact multiple of **512 bits** ($448 + 64 = 512$).
3. **Step 3 (Initialize MD Buffer)**:
   - A 128-bit buffer divided into **four 32-bit registers ($A, B, C, D$)** is initialized in little-endian hex:
     - $A = \text{0x67452301}$, $B = \text{0xEFCDAB89}$, $C = \text{0x98BADCFE}$, $D = \text{0x10325476}$.
4. **Step 4 (Process Message in 512-Bit Blocks — 4 Rounds $\times$ 16 Steps)**:
   - Each 512-bit block is split into sixteen 32-bit words $M[0 \dots 15]$ and processed through **4 Rounds of 16 steps each (Total = 64 steps)** using four non-linear functions:
     - **Round 1**: $F(B,C,D) = (B \land C) \lor (\neg B \land D)$
     - **Round 2**: $G(B,C,D) = (B \land D) \lor (C \land \neg D)$
     - **Round 3**: $H(B,C,D) = B \oplus C \oplus D$
     - **Round 4**: $I(B,C,D) = C \oplus (B \lor \neg D)$
   - Step equation: $A \leftarrow B + ((A + g(B,C,D) + M[k] + T[i]) \lll s)$.
5. **Step 5 (Output)**:
   - After all 512-bit blocks are processed, registers $A, B, C, D$ are concatenated to output the **128-bit Message Digest**.

#### 4. Advantages, Disadvantages & Applications of MD5
- **Advantages**: Very fast execution on 32-bit CPUs; compact 128-bit digest.
- **Disadvantages**: Vulnerable to collision attacks ($2^{64}$ Birthday bound); replaced by SHA-256 for security-critical tasks.
- **Applications**: File download integrity verification (`md5sum`), checksums, and data indexing.