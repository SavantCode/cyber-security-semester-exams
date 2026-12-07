# PYQ 10: Role of S-Box in DES & Playfair Cipher Numerical (`LARGEST`)

**Module**: Module 1  
**Asked in University Exam**:
- **April 2019 — Q.1 (b) [7 Marks]**:  
  *Explain the role of S-Box in DES and construct the Playfair matrix using keyword **`LARGEST`** and encrypt the message:*  
  **`"Must see you over Cadogan West. Coming at once."`**

---

## Complete Exam Answer

### Part 1: Role of S-Box in DES (Data Encryption Standard)

#### 1. Definition & Role of S-Boxes
> In DES, the **Substitution Boxes (S-Boxes)** consist of **8 distinct lookup tables ($S_1, S_2, \dots, S_8$)**. Each S-Box accepts a **6-bit input** and produces a **4-bit output** (compressing 48 bits down to 32 bits in every round).

**Why the S-Box is the Most Critical Component of DES**:
1. **Provides Confusion**: The S-Boxes obscure the relationship between the Secret Key ($K$) and the Ciphertext ($C$).
2. **Only Source of Non-Linearity**: Every other operation in DES ($IP$, $E$-Box, XOR, $P$-Box) is completely linear. Without the non-linear S-Boxes, DES could be cracked in milliseconds by solving 64 linear equations!
3. **Contributes to Avalanche Effect**: Changing just 1 input bit to an S-Box is designed to change **at least 2 output bits**.

#### 2. Diagram & Working of a DES S-Box (6-Bit to 4-Bit Rule)
```
        6-Bit Input to S-Box:   [ b1 | b2  b3  b4  b5 | b6 ]
                                  |    \____________/   |
                                  |          |          |
        Outer 2 Bits (b1 b6) <----+----------+          +----> Inner 4 Bits (b2 b3 b4 b5)
        Selects ROW (0 to 3)                                   Selects COLUMN (0 to 15)
                                       \            /
                                        v          v
                              +------------------------------+
                              |   4 x 16 S-BOX LOOKUP TABLE  |
                              +------------------------------+
                                             |
                                             v
                                   4-Bit Binary Output
                         (8 S-Boxes x 4 bits = 32 bits total)
```
- **Example**: If input to $S_1$ is `011011`, the outer bits `01` select **Row 1**, and the inner bits `1101` select **Column 13**.

---

### Part 2: Playfair Cipher Numerical (`Keyword = LARGEST`)

#### Step 1: Construct the $5 \times 5$ Playfair Matrix Using Keyword `LARGEST`
1. Write the unique letters of the keyword **`L A R G E S T`** first.
2. Fill the remaining cells with the rest of the alphabet `A–Z` in order, skipping letters already used and combining **`I/J`** in one cell:

```
      Col 1   Col 2   Col 3   Col 4   Col 5
    +-------+-------+-------+-------+-------+
R1  |   L   |   A   |   R   |   G   |   E   |
    +-------+-------+-------+-------+-------+
R2  |   S   |   T   |   B   |   C   |   D   |
    +-------+-------+-------+-------+-------+
R3  |   F   |   H   |  I/J  |   K   |   M   |
    +-------+-------+-------+-------+-------+
R4  |   N   |   O   |   P   |   Q   |   U   |
    +-------+-------+-------+-------+-------+
R5  |   V   |   W   |   X   |   Y   |   Z   |
    +-------+-------+-------+-------+-------+
```

---

#### Step 2: Prepare Plaintext into Digrams (Pairs of 2 Letters)
- **Original Message**: `"Must see you over Cadogan West. Coming at once."`
- Remove spaces and punctuation: `MUSTSEEYOUOVERCADOGANWESTCOMINGATONCE`
- Break into pairs (inserting `'X'` if two letters in a pair are identical, or at the very end if odd length):
  `MU` `ST` `SE` `EY` `OU` `OV` `ER` `CA` `DO` `GA` `NW` `ES` `TC` `OM` `IN` `GA` `TO` `NC` `EX`  
  *(Total = 19 pairs)*

---

#### Step 3: Encrypt Each Digram Using the 3 Playfair Rules
- **Rule 1 (Same Row)**: Replace each letter with the letter to its immediate **right** (wrap around).
- **Rule 2 (Same Column)**: Replace each letter with the letter immediately **below** it (wrap around).
- **Rule 3 (Rectangle)**: Replace each letter with the letter in its **own row** and the **other letter's column**.

| Pair No. | Plaintext Pair | Rule Applied | Matrix Lookup Positions | Encrypted Pair |
| :---: | :---: | :--- | :--- | :---: |
| **1.** | **`MU`** | **Same Column (Col 5)** | Below `M`(R3,C5) is `U`; Below `U`(R4,C5) is `Z` | **`UZ`** |
| **2.** | **`ST`** | **Same Row (Row 2)** | Right of `S`(R2,C1) is `T`; Right of `T`(R2,C2) is `B` | **`TB`** |
| **3.** | **`SE`** | **Rectangle** | `S`(R2,C1) & `E`(R1,C5) $\rightarrow$ (R2,C5)=`D`, (R1,C1)=`L` | **`DL`** |
| **4.** | **`EY`** | **Rectangle** | `E`(R1,C5) & `Y`(R5,C4) $\rightarrow$ (R1,C4)=`G`, (R5,C5)=`Z` | **`GZ`** |
| **5.** | **`OU`** | **Same Row (Row 4)** | Right of `O`(R4,C2) is `P`; Right of `U`(R4,C5) wraps to `N` | **`PN`** |
| **6.** | **`OV`** | **Rectangle** | `O`(R4,C2) & `V`(R5,C1) $\rightarrow$ (R4,C1)=`N`, (R5,C2)=`W` | **`NW`** |
| **7.** | **`ER`** | **Same Row (Row 1)** | Right of `E`(R1,C5) wraps to `L`; Right of `R`(R1,C3) is `G` | **`LG`** |
| **8.** | **`CA`** | **Rectangle** | `C`(R2,C4) & `A`(R1,C2) $\rightarrow$ (R2,C2)=`T`, (R1,C4)=`G` | **`TG`** |
| **9.** | **`DO`** | **Rectangle** | `D`(R2,C5) & `O`(R4,C2) $\rightarrow$ (R2,C2)=`T`, (R4,C5)=`U` | **`TU`** |
| **10.** | **`GA`** | **Same Row (Row 1)** | Right of `G`(R1,C4) is `E`; Right of `A`(R1,C2) is `R` | **`ER`** |
| **11.** | **`NW`** | **Rectangle** | `N`(R4,C1) & `W`(R5,C2) $\rightarrow$ (R4,C2)=`O`, (R5,C1)=`V` | **`OV`** |
| **12.** | **`ES`** | **Rectangle** | `E`(R1,C5) & `S`(R2,C1) $\rightarrow$ (R1,C1)=`L`, (R2,C5)=`D` | **`LD`** |
| **13.** | **`TC`** | **Same Row (Row 2)** | Right of `T`(R2,C2) is `B`; Right of `C`(R2,C4) is `D` | **`BD`** |
| **14.** | **`OM`** | **Rectangle** | `O`(R4,C2) & `M`(R3,C5) $\rightarrow$ (R4,C5)=`U`, (R3,C2)=`H` | **`UH`** |
| **15.** | **`IN`** | **Rectangle** | `I`(R3,C3) & `N`(R4,C1) $\rightarrow$ (R3,C1)=`F`, (R4,C3)=`P` | **`FP`** |
| **16.** | **`GA`** | **Same Row (Row 1)** | Right of `G`(R1,C4) is `E`; Right of `A`(R1,C2) is `R` | **`ER`** |
| **17.** | **`TO`** | **Same Column (Col 2)** | Below `T`(R2,C2) is `H`; Below `O`(R4,C2) is `W` | **`HW`** |
| **18.** | **`NC`** | **Rectangle** | `N`(R4,C1) & `C`(R2,C4) $\rightarrow$ (R4,C4)=`Q`, (R2,C1)=`S` | **`QS`** |
| **19.** | **`EX`** | **Rectangle** | `E`(R1,C5) & `X`(R5,C3) $\rightarrow$ (R1,C3)=`R`, (R5,C5)=`Z` | **`RZ`** |

---

#### Step 4: Final Encrypted Ciphertext
**`UZ TB DL GZ PN NW LG TG TU ER OV LD BD UH FP ER HW QS RZ`**