# Topic 4: Substitution Ciphers (With Solved Numericals)

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Substitution Cipher** is a classical encryption technique in which every letter (or group of letters/bits) in the **Plaintext** is systematically **replaced (substituted)** by another letter, number, or symbol to form the **Ciphertext**, without changing the order/position of the letters.

### Easy Analogy to Remember
Think of a jersey number change on a cricket team: the players are standing in the **exact same positions** on the field, but each player puts on a **different jersey name** so the opposing coach cannot recognize who is who.

---

## 2. Classification of Substitution Ciphers

```
                      +-------------------------------+
                      |     SUBSTITUTION CIPHERS      |
                      +-------------------------------+
                                      |
            +-------------------------+-------------------------+
            |                                                   |
            v                                                   v
+-----------------------------------+       +-----------------------------------+
|  1. MONOALPHABETIC CIPHERS        |       |  2. POLYALPHABETIC CIPHERS        |
| (One plaintext letter ALWAYS      |       | (Same plaintext letter maps to    |
|  maps to the SAME cipher letter)  |       |  DIFFERENT cipher letters based   |
+-----------------------------------+       |  on position in message)          |
  - Caesar Cipher                           +-----------------------------------+
  - Additive / Shift Cipher                   - Playfair Cipher (Digram)
  - Monoalphabetic Keyword Cipher             - Hill Cipher (Matrix-based)
                                              - Vigenere Cipher
                                              - Vernam Cipher & One-Time Pad
```

---

## 3. Detailed Study of All Substitution Ciphers

### A. Caesar Cipher (Shift Cipher)
- **Definition**: The earliest and simplest substitution cipher, used by Julius Caesar. Every letter in the plaintext is shifted forward in the alphabet by a fixed key $k$ positions (classically $k = 3$).
- **Alphabet Numbering ($0$ to $25$)**:
  `A=0, B=1, C=2, D=3, E=4, F=5, G=6, H=7, I=8, J=9, K=10, L=11, M=12, N=13, O=14, P=15, Q=16, R=17, S=18, T=19, U=20, V=21, W=22, X=23, Y=24, Z=25`
- **Formulas**:
  - **Encryption**: $C = (P + k) \pmod{26}$
  - **Decryption**: $P = (C - k) \pmod{26}$
- **Solved Example**:
  - Plaintext: ` RGPV `, Key $k = 3$
  - `R (17)` $\rightarrow (17+3) \pmod{26} = 20 \rightarrow \text{U}$
  - `G (6)` $\rightarrow (6+3) \pmod{26} = 9 \rightarrow \text{J}$
  - `P (15)` $\rightarrow (15+3) \pmod{26} = 18 \rightarrow \text{S}$
  - `V (21)` $\rightarrow (21+3) \pmod{26} = 24 \rightarrow \text{Y}$
  - **Ciphertext**: `UJSY`
- **Weakness**: There are only **25 possible keys** ($k = 1 \text{ to } 25$), so an attacker can break it in 1 minute using a Brute-Force attack.

---

### B. Playfair Cipher (Multiple-Letter / Digram Cipher)
- **Definition**: Invented by Charles Wheatstone in 1854, the Playfair cipher encrypts **pairs of 2 letters (digrams)** at a time using a **$5 \times 5$ Key Matrix** constructed from a secret keyword.

#### Step 1: Constructing the $5 \times 5$ Matrix (Example Keyword = `MONARCHY`)
1. Write the keyword letters without repeating any letter: `M O N A R C H Y`.
2. Fill the remaining cells with the rest of the alphabet `A–Z` in order.
3. Combine **`I` and `J`** into the same single cell so 26 letters fit into 25 cells ($5 \times 5$).

```
      Col 1   Col 2   Col 3   Col 4   Col 5
    +-------+-------+-------+-------+-------+
R1  |   M   |   O   |   N   |   A   |   R   |
    +-------+-------+-------+-------+-------+
R2  |   C   |   H   |   Y   |   B   |   D   |
    +-------+-------+-------+-------+-------+
R3  |   E   |   F   |   G   |  I/J  |   K   |
    +-------+-------+-------+-------+-------+
R4  |   L   |   P   |   Q   |   S   |   T   |
    +-------+-------+-------+-------+-------+
R5  |   U   |   V   |   W   |   X   |   Z   |
    +-------+-------+-------+-------+-------+
```

#### Step 2: Preparing the Plaintext into Pairs (Digrams)
- Break plaintext into pairs of 2 letters.
- **Rule A**: If both letters in a pair are identical (e.g., `BALLOON` $\rightarrow$ `BA LL OO N`), insert a filler letter `'X'` between them: `BA LX LO ON`.
- **Rule B**: If a single letter is left alone at the end, add `'X'` (or `'Z'`) at the end to complete the pair.
- *Example*: Plaintext `INSTRUMENTS` $\rightarrow$ `IN ST RU ME NT SX`.

#### Step 3: Three Encryption Rules of Playfair
1. **Same Row Rule**: If both letters fall in the **same row**, replace each with the letter to its **immediate right** (wrapping around to the left if at the edge).
   - *Example*: `M E` is not same row, let's check `A R` (Row 1) $\rightarrow$ `R M`.
2. **Same Column Rule**: If both letters fall in the **same column**, replace each with the letter **immediately below** it (wrapping around to the top).
   - *Example*: `M E` (Both in Col 1) $\rightarrow$ `M` becomes `C`, `E` becomes `L` $\rightarrow$ **`CL`**.
3. **Rectangle (Different Row & Column) Rule**: Replace each letter with the letter in its **own row** but at the **column corner of the other letter**.
   - *Example*: `S T` (Both in Row 4 $\rightarrow$ Same Row $\rightarrow$ `T L`).
   - *Example*: `I N` (`I` is at R3,C4; `N` is at R1,C3) $\rightarrow$ `I`'s row + `N`'s col = `G`; `N`'s row + `I`'s col = `A` $\rightarrow$ **`GA`**.

---

### C. Hill Cipher (Matrix Substitution Cipher)
- **Definition**: Invented by Lester S. Hill in 1929, the Hill cipher is a polygraphic substitution cipher based on **Linear Algebra (Matrix Multiplication modulo 26)**.
- **Formulas**:
  - **Encryption**: $C = (K \times P) \pmod{26}$
  - **Decryption**: $P = (K^{-1} \times C) \pmod{26}$
  *(Where $K$ is an $m \times m$ key matrix and $K^{-1}$ is its modular inverse matrix).*
- **Quick $2 \times 2$ Solved Example**:
  - Encrypt Plaintext `"HI"` ($H = 7, I = 8$) using Key Matrix $K = \begin{pmatrix} 3 & 3 \\ 2 & 5 \end{pmatrix}$:
    $$\begin{pmatrix} C_1 \\ C_2 \end{pmatrix} = \begin{pmatrix} 3 & 3 \\ 2 & 5 \end{pmatrix} \begin{pmatrix} 7 \\ 8 \end{pmatrix} \pmod{26} = \begin{pmatrix} 21 + 24 \\ 14 + 40 \end{pmatrix} \pmod{26} = \begin{pmatrix} 45 \\ 54 \end{pmatrix} \pmod{26} = \begin{pmatrix} 19 \\ 2 \end{pmatrix}$$
  - $19 = \text{T}$, $2 = \text{C}$. So `"HI"` encrypts to **`"TC"`**.

---

### D. Vigenère Cipher (Polyalphabetic Cipher)
- **Definition**: Uses a repeating secret **Keyword** to shift each plaintext letter by a different amount.
- **Formulas**:
  - **Encryption**: $C_i = (P_i + K_i) \pmod{26}$
  - **Decryption**: $P_i = (C_i - K_i + 26) \pmod{26}$
- **Solved Example**:
  - Plaintext: `ATTACK`, Keyword: `KEY` (repeated as `KEYKEY`)
  - `A(0) + K(10) = 10 (K)`
  - `T(19) + E(4) = 23 (X)`
  - `T(19) + Y(24) = 43 mod 26 = 17 (R)`
  - Notice that the two `'T'`s in `ATTACK` got encrypted into two completely different letters (`'X'` and `'R'`)! This hides letter frequency.

---

### E. Vernam Cipher & One-Time Pad (OTP)
- **Vernam Cipher**: Works on binary bits using the **XOR ($\oplus$)** operation between Plaintext bits ($P_i$) and Key bits ($K_i$):
  - **Encryption**: $C_i = P_i \oplus K_i$
  - **Decryption**: $P_i = C_i \oplus K_i$
- **One-Time Pad (OTP)**:
  - An enhancement of the Vernam cipher proposed by Joseph Mauborgne.
  - Uses a **truly random key** that is **at least as long as the plaintext message** and is **used only once** (then destroyed).
  - **Unbreakable Property**: It is the **only mathematically unbreakable cipher in the world** (possesses *Perfect Secrecy* according to Claude Shannon).

---

## 4. Comparison: Monoalphabetic vs. Polyalphabetic Substitution Ciphers

| Feature | Monoalphabetic Cipher | Polyalphabetic Cipher |
| :--- | :--- | :--- |
| **Letter Mapping** | One-to-One (A plaintext letter `'E'` always becomes the same ciphertext letter). | One-to-Many (A plaintext letter `'E'` can become `'X'`, `'Q'`, or `'B'` at different places). |
| **Letter Frequency** | Preserves English letter frequencies (easy to break with Frequency Analysis). | Flattens/hides English letter frequencies (much harder to break). |
| **Security Level** | Very Weak. | Moderate to Very Strong (OTP is unbreakable). |
| **Examples** | Caesar Cipher, Simple Keyword Cipher. | Playfair, Hill, Vigenère, One-Time Pad. |

---

## 5. Advantages & Disadvantages of Substitution Ciphers

### Advantages
1. **Simple & Fast**: Requires very little memory and can even be done by hand or on microcontrollers.
2. **No Message Expansion**: The length of the ciphertext remains equal to the length of the plaintext.
3. **Foundation of Modern S-Boxes**: The substitution concept is used inside modern block ciphers like **DES (8 S-Boxes)** and **AES (SubBytes)**.

### Disadvantages
1. **Vulnerable to Frequency Analysis**: Classical monoalphabetic ciphers are broken in seconds by counting the most frequent letters (`E, T, A, O, I, N`).
2. **Known-Plaintext Vulnerability**: Hill Cipher is easily broken if the attacker gets $m$ known plaintext-ciphertext pairs.
3. **Key Distribution Issue in OTP**: One-Time Pad requires sending a key as huge as the file itself.

---

## 6. Real-World Applications

1. **S-Boxes in DES and AES**: Modern symmetric ciphers use non-linear substitution tables (S-Boxes) to provide **Confusion**.
2. **Military Hotlines (One-Time Pad)**: The Moscow–Washington diplomatic hotline historically used One-Time Pads for absolute secrecy.
3. **Puzzles, Capture-The-Flag (CTF) & Obfuscation**: ROT13 (Caesar shift of 13) is used on online forums to hide movie spoilers and puzzle hints.