# PYQ 12: Write Short Note on Vernam Cipher (and One-Time Pad)

**Module**: Module 1  
**Asked in University Exam**:
- **April 2019 — Q.8 (a) [5 Marks]**: *Write short note on Vernam Cipher.*

---

## Complete Exam Answer

### 1. Definition of Vernam Cipher
> The **Vernam Cipher** is a symmetric stream/polyalphabetic substitution cipher invented by **Gilbert Vernam** at AT&T Bell Labs in **1917**.
> - It operates directly on binary bits (or alphabet numbers) by combining each bit of the **Plaintext ($P_i$)** with a corresponding bit of a **Secret Keystream ($K_i$)** using the bitwise **Exclusive-OR (XOR, $\oplus$)** operation.

---

### 2. Block Diagram of Vernam Cipher

```
    Plaintext Bit Stream (P_i)                  Ciphertext Bit Stream (C_i)
        [ 1  0  1  1  0 ]                           [ 1  1  1  0  1 ]
                |                                           |
                v                                           v
               (+) --------> Ciphertext (C_i) -----------> (+)
               XOR          [ 1  1  1  0  1 ]              XOR
                ^                                           ^
                |                                           |
        [ 0  1  0  1  1 ]                           [ 0  1  0  1  1 ]
    Secret Key Bit Stream (K_i)                 Same Key Bit Stream (K_i)
        (AT SENDER SIDE)                            (AT RECEIVER SIDE)
```

---

### 3. Mathematical Formulas & Proof of Decryption

#### Binary Bitwise XOR Form:
- **Encryption**:
  $$C_i = P_i \oplus K_i$$
- **Decryption**:
  $$P_i = C_i \oplus K_i$$
- **Why Decryption Works (XOR Self-Inverse Property)**:
  $$\text{Since } C_i = P_i \oplus K_i, \quad C_i \oplus K_i = (P_i \oplus K_i) \oplus K_i = P_i \oplus (K_i \oplus K_i) = P_i \oplus 0 = P_i$$

#### Alphabetical Modulo-26 Form:
- **Encryption**: $C_i = (P_i + K_i) \pmod{26}$
- **Decryption**: $P_i = (C_i - K_i + 26) \pmod{26}$

---

### 4. Solved Example (Binary Vernam Cipher)
- Suppose Plaintext byte $P =$ **`10110010`**
- Suppose Secret Key byte $K =$ **`01101001`**
- **Encryption ($C = P \oplus K$)**:
  ```
    P :  1 0 1 1 0 0 1 0
  ⊕ K :  0 1 1 0 1 0 0 1
  ----------------------
    C :  1 1 0 1 1 0 1 1   (Ciphertext)
  ```
- **Decryption ($P = C \oplus K$)**:
  ```
    C :  1 1 0 1 1 0 1 1
  ⊕ K :  0 1 1 0 1 0 0 1
  ----------------------
    P :  1 0 1 1 0 0 1 0   (Original Plaintext Recovered!)
  ```

---

### 5. Enhancement to One-Time Pad (OTP)
Originally, Vernam used a short key on a looped paper tape that repeated over time, which made it breakable. Soon after, **Joseph Mauborgne** added two strict rules to create the **One-Time Pad (OTP)**:
1. The key ($K$) must be **truly random** and **at least as long as the plaintext message**.
2. The key must be **used only once** to encrypt a single message and then destroyed forever.
- With these rules, the Vernam One-Time Pad achieves **Perfect Secrecy** (mathematically 100% unbreakable even by infinite computing power).

---

### 6. Advantages, Disadvantages & Applications

#### Advantages
1. **Extremely Fast**: Bitwise XOR takes just 1 CPU clock cycle.
2. **Mathematically Unbreakable (as OTP)**: Every possible plaintext of the same length is equally likely, leaving zero statistical clues for cryptanalysis.

#### Disadvantages
1. **Huge Key Distribution Problem**: If you want to encrypt a 10 GB file, you must first securely generate and deliver a 10 GB random key!
2. **Catastrophic if Key is Reused**: If the same key is used twice ($C_1 = P_1 \oplus K$ and $C_2 = P_2 \oplus K$), an attacker XORs the ciphertexts ($C_1 \oplus C_2 = P_1 \oplus P_2$) and removes the key completely.

#### Applications
1. **Military & Diplomatic Hotlines**: Used between Washington and Moscow during the Cold War.
2. **Foundation of All Modern Stream Ciphers**: RC4, ChaCha20, and AES-CTR all use Vernam's XOR principle with a pseudorandom keystream generator.