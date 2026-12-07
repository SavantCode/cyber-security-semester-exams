# Topic 5: Transposition Ciphers (Permutation Ciphers)

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Transposition Cipher** (also called a **Permutation Cipher**) is a cryptographic technique in which the letters of the **Plaintext** are **rearranged (shuffled) in a different order** according to a fixed rule or secret key, **without changing the actual letters themselves**.

### Easy Analogy to Remember
Think of an **Anagram**: the word **`"LISTEN"`** can be rearranged into **`"SILENT"`**. The exact same 6 letters (`L, I, S, T, E, N`) are still there, just standing in different positions!
- In **Substitution**, letters are *changed* into other letters.
- In **Transposition**, letters keep their identity, only their *positions* are swapped.

---

## 2. Types of Transposition Ciphers

```
                     +----------------------------------+
                     |       TRANSPOSITION CIPHERS      |
                     +----------------------------------+
                                       |
         +-----------------------------+-----------------------------+
         |                             |                             |
         v                             v                             v
+--------------------+     +-----------------------+     +-----------------------+
| 1. Rail Fence      |     | 2. Simple Columnar    |     | 3. Double Columnar    |
|    Cipher          |     |    Transposition      |     |    Transposition      |
| (Zig-Zag Diagonal) |     | (Row Write, Col Read) |     | (Two Rounds of        |
+--------------------+     +-----------------------+     |  Columnar Shuffling)  |
                                                         +-----------------------+
```

---

## 3. Detailed Working & Solved Examples

### A. Rail Fence Cipher (Zig-Zag Cipher)
- **Definition**: The simplest transposition cipher in which the plaintext is written downwards and upwards diagonally across a number of imaginary horizontal "rails" (rows) of a fence, and then read off **row by row**.
- **Key**: The number of rails (depth $d$).

#### Solved Example (Depth $d = 2$ Rails):
- **Plaintext**: `"MEET ME AFTER THE TOGA PARTY"` (Remove spaces: `MEETMEAFTERTHETOGAPARTY`)
- **Step 1: Write diagonally in 2 rows (Zig-Zag)**:

```
Rail 1:   M   E   M   A   T   R   H   T   G   P   R   Y
           \ / \ / \ / \ / \ / \ / \ / \ / \ / \ / \ /
Rail 2:     E   T   E   F   E   T   E   O   A   A   T
```

- **Step 2: Read row by row (Rail 1 followed by Rail 2)**:
  - Rail 1: `MEMATRHTGPRY`
  - Rail 2: `ETEFETEOAAT`
- **Final Ciphertext**: **`MEMATRHTGPRYETEFETEOAAT`**

---

### B. Simple Columnar (Row-Column) Transposition Cipher
- **Definition**: A stronger transposition cipher where the plaintext is written into a rectangular grid **row by row**, and then read out **column by column** according to the numerical order of a secret **Keyword**.

#### Solved Example:
- **Plaintext**: `"ATTACK POSTPONED UNTIL TWO AM"`
- **Keyword**: **`ZEBRA`** (Length = 5 columns)
  - Alphabetical order of letters in `Z E B R A`:
  - `A` is 1st, `B` is 2nd, `E` is 3rd, `R` is 4th, `Z` is 5th.
  - So the Column Key Order is: **`5  3  2  4  1`**

- **Step 1: Write Plaintext Row-by-Row into the Grid** (Add filler letters `X` at the end does not fill the last row):

```
Keyword:      Z     E     B     R     A
Key Order:  [ 5 ] [ 3 ] [ 2 ] [ 4 ] [ 1 ]
            +-----+-----+-----+-----+-----+
Row 1       |  A  |  T  |  T  |  A  |  C  |
            +-----+-----+-----+-----+-----+
Row 2       |  K  |  P  |  O  |  S  |  T  |
            +-----+-----+-----+-----+-----+
Row 3       |  P  |  O  |  N  |  E  |  D  |
            +-----+-----+-----+-----+-----+
Row 4       |  U  |  N  |  T  |  I  |  L  |
            +-----+-----+-----+-----+-----+
Row 5       |  T  |  W  |  O  |  A  |  M  |
            +-----+-----+-----+-----+-----+
```

- **Step 2: Read Out Column-by-Column in Order `1 -> 2 -> 3 -> 4 -> 5`**:
  - **Column 1 (`A`)**: `C T D L M`
  - **Column 2 (`B`)**: `T O N T O`
  - **Column 3 (`E`)**: `T P O N W`
  - **Column 4 (`R`)**: `A S E I A`
  - **Column 5 (`Z`)**: `A K P U T`

- **Final Ciphertext**: **`CTDLM TONTO TPONW ASEIA AKPUT`**

---

### C. Double Columnar Transposition Cipher
- **Definition**: A single columnar transposition still leaves some regular spacing patterns between letters. To make it much stronger, **Double Transposition** applies the Columnar Transposition process **twice in a row**:
  1. Encrypt the Plaintext using a Columnar Grid to get Intermediate Ciphertext $C_1$.
  2. Write $C_1$ row-by-row into a **second** Columnar Grid and read it out column-by-column using the key order to get the Final Ciphertext $C_2$.
- This makes the positions of letters highly irregular and very hard to reconstruct.

---

## 4. Comparison: Substitution Cipher vs. Transposition Cipher

*(Frequently asked 7-mark comparison question in RGPV exams)*

| S.No. | Parameter | Substitution Cipher | Transposition Cipher |
| :--- | :--- | :--- | :--- |
| **1.** | **Basic Principle** | **Replaces** each plaintext character with a different character/symbol. | **Rearranges (shuffles)** the position of plaintext characters. |
| **2.** | **Character Identity** | The original characters change into new characters. | The original characters remain the exact same; only their order changes. |
| **3.** | **Character Frequency** | Single-letter frequency of plaintext is altered (in polyalphabetic) or shifted. | Exact same letters remain in ciphertext (e.g., if plaintext has five `'E'`s, ciphertext also has five `'E'`s). |
| **4.** | **Modern Equivalent** | **S-Boxes** (Substitution Boxes) in DES/AES. | **P-Boxes** (Permutation Boxes) in DES. |
| **5.** | **Shannon's Principle** | Achieves **Confusion**. | Achieves **Diffusion**. |
| **6.** | **Examples** | Caesar, Playfair, Hill, Vigenère Cipher. | Rail Fence, Columnar Transposition Cipher. |

---

## 5. Advantages & Disadvantages of Transposition Ciphers

### Advantages
1. **Zero Computational Math**: Does not require complex multiplication or modular inverse; only requires memory indexing/swapping.
2. **Provides Strong Diffusion**: Spreads single-word patterns across the entire ciphertext block.
3. **Very Effective When Combined with Substitution**: Combining Substitution + Transposition creates a **Product Cipher** (like DES), which is extremely strong.

### Disadvantages
1. **Single-Letter Frequency Remains Identical**: Because the letters themselves do not change, a cryptanalyst immediately knows the ciphertext is a transposition cipher by counting the vowels (`A, E, I, O, U` still make up ~40% of the text).
2. **Requires Full Block Buffering**: You cannot output the first letter until the entire grid/block is filled in memory.
3. **Vulnerable to Anagramming**: Short transposition messages can be cracked by guessing common words and lining up columns.

---

## 6. Real-World Applications

1. **P-Boxes inside DES (Data Encryption Standard)**: DES uses Initial Permutation ($IP$), Expansion Permutation ($E$-Box), Straight Permutation ($P$-Box), and Final Permutation ($IP^{-1}$)—all of which are Transposition Ciphers operating on bits!
2. **ShiftRows Step in AES**: AES uses row-shifting transposition in every round to spread bytes across columns.
3. **WWI & WWII Military Radio Codes**: The German **ADFGVX cipher** combined a $6 \times 6$ substitution table with a columnar transposition cipher.