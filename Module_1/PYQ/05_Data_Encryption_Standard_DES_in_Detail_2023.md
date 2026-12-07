# PYQ 5: Discuss in Detail About Data Encryption Standard (DES)

**Module**: Module 1  
**Asked in University Exam**:
- **April 2023 — Q.1 (b) [7 Marks]**: *Discuss in detail about Data Encryption Standard.*

---

## Complete Exam Answer

### 1. Definition of DES
> **Data Encryption Standard (DES)** is a symmetric-key **Feistel block cipher** developed by IBM and adopted as a federal standard by NIST in **1977**.
> - DES takes a **64-bit Plaintext block** and a **64-bit Key** (of which **56 bits** are effective key bits and 8 bits are parity bits) and runs **16 identical Feistel rounds** to produce a **64-bit Ciphertext block**.

---

### 2. Key Parameters of DES (At a Glance)
- **Block Size**: 64 bits
- **Key Size**: 56 bits effective (out of 64-bit input key)
- **Number of Rounds**: 16 Rounds
- **Round Subkeys**: 16 Subkeys ($K_1$ to $K_{16}$), each **48 bits** long
- **Number of S-Boxes**: 8 S-Boxes ($S_1$ to $S_8$, each **6 bits in $\rightarrow$ 4 bits out**)

---

### 3. Complete Architecture Diagram of DES

```
       64-bit Plaintext Block                          64-bit Key (with 8 Parity Bits)
                 |                                                   |
                 v                                                   v
   +---------------------------+                       +---------------------------+
   | Initial Permutation (IP)  |                       |  Permuted Choice 1 (PC-1) |
   |   (64 bits -> 64 bits)    |                       |  (64 bits -> 56 bits)     |
   +---------------------------+                       +---------------------------+
                 |                                                   |
         L_0 (32b) | R_0 (32b)                                       v
                 |                                     +---------------------------+
                 v                                     | Circular Left Shifts &    |
   +---------------------------+     48-bit Subkey K1  | Permuted Choice 2 (PC-2)  |
   |         ROUND 1           | <-------------------- | (56 bits -> 48 bits)      |
   +---------------------------+                       +---------------------------+
                 |                                                   |
                ...                  (16 Rounds)                    ...
                 |                                                   |
                 v                                                   v
   +---------------------------+     48-bit Subkey K16 +---------------------------+
   |         ROUND 16          | <-------------------- | Shift & PC-2 for Round 16 |
   +---------------------------+                       +---------------------------+
                 |
                 v
   +---------------------------+
   | 32-bit Swap (R_16 || L_16)|
   +---------------------------+
                 |
                 v
   +---------------------------+
   | Final Permutation (IP^-1) |
   +---------------------------+
                 |
                 v
       64-bit Ciphertext Block
```

---

### 4. Step-by-Step Working of DES

#### Step 1: Initial Permutation ($IP$)
- The 64-bit plaintext block undergoes a fixed bit-level transposition called **Initial Permutation ($IP$)**.
- The permuted 64-bit block is split into two 32-bit halves:
  - **Left Half ($L_0$)**: 32 bits
  - **Right Half ($R_0$)**: 32 bits

#### Step 2: 16 Identical Feistel Rounds
In each round $i$ ($1 \le i \le 16$), the halves are updated using the formulas:
$$L_i = R_{i-1}$$
$$R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$

Inside the **Mangler / Round Function $f(R_{i-1}, K_i)$**, 4 operations take place:
1. **Expansion Permutation ($E$-Box)**: Expands the 32-bit $R_{i-1}$ to **48 bits** by duplicating boundary bits across eight 4-bit groups.
2. **XOR with Round Key ($K_i$)**: The 48-bit expanded $R_{i-1}$ is XORed with the 48-bit Round Subkey $K_i$.
3. **S-Box Substitution (8 S-Boxes)**: The 48-bit result is divided into eight 6-bit blocks. Each S-Box takes **6 bits** (outer 2 bits $b_1 b_6$ select Row `0–3`; inner 4 bits $b_2 b_3 b_4 b_5$ select Column `0–15`) and outputs **4 bits**, compressing 48 bits back to **32 bits**.
4. **Straight Permutation ($P$-Box)**: Permutes the 32 bits from the S-Boxes to provide diffusion.

#### Step 3: 32-Bit Swap
- After Round 16, the left and right halves ($L_{16}$ and $R_{16}$) are swapped to form a 64-bit block.

#### Step 4: Final Permutation ($IP^{-1}$)
- The 64-bit block passes through the **Inverse Initial Permutation ($IP^{-1}$)** to produce the final **64-bit Ciphertext**.

---

### 5. Subkey Generation (Key Schedule)
1. **PC-1**: Removes 8 parity bits from the 64-bit key, leaving **56 bits** split into two 28-bit halves ($C_0$ and $D_0$).
2. **Left Shifts**: In each round, $C_i$ and $D_i$ are shifted left by **1 bit** (rounds $1, 2, 9, 16$) or **2 bits** (all other rounds).
3. **PC-2**: Selects and permutes **48 bits** out of the 56 bits to form subkey $K_i$.

---

### 6. DES Decryption
Decryption uses the **exact same algorithm**, except the 16 subkeys are fed in reverse order: **$K_{16}, K_{15}, \dots, K_1$**.

---

### 7. Advantages, Disadvantages & Applications

- **Advantages**:
  1. Strong **Avalanche Effect** (1-bit change in plaintext flips ~34 bits in ciphertext).
  2. Very fast in hardware circuits; identical hardware for encryption and decryption.
- **Disadvantages**:
  1. **56-bit key is too short** ($2^{56}$ keys can be cracked by modern Brute-Force machines in hours).
  2. 64-bit block size is small compared to modern 128-bit AES.
- **Applications**:
  1. Used as the core building block of **Triple DES (3DES)** in ATM PIN pads, EMV smart bank cards, and legacy banking networks.