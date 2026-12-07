# PYQ 7: What Is Secure Hash Algorithm (SHA)? Explain All Steps Involved in SHA

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2023 (Q.4b)** & **April 2022 (Q.4b-ii)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Secure Hash Algorithm (SHA)
The **Secure Hash Algorithm (SHA)** is a standard cryptographic hash function developed by the **National Security Agency (NSA)** and published by **NIST in 1995 (FIPS 180-1)**.
- **SHA-1** accepts an input message of any length less than $2^{64}$ bits, processes the message in **512-bit blocks**, and produces a fixed-length **160-bit Message Digest** (40 hexadecimal digits).
- It is designed to be a **one-way, collision-resistant** function used in Digital Signatures (DSS), SSL/TLS, and data integrity verification.

---

### 2. Block Diagram of SHA-1 Architecture

```
+-----------------------------------------------------------------------+
| STEP 1: Append Padding Bits (`100...0`) so Length = 448 mod 512       |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| STEP 2: Append 64-Bit Original Message Length -> Multiple of 512 Bits |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| STEP 3: Initialize 160-Bit Buffer -> 5 Registers (A, B, C, D, E)      |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| STEP 4: Process Each 512-Bit Block in 4 Rounds x 20 Steps (80 Steps)  |
|         - Expand 16 words (32-bit) into 80 words (W_0 ... W_79)       |
|         - Round 1 (Steps 0-19):  f1(B,C,D), Constant K1               |
|         - Round 2 (Steps 20-39): f2(B,C,D), Constant K2               |
|         - Round 3 (Steps 40-59): f3(B,C,D), Constant K3               |
|         - Round 4 (Steps 60-79): f4(B,C,D), Constant K4               |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
| STEP 5: Final Output = 160-Bit Message Digest (A || B || C || D || E) |
+-----------------------------------------------------------------------+
```

---

### 3. All 5 Steps Involved in SHA-1 (Detailed Explanation)

#### Step 1: Append Padding Bits
- The input message is padded so that its length in bits is congruent to **$448 \pmod{512}$**.
- Padding is **always performed** (from 1 to 512 bits), even if the message is already the desired length.
- Padding consists of a **single `1` bit** followed by the necessary number of **`0` bits** (`1000...0`).

#### Step 2: Append Length (64 Bits)
- A **64-bit block** (treated as an unsigned Big-Endian integer) containing the length of the original message before padding is appended to the message.
- The total length of the expanded message is now an **exact multiple of 512 bits** ($N \times 512$ bits).

#### Step 3: Initialize the 160-Bit MD Buffer
- A **160-bit buffer** is used to hold intermediate and final hash values.
- It consists of **five 32-bit registers ($A, B, C, D, E$)** initialized to the following Big-Endian hexadecimal values:
  - **$A$** = `0x67452301`
  - **$B$** = `0xEFCDAB89`
  - **$C$** = `0x98BADCFE`
  - **$D$** = `0x10325476`
  - **$E$** = `0xC3D2E1F0`

#### Step 4: Process Message in 512-Bit Blocks (80 Steps)
The heart of SHA-1 is a module that processes each 512-bit block through **4 Rounds of 20 steps each (Total = 80 steps)**:
1. **Word Expansion ($16 \to 80$ Words)**:
   - The 512-bit block is divided into sixteen 32-bit words $W_0, W_1, \dots, W_{15}$.
   - The remaining 64 words ($W_{16}$ to $W_{79}$) are derived using:
     $$W_t = (W_{t-16} \oplus W_{t-14} \oplus W_{t-8} \oplus W_{t-3}) \lll 1$$
2. **Round Logical Functions $f_t(B, C, D)$ and Constants $K_t$**:

| Round | Steps ($t$) | Function $f_t(B, C, D)$ | Constant $K_t$ |
| :--- | :--- | :--- | :--- |
| **Round 1** | $0 \dots 19$ | $(B \land C) \lor (\neg B \land D)$ | `0x5A827999` |
| **Round 2** | $20 \dots 39$ | $B \oplus C \oplus D$ | `0x6ED9EBA1` |
| **Round 3** | $40 \dots 59$ | $(B \land C) \lor (B \land D) \lor (C \land D)$ | `0x8F1BBCDC` |
| **Round 4** | $60 \dots 79$ | $B \oplus C \oplus D$ | `0xCA62C1D6` |

3. **Single Step Update Operation**:
   In each step $t$ ($0 \le t \le 79$), the 5 registers are updated as:
   $$\text{TEMP} = (A \lll 5) + f_t(B, C, D) + E + W_t + K_t$$
   $$E = D, \quad D = C, \quad C = (B \lll 30), \quad B = A, \quad A = \text{TEMP}$$
4. **Block Addition**:
   After all 80 steps, the resulting $A, B, C, D, E$ values are added modulo $2^{32}$ to the buffer values from before the block started.

#### Step 5: Output (160-Bit Message Digest)
- After all $N$ 512-bit blocks have been processed, the output from the final stage is the **160-bit Message Digest**.

---

### 4. Advantages, Disadvantages & Applications of SHA
- **Advantages**:
  1. Stronger security than MD5 (160-bit digest vs. 128-bit; 80 steps vs. 64 steps).
  2. Newer SHA-2 variants (**SHA-256, SHA-512**) have zero known practical collisions.
- **Disadvantages**:
  1. Slightly slower than MD5 due to 80 steps and 5 registers.
  2. SHA-1 is now deprecated for web certificates in favor of **SHA-256**.
- **Applications**:
  1. **Digital Signature Standard (DSS)**, **SSL/TLS Certificates**, **Git Commit Hashes**, and **Bitcoin Mining (SHA-256)**.