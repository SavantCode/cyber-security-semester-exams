# PYQ 10: Explain MD5 Message Digest Algorithm With All Its Steps and Round Functions

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2019 (Q.2b)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of MD5
**MD5 (Message Digest Algorithm 5)** is a widely used cryptographic hash function invented by **Ron Rivest in 1991 (RFC 1321)**.
- It takes an input message of **arbitrary length**, processes it in **512-bit blocks**, and produces a fixed **128-bit Message Digest** (32 hex digits).

---

### 2. Block Diagram of MD5 Algorithm

```
Input Message (M)
       |
       v
[Step 1: Pad with `100...0` so Length = 448 mod 512]
       |
       v
[Step 2: Append 64-bit Original Length -> Multiple of 512 bits (Y_0 ... Y_{L-1})]
       |
       v
[Step 3: Initialize 128-bit Buffer -> Four 32-bit Registers (A, B, C, D)]
       |
       v
[Step 4: Process Each 512-bit Block Through 4 Rounds x 16 Steps = 64 Steps]
       |---> Round 1 (16 steps): Function F(B,C,D) = (B AND C) OR (NOT B AND D)
       |---> Round 2 (16 steps): Function G(B,C,D) = (B AND D) OR (C AND NOT D)
       |---> Round 3 (16 steps): Function H(B,C,D) = B XOR C XOR D
       |---> Round 4 (16 steps): Function I(B,C,D) = C XOR (B OR NOT D)
       |
       v
[Step 5: Output Final 128-Bit Message Digest (A || B || C || D)]
```

---

### 3. Detailed 5-Step Explanation of MD5

#### Step 1: Append Padding Bits
- The message is padded so that its length in bits is congruent to **$448 \pmod{512}$** (leaving 64 bits short of a multiple of 512).
- Padding is **always added** (between 1 and 512 bits), even if the message length is already $448 \pmod{512}$.
- The padding bits consist of a single **`1` bit** followed by the required number of **`0` bits** (`1000...0`).

#### Step 2: Append Message Length (64 Bits)
- A **64-bit representation** of the original message length (before padding) is appended to the padded message (in Little-Endian format).
- If the original length exceeds $2^{64}$, only the low-order 64 bits are used.
- The total message length is now an **exact multiple of 512 bits**, partitioned into $L$ blocks of 512 bits each ($Y_0, Y_1, \dots, Y_{L-1}$). Each 512-bit block is divided into **16 words of 32 bits ($M_0 \dots M_{15}$)**.

#### Step 3: Initialize MD Buffer (Four 32-Bit Registers)
- A **128-bit buffer** holds intermediate and final results using **four 32-bit registers ($A, B, C, D$)** initialized to:
  - **$A$** = `0x67452301`
  - **$B$** = `0xEFCDAB89`
  - **$C$** = `0x98BADCFE`
  - **$D$** = `0x10325476`

#### Step 4: Process Message in 512-Bit Blocks (4 Rounds & Round Functions)
Each 512-bit block passes through **4 Rounds**, and each round consists of **16 steps** ($4 \times 16 = \mathbf{64 \text{ steps}}$).
Each round uses a distinct **non-linear auxiliary boolean function** on 32-bit inputs $(B, C, D)$:

| Round | Steps | Function | Bitwise Formula | Truth-Table Role |
| :--- | :--- | :--- | :--- | :--- |
| **Round 1** | $1 \dots 16$ | **$F(B,C,D)$** | $(B \land C) \lor (\neg B \land D)$ | If $B=1$ then $C$, else $D$ |
| **Round 2** | $17 \dots 32$ | **$G(B,C,D)$** | $(B \land D) \lor (C \land \neg D)$ | If $D=1$ then $B$, else $C$ |
| **Round 3** | $33 \dots 48$ | **$H(B,C,D)$** | $B \oplus C \oplus D$ | 3-input Bitwise XOR Parity |
| **Round 4** | $49 \dots 64$ | **$I(B,C,D)$** | $C \oplus (B \lor \neg D)$ | Non-linear mixing |

- **Mathematical Formula of a Single Step**:
  $$A \leftarrow B + \left((A + g(B,C,D) + M[k] + T[i]) \lll s\right)$$
  where:
  - $g \in \{F, G, H, I\}$ is the round function.
  - $M[k]$ is one of the sixteen 32-bit message sub-blocks.
  - $T[i] = \lfloor 2^{32} \times |\sin(i)| \rfloor$ is the $i$-th 32-bit constant ($i = 1 \dots 64$).
  - $\lll s$ is a left circular shift by $s$ bits.
- After step 64, the updated registers $A, B, C, D$ are added modulo $2^{32}$ to the previous block's chaining variables.

#### Step 5: Final 128-Bit Output
- After all 512-bit blocks are processed, the final output is the **128-bit Message Digest** residing in $A, B, C, D$.

---

### 4. Advantages, Disadvantages & Applications
- **Advantages**: Fast 32-bit bitwise operations; produces a compact 128-bit digest.
- **Disadvantages**: Vulnerable to collision attacks ($2^{64}$ Birthday bound); should not be used for SSL certificates or digital signatures today.
- **Applications**: File download checksum verification (`md5sum`), deduplication, and hash tables.