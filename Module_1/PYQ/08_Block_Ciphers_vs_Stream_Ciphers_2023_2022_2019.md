# PYQ 8: Block Ciphers and Stream Ciphers (With Types & Modes)

**Module**: Module 1  
**Asked in University Exams**:
- **April 2022 — Q.1 (a) [7 Marks]**: *What is Block cipher and Stream cipher? Explain its types and various modes of operations.*
- **April 2019 — Q.1 (a) [7 Marks]**: *Differentiate between Stream Cipher and Block Cipher with full detail.*
- **April 2023 — Q.9 (i) [3.5 Marks]**: *Define the term: Block Cipher.*

---

## Complete Exam Answer

### 1. Definitions

#### A. Block Cipher
> A **Block Cipher** is a symmetric encryption algorithm that divides the input plaintext into **fixed-size blocks** (such as **64 bits** in DES or **128 bits** in AES) and encrypts one entire block at a time using a secret key $K$ to produce a ciphertext block of the exact same size.

#### B. Stream Cipher
> A **Stream Cipher** is a symmetric encryption algorithm that encrypts digital data **one bit or one byte at a time** continuously, by XORing the plaintext stream ($P_i$) with a pseudorandom keystream ($K_i$) generated from a secret key.

---

### 2. Architectural Diagrams

#### Block Cipher vs. Stream Cipher Diagram
```
[ BLOCK CIPHER ]                                  [ STREAM CIPHER ]
64/128-bit Plaintext Block (P)                    Secret Key (K)
             |                                          |
             v                                          v
   +-------------------+                      +-------------------+
   |   Block Cipher    | <--- Key (K)         | Keystream Gen.    |
   |  (DES / 3DES/AES) |                      +-------------------+
   +-------------------+                                | Keystream (k_i)
             |                                          v
             v                                 p_i ---> (+) ---> c_i
64/128-bit Ciphertext Block (C)               (1 bit)   XOR     (1 bit)
```

---

### 3. Types of Stream Ciphers and Block Ciphers

#### Types of Stream Ciphers:
1. **Synchronous Stream Ciphers**:
   - The keystream is generated **independently** of the plaintext and ciphertext streams (e.g., **RC4, ChaCha20, OFB Mode**). Sender and receiver must stay in exact clock sync.
2. **Self-Synchronizing (Asynchronous) Stream Ciphers**:
   - Each keystream bit is derived from a fixed number of **previous ciphertext bits** (e.g., **CFB Mode**). If a bit is lost in transit, the cipher automatically re-synchronizes after $N$ bits.

#### Types of Block Ciphers:
1. **Feistel Network Block Ciphers**:
   - Splits the block into Left and Right halves ($L_i, R_i$) and applies round functions so encryption and decryption share the same circuit (e.g., **DES, 3DES, Blowfish, Twofish**).
2. **Substitution-Permutation Network (SPN) Block Ciphers**:
   - Applies substitution (S-Boxes) and permutation layers across the **entire block** at once in every round (e.g., **AES / Rijndael, Serpent**).

---

### 4. Complete Comparison Table: Block Cipher vs. Stream Cipher

| S.No. | Parameter | Block Cipher | Stream Cipher |
| :--- | :--- | :--- | :--- |
| **1.** | **Data Unit** | Fixed-size blocks (**64 bits or 128 bits**). | Continuous **1 bit or 1 byte** at a time. |
| **2.** | **Padding** | Requires padding if the last block is incomplete. | **No padding** needed. |
| **3.** | **Shannon Principles** | Uses both **Confusion and Diffusion**. | Relies mainly on **Confusion (XOR)**. |
| **4.** | **Speed & Latency** | Slower (waits for full block to arrive). | **Very fast** with zero waiting delay. |
| **5.** | **Error Propagation** | 1-bit transmission error ruins the **entire block**. | 1-bit transmission error affects **only that 1 bit**. |
| **6.** | **Circuit Complexity** | Complex (multiple S-Boxes, P-Boxes, rounds). | Simple (Shift registers + XOR gate). |
| **7.** | **Examples** | **DES, 3DES, AES, Blowfish, IDEA**. | **RC4, A5/1, Salsa20, ChaCha20, Vernam**. |

---

### 5. Five Modes of Operation of Block Ciphers

To encrypt messages larger than 1 block, NIST defines **5 Modes of Operation**:

1. **Electronic Codebook (ECB)**:
   - Each block $P_i$ is encrypted independently: $C_i = E_K(P_i)$.
   - *Drawback*: Identical plaintext blocks produce identical ciphertext blocks.
2. **Cipher Block Chaining (CBC)**:
   - Each plaintext block $P_i$ is XORed with the previous ciphertext block $C_{i-1}$ before encryption: $C_i = E_K(P_i \oplus C_{i-1})$, starting with an Initialization Vector ($IV$).
3. **Cipher Feedback (CFB)**:
   - Converts a block cipher into a **Self-Synchronizing Stream Cipher** by encrypting a shift register of previous ciphertexts and XORing $s$ bits with $P_i$.
4. **Output Feedback (OFB)**:
   - Converts a block cipher into a **Synchronous Stream Cipher** by repeatedly encrypting the $IV$ ($O_i = E_K(O_{i-1})$) and XORing with $P_i$: $C_i = P_i \oplus O_i$.
5. **Counter Mode (CTR)**:
   - Encrypts an incrementing counter value ($T_1, T_2, \dots$) and XORs the output with $P_i$: $C_i = P_i \oplus E_K(T_i)$. Supports **full parallel processing**.

---

### 6. Advantages, Disadvantages & Applications

- **Advantages**: Block ciphers provide strong diffusion and tamper resistance; Stream ciphers provide real-time speed and zero error propagation.
- **Applications**:
  - **Block Ciphers**: File/disk encryption (BitLocker), HTTPS packet encryption, database security.
  - **Stream Ciphers**: Live voice calls (GSM mobile calls), encrypted video streaming, wireless links.