# Topic 6: Block Ciphers and Stream Ciphers (With Feistel Structure)

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definitions

Symmetric (Secret Key) ciphers are divided into two families based on **how they process the input plaintext**:

### A. Stream Cipher
> A **Stream Cipher** is a symmetric key cipher that encrypts digital data continuously **one bit or one byte at a time**, by combining the plaintext bit stream with a pseudorandom keystream using the bitwise **XOR ($\oplus$)** operation.

### B. Block Cipher
> A **Block Cipher** is a symmetric key cipher that breaks the input plaintext into **fixed-size blocks** (typically **64 bits** in DES or **128 bits** in AES) and encrypts one entire block at a time to produce a ciphertext block of the exact same size.

---

## 2. Easy Real-Life Analogy to Remember

- **Stream Cipher = Water Pipe Tap**: Water flows continuously drop by drop through a filter without waiting. Good for live voice/video calls where you cannot wait!
- **Block Cipher = Elevator (Lift) or Ice-Cube Tray**: An elevator waits until a fixed group of 8 people step inside, closes the door, and takes the whole group up together. If only 5 people are there, 3 dummy mannequins (**Padding**) are added to fill the group of 8.

---

## 3. Architecture & Block Diagrams

### A. Stream Cipher Diagram

```
     +-------------------+                         +-------------------+
     | Secret Key (K)    |                         | Secret Key (K)    |
     +-------------------+                         +-------------------+
               |                                             |
               v                                             v
     +-------------------+                         +-------------------+
     | Pseudorandom Key  |                         | Pseudorandom Key  |
     | Stream Generator  |                         | Stream Generator  |
     +-------------------+                         +-------------------+
               | Keystream (k_i)                             | Keystream (k_i)
               | (1 bit/byte)                                | (1 bit/byte)
               v                                             v
Plaintext ---> (+) --- Ciphertext Stream (c_i) ------------> (+) ---> Original
Stream (p_i)  XOR      (c_i = p_i XOR k_i)                   XOR      Plaintext (p_i)
```

- **Encryption Formula**: $C_i = P_i \oplus K_i$
- **Decryption Formula**: $P_i = C_i \oplus K_i$ *(Because $(P_i \oplus K_i) \oplus K_i = P_i$)*

---

### B. Block Cipher Diagram

```
                  b-bit Plaintext Block (e.g., 64 bits or 128 bits)
                  +---+---+---+---+---+---+---+---+---+---+---+---+
                  | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | . | . | . | 1 |
                  +---+---+---+---+---+---+---+---+---+---+---+---+
                                          |
                                          v
                            +---------------------------+
         Secret Key (K) --->|   BLOCK CIPHER ALGORITHM  |
                            |  (e.g., DES / 3DES / AES) |
                            +---------------------------+
                                          |
                                          v
                  +---+---+---+---+---+---+---+---+---+---+---+---+
                  | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 1 | . | . | . | 0 |
                  +---+---+---+---+---+---+---+---+---+---+---+---+
                  b-bit Ciphertext Block (Same size: 64 or 128 bits)
```

---

## 4. The Feistel Cipher Structure (Heart of Block Ciphers)

Most modern block ciphers (including **DES**) are built on the **Feistel Cipher Structure**, proposed by **Horst Feistel** at IBM in 1973.

### Why Feistel Structure is Used
A general block cipher of 64 bits would require a giant lookup table of $2^{64}$ entries (impossible to store in memory!). Horst Feistel solved this by applying **alternating rounds of Substitution and Permutation** on two halves of the data block.

### Diagram of One Round of Feistel Cipher

```
           Left Half: L_(i-1)                 Right Half: R_(i-1)
              (w/2 bits)                          (w/2 bits)
                  |                                   |
                  |                                   +------------------+
                  |                                   |                  |
                  v                                   v                  |
                 (+) <----- [ Round Function F ] <----+                  |
                 XOR                 ^                                   |
                  |                  | Subkey K_i                        |
                  |                                                      |
                  +-----------------------------------+                  |
                                                      |                  |
                                     +----------------+------------------+
                                     |                |
                                     v                v
                           Left Half: L_i       Right Half: R_i
                            (L_i = R_(i-1))     (R_i = L_(i-1) XOR F(R_(i-1), K_i))
```

### Mathematical Equations of a Feistel Round
If the input block is split into Left Half ($L_{i-1}$) and Right Half ($R_{i-1}$), then for Round $i$:
1. $$L_i = R_{i-1}$$
2. $$R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$$

**Biggest Advantage of Feistel Structure**:
- **Identical Encryption and Decryption Hardware**: Even if the Round Function $F$ is completely irreversible (one-way), the whole Feistel round is 100% reversible! You use the **exact same circuit/code for Decryption**, just by feeding the subkeys in reverse order ($K_{16}, K_{15}, \dots, K_1$).

### Design Parameters of a Feistel Block Cipher
1. **Block Size**: Larger blocks mean higher security (e.g., 64 bits in DES, 128 bits in AES).
2. **Key Size**: Larger keys prevent brute-force attacks (e.g., 56 bits in DES, 128/256 bits in AES).
3. **Number of Rounds**: More rounds increase security (typically **16 rounds** in DES).
4. **Subkey Generation Algorithm**: More complex key schedules make cryptanalysis harder.
5. **Round Function ($F$)**: Greater non-linearity inside $F$ provides stronger resistance.

---

## 5. Complete Comparison: Block Cipher vs. Stream Cipher

*(Asked in 2019 Q.1a, 2022 Q.1a, and 2023 Q.9i)*

| S.No. | Parameter | Block Cipher | Stream Cipher |
| :--- | :--- | :--- | :--- |
| **1.** | **Unit of Processing** | Processes data in fixed-size blocks (**64 bits or 128 bits** at a time). | Processes data **1 bit or 1 byte** at a time continuously. |
| **2.** | **Padding Required?** | **Yes**, if the last block is shorter than the block size, padding bits must be added. | **No padding needed**; ciphertext is the exact same bit-length as plaintext. |
| **3.** | **Core Principles** | Uses **both Confusion and Diffusion** (Substitution + Permutation). | Primarily relies on **Confusion** (XORing with keystream). |
| **4.** | **Speed** | Slightly slower (must wait for a full block to accumulate in buffer). | **Extremely fast** and zero waiting delay (low latency). |
| **5.** | **Hardware Complexity** | More complex circuitry/code. | Very simple circuitry (Linear Feedback Shift Registers + XOR gate). |
| **6.** | **Error Propagation** | A 1-bit transmission error corrupts the **entire 64/128-bit block**. | A 1-bit transmission error affects **only that single bit** in the decrypted output. |
| **7.** | **Key Reuse Rule** | Same key can safely encrypt many blocks (using modes like CBC/CTR with IV). | Keystream must **NEVER repeat** (reusing the same keystream breaks security immediately). |
| **8.** | **Best Suited For** | File encryption, database storage, emails, HTTPS packets (known data chunks). | Live audio calls, military radio, real-time video streaming, GSM mobile voice. |
| **9.** | **Examples** | **DES, 3DES, AES, Blowfish, IDEA**. | **RC4, A5/1 (GSM), Salsa20, ChaCha20, Vernam Cipher**. |

---

## 6. Advantages & Disadvantages

### Advantages of Block Ciphers
1. **High Immunity to Insertion/Modification**: Because every bit in a block depends on every other bit (Diffusion), an attacker cannot flip a specific bit predictably.
2. **Versatile**: Can even be turned into a Stream Cipher by using **CFB, OFB, or CTR modes**!

### Disadvantages of Block Ciphers
1. **Requires Padding**: Wastes a few bytes on short messages.
2. **High Error Propagation**: One flipped bit ruins the whole decrypted block.

### Advantages of Stream Ciphers
1. **High Speed & Zero Latency**: Encrypts each byte the instant it is typed on a keyboard or spoken into a microphone.
2. **No Error Propagation**: Ideal for noisy wireless/radio channels where bit flips happen often.

### Disadvantages of Stream Ciphers
1. **Vulnerable to Bit-Flipping Attacks**: If an attacker knows the position of a salary field in a stream cipher, flipping a bit in ciphertext flips the exact same bit in plaintext.
2. **Catastrophic Failure on Key Reuse**: If two messages are encrypted with the same keystream ($C_1 = P_1 \oplus K$ and $C_2 = P_2 \oplus K$), an attacker simply XORs them ($C_1 \oplus C_2 = P_1 \oplus P_2$) and cancels out the key!

---

## 7. Real-World Applications

1. **Block Ciphers**:
   - **AES-128/256** in HTTPS web browsing, Wi-Fi (WPA2/WPA3), and WhatsApp message databases.
   - **3DES** in EMV Chip-and-PIN bank debit/credit cards.
2. **Stream Ciphers**:
   - **ChaCha20** in modern Android/mobile TLS connections and WireGuard VPN.
   - **A5/1 & A5/2** in GSM 2G mobile phone voice encryption.