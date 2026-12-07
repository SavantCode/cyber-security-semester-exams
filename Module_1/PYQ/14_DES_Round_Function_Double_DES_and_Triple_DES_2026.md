# PYQ 14: Explain the DES Round Function, Double DES, and Triple DES (3DES)

**Module**: Module 1  
**Exam Status**: **High-Probability 2026 Exam Question (Module 1 Syllabus Topic: Round Function & DES Variants)**

---

## Complete Exam Answer

### 1. Part A: The DES Round Function $f(R_{i-1}, K_i)$

#### Definition
> In each of the 16 rounds of DES, the **Round Function $f(R_{i-1}, K_i)$** (also called the **Mangler Function**) takes the **32-bit Right Half ($R_{i-1}$)** and the **48-bit Round Subkey ($K_i$)** and produces a **32-bit scrambled output** according to:
$$L_i = R_{i-1}, \quad R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$

#### Diagram of the DES Round Function
```
               32-bit Right Half: R_(i-1)
                          |
                          v
         +---------------------------------+
         | 1. Expansion Permutation (E-Box)| (32 bits -> 48 bits)
         +---------------------------------+
                          |
                          v
                         (+) <---- 48-bit Round Subkey (K_i) [2. Key Mixing]
                         XOR
                          | (48 bits split into eight 6-bit blocks)
                          v
         +---------------------------------+
         | 3. Eight S-Boxes (S1 to S8)     | (8 x 6 bits -> 8 x 4 bits = 32 bits)
         +---------------------------------+
                          |
                          v
         +---------------------------------+
         | 4. Straight Permutation (P-Box) | (32 bits -> 32 bits)
         +---------------------------------+
                          |
                          v
             32-bit Output of f(R_(i-1), K_i)
```

#### The 4 Internal Steps of $f(R_{i-1}, K_i)$
1. **Expansion Permutation ($E$-Box)**: Expands the 32-bit $R_{i-1}$ to **48 bits** by duplicating boundary bits of each 4-bit group.
2. **Key Mixing (XOR)**: Bitwise XORs the 48-bit expanded data with the 48-bit Round Subkey $K_i$.
3. **Substitution (8 S-Boxes)**: Splits the 48 bits into eight 6-bit blocks. Each S-Box uses the **outer 2 bits ($b_1 b_6$)** for Row (`0–3`) and **inner 4 bits ($b_2 b_3 b_4 b_5$)** for Column (`0–15`) to output **4 bits** (total 32 bits).
4. **Straight Permutation ($P$-Box)**: Permutes the 32 bits to spread each S-Box's output across different S-Boxes in the next round.

---

### 2. Part B: Why Multiple Encryption Was Needed (Double DES & Triple DES)

Single DES uses only a **56-bit key** ($2^{56}$ keys), which became vulnerable to **Brute-Force Attacks** in the late 1990s. To increase key length without inventing a new cipher, **Double DES** and **Triple DES** were introduced.

#### I. Double DES (2DES) & Meet-in-the-Middle Attack
- **Formula**: Uses two 56-bit keys ($K_1, K_2$, total 112 bits):
  $$C = E_{K_2}(E_{K_1}(P))$$
- **Why Double DES Failed (Meet-in-the-Middle Attack)**:
  - Given a single Known-Plaintext pair $(P, C)$, an attacker computes $X = E_{K_1}(P)$ for all $2^{56}$ keys and stores them in a table, then computes $X = D_{K_2}(C)$ for all $2^{56}$ keys until a match is found in the middle.
  - This reduces the effective security from $2^{112}$ down to just **$2^{57}$ operations** (barely stronger than Single DES!).

#### II. Triple DES (3DES)
- **Definition**: To defeat the Meet-in-the-Middle attack, **Triple DES** applies the DES cipher **three times** in an **Encrypt–Decrypt–Encrypt (EDE)** sequence:
  - **Encryption**: $C = E_{K_3}(D_{K_2}(E_{K_1}(P)))$
  - **Decryption**: $P = D_{K_1}(E_{K_2}(D_{K_3}(C)))$

```
                +---------+       +---------+       +---------+
Plaintext P --->| DES Enc |------>| DES Dec |------>| DES Enc |---> Ciphertext C
                +---------+       +---------+       +---------+
                     ^                 ^                 ^
                     |                 |                 |
                  Key K1            Key K2            Key K3
```

- **Key Options in 3DES**:
  1. **2-Key 3DES ($K_1 = K_3$)**: Effective key size = **112 bits**.
  2. **3-Key 3DES ($K_1, K_2, K_3$ distinct)**: Effective key size = **168 bits**.
- **Applications**: Widely used in **EMV bank debit/credit cards, ATM PIN encryption, and financial payment gateways**.