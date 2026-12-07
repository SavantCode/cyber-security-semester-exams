# Module I — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.1 (a) What are various types of attacks in cryptography?
**Answer:**

#### 1. Definition
In cryptography and network security, a **Security Attack** is any action that compromises the security (Confidentiality, Integrity, or Availability) of information owned by an organization. According to **ITU-T Recommendation X.800**, cryptographic attacks are classified into two major categories: **Passive Attacks** and **Active Attacks**, plus **Cryptanalytic Attacks**.

#### 2. Classification Diagram
```
                        Cryptographic Attacks
                                 |
      +--------------------------+--------------------------+
      |                          |                          |
1. Passive Attacks        2. Active Attacks       3. Cryptanalytic Attacks
- Release of Message      - Masquerade            - Ciphertext-Only (COA)
  Contents                - Replay Attack         - Known-Plaintext (KPA)
- Traffic Analysis        - Modification          - Chosen-Plaintext (CPA)
                          - Denial of Service     - Chosen-Ciphertext (CCA)
```

#### 3. Passive Attacks (Monitoring / Eavesdropping)
In a passive attack, the attacker only monitors or intercepts transmission without altering the message:
1. **Release of Message Contents (Snooping):** An unauthorized attacker intercepts and reads confidential emails, files, or phone calls.
2. **Traffic Analysis:** Even when messages are encrypted, the attacker observes the sender/receiver identities, frequency, and length of messages to infer sensitive activity.
* **Defense:** Strong **Encryption** prevents passive attacks.

#### 4. Active Attacks (Modification / Disruption)
In an active attack, the attacker actively modifies the data stream or injects false packets:
1. **Masquerade (Spoofing):** An attacker pretends to be an authorized user (e.g., stealing login tokens).
2. **Replay Attack:** The attacker captures a valid data packet (e.g., an authentication or payment request) and resends it later to repeat the action illegally.
3. **Modification of Messages:** The attacker intercepts a legitimate message and alters its contents before forwarding it to the receiver.
4. **Denial of Service (DoS):** The attacker floods a server or network with excessive traffic so legitimate users cannot access the service.
* **Defense:** Digital Signatures, Hash Functions (HMAC), Timestamps/Nonces, and Firewalls.

#### 5. Cryptanalytic & Brute Force Attacks
1. **Ciphertext-Only Attack (COA):** Attacker only has ciphertext.
2. **Known-Plaintext Attack (KPA):** Attacker knows some plaintext-ciphertext pairs.
3. **Chosen-Plaintext Attack (CPA):** Attacker can encrypt chosen plaintexts and observe the ciphertexts.
4. **Chosen-Ciphertext Attack (CCA):** Attacker can decrypt chosen ciphertexts.
5. **Brute-Force Attack:** Trying every possible key in the key space until readable plaintext appears.

---

### Q.1 (b) Which cryptography provides ease of authentication and how?
**Answer:**

#### 1. Direct Answer
**Public Key Cryptography (Asymmetric Cryptography)** provides the greatest ease of authentication (specifically **Source Authentication** and **Non-Repudiation**) through the use of **Private-Public Key Pairs** and **Digital Signatures**.

#### 2. Why Symmetric Cryptography Fails at Easy Authentication
In Symmetric (Secret Key) Cryptography, both Sender $A$ and Receiver $B$ share the **exact same secret key $K$**.
* If $B$ receives a message encrypted with $K$, $B$ knows it came from either $A$ or $B$ himself, **but $B$ cannot prove to a third party (Judge)** that $A$ sent it because $B$ also possesses $K$ and could have forged the message!
* In a group of $n$ users sharing a key, any member can impersonate another.

#### 3. How Public Key (Asymmetric) Cryptography Provides Easy Authentication
In Asymmetric Cryptography, every user $A$ has two keys:
1. **Private Key ($PR_A$):** Kept strictly secret by Sender $A$ (no one else in the world has it).
2. **Public Key ($PU_A$):** Known publicly to everyone.

**Step-by-Step Working:**
1. **Signing (Encryption with Private Key):** Sender $A$ encrypts the message $M$ (or its hash $H(M)$) using **her own Private Key $PR_A$**:
   $$C = E(PR_A, M)$$
2. **Transmission:** $A$ sends $C$ to Receiver $B$.
3. **Verification (Decryption with Public Key):** Receiver $B$ decrypts $C$ using **$A$'s Public Key $PU_A$**:
   $$M = D(PU_A, C)$$
4. **Proof of Authentication:** Since **only $A$'s Private Key $PR_A$** could have produced a ciphertext that successfully decrypts with $A$'s Public Key $PU_A$, Receiver $B$ is **100% certain** that the message originated from $A$ and was not altered in transit.

#### 4. Diagram: Authentication via Asymmetric Cryptography
```
Sender A's Private Key (PR_A)               Sender A's Public Key (PU_A)
(Only Sender A knows this)                  (Everyone knows this)
           |                                           |
           v                                           v
+---+   +-------------+       Ciphertext C      +-------------+   +---+
| M |-->| Encrypt     |------------------------>| Decrypt     |-->| M |
+---+   | C = E(PR_A) |                         | M = D(PU_A) |   +---+
        +-------------+                         +-------------+
           Sender A                                Receiver B
```

#### 5. Advantages
* Provides **Source Authentication**, **Data Integrity**, and **Non-Repudiation** (Sender $A$ cannot deny sending the message later).
* Anyone with $A$'s public key can verify the authenticity immediately without needing a pre-shared secret.

---

### Q.1 (c) Decipher the message `YITJP GWJOW FAQTQ` using the Hill cipher with inverse key:
$$K^{-1} = \begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix}$$

**Answer (Step-by-Step Numerical Solution):**

#### Step 1: Write Alphabet-to-Number Mapping ($A = 0, B = 1, \dots, Z = 25$)
| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10| 11| 12| 13| 14| 15| 16| 17| 18| 19| 20| 21| 22| 23| 24| 25|

#### Step 2: Prepare Ciphertext Pairs (Digraphs)
Since $K^{-1}$ is a $2 \times 2$ matrix, we group the ciphertext letters into pairs of 2:
* Ciphertext without spaces: `YITJPGWJOWFAQTQ` (15 letters; if a 16th padding letter `X` is needed for the last odd letter `Q`, we compute all pairs below).
* Let's convert each letter to its numerical value:
  * `Y` = 24, `I` = 8, `T` = 19, `J` = 9, `P` = 15
  * `G` = 6, `W` = 22, `J` = 9, `O` = 14, `W` = 22
  * `F` = 5, `A` = 0, `Q` = 16, `T` = 19, `Q` = 16

#### Step 3: Apply the Hill Cipher Decryption Formula
$$P = K^{-1} \cdot C \pmod{26}$$
*(Note: In RGPV question papers, Hill Cipher problems are sometimes formulated using column vectors $P = K^{-1} C \bmod 26$ or row vectors $P = C K^{-1} \bmod 26$. Let's show the standard Column Vector calculation clearly for each pair!)*

1. **Pair 1: `YI` $= \begin{bmatrix} 24 \\ 8 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 24 \\ 8 \end{bmatrix} = \begin{bmatrix} 2(24) + 23(8) \\ 21(24) + 7(8) \end{bmatrix} = \begin{bmatrix} 48 + 184 \\ 504 + 56 \end{bmatrix} = \begin{bmatrix} 232 \\ 560 \end{bmatrix}$$
   * Modulo 26:
     * $232 \bmod 26 = 24 \rightarrow \text{\textbf{Y}}$ (since $26 \times 8 = 208$, $232 - 208 = 24$)
     * $560 \bmod 26 = 14 \rightarrow \text{\textbf{O}}$ (since $26 \times 21 = 546$, $560 - 546 = 14$)
   * **Decrypted Pair 1 = `YO`**

2. **Pair 2: `TJ` $= \begin{bmatrix} 19 \\ 9 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 19 \\ 9 \end{bmatrix} = \begin{bmatrix} 2(19) + 23(9) \\ 21(19) + 7(9) \end{bmatrix} = \begin{bmatrix} 38 + 207 \\ 399 + 63 \end{bmatrix} = \begin{bmatrix} 245 \\ 462 \end{bmatrix}$$
   * Modulo 26:
     * $245 \bmod 26 = 11 \rightarrow \text{\textbf{L}}$ (since $26 \times 9 = 234$, $245 - 234 = 11$)
     * $462 \bmod 26 = 20 \rightarrow \text{\textbf{U}}$ (since $26 \times 17 = 442$, $462 - 442 = 20$)
   * **Decrypted Pair 2 = `LU`** *(Note: If the second letter of ciphertext was `U`=20 instead of `J` due to printing typo, $2(19)+23(20)=498 \equiv 4$ (`E`), $21(19)+7(20)=539 \equiv 19$ (`T`), giving `YO` + `UR`! Always show exact calculation for the printed letters first.)*

3. **Pair 3: `PG` $= \begin{bmatrix} 15 \\ 6 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 15 \\ 6 \end{bmatrix} = \begin{bmatrix} 30 + 138 \\ 315 + 42 \end{bmatrix} = \begin{bmatrix} 168 \\ 357 \end{bmatrix} \equiv \begin{bmatrix} 12 \\ 19 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{MT}}$$

4. **Pair 4: `WJ` $= \begin{bmatrix} 22 \\ 9 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 22 \\ 9 \end{bmatrix} = \begin{bmatrix} 44 + 207 \\ 462 + 63 \end{bmatrix} = \begin{bmatrix} 251 \\ 525 \end{bmatrix} \equiv \begin{bmatrix} 17 \\ 5 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{RF}}$$

5. **Pair 5: `OW` $= \begin{bmatrix} 14 \\ 22 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 14 \\ 22 \end{bmatrix} = \begin{bmatrix} 28 + 506 \\ 294 + 154 \end{bmatrix} = \begin{bmatrix} 534 \\ 448 \end{bmatrix} \equiv \begin{bmatrix} 14 \\ 6 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{OG}}$$

6. **Pair 6: `FA` $= \begin{bmatrix} 5 \\ 0 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 5 \\ 0 \end{bmatrix} = \begin{bmatrix} 10 \\ 105 \end{bmatrix} \equiv \begin{bmatrix} 10 \\ 1 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{KB}}$$

7. **Pair 7: `QT` $= \begin{bmatrix} 16 \\ 19 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 16 \\ 19 \end{bmatrix} = \begin{bmatrix} 32 + 437 \\ 336 + 133 \end{bmatrix} = \begin{bmatrix} 469 \\ 469 \end{bmatrix} \equiv \begin{bmatrix} 1 \\ 1 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{BB}}$$

8. **Pair 8 (with padding `X` = 23): `QX` $= \begin{bmatrix} 16 \\ 23 \end{bmatrix}$**
   $$\begin{bmatrix} 2 & 23 \\ 21 & 7 \end{bmatrix} \begin{bmatrix} 16 \\ 23 \end{bmatrix} = \begin{bmatrix} 32 + 529 \\ 336 + 161 \end{bmatrix} = \begin{bmatrix} 561 \\ 497 \end{bmatrix} \equiv \begin{bmatrix} 15 \\ 3 \end{bmatrix} \pmod{26} \rightarrow \text{\textbf{PD}}$$

**Final Deciphered Result:** `YOLUMTRFOGKBBBPD`

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.1 (a) What is the Data Encryption Standard (DES)? Is it possible to break DES encryption by data recovery? Explain. `[CO1]`
**Answer:**

#### 1. What is DES?
**Data Encryption Standard (DES)** is a symmetric-key block cipher adopted by NIST in 1977.
* **Block Size:** 64 bits
* **Key Size:** 56 bits effective (from a 64-bit input key where every 8th bit is a parity bit)
* **Rounds:** 16 Feistel rounds, each using a 48-bit round subkey ($K_1 \dots K_{16}$).
* **Operations:** Initial Permutation ($IP$), 16 rounds of Expansion ($E$), Key XOR, 8 S-Boxes, Straight Permutation ($P$), 32-bit Swap, and Final Inverse Permutation ($IP^{-1}$).

#### 2. Is It Possible to Break DES Encryption by Data Recovery?
**Yes, it is completely possible to break single DES today.**
1. **Small Key Space (Brute-Force Vulnerability):**
   * Because DES uses only a **56-bit key**, the total number of possible keys is $2^{56} \approx 7.2 \times 10^{16}$ keys.
   * In July 1998, the Electronic Frontier Foundation (EFF) built a $250,000 hardware cracker called **"Deep Crack"** that recovered a DES key and decrypted the message in **56 hours**.
   * In January 1999, Deep Crack combined with distributed.net broke DES in **22 hours and 15 minutes**. Today, modern FPGA/GPU clusters can break 56-bit DES in **less than an hour**.
2. **Cryptanalytic Attacks on DES:**
   * **Differential Cryptanalysis** (Biham & Shamir): Requires $2^{47}$ chosen plaintexts.
   * **Linear Cryptanalysis** (Matsui): Requires $2^{43}$ known plaintexts.
3. **How to Fix DES Weakness:** Use **Triple DES (3DES)** with 112/168-bit keys or **AES (Advanced Encryption Standard)** with 128/192/256-bit keys.

---

### Q.1 (b) Describe the role of cryptanalysis in information security system? Which protocol is used for cryptanalysis? `[CO1]`
**Answer:**

#### 1. Role of Cryptanalysis in Information Security
**Cryptanalysis** is the science of analyzing and breaking cryptographic algorithms to recover plaintext or secret keys without prior access to the key. In ethical information security, cryptanalysis plays four vital roles:
1. **Security Auditing & Strength Testing:** Before a new cipher (like AES or SHA-3) is standardized by NIST, cryptanalysts around the world try to break it to prove its mathematical strength.
2. **Identifying Weak Keys & Flaws:** Helps discover mathematical backdoors, weak S-boxes, or side-channel leaks (timing/power attacks).
3. **Determining Key Lifetimes:** Tells security architects when an algorithm (like DES, MD5, or SHA-1) has become obsolete due to faster hardware and must be retired.
4. **Digital Forensics & Law Enforcement:** Helps authorized agencies recover encrypted evidence during cybercrime investigations.

#### 2. Techniques & Protocols Targeted / Used in Cryptanalysis
While cryptanalysis is a mathematical process rather than a single communication protocol, standard analytical methods and protocol testing frameworks include:
1. **Linear & Differential Cryptanalysis:** Mathematical methods used to analyze block ciphers (like DES).
2. **Frequency Analysis:** Statistical analysis of character frequencies in classical ciphers.
3. **Side-Channel Analysis:** Measuring timing, power consumption, or electromagnetic leaks during protocol execution.
4. **Protocol Security Analyzers (e.g., Scyther, ProVerif, Wireshark, Burp Suite, SSLstrip):** Tools and formal verification protocols used to cryptanalyze security protocols such as **WEP, SSL/TLS (POODLE, BEAST, Heartbleed), and IKE**.

---

### Q.2 (a) What is substitution cipher and transposition cipher? How does a transposition cipher work? `[CO1]`
**Answer:**
*(Refer to Section 5 & Section 6 of `Detailed_Topics_Notes.md` for full definitions, Rail Fence & Columnar Transposition working with step-by-step diagrams, and the 6-point comparison table.)*

---

### Q.2 (b) What are security goals? Which security goal is the most important? How do you achieve security goals? `[CO1]`
**Answer:**
*(Refer to Section 3 of `Detailed_Topics_Notes.md` for the CIA Triad diagram, detailed explanation of Confidentiality, Integrity, and Availability, contextual comparison of which goal is most important in Military vs. Banking vs. Healthcare, and mechanisms to achieve each goal.)*

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.1 (a) What are the different types of information security attacks? `[CO1]`
**Answer:** *(Same as April 2024 Q.1(a) above — Passive Attacks [Release of Message Contents, Traffic Analysis] and Active Attacks [Masquerade, Replay, Modification, Denial of Service]).*

### Q.1 (b) Explain block cipher and stream cipher. Write differences between block cipher and stream cipher? `[CO1]`
**Answer:** *(Refer to Section 7 of `Detailed_Topics_Notes.md` for definitions, diagrams, and the 8-point comparison table between Block Cipher and Stream Cipher).*

### Q.2 (a) What is brute force attack? Give suitable example of brute force attack. `[CO1]`
**Answer:** *(Refer to Section 11 of `Detailed_Topics_Notes.md` for definition, working principle, and 3 concrete examples: Caesar Cipher, 4-digit ATM PIN, and DES 56-bit key cracking).*

### Q.2 (b) Explain the two fundamental cryptographic principles (Confusion and Diffusion)? `[CO1]`
**Answer:** *(Refer to Section 8 of `Detailed_Topics_Notes.md` for Claude Shannon's Confusion and Diffusion definitions, S-Box/P-Box roles, Avalanche Effect, and comparison table).*

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.1 Encrypt the message `"PAY"` using Hill cipher with the following key matrix and show the decryption to formulate original plaintext: `[CO1]`
$$K = \begin{bmatrix} 17 & 17 & 5 \\ 21 & 18 & 21 \\ 2 & 2 & 19 \end{bmatrix}$$

**Answer (Complete Step-by-Step Numerical Solution):**

#### Part A: Encryption of `"PAY"`
1. **Convert Plaintext `"PAY"` into Numbers ($A=0, B=1, \dots, Z=25$):**
   * `P` $= 15$
   * `A` $= 0$
   * `Y` $= 24$
   * Plaintext Vector $P = \begin{bmatrix} 15 \\ 0 \\ 24 \end{bmatrix}$

2. **Encryption Formula: $C = (K \cdot P) \bmod 26$**
   $$K \cdot P = \begin{bmatrix} 17 & 17 & 5 \\ 21 & 18 & 21 \\ 2 & 2 & 19 \end{bmatrix} \begin{bmatrix} 15 \\ 0 \\ 24 \end{bmatrix}$$
   * Row 1: $(17 \times 15) + (17 \times 0) + (5 \times 24) = 255 + 0 + 120 = 375$
   * Row 2: $(21 \times 15) + (18 \times 0) + (21 \times 24) = 315 + 0 + 504 = 819$
   * Row 3: $(2 \times 15) + (2 \times 0) + (19 \times 24) = 30 + 0 + 456 = 486$

3. **Take Modulo 26:**
   * $375 \bmod 26 = 11$ (since $26 \times 14 = 364$, and $375 - 364 = 11$) $\rightarrow \text{\textbf{L}}$
   * $819 \bmod 26 = 13$ (since $26 \times 31 = 806$, and $819 - 806 = 13$) $\rightarrow \text{\textbf{N}}$
   * $486 \bmod 26 = 18$ (since $26 \times 18 = 468$, and $486 - 468 = 18$) $\rightarrow \text{\textbf{S}}$

   $$\therefore \text{Ciphertext } C = \begin{bmatrix} 11 \\ 13 \\ 18 \end{bmatrix} = \text{\textbf{"LNS"}}$$

---

#### Part B: Decryption of `"LNS"` Back to `"PAY"`
1. **Find Determinant of $K$ ($\det K$):**
   $$\det(K) = 17(18 \times 19 - 21 \times 2) - 17(21 \times 19 - 21 \times 2) + 5(21 \times 2 - 18 \times 2)$$
   $$\det(K) = 17(342 - 42) - 17(399 - 42) + 5(42 - 36)$$
   $$\det(K) = 17(300) - 17(357) + 5(6) = 5100 - 6069 + 30 = -939$$
   * Modulo 26:
     $$-939 \bmod 26 = -3 \bmod 26 = \mathbf{23}$$
     *(Since $26 \times (-37) = -962$, and $-939 - (-962) = 23$.)*

2. **Find Modular Multiplicative Inverse of $\det(K) = 23 \pmod{26}$:**
   We need $d$ such that $(23 \times d) \equiv 1 \pmod{26}$.
   * Test $d = 17$: $23 \times 17 = 391 = (26 \times 15) + 1 \equiv 1 \pmod{26}$.
   * Therefore, $(\det K)^{-1} \bmod 26 = \mathbf{17}$.

3. **Find Adjugate Matrix $\text{adj}(K)$ (Transpose of Cofactor Matrix):**
   * Cofactors $C_{ij}$:
     * $C_{11} = +(342 - 42) = 300 \equiv 14 \pmod{26}$
     * $C_{12} = -(399 - 42) = -357 \equiv 7 \pmod{26}$
     * $C_{13} = +(42 - 36) = 6 \equiv 6 \pmod{26}$
     * $C_{21} = -(17 \times 19 - 5 \times 2) = -313 \equiv 25 \pmod{26}$
     * $C_{22} = +(17 \times 19 - 5 \times 2) = 313 \equiv 1 \pmod{26}$
     * $C_{23} = -(17 \times 2 - 17 \times 2) = 0 \equiv 0 \pmod{26}$
     * $C_{31} = +(17 \times 21 - 5 \times 18) = 267 \equiv 7 \pmod{26}$
     * $C_{32} = -(17 \times 21 - 5 \times 21) = -252 \equiv 8 \pmod{26}$
     * $C_{33} = +(17 \times 18 - 17 \times 21) = -51 \equiv 1 \pmod{26}$
   * Transpose of Cofactor Matrix ($\text{adj}(K) \bmod 26$):
     $$\text{adj}(K) = \begin{bmatrix} 14 & 25 & 7 \\ 7 & 1 & 8 \\ 6 & 0 & 1 \end{bmatrix}$$

4. **Compute Inverse Key Matrix $K^{-1} = 17 \times \text{adj}(K) \bmod 26$:**
   $$K^{-1} = 17 \begin{bmatrix} 14 & 25 & 7 \\ 7 & 1 & 8 \\ 6 & 0 & 1 \end{bmatrix} \bmod 26 = \begin{bmatrix} 238 & 425 & 119 \\ 119 & 17 & 136 \\ 102 & 0 & 17 \end{bmatrix} \bmod 26 = \begin{bmatrix} 4 & 9 & 15 \\ 15 & 17 & 6 \\ 24 & 0 & 17 \end{bmatrix}$$

5. **Recover Original Plaintext $P = (K^{-1} \cdot C) \bmod 26$:**
   $$P = \begin{bmatrix} 4 & 9 & 15 \\ 15 & 17 & 6 \\ 24 & 0 & 17 \end{bmatrix} \begin{bmatrix} 11 \\ 13 \\ 18 \end{bmatrix} = \begin{bmatrix} 44 + 117 + 270 \\ 165 + 221 + 108 \\ 264 + 0 + 306 \end{bmatrix} = \begin{bmatrix} 431 \\ 494 \\ 570 \end{bmatrix}$$
   * Modulo 26:
     * $431 \bmod 26 = 15 \rightarrow \text{\textbf{P}}$
     * $494 \bmod 26 = 0 \rightarrow \text{\textbf{A}}$
     * $570 \bmod 26 = 24 \rightarrow \text{\textbf{Y}}$
   $$\therefore \text{Original Plaintext } P = \text{\textbf{"PAY"}} \quad \text{(Hence Verified!)}$$

---

### Q.2 (a) How many keys are required for two people to communicate via a cipher? `[CO1]`
**Answer:**
1. **In Symmetric (Secret Key) Cryptography:**
   * Formula for $n$ people: $\frac{n(n-1)}{2}$ keys.
   * For $n = 2$ people: $\frac{2(2-1)}{2} = \mathbf{1\text{ shared secret key}}$ is required.
2. **In Asymmetric (Public Key) Cryptography:**
   * Formula for $n$ people: $2n$ keys ($1$ public key + $1$ private key per person).
   * For $n = 2$ people: $2 \times 2 = \mathbf{4\text{ keys}}$ (2 key pairs: $PU_A, PR_A$ for User A and $PU_B, PR_B$ for User B) are required for confidential two-way communication.

---

### Q.2 (b) Illustrate the basic approaches to symmetric encryption and the types of attacks. `[CO1]`
**Answer:**
* **Two Basic Approaches to Symmetric Encryption:**
  1. **Substitution** (replacing elements of plaintext with other symbols — Caesar, Playfair, Hill, S-boxes).
  2. **Transposition** (rearranging positions of elements of plaintext — Rail Fence, Columnar, P-boxes).
  * *(Also classified by processing method into **Block Ciphers** and **Stream Ciphers**).*
* **Two Types of Attacks on Symmetric Encryption:**
  1. **Cryptanalytic Attacks** (COA, KPA, CPA, CCA, Chosen-Text).
  2. **Brute-Force Attack** (Exhaustive Key Search).

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.1 (a) What is DES? Explain round function of DES.
**Answer:** *(Refer to Section 9 of `Detailed_Topics_Notes.md` for complete DES overview, 64-bit Feistel architecture, and the 4-step Mangler/Round function $F(R_{i-1}, K_i)$ with diagram).*

### Q.1 (b) Compare the following: (i) Symmetric & Asymmetric key cryptography (ii) Stream and Block cipher
**Answer:** *(Refer to Section 2 and Section 7 of `Detailed_Topics_Notes.md` for both comparison tables).*

### Q.2 (a) Write a Java program to perform encryption and decryption using Caesar cipher.
**Answer:**

```java
import java.util.Scanner;

public class CaesarCipher {

    // Method to encrypt plaintext using shift key k
    public static String encrypt(String text, int shift) {
        StringBuilder result = new StringBuilder();
        shift = shift % 26;

        for (int i = 0; i < text.length(); i++) {
            char ch = text.charAt(i);

            if (Character.isUpperCase(ch)) {
                // Formula: C = (P + k) mod 26
                char c = (char) (((ch - 'A' + shift) % 26) + 'A');
                result.append(c);
            } else if (Character.isLowerCase(ch)) {
                char c = (char) (((ch - 'a' + shift) % 26) + 'a');
                result.append(c);
            } else {
                // Keep spaces and punctuation unchanged
                result.append(ch);
            }
        }
        return result.toString();
    }

    // Method to decrypt ciphertext using shift key k
    public static String decrypt(String cipher, int shift) {
        // Decryption is simply shifting by (26 - shift)
        return encrypt(cipher, 26 - (shift % 26));
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter Plaintext Message: ");
        String plaintext = sc.nextLine();

        System.out.print("Enter Shift Key (0-25): ");
        int key = sc.nextInt();

        String ciphertext = encrypt(plaintext, key);
        String decryptedText = decrypt(ciphertext, key);

        System.out.println("Encrypted Ciphertext : " + ciphertext);
        System.out.println("Decrypted Plaintext  : " + decryptedText);

        sc.close();
    }
}
```

**Sample Output:**
```
Enter Plaintext Message: CYBER SECURITY
Enter Shift Key (0-25): 3
Encrypted Ciphertext : FBEHU VHFXULWB
Decrypted Plaintext  : CYBER SECURITY
```

---

### Q.2 (b) What are various modes of operation used in block cipher? Also state why do some block cipher modes of operation only use encryption while others use both encryption and decryption.
**Answer:** *(Refer to Section 10 of `Detailed_Topics_Notes.md` for all 5 modes [ECB, CBC, CFB, OFB, CTR] with diagrams and the exact explanation of why CFB, OFB, and CTR only use the Encryption function $E_K$ during decryption).*