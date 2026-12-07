# Topic 8: Data Encryption Standard (DES), Double DES & Triple DES

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **Data Encryption Standard (DES)** is a symmetric-key **Feistel block cipher** developed by IBM (based on Horst Feistel's *Lucifer* cipher) and adopted by the US National Institute of Standards and Technology (NIST) in **1977**.
> - It encrypts data in **64-bit blocks** using an effective **56-bit secret key** over **16 identical rounds** of substitution and permutation.

---

## 2. Quick DES Numbers to Memorize for Exam

Write this summary box at the top of your exam answer to impress the examiner immediately:

| DES Parameter | Exact Value |
| :--- | :--- |
| **Cipher Type** | Symmetric Feistel Block Cipher |
| **Plaintext Block Size** | **64 bits** |
| **Ciphertext Block Size** | **64 bits** |
| **Initial Key Size Given** | **64 bits** (includes 8 parity bits at positions $8, 16, 24, 32, 40, 48, 56, 64$) |
| **Effective Secret Key Size** | **56 bits** (used for actual encryption) |
| **Total Number of Rounds** | **16 Rounds** |
| **Number of Subkeys** | **16 Subkeys** ($K_1, K_2, \dots, K_{16}$) |
| **Size of Each Round Subkey** | **48 bits** |
| **Number of S-Boxes** | **8 S-Boxes** ($S_1$ to $S_8$, each takes **6 bits in $\rightarrow$ 4 bits out**) |

---

## 3. Overall Block Diagram of DES Encryption

*(Draw this clean vertical flow diagram in the exam)*

![alt text](image.png)

```
       64-bit Plaintext Block                          64-bit Key (with 8 Parity Bits)
                 |                                                   |
                 v                                                   v
   +---------------------------+                       +---------------------------+
   | Initial Permutation (IP)  |                       |  Permuted Choice 1 (PC-1) |
   |   (64 bits -> 64 bits)    |                       |  (Drops 8 parity bits ->  |
   +---------------------------+                       |   56-bit Effective Key)   |
                 |                                     +---------------------------+
        Splits into Two Halves                                       |
         L_0 (32b) | R_0 (32b)                                       v
                 |                                     +---------------------------+
                 v                                     | Left Circular Shifts &    |
   +---------------------------+     48-bit Subkey K1  | Permuted Choice 2 (PC-2)  |
   |         ROUND 1           | <-------------------- | (56 bits -> 48 bits)      |
   +---------------------------+                       +---------------------------+
                 |                                                   |
                 v                                                   v
                ...                  (16 Identical                   ...
                 |                    Feistel Rounds)                |
                 v                                                   v
   +---------------------------+     48-bit Subkey K16 +---------------------------+
   |         ROUND 16          | <-------------------- | Shift & PC-2 for Round 16 |
   +---------------------------+                       +---------------------------+
                 |
                 v
   +---------------------------+
   |      32-bit Swap          |
   |    (Swaps L_16 and R_16)  |
   +---------------------------+
                 |
                 v
   +---------------------------+
   | Final Permutation (IP^-1) |
   |  (Inverse of IP: 64 bits) |
   +---------------------------+
                 |
                 v
       64-bit Ciphertext Block
```

---

## 4. Step-by-Step Working of DES

DES encryption happens in **4 main phases**:

### Phase 1: Initial Permutation ($IP$)
- The 64-bit plaintext block first passes through a fixed bit-shuffling table called **Initial Permutation ($IP$)**.
- It rearranges the 64 bits according to a predefined table (e.g., bit 58 moves to position 1, bit 50 moves to position 2, etc.).
- After $IP$, the 64-bit output is divided into two 32-bit halves:
  - **Left Half ($L_0$)**: 32 bits
  - **Right Half ($R_0$)**: 32 bits

### Phase 2: 16 Identical Feistel Rounds
- For each round $i = 1, 2, \dots, 16$, the 32-bit halves are processed using the 48-bit round subkey $K_i$:
  $$L_i = R_{i-1}$$
  $$R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$
- Inside the **Round Function $f(R_{i-1}, K_i)$**, four sub-steps happen:
  1. **Expansion Permutation ($E$-Box)**: Expands $R_{i-1}$ from **32 bits to 48 bits**.
  2. **Key Mixing (XOR)**: XORs the 48-bit expanded $R_{i-1}$ with the 48-bit Round Subkey $K_i$.
  3. **Substitution (8 S-Boxes)**: Splits the 48 bits into eight 6-bit chunks. Each S-Box converts **6 bits into 4 bits**, compressing 48 bits back down to **32 bits**.
  4. **Straight Permutation ($P$-Box)**: Permutes the 32 bits from the S-Boxes to spread bits across different S-Boxes in the next round.

### Phase 3: 32-Bit Swap
- After Round 16 finishes, the Left Half ($L_{16}$) and Right Half ($R_{16}$) are **swapped** one final time to form the 64-bit pre-output $(R_{16} \parallel L_{16})$.
- This swap allows the exact same algorithm to be used for both Encryption and Decryption!

### Phase 4: Final Permutation ($IP^{-1}$)
- The 64-bit swapped block passes through the **Inverse Initial Permutation ($IP^{-1}$)**, which is the exact reverse of $IP$.
- The output is the final **64-bit Ciphertext Block**.

---

## 5. DES Key Generation (Subkey Schedule)

How does DES create sixteen 48-bit subkeys ($K_1$ to $K_{16}$) from a 64-bit key?
1. **Permuted Choice 1 (PC-1)**: Takes the 64-bit input key, removes every 8th bit ($8, 16, 24, 32, 40, 48, 56, 64$ used as parity bits), and permutes the remaining **56 bits**.
2. **Split into $C_0$ and $D_0$**: The 56 bits are divided into two 28-bit halves: $C_0$ (28 bits) and $D_0$ (28 bits).
3. **Left Circular Shifts**: In each of the 16 rounds, $C_{i-1}$ and $D_{i-1}$ are circularly shifted left by **1 bit** (in rounds $1, 2, 9, 16$) or **2 bits** (in all other rounds).
4. **Permuted Choice 2 (PC-2)**: Combines $C_i$ and $D_i$ (56 bits) and selects/permutes **48 bits** to output the Round Subkey $K_i$.

---

## 6. DES Decryption

- Because DES is a Feistel cipher, **DES Decryption uses the exact same algorithm and hardware as DES Encryption**, with only ONE difference:
  - The 16 round subkeys are applied in **reverse order**: $K_{16}$ in Round 1, $K_{15}$ in Round 2, ..., down to $K_1$ in Round 16.

---

## 7. Strengths & Weaknesses of DES (Why DES Failed)

### Strengths of DES
1. **Strong Avalanche Effect**: Changing 1 bit of plaintext flips ~34 bits of the 64-bit ciphertext.
2. **Non-Linear S-Boxes**: The 8 S-Boxes were carefully designed by IBM and NSA to resist **Differential Cryptanalysis**.
3. **Fast in Hardware**: Bitwise permutations and small lookup tables run very fast on silicon chips.

### Weaknesses of DES
1. **56-Bit Key is Too Small (Main Weakness!)**:
   - Total possible keys = $2^{56} \approx 7.2 \times 10^{16}$ keys.
   - In 1998, the Electronic Frontier Foundation built a machine called **"Deep Crack"** that broke DES in **56 hours** (and later in 22 hours) using a Brute-Force attack!
2. **Weak and Semi-Weak Keys**: DES has 4 weak keys for which encryption and decryption become identical ($E_K(E_K(P)) = P$).
3. **Small 64-Bit Block Size**: Vulnerable to the Sweet32 birthday attack when encrypting gigabytes of data.

---

## 8. Double DES and Triple DES (3DES)

To fix the short 56-bit key of DES without designing a brand-new cipher from scratch, two extensions were created:

### A. Double DES (2DES) & Meet-in-the-Middle Attack
- Uses two 56-bit keys ($K_1, K_2$, total 112 bits): $C = E_{K_2}(E_{K_1}(P))$.
- **Why Double DES is NOT used**: It fails due to the **Meet-in-the-Middle Attack**. An attacker with one Known-Plaintext pair $(P, C)$ encrypts $P$ with all $2^{56}$ keys to get $X = E_{K_1}(P)$ and decrypts $C$ with all $2^{56}$ keys to get $X = D_{K_2}(C)$, reducing the effort from $2^{112}$ down to just **$2^{57}$ operations**!

### B. Triple DES (3DES)
- Applies DES **three times** using the **EDE (Encrypt–Decrypt–Encrypt)** sequence:
  $$C = E_{K_3}(D_{K_2}(E_{K_1}(P)))$$

```
                +---------+       +---------+       +---------+
Plaintext P --->| DES Enc |------>| DES Dec |------>| DES Enc |---> Ciphertext C
                +---------+       +---------+       +---------+
                     ^                 ^                 ^
                     |                 |                 |
                  Key K1            Key K2            Key K3
```

- **Why is the middle step Decryption ($D_{K_2}$)?**
  - For **Backward Compatibility** with old Single-DES systems! If you set $K_1 = K_2 = K_3$, the first two steps cancel out and it acts just like Single DES.
- **Key Length of 3DES**:
  - **2-Key 3DES ($K_1 = K_3$)**: **112 bits** effective key length.
  - **3-Key 3DES ($K_1, K_2, K_3$ all different)**: **168 bits** effective key length.

---

## 9. Applications of DES and 3DES

1. **ATM PIN Encryption & Banking (ISO 9564)**: Banks worldwide used 3DES for decades to encrypt 4-digit PIN blocks sent from ATM machines.
2. **EMV Smart Debit/Credit Cards**: Chip cards use 3DES for transaction authentication.
3. **Legacy VPNs & UNIX Passwords**: Early IPsec VPNs and the classic UNIX `crypt()` password function were built on DES.