# PYQ 4: Explain Substitution Ciphers and Transposition Ciphers

**Module**: Module 1  
**Asked in University Exam**:
- **April 2023 — Q.1 (a) [7 Marks]**: *Explain about Substitution ciphers and Transposition ciphers.*

---

## Complete Exam Answer

### 1. Introduction
Classical encryption techniques are divided into two fundamental building blocks based on how they transform the plaintext:
1. **Substitution Ciphers** *(Replacing characters)*
2. **Transposition Ciphers** *(Rearranging character positions)*

---

### 2. Part A: Substitution Ciphers

#### Definition
> A **Substitution Cipher** is an encryption technique in which each letter (or group of letters/bits) in the **Plaintext** is systematically **replaced by another letter, number, or symbol** to produce the Ciphertext, while keeping the positions of the characters unchanged.

#### Diagram of Substitution Cipher
```
Plaintext Letters :   [ H ]    [ E ]    [ L ]    [ L ]    [ O ]
                        |        |        |        |        |    (Each letter replaced
                        v        v        v        v        v     by Key + 3 shift)
Ciphertext Letters:   [ K ]    [ H ]    [ O ]    [ O ]    [ R ]
```

#### Types of Substitution Ciphers (With Examples)
1. **Caesar Cipher (Shift Cipher)**:
   - Replaces each letter with the letter standing $k$ places further down the alphabet.
   - **Formula**: $C = (P + k) \pmod{26}$ and $P = (C - k) \pmod{26}$.
   - *Example ($k=3$)*: Plaintext `CAT` $\rightarrow$ Ciphertext `FDW`.
2. **Monoalphabetic Cipher**:
   - Uses a random permutation of all 26 letters (`26!` possible keys), where one plaintext letter always maps to the same ciphertext letter.
3. **Playfair Cipher (Digram Substitution)**:
   - Uses a **$5 \times 5$ key matrix** (combining `I/J`) to encrypt pairs of 2 letters at a time using Row, Column, and Rectangle rules.
4. **Hill Cipher (Matrix Substitution)**:
   - Encrypts $m$ letters at a time using matrix multiplication: $C = (K \times P) \pmod{26}$.
5. **Polyalphabetic Ciphers (Vigenère & Vernam / One-Time Pad)**:
   - Uses multiple substitution alphabets via a keyword so the same plaintext letter encrypts into different ciphertext letters at different positions.

---

### 3. Part B: Transposition Ciphers

#### Definition
> A **Transposition Cipher** (or **Permutation Cipher**) is an encryption technique in which the actual letters of the **Plaintext are NOT changed**, but their **positions/order are rearranged (shuffled)** according to a secret geometric pattern or key to produce the Ciphertext.

#### Diagram of Transposition Cipher
```
Plaintext Letters :   [ S ]    [ I ]    [ L ]    [ E ]    [ N ]    [ T ]
                         \____   \___     /       /        /       /
                              \______\___/_______/________/_______/
                                 /   /  \       \        \
Ciphertext Letters:   [ L ]    [ I ]    [ S ]    [ T ]    [ E ]    [ N ]
                      (Exact same letters, only positions are shuffled!)
```

#### Types of Transposition Ciphers (With Examples)
1. **Rail Fence Cipher**:
   - Plaintext is written diagonally up and down across $d$ imaginary "rails" (rows) and read off row-by-row.
   - *Example (Depth = 2)*: Plaintext `HELLO WORLD` (`HELLOWORLD`):
     - Row 1: `H   L   O   O   L`
     - Row 2: `  E   L   W   R   D`
     - **Ciphertext**: `HLOOLELWRD`.
2. **Simple Columnar Transposition Cipher**:
   - Plaintext is written **row-by-row** into a grid under a secret keyword, and read out **column-by-column** in alphabetical order of the keyword letters.
   - *Example (Keyword `CAB` $\rightarrow$ Order `2 1 3`, Plaintext `MEETME`)*:
```
      C (2)   A (1)   B (3)
    +-------+-------+-------+
    |   M   |   E   |   E   |
    +-------+-------+-------+
    |   T   |   M   |   E   |
    +-------+-------+-------+
```
   - Read Col 1 (`EM`), Col 2 (`MT`), Col 3 (`EE`) $\rightarrow$ **Ciphertext**: `EMMTEE`.
3. **Double Transposition Cipher**:
   - Applies Columnar Transposition **twice in succession** to destroy spacing patterns.

---

### 4. Comparison Table: Substitution Cipher vs. Transposition Cipher

| S.No. | Parameter | Substitution Cipher | Transposition Cipher |
| :--- | :--- | :--- | :--- |
| **1.** | **Core Operation** | **Replaces** each character with a different character. | **Rearranges (shuffles)** the positions of existing characters. |
| **2.** | **Character Identity** | Characters change their identity. | Characters keep their original identity. |
| **3.** | **Shannon's Principle** | Provides **Confusion**. | Provides **Diffusion**. |
| **4.** | **Modern Block Equivalent** | **S-Boxes** in DES and AES. | **P-Boxes** in DES and `ShiftRows` in AES. |
| **5.** | **Main Vulnerability** | Broken by letter frequency analysis (if monoalphabetic). | Broken by anagramming (since vowel/consonant counts stay identical). |
| **6.** | **Examples** | Caesar, Playfair, Hill, Vigenère. | Rail Fence, Columnar Transposition. |

---

### 5. Advantages, Disadvantages & Applications

- **Advantages**:
  - Fast, simple, and when combined together (**Product Cipher**), they form virtually unbreakable modern block ciphers.
- **Disadvantages**:
  - Used alone, classical substitution or transposition ciphers are easily broken by computer cryptanalysis.
- **Applications**:
  - **DES & AES** combine both Substitution (S-Boxes) and Transposition (P-Boxes) in 10 to 16 rounds to secure banking, HTTPS, and Wi-Fi networks.