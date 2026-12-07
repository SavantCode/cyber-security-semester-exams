# Topic 7: Secure Hash Algorithm (SHA / SHA-1) & Comparison with MD5

---

## 1. Simple Definition
The **Secure Hash Algorithm (SHA)** is a family of cryptographic hash functions designed by the **National Security Agency (NSA)** and published by **NIST (National Institute of Standards and Technology)** as a U.S. Federal Information Processing Standard (**FIPS 180**).

- **SHA-0** was published in 1993, and **SHA-1** (the most famous version asked in university exams) was published in **1995**.
- **SHA-1** takes an input message of maximum length $< 2^{64}$ bits, processes it in **512-bit blocks**, and produces a **160-bit Message Digest**.
- Later versions include **SHA-2** (SHA-224, SHA-256, SHA-384, SHA-512) and **SHA-3** (Keccak).

---

## 2. Quick Numbers Table for SHA-1 (Memorize for Exam)

| Parameter | Value in SHA-1 |
| :--- | :--- |
| **Designer & Year** | NSA & NIST (1995) |
| **Maximum Input Message Length** | $< 2^{64}$ bits |
| **Input Block Size** | **512 bits** |
| **Output Message Digest Size** | **160 bits** (40 hexadecimal characters) |
| **Chaining Variables (Buffers)** | **5 Registers ($A, B, C, D, E$)** of **32 bits** each ($5 \times 32 = 160$ bits) |
| **Number of Rounds & Steps** | **4 Rounds $\times$ 20 Steps = 80 Steps** per 512-bit block |
| **Word Expansion** | 16 words of 32 bits are expanded into **80 words ($W_0 \dots W_{79}$)** |
| **Byte Ordering (Endianness)** | **Big-Endian** |

---

## 3. Overall Block Diagram of SHA-1

```
+-------------------------------------------------------------------------+
| STEP 1: Append Padding Bits (`1000...0`) so Length = 448 mod 512        |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 2: Append 64-bit Original Length -> Total Multiple of 512 Bits     |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 3: Initialize 160-bit Buffer: Five 32-bit Registers (A, B, C, D, E)|
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 4: Expand 512-bit Block (16 Words) into 80 Words (W_0 to W_79)     |
|         Process Through 4 Rounds of 20 Steps Each (Total = 80 Steps):   |
|                                                                         |
|         [ Round 1 (Steps 0-19):   f1(B,C,D), Constant K1 ]              |
|                              |                                          |
|         [ Round 2 (Steps 20-39):  f2(B,C,D), Constant K2 ]              |
|                              |                                          |
|         [ Round 3 (Steps 40-59):  f3(B,C,D), Constant K3 ]              |
|                              |                                          |
|         [ Round 4 (Steps 60-79):  f4(B,C,D), Constant K4 ]              |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 5: Final Output = 160-Bit Message Digest (A || B || C || D || E)   |
+-------------------------------------------------------------------------+
```

---

## 4. Detailed Step-by-Step Working of SHA-1

### Step 1: Append Padding Bits
- The message is padded so its length is congruent to **$448 \pmod{512}$**.
- Padding is **always added** (1 to 512 bits), starting with a single **`1` bit** followed by **`0` bits** (`1000...0`).

### Step 2: Append Length (64 Bits)
- A **64-bit unsigned integer** (in Big-Endian format) representing the original message length before padding is appended.
- The resulting message is an exact multiple of **512 bits**, divided into blocks $Y_0, Y_1, \dots, Y_{L-1}$.

### Step 3: Initialize 160-Bit MD Buffer (Five 32-Bit Registers)
SHA-1 uses **five 32-bit registers ($A, B, C, D, E$)** to hold the 160-bit state ($5 \times 32 = 160$ bits):
- **$A$** = `0x67452301`
- **$B$** = `0xEFCDAB89`
- **$C$** = `0x98BADCFE`
- **$D$** = `0x10325476`
- **$E$** = `0xC3D2E1F0` *(5th register added in SHA-1!)*

### Step 4: Process 512-Bit Block in 80 Steps (4 Rounds $\times$ 20 Steps)
1. **Word Expansion ($16 \to 80$ Words)**:
   - The 512-bit block is initially split into sixteen 32-bit words $W_0, W_1, \dots, W_{15}$.
   - The remaining 64 words ($W_{16}$ to $W_{79}$) are generated using XOR and left circular shift by 1 bit:
     $$W_t = (W_{t-16} \oplus W_{t-14} \oplus W_{t-8} \oplus W_{t-3}) \lll 1 \quad \text{for } 16 \le t \le 79$$
2. **Round Functions & Constants**:
   Each of the 4 rounds (20 steps each) uses a logical function $f_t(B, C, D)$ and an additive constant $K_t$:

| Round | Steps $t$ | Logical Function $f_t(B, C, D)$ | Constant $K_t$ |
| :--- | :--- | :--- | :--- |
| **Round 1** | $0 \text{ to } 19$ | $(B \land C) \lor (\neg B \land D)$ *(Conditional)* | `0x5A827999` ($\lfloor 2^{30}\sqrt{2}\rfloor$) |
| **Round 2** | $20 \text{ to } 39$ | $B \oplus C \oplus D$ *(Parity)* | `0x6ED9EBA1` ($\lfloor 2^{30}\sqrt{3}\rfloor$) |
| **Round 3** | $40 \text{ to } 59$ | $(B \land C) \lor (B \land D) \lor (C \land D)$ *(Majority)* | `0x8F1BBCDC` ($\lfloor 2^{30}\sqrt{5}\rfloor$) |
| **Round 4** | $60 \text{ to } 79$ | $B \oplus C \oplus D$ *(Parity)* | `0xCA62C1D6` ($\lfloor 2^{30}\sqrt{10}\rfloor$) |

#### Diagram of a Single Elementary SHA-1 Step ($t = 0 \dots 79$):
```
    A              B              C              D              E
    |              |              |              |              |
    |              +--------------+--------------+              |
    |              |              |              |              |
    |              |              v              |              |
    |              |        +-----------+        |              |
    |              |        | f_t(B,C,D)|        |              |
    |              |        +-----------+        |              |
    |              |              |              |              |
    |              |              +------------>(+)<------------+
    |              |                             |
    +---[ <<< 5 ]--|--------------------------->(+)
    |              |                             |
    |              |             W_t ----------->(+)
    |              |                             |
    |              |             K_t ----------->(+)
    |              |                             |
    |              |     +-----------------------+
    |              |     |
    |        [ <<< 30 ]  |
    |              |     |
    |    +---------+     |     +--------------+--------------+
    |    |               |     |              |              |
    |    |      +--------+     |              |              |
    v    v      v              |              v              v
    B    C      A              |              D              E
  (New)(New)  (New)                         (New)          (New)
```
- **Single Step Equations**:
  $$\text{TEMP} = (A \lll 5) + f_t(B, C, D) + E + W_t + K_t$$
  $$E = D, \quad D = C, \quad C = (B \lll 30), \quad B = A, \quad A = \text{TEMP}$$

### Step 5: Final 160-Bit Output
After all 80 steps, the registers $A, B, C, D, E$ are added modulo $2^{32}$ to their values from before the block was processed. After the last 512-bit block, the final **160-bit Message Digest** is emitted.

---

## 5. Comparison Table: MD5 vs. SHA-1 (Frequently Asked in Exam)

| Feature | MD5 (Message Digest 5) | SHA-1 (Secure Hash Algorithm 1) |
| :--- | :--- | :--- |
| **Message Digest Size** | **128 bits** (32 hex chars) | **160 bits** (40 hex chars) |
| **Input Block Size** | 512 bits | 512 bits |
| **Number of Registers** | **4 Registers** ($A, B, C, D$) of 32 bits | **5 Registers** ($A, B, C, D, E$) of 32 bits |
| **Number of Steps / Rounds** | **64 steps** (4 rounds $\times$ 16 steps) | **80 steps** (4 rounds $\times$ 20 steps) |
| **Unique Additive Constants** | 64 different constants $T[1 \dots 64]$ | 4 constants $K_1, K_2, K_3, K_4$ |
| **Endianness** | Little-Endian | Big-Endian |
| **Execution Speed** | Faster (fewer steps & registers) | Slightly slower (~25% more steps) |
| **Brute-Force Pre-Image Security** | $2^{128}$ operations | $2^{160}$ operations (More secure) |
| **Birthday Collision Resistance** | $2^{64}$ operations | $2^{80}$ operations (More secure) |

---

## 6. Overview of SHA-2 Family (SHA-256 and SHA-512)
Because SHA-1 collisions were practically demonstrated in 2017 (SHAttered attack), modern systems use **SHA-2**:
- **SHA-256**: Uses **512-bit input blocks**, **eight 32-bit registers ($A \dots H$)**, **64 steps**, and produces a **256-bit digest**.
- **SHA-512**: Uses **1024-bit input blocks**, **eight 64-bit registers ($A \dots H$)**, **80 steps**, and produces a **512-bit digest**.

---

## 7. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Strong avalanche effect and one-way pre-image resistance.
  2. Standardized across all hardware/software platforms (NIST FIPS 180-4).
- **Disadvantages**:
  1. SHA-0 and SHA-1 are deprecated for SSL certificates due to collision attacks; SHA-256 or SHA-3 must be used for new systems.
- **Applications**:
  1. **TLS/SSL Digital Certificates** and **Digital Signatures (DSS/DSA)**.
  2. **Git Version Control** (identifies every commit and file blob using hashes).
  3. **Bitcoin Proof-of-Work Mining** (uses SHA-256).