# Topic 9: DES Round Function $f(R_{i-1}, K_i)$ and Role of S-Boxes

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> The **DES Round Function $f(R_{i-1}, K_i)$** (also called the **Mangler Function**) is the core cryptographic engine inside each of the 16 rounds of DES. It takes the **32-bit Right Half ($R_{i-1}$)** and the **48-bit Round Subkey ($K_i$)** as inputs, and produces a **32-bit scrambled output** that is XORed with the Left Half ($L_{i-1}$).

### Mathematical Equations of One DES Round
In every Round $i$ (where $i = 1 \text{ to } 16$):
1. $$L_i = R_{i-1}$$
2. $$R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$

---

## 2. Detailed Block Diagram of the DES Round Function $f(R, K)$

*(Draw this diagram whenever a question asks about the DES Round Function or S-Boxes)*

```
                   32-bit Right Half Input: R_(i-1)
                                  |
                                  v
              +---------------------------------------+
              | 1. Expansion Permutation (E-Box)      |
              |    (Expands 32 bits ---> 48 bits)     |
              +---------------------------------------+
                                  |
                                  | (48 bits)
                                  v
                                 (+) <--------- 48-bit Round Subkey (K_i)
                                 XOR            (2. Key Mixing)
                                  |
                                  | (48 bits split into eight 6-bit blocks)
         +------+------+------+---+--+------+------+------+
         |6b    |6b    |6b    |6b    |6b    |6b    |6b    |6b
         v      v      v      v      v      v      v      v
       +----+ +----+ +----+ +----+ +----+ +----+ +----+ +----+
       | S1 | | S2 | | S3 | | S4 | | S5 | | S6 | | S7 | | S8 |  3. Substitution
       +----+ +----+ +----+ +----+ +----+ +----+ +----+ +----+     (8 S-Boxes)
         |4b    |4b    |4b    |4b    |4b    |4b    |4b    |4b
         +------+------+------+---+--+------+------+------+
                                  |
                                  | (Combined = 32 bits)
                                  v
              +---------------------------------------+
              | 4. Straight Permutation (P-Box)       |
              |    (Permutes 32 bits ---> 32 bits)    |
              +---------------------------------------+
                                  |
                                  v
                  32-bit Output of Function f(R_(i-1), K_i)
```

---

## 3. The 4 Internal Steps of the DES Round Function

The DES Round Function $f(R_{i-1}, K_i)$ works in **4 exact steps**:

### Step 1: Expansion Permutation ($E$-Box) [32 bits $\rightarrow$ 48 bits]
- **Why is Expansion needed?** The Right Half $R_{i-1}$ is only **32 bits**, whereas the Round Subkey $K_i$ is **48 bits**. You cannot XOR a 32-bit number with a 48-bit key!
- **How it works**:
  1. The 32-bit $R_{i-1}$ is divided into **8 groups of 4 bits each** ($8 \times 4 = 32$ bits).
  2. Each 4-bit group is expanded to **6 bits** by copying the outer boundary bits of the adjacent groups on the left and right.
  3. Thus, $8 \text{ groups} \times 6 \text{ bits} = \mathbf{48\text{ bits}}$.

```
   Adjacent Bit               4-Bit Group               Adjacent Bit
   from Left Group          [ b1  b2  b3  b4 ]          from Right Group
         |                    /   |    |    \                  |
         v                   v    v    v     v                 v
       [ b0 ]              [ b1  b2   b3   b4 ]              [ b5 ]
         \____________________\___|____|____/__________________/
                                  |
                         6-Bit Expanded Output
                       (8 groups x 6 bits = 48 bits)
```

- **Extra Benefit**: Because half of the bits are duplicated into two different 6-bit groups, 1 input bit now influences **2 different S-Boxes**, creating a rapid **Avalanche Effect (Diffusion)**!

---

### Step 2: Key Mixing (XOR Operation) [48 bits $\oplus$ 48 bits $\rightarrow$ 48 bits]
- The 48-bit expanded output $E(R_{i-1})$ is bitwise **XORed ($\oplus$)** with the 48-bit Round Subkey $K_i$:
  $$B = E(R_{i-1}) \oplus K_i$$
- The 48-bit result $B$ is divided into **eight 6-bit blocks**: $B_1, B_2, B_3, B_4, B_5, B_6, B_7, B_8$.

---

### Step 3: Substitution Boxes (8 S-Boxes: $S_1$ to $S_8$) [48 bits $\rightarrow$ 32 bits]
- **Definition**: The 8 S-Boxes are the **ONLY non-linear components in the entire DES algorithm**. They provide **Confusion** and give DES its real cryptographic security.
- Each of the 8 S-Boxes ($S_1, S_2, \dots, S_8$) is a fixed lookup table with **4 Rows** (numbered `0` to `3`) and **16 Columns** (numbered `0` to `15`), containing numbers from `0` to `15` (4 bits).

#### The Golden 6-Bit to 4-Bit Rule of DES S-Box (Must Write in Exam!):
Suppose a 6-bit input to an S-Box is $b_1 b_2 b_3 b_4 b_5 b_6$:
1. **Outer 2 Bits ($b_1 b_6$) select the ROW**:
   - Combine the **1st bit ($b_1$)** and **6th bit ($b_6$)** to form a 2-bit binary number ($00, 01, 10, \text{ or } 11$), which selects **Row $0, 1, 2, \text{ or } 3$**.
2. **Inner 4 Bits ($b_2 b_3 b_4 b_5$) select the COLUMN**:
   - The **middle 4 bits ($b_2 b_3 b_4 b_5$)** form a 4-bit binary number ($0000$ to $1111$), which selects **Column $0$ to $15$**.
3. **Output (4 Bits)**:
   - The decimal number (between $0$ and $15$) found at the intersection of that Row and Column is converted into a **4-bit binary output**.

```
                   6-Bit Input to S-Box:  [ b1 | b2  b3  b4  b5 | b6 ]
                                            |    \____________/   |
                                            |          |          |
                                            +----------+----------+
                                            |          |
               Outer 2 Bits: (b1 b6) <------+          +------> Inner 4 Bits: (b2 b3 b4 b5)
               Selects ROW (0 to 3)                             Selects COLUMN (0 to 15)
                                            \          /
                                             v        v
                                   +----------------------------+
                                   |   4 x 16 S-BOX TABLE       |
                                   |   (Finds cell value 0..15) |
                                   +----------------------------+
                                                 |
                                                 v
                                       4-Bit Binary Output
                              (8 S-Boxes x 4 bits = 32 bits total)
```

#### Numerical Example of S-Box Lookup (Easy to Write in Exam):
- Suppose input to S-Box $S_1$ is **`011011`**:
  - **Outer 2 bits** ($b_1 b_6$) = `0` and `1` $\rightarrow$ `01` in binary = **Row 1**.
  - **Inner 4 bits** ($b_2 b_3 b_4 b_5$) = `1101` in binary = **Column 13**.
  - Look up **Row 1, Column 13** in table $S_1$: suppose the value is `5`.
  - Convert `5` into 4-bit binary = **`0101`** (4-bit output).

---

### Step 4: Straight Permutation ($P$-Box) [32 bits $\rightarrow$ 32 bits]
- The 32 bits produced by the eight S-Boxes ($8 \times 4 = 32$ bits) are passed through a **Straight Permutation Table ($P$-Box)**.
- It rearranges the 32 bits without adding or removing any bits, ensuring that the 4 output bits of one S-Box in Round $i$ are spread across **different S-Boxes** in Round $i+1$.

---

## 4. Advantages & Disadvantages of the DES Round Function

### Advantages
1. **Non-Linearity Prevents Algebra Attacks**: Without the S-Boxes, all other operations in DES (Permutations and XOR) are linear, meaning DES could be broken by solving 64 linear equations! The S-Boxes make DES non-linear and secure.
2. **Irreversible S-Boxes in a Reversible Cipher**: Even though 6 bits are compressed into 4 bits (many-to-one mapping), the surrounding Feistel XOR structure allows 100% lossless decryption.
3. **Fast Avalanche Effect**: Because of $E$-Box expansion + S-Box substitution + $P$-Box permutation, a 1-bit change spreads to all 64 bits within just **5 rounds**.

### Disadvantages
1. **Fixed Static S-Boxes**: The S-Boxes in DES are fixed and public (unlike Blowfish, which uses key-dependent S-Boxes).
2. **Hardware vs. Software Speed**: Bit-level permutations ($E$-Box and $P$-Box) are super fast in hardware wires, but slow in software CPU instructions.

---

## 5. Applications

1. **Core Engine of Single DES and Triple DES (3DES)**.
2. **Design Blueprint for Modern Ciphers**: The S-Box + P-Box round concept inspired **CAST-128**, **Blowfish**, and **Serpent**.