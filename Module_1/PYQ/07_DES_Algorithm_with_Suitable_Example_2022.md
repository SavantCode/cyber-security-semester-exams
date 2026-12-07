# PYQ 7: Write and Explain DES Algorithm with Suitable Example

**Module**: Module 1  
**Asked in University Exam**:
- **April 2022 — Q.2 (a) [7 Marks]**: *Write and explain Data Encryption Standard (DES) algorithm with the help of suitable example.*

---

## Complete Exam Answer

### 1. Definition of DES
> **Data Encryption Standard (DES)** is a symmetric-key Feistel block cipher standardized by NIST in 1977. It encrypts **64-bit plaintext blocks** into **64-bit ciphertext blocks** using a **56-bit effective secret key** (derived from a 64-bit input key containing 8 parity bits) across **16 rounds**.

---

### 2. Block Diagram of DES Algorithm

```
       64-bit Plaintext Block (M)                      64-bit Key (K)
                 |                                           |
                 v                                           v
   +---------------------------+               +---------------------------+
   | Initial Permutation (IP)  |               |  Permuted Choice 1 (PC-1) |
   +---------------------------+               |   (56-bit Effective Key)  |
                 |                             +---------------------------+
         L_0 (32b) | R_0 (32b)                               |
                 v                                           v
   +---------------------------+     K1 (48b)  +---------------------------+
   |   Round 1: L1 = R0        | <------------ | Left Shift + PC-2         |
   |   R1 = L0 XOR f(R0, K1)   |               +---------------------------+
   +---------------------------+                             |
                 |                                          ...
                ... (Rounds 2 to 15)                        ...
                 |                                           v
   +---------------------------+     K16 (48b) +---------------------------+
   |   Round 16: L16 = R15     | <------------ | Left Shift + PC-2         |
   |   R16 = L15 XOR f(R15,K16)|               +---------------------------+
   +---------------------------+
                 |
                 v
   +---------------------------+
   | 32-bit Swap (R16 || L16)  |
   +---------------------------+
                 |
                 v
   +---------------------------+
   | Final Permutation (IP^-1) |
   +---------------------------+
                 |
                 v
       64-bit Ciphertext Block (C)
```

---

### 3. Step-by-Step DES Algorithm

1. **Input**: Read 64-bit Plaintext $M$ and 64-bit Key $K$.
2. **Subkey Generation**:
   - Pass 64-bit Key $K$ through **PC-1** to drop 8 parity bits and get 56 bits ($C_0, D_0$ of 28 bits each).
   - For each round $i = 1 \text{ to } 16$, apply circular left shifts (1 or 2 bits) and pass through **PC-2** to generate sixteen **48-bit subkeys ($K_1 \dots K_{16}$)**.
3. **Initial Permutation ($IP$)**:
   - Permute the 64-bit Plaintext $M$ using the $IP$ table and split into 32-bit Left Half $L_0$ and 32-bit Right Half $R_0$.
4. **16 Feistel Rounds**:
   - For $i = 1$ to $16$, compute:
     $$L_i = R_{i-1}$$
     $$R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$
   - Where $f(R_{i-1}, K_i)$ performs:
     - **Expansion ($E$-Box)**: Expands 32-bit $R_{i-1}$ to 48 bits.
     - **Key Mixing**: Computes $E(R_{i-1}) \oplus K_i$ (48 bits).
     - **S-Box Substitution**: Passes eight 6-bit chunks through 8 S-Boxes ($S_1 \dots S_8$) to produce 32 bits.
     - **Straight Permutation ($P$-Box)**: Permutes the 32 bits.
5. **Swap & Final Permutation ($IP^{-1}$)**:
   - Swap $L_{16}$ and $R_{16}$ to get $(R_{16} \parallel L_{16})$ and apply $IP^{-1}$ to output the **64-bit Ciphertext $C$**.

---

### 4. Suitable Worked Example (Walkthrough of Round & S-Box Calculation)

*(In a university exam, you cannot calculate 16 full 64-bit rounds by hand, so examiners look for a clear Hexadecimal Block Example + a concrete S-Box 6-bit to 4-bit numerical trace!)*

#### A. Hexadecimal Input/Output Trace Example
- **Plaintext (64-bit Hex)**: `M = 0123456789ABCDEF`
  - In Binary: `0000 0001 0010 0011 ... 1110 1111` (64 bits)
- **64-bit Key (Hex)**: `K = 133457799BBCDFF1`
- **After Initial Permutation ($IP$)**:
  - Left Half $L_0$ (32 bits) = `CC00CCFF`
  - Right Half $R_0$ (32 bits) = `F0AAF0AA`
- **Round 1 Calculation Trace**:
  1. $L_1 = R_0 =$ `F0AAF0AA`.
  2. $R_0$ (`F0AAF0AA` = 32 bits) is expanded by the **$E$-Box** into 48 bits: `785557855555`.
  3. XORed with 48-bit Round 1 Subkey $K_1$ (`1B02EFFC7072`).
  4. Passed through the **8 S-Boxes ($S_1$ to $S_8$)**.

#### B. Concrete S-Box Calculation Example (For First 6-Bit Chunk $B_1$)
Suppose the first 6-bit input entering S-Box $S_1$ is **`011011`**:
1. **Row Selection (Outer 2 bits $b_1 b_6$)**:
   - First bit $b_1 = 0$, Last bit $b_6 = 1$ $\rightarrow$ Binary `01` = **Row 1**.
2. **Column Selection (Inner 4 bits $b_2 b_3 b_4 b_5$)**:
   - Middle 4 bits = `1101` $\rightarrow$ Decimal = **Column 13**.
3. **Table Lookup**:
   - In S-Box $S_1$, the value at **(Row 1, Column 13)** is **`5`**.
   - Converting `5` to 4-bit binary gives **`0101`**.
4. Similarly, all 8 S-Boxes produce $8 \times 4 = 32$ bits, which are permuted by the $P$-Box and XORed with $L_0$ to form $R_1$.
- **Final Ciphertext Output after 16 Rounds & $IP^{-1}$**: `C = 85E813540F0AB405`

---

### 5. Advantages, Disadvantages & Applications

- **Advantages**: Fast hardware execution, strong Avalanche effect, reversible Feistel design.
- **Disadvantages**: 56-bit key is vulnerable to brute-force attacks.
- **Applications**: Banking ATM networks (via 3DES), smart cards, and POS terminals.