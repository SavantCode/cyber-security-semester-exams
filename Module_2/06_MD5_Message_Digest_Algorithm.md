# Topic 6: Message Digest Algorithm 5 (MD5)

---

## 1. Simple Definition
**MD5 (Message Digest Algorithm 5)** is a widely known cryptographic hash function designed by **Ron Rivest in 1991** (published as **RFC 1321**) to replace the older MD4 algorithm.

- **Input**: Message of **arbitrary length** (processed in **512-bit blocks**).
- **Output**: Fixed **128-bit Message Digest** (represented as 32 hexadecimal digits).
- **Internal Structure**: Uses **4 Chaining Registers ($A, B, C, D$)** of 32 bits each and processes each 512-bit block through **4 Rounds of 16 steps each (Total = 64 steps)**.

---

## 2. Quick Numbers Table for MD5 (Memorize for Exam)

| Parameter | Value in MD5 |
| :--- | :--- |
| **Designer & Year** | Ron Rivest (1991) |
| **Input Block Size** | **512 bits** (divided into sixteen 32-bit sub-blocks $M_0 \dots M_{15}$) |
| **Length Field Size** | **64 bits** (appended after padding so length $\equiv 448 \pmod{512}$) |
| **Output Digest Size** | **128 bits** (32 hex characters) |
| **Chaining Variables (Buffers)** | **4 Registers ($A, B, C, D$)** of **32 bits** each ($4 \times 32 = 128$ bits) |
| **Number of Rounds** | **4 Rounds** per 512-bit block |
| **Steps per Round** | **16 Steps** per round (**Total = $4 \times 16 = 64$ steps**) |
| **Byte Ordering (Endianness)** | **Little-Endian** |

---

## 3. Overall Block Diagram of MD5 Algorithm

```
+-------------------------------------------------------------------------+
| STEP 1: Append Padding Bits (`1000...0`) so Length = 448 mod 512        |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 2: Append 64-bit Original Length -> Total Multiple of 512 Bits     |
|         Break into N blocks of 512 bits: Y_0, Y_1, ..., Y_{N-1}         |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 3: Initialize 128-bit MD Buffer: फोर 32-bit Registers (A, B, C, D) |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 4: Process Each 512-Bit Block Y_q Through 4 Rounds (16 Steps Each) |
|                                                                         |
|              +-----> [ Round 1: Function F (16 Steps) ]                 |
|              |               |                                          |
|   512-Bit    |               v                                          |
|   Block Y_q -+-----> [ Round 2: Function G (16 Steps) ]                 |
|   (16 words  |               |                                          |
|    of 32b)   |               v                                          |
|              +-----> [ Round 3: Function H (16 Steps) ]                 |
|              |               |                                          |
|              |               v                                          |
|              +-----> [ Round 4: Function I (16 Steps) ]                 |
|                              |                                          |
|                              v                                          |
|                Add to Previous Buffer (A, B, C, D)                      |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| STEP 5: Final Output = 128-Bit Message Digest (A || B || C || D)        |
+-------------------------------------------------------------------------+
```

---

## 4. Detailed 5-Step Working of MD5 (Write This in Exam)

### Step 1: Append Padding Bits
- The input message is padded so that its length in bits is **congruent to $448 \pmod{512}$** (i.e., leaving exactly $512 - 448 = 64$ bits at the end).
- **Important Rule**: Padding is ** ALWAYS added**, even if the message length is already $448 \pmod{512}$ (in that case, 512 bits of padding are added).
- Therefore, the number of padding bits is between **1 and 512 bits**.
- The padding consists of a **single `1` bit** followed by the required number of **`0` bits** (`1000...0`).

### Step 2: Append Message Length (64 Bits)
- A **64-bit representation** of the original message length (before padding) is appended to the end of the padded message.
- Now the total message length is an **exact multiple of 512 bits** ($448 + 64 = 512$).
- The message is split into $L$ blocks of **512 bits** each ($Y_0, Y_1, \dots, Y_{L-1}$). Each 512-bit block is further divided into **16 words of 32 bits each** ($M_0, M_1, \dots, M_{15}$).

### Step 3: Initialize MD Buffer (Four 32-Bit Registers)
A **128-bit buffer** is used to hold intermediate and final hash results. It consists of **four 32-bit registers ($A, B, C, D$)** initialized to the following hexadecimal values (stored in little-endian format):
- **$A$** = `0x67452301`
- **$B$** = `0xEFCDAB89`
- **$C$** = `0x98BADCFE`
- **$D$** = `0x10325476`
*(Easy Memory Trick: Notice $A$ and $B$ count up `01 23 45 67 89 AB CD EF`, and $C$ and $D$ count back down `FE DC BA 98 76 54 32 10`!)*

### Step 4: Process Message in 512-Bit Blocks (4 Rounds $\times$ 16 Steps)
- The heart of MD5 is a compression function consisting of **4 Rounds**, where each round performs **16 operations** (Total = **64 steps**).
- Each round uses a different **non-linear auxiliary boolean function ($F, G, H, I$)** on buffers $B, C, D$:

| Round | Steps | Function Name | Bitwise Formula on $(B, C, D)$ |
| :--- | :--- | :--- | :--- |
| **Round 1** | $1 \text{ to } 16$ | $F(B, C, D)$ | $(B \land C) \lor (\neg B \land D)$ |
| **Round 2** | $17 \text{ to } 32$ | $G(B, C, D)$ | $(B \land D) \lor (C \land \neg D)$ |
| **Round 3** | $33 \text{ to } 48$ | $H(B, C, D)$ | $B \oplus C \oplus D$ |
| **Round 4** | $49 \text{ to } 64$ | $I(B, C, D)$ | $C \oplus (B \lor \neg D)$ |

#### Diagram of a Single Elementary MD5 Step:
```
     A               B               C               D
     |               |               |               |
     |               +-------+-------+-------+       |
     |               |       |               |       |
     |               |       v               |       |
     |               |  +---------+          |       |
     |               |  |g(B,C,D) |          |       |
     |               |  +---------+          |       |
     |               |       |               |       |
     +------------->(+)<-----+               |       |
                     |                       |       |
      M[k] -------->(+)                      |       |
                     |                       |       |
      T[i] -------->(+)                      |       |
                     |                       |       |
                  [ <<< s ] (Circular Left Shift)    |
                     |                       |       |
                     +------(+)<-------------+       |
                     |       |                       |
     +---------------+-------|-----------------------+
     |                       |       |               |
     v                       v       v               v
     A                       B       C               D
```
- **Single Step Equation**:
  $$A \leftarrow B + \left((A + g(B,C,D) + M[k] + T[i]) \lll s\right)$$
  where:
  - $M[k]$ = one of the sixteen 32-bit message words from the current 512-bit block.
  - $T[i]$ = $i$-th 32-bit constant from a 64-element table derived from the sine function: $\lfloor 2^{32} \times |\sin(i)| \rfloor$.
  - $\lll s$ = circular left shift by $s$ bits.
- After all 4 rounds (64 steps), the outputs are added modulo $2^{32}$ to the initial values of $A, B, C, D$.

### Step 5: Output (128-Bit Digest)
After all $L$ blocks of 512 bits have been processed, the final 128-bit Message Digest is the concatenation of the four 32-bit registers **$A, B, C, D$**.

---

## 5. Advantages, Disadvantages & Applications of MD5
- **Advantages**:
  1. Very fast execution on 32-bit processors using simple bitwise operations ($\land, \lor, \oplus, \neg$, shifts, and additions).
  2. Compact 128-bit (32 hex character) output is easy to store and compare.
- **Disadvantages**:
  1. **Cryptographically Broken for Collisions**: Researchers (Wang et al., 2004) demonstrated that MD5 collisions can be generated in seconds on a standard computer.
  2. Vulnerable to **Birthday Attacks** ($2^{64}$ complexity) and **Rainbow Table Attacks** for unsalted passwords.
- **Applications**:
  1. **Non-Cryptographic File Integrity Checksums**: Checking whether a downloaded file was corrupted due to network errors (`md5sum`).
  2. **Database Partitioning & Caching Keys**: Fast hashing of URLs or cache keys. *(Note: For security/passwords/certificates, SHA-256 is now used instead).*