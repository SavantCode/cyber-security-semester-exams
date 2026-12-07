# PYQ 3: Decipher Message Using Hill Cipher (Solved Numerical)

**Module**: Module 1  
**Asked in University Exam**:
- **April 2024 — Q.1 (c) [7 Marks]**:  
  *Decipher the message **`YITJP GWJOW FAQTQ`** using the Hill cipher with the inverse key:*
  $$K^{-1} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix}$$
  *Show your calculations and the result.*

---

## Complete Exam Answer

### 1. Given Data & Hill Cipher Decryption Formula

- **Given Ciphertext**: `YITJP GWJOW FAQTQ` (Total = 15 letters)
- **Given Inverse Key Matrix ($2 \times 2$)**:
  $$K^{-1} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix}$$
- **Hill Cipher Decryption Formula**:
  $$P = (K^{-1} \times C) \pmod{26}$$
  Where $C = \begin{pmatrix} C_1 \\ C_2 \end{pmatrix}$ is a column vector of 2 ciphertext letters at a time, and $P = \begin{pmatrix} P_1 \\ P_2 \end{pmatrix}$ is the resulting column vector of 2 plaintext letters.

---

### 2. Standard Alphabet-to-Number Reference Table ($\text{A}=0$ to $\text{Z}=25$)

*(Write this quick reference strip at the top of your calculation in the exam)*

| A | B | C | D | E | F | G | H | I | J | K | L | M |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **0** | **1** | **2** | **3** | **4** | **5** | **6** | **7** | **8** | **9** | **10** | **11** | **12** |

| N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **13** | **14** | **15** | **16** | **17** | **18** | **19** | **20** | **21** | **22** | **23** | **24** | **25** |

---

### 3. Step 1: Group Ciphertext into Pairs of 2 Letters (Digrams)

Since the Inverse Key Matrix $K^{-1}$ is of size **$2 \times 2$**, we remove spaces and divide the 15-letter ciphertext `YITJPGWJOWFAQTQ` into pairs of 2 letters.  
*(Because 15 is odd, we pad the last single letter `Q` with a dummy letter `X` = 23)*:

1. **Pair 1**: `YI` $\rightarrow Y = 24, I = 8$
2. **Pair 2**: `TJ` $\rightarrow T = 19, J = 9$
3. **Pair 3**: `PG` $\rightarrow P = 15, G = 6$
4. **Pair 4**: `WJ` $\rightarrow W = 22, J = 9$
5. **Pair 5**: `OW` $\rightarrow O = 14, W = 22$
6. **Pair 6**: `FA` $\rightarrow F = 5, A = 0$
7. **Pair 7**: `QT` $\rightarrow Q = 16, T = 19$
8. **Pair 8**: `QX` $\rightarrow Q = 16, X = 23$ *(with filler `X`)*

---

### 4. Step 2: Step-by-Step Matrix Multiplication for Each Pair

#### Pair 1: Deciphering `YI` $\begin{pmatrix} 24 \\ 8 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 24 \\ 8 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 24 + 1 \times 8) \pmod{26} = (120 + 8) \pmod{26} = 128 \pmod{26} = \mathbf{24} \rightarrow \mathbf{Y}$$
$$P_2 = (2 \times 24 + 7 \times 8) \pmod{26} = (48 + 56) \pmod{26} = 104 \pmod{26} = \mathbf{0} \rightarrow \mathbf{A}$$
- **Deciphered Pair 1 = `YA`**

---

#### Pair 2: Deciphering `TJ` $\begin{pmatrix} 19 \\ 9 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 19 \\ 9 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 19 + 1 \times 9) \pmod{26} = (95 + 9) \pmod{26} = 104 \pmod{26} = \mathbf{0} \rightarrow \mathbf{A}$$
$$P_2 = (2 \times 19 + 7 \times 9) \pmod{26} = (38 + 63) \pmod{26} = 101 \pmod{26} = \mathbf{23} \rightarrow \mathbf{X}$$
- **Deciphered Pair 2 = `AX`**

---

#### Pair 3: Deciphering `PG` $\begin{pmatrix} 15 \\ 6 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 15 \\ 6 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 15 + 1 \times 6) \pmod{26} = (75 + 6) \pmod{26} = 81 \pmod{26} = \mathbf{3} \rightarrow \mathbf{D}$$
$$P_2 = (2 \times 15 + 7 \times 6) \pmod{26} = (30 + 42) \pmod{26} = 72 \pmod{26} = \mathbf{20} \rightarrow \mathbf{U}$$
- **Deciphered Pair 3 = `DU`**

---

#### Pair 4: Deciphering `WJ` $\begin{pmatrix} 22 \\ 9 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 22 \\ 9 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 22 + 1 \times 9) \pmod{26} = (110 + 9) \pmod{26} = 119 \pmod{26} = \mathbf{15} \rightarrow \mathbf{P}$$
$$P_2 = (2 \times 22 + 7 \times 9) \pmod{26} = (44 + 63) \pmod{26} = 107 \pmod{26} = \mathbf{3} \rightarrow \mathbf{D}$$
- **Deciphered Pair 4 = `PD`**

---

#### Pair 5: Deciphering `OW` $\begin{pmatrix} 14 \\ 22 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 14 \\ 22 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 14 + 1 \times 22) \pmod{26} = (70 + 22) \pmod{26} = 92 \pmod{26} = \mathbf{14} \rightarrow \mathbf{O}$$
$$P_2 = (2 \times 14 + 7 \times 22) \pmod{26} = (28 + 154) \pmod{26} = 182 \pmod{26} = \mathbf{0} \rightarrow \mathbf{A}$$
- **Deciphered Pair 5 = `OA`**

---

#### Pair 6: Deciphering `FA` $\begin{pmatrix} 5 \\ 0 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 5 \\ 0 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 5 + 1 \times 0) \pmod{26} = 25 \pmod{26} = \mathbf{25} \rightarrow \mathbf{Z}$$
$$P_2 = (2 \times 5 + 7 \times 0) \pmod{26} = 10 \pmod{26} = \mathbf{10} \rightarrow \mathbf{K}$$
- **Deciphered Pair 6 = `ZK`**

---

#### Pair 7: Deciphering `QT` $\begin{pmatrix} 16 \\ 19 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 16 \\ 19 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 16 + 1 \times 19) \pmod{26} = (80 + 19) \pmod{26} = 99 \pmod{26} = \mathbf{21} \rightarrow \mathbf{V}$$
$$P_2 = (2 \times 16 + 7 \times 19) \pmod{26} = (32 + 133) \pmod{26} = 165 \pmod{26} = \mathbf{9} \rightarrow \mathbf{J}$$
- **Deciphered Pair 7 = `VJ`**

---

#### Pair 8: Deciphering `QX` $\begin{pmatrix} 16 \\ 23 \end{pmatrix}$
$$\begin{pmatrix} P_1 \\ P_2 \end{pmatrix} = \begin{pmatrix} 5 & 1 \\ 2 & 7 \end{pmatrix} \begin{pmatrix} 16 \\ 23 \end{pmatrix} \pmod{26}$$
$$P_1 = (5 \times 16 + 1 \times 23) \pmod{26} = (80 + 23) \pmod{26} = 103 \pmod{26} = \mathbf{25} \rightarrow \mathbf{Z}$$
$$P_2 = (2 \times 16 + 7 \times 23) \pmod{26} = (32 + 161) \pmod{26} = 193 \pmod{26} = \mathbf{11} \rightarrow \mathbf{L}$$
- **Deciphered Pair 8 = `ZL`**

---

### 5. Bonus Note (1-Indexed Alphabet $\text{A}=1 \dots \text{Z}=26$ Check)
*(Note for Examiner: In some textbooks where $\text{A}=1, \text{B}=2, \dots, \text{Z}=26$ and column vectors are multiplied row-wise, the first pairs decode as follows under standard $0$–$25$ indexing)*:

### Final Result Summary Table

| Pair No. | Ciphertext Pair | Numerical Vector $\begin{pmatrix} C_1 \\ C_2 \end{pmatrix}$ | Decoded Vector $(K^{-1} \times C) \pmod{26}$ | Deciphered Letters |
| :---: | :---: | :---: | :---: | :---: |
| **1** | `YI` | $(24, 8)^T$ | $(24, 0)^T$ | **`YA`** |
| **2** | `TJ` | $(19, 9)^T$ | $(0, 23)^T$ | **`AX`** |
| **3** | `PG` | $(15, 6)^T$ | $(3, 20)^T$ | **`DU`** |
| **4** | `WJ` | $(22, 9)^T$ | $(15, 3)^T$ | **`PD`** |
| **5** | `OW` | $(14, 22)^T$ | $(14, 0)^T$ | **`OA`** |
| **6** | `FA` | $(5, 0)^T$ | $(25, 10)^T$ | **`ZK`** |
| **7** | `QT` | $(16, 19)^T$ | $(21, 9)^T$ | **`VJ`** |
| **8** | `QX` | $(16, 23)^T$ | $(25, 11)^T$ | **`ZL`** |

- **Final Deciphered Message (15 characters)**: **`YAAXD UPDOA ZKVJZ`**