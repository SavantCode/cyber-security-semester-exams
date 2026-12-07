# Topic 10: Block Cipher Modes of Operation (ECB, CBC, CFB, OFB, CTR)

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

A block cipher like **DES** (64-bit) or **AES** (128-bit) only knows how to encrypt **one single block** of fixed size at a time.  
> **Block Cipher Modes of Operation** are standard algorithmic techniques defined by NIST that specify how to repeatedly apply a single-block cipher to securely encrypt **large messages, files, or data streams** consisting of many blocks ($P_1, P_2, P_3, \dots, P_n$).

### Easy Mnemonic to Remember the 5 Modes
Remember the 5 modes as: **E - C - C - O - C**
1. **ECB** — Electronic Codebook Mode *(Block Mode)*
2. **CBC** — Cipher Block Chaining Mode *(Block Mode)*
3. **CFB** — Cipher Feedback Mode *(Converts Block Cipher $\rightarrow$ Stream Cipher)*
4. **OFB** — Output Feedback Mode *(Converts Block Cipher $\rightarrow$ Stream Cipher)*
5. **CTR** — Counter Mode *(Fast Parallel Stream-like Mode)*

---

## 2. Mode 1: Electronic Codebook Mode (ECB)

### Definition
The simplest mode in which the plaintext is divided into blocks ($P_1, P_2, \dots, P_n$) and **each block is encrypted independently** using the exact same Secret Key ($K$).

### Diagram of ECB Mode

```
   Plaintext P_1                        Plaintext P_2
         |                                    |
         v                                    v
  +--------------+                     +--------------+
  | Encrypt (E)  | <--- Key (K)        | Encrypt (E)  | <--- Key (K)
  +--------------+                     +--------------+
         |                                    |
         v                                    v
  Ciphertext C_1                       Ciphertext C_2
```

- **Formulas**:
  - **Encryption**: $C_i = E_K(P_i)$
  - **Decryption**: $P_i = D_K(C_i)$
- **Advantages**:
  - Very simple and supports **parallel encryption/decryption** (all blocks can be encrypted at the same time on multi-core CPUs).
  - No error propagation between different blocks.
- **Disadvantages (Major Weakness)**:
  - **Identical Plaintext blocks produce Identical Ciphertext blocks!** ($P_1 = P_2 \implies C_1 = C_2$).
  - It does not hide visual patterns in images or repeated text blocks, making it insecure for long messages.
- **Application**: Only suitable for sending a single block of data (such as encrypting a single 64-bit/128-bit secret key).

---

## 3. Mode 2: Cipher Block Chaining Mode (CBC)

### Definition
To overcome the weakness of ECB, **Cipher Block Chaining (CBC)** XORs each plaintext block ($P_i$) with the **previous ciphertext block ($C_{i-1}$)** before encrypting it. For the very first block ($P_1$), a random **Initialization Vector ($IV$)** is used.

### Diagram of CBC Mode

```
                    Plaintext P_1                        Plaintext P_2
                          |                                    |
   Init Vector (IV) ----> (+)                                  (+) <----+
                          |                                    |        |
                          v                                    v        |
                   +--------------+                     +--------------+ |
      Key (K) ---> | Encrypt (E)  |        Key (K) ---> | Encrypt (E)  | |
                   +--------------+                     +--------------+ |
                          |                                    |        |
                          +------------------------------------+--------+
                          |                                    |
                          v                                    v
                   Ciphertext C_1                       Ciphertext C_2
```

- **Formulas**:
  - **Encryption**: $C_i = E_K(P_i \oplus C_{i-1})$ *(where $C_0 = IV$)*
  - **Decryption**: $P_i = D_K(C_i) \oplus C_{i-1}$ *(where $C_0 = IV$)*
- **Advantages**:
  - **Hides all patterns**: Even if $P_1 = P_2$, their ciphertexts $C_1$ and $C_2$ will be completely different!
  - Decryption can still be done in parallel.
- **Disadvantages**:
  - **Encryption cannot be parallelized** (because you must wait for $C_1$ to finish before you can encrypt $P_2$).
  - Requires padding if the file size is not a multiple of the block size.
- **Application**: File encryption, disk encryption, CBC-MAC authentication, and SSL/TLS bulk data transfer.

---

## 4. Mode 3: Cipher Feedback Mode (CFB)

### Definition
**Cipher Feedback Mode (CFB)** converts a block cipher (like DES/AES) into a **Self-Synchronizing Stream Cipher**. Instead of encrypting plaintext directly, the block cipher encrypts a shift register holding previous ciphertext, and the top $s$ bits (e.g., $s = 8$ bits / 1 byte) are XORed with $s$ bits of plaintext.

### Diagram of CFB Mode

```
       Init Vector (IV)                    Shift Register (Left Shift s bits)
              |                                           |
              v                                           v
       +--------------+                            +--------------+
Key -> | Encrypt (E)  |                     Key -> | Encrypt (E)  |
       +--------------+                            +--------------+
              |                                           |
       [ Select Left s bits ]                      [ Select Left s bits ]
              |                                           |
              v                                           v
   P_1 -----> (+) -----> C_1 ----------------------->    (+) <----- P_2
  (s bits)    XOR      (s bits)                          XOR      (s bits)
                                                          |
                                                          v
                                                         C_2
```

- **Formulas**:
  - **Encryption**: $C_i = P_i \oplus \text{MSB}_s[E_K(\text{ShiftRegister}_{i-1})]$
  - **Decryption**: $P_i = C_i \oplus \text{MSB}_s[E_K(\text{ShiftRegister}_{i-1})]$ *(Notice both use the **Encrypt** function $E_K$!)*
- **Advantages**:
  - **No Padding Needed**: Works on individual bytes/bits in real time like a stream cipher.
  - Self-synchronizing if bytes are lost in transit.
- **Disadvantages**:
  - Cannot encrypt in parallel.
  - A 1-bit transmission error corrupts the current byte and the next few bytes until the bad bit shifts out of the register.
- **Application**: Real-time character-by-character terminal transmission (like remote SSH sessions).

---

## 5. Mode 4: Output Feedback Mode (OFB)

### Definition
**Output Feedback Mode (OFB)** converts a block cipher into a **Synchronous Stream Cipher**. It is similar to CFB, except that the **output of the Encryption box itself (before XORing with plaintext)** is fed back into the next block's Encryption box.

### Diagram of OFB Mode

```
       Nonce / IV (I_1)       +------------------>+
              |               |                   |
              v               |                   v
       +--------------+       |            +--------------+
Key -> | Encrypt (E)  |       |     Key -> | Encrypt (E)  |
       +--------------+       |            +--------------+
              |               |                   |
              +---------------+                   | (Keystream O_2)
              | (Keystream O_1)                   |
              v                                   v
   P_1 -----> (+) -----> C_1           P_2 -----> (+) -----> C_2
              XOR                                 XOR
```

- **Formulas**:
  - Keystream Generation: $O_i = E_K(O_{i-1})$ *(where $O_0 = IV$)*
  - **Encryption**: $C_i = P_i \oplus O_i$
  - **Decryption**: $P_i = C_i \oplus O_i$
- **Advantages**:
  - **Zero Bit-Error Propagation**: If 1 bit is flipped in $C_1$ during noisy wireless/satellite transmission, **only 1 bit** is corrupted in $P_1$!
  - Keystream ($O_1, O_2, \dots$) can be **pre-computed in advance** before the message even arrives.
- **Disadvantages**:
  - Vulnerable to active bit-flipping tampering if no MAC/signature is used.
- **Application**: Satellite communication, noisy wireless video/voice channels.

---

## 6. Mode 5: Counter Mode (CTR)

### Definition
**Counter Mode (CTR)** encrypts successive values of an incrementing **Counter** (`Counter, Counter + 1, Counter + 2, ...`) and XORs the encrypted counter output with the plaintext blocks.

### Diagram of CTR Mode

```
        Counter 1 (T_1)                     Counter 2 (T_1 + 1)
              |                                     |
              v                                     v
       +--------------+                      +--------------+
Key -> | Encrypt (E)  |               Key -> | Encrypt (E)  |
       +--------------+                      +--------------+
              |                                     |
              v                                     v
   P_1 -----> (+) -----> C_1             P_2 -----> (+) -----> C_2
              XOR                                   XOR
```

- **Formulas**:
  - **Encryption**: $C_i = P_i \oplus E_K(T_i)$
  - **Decryption**: $P_i = C_i \oplus E_K(T_i)$
- **Advantages**:
  - **100% Parallelizable**: Both Encryption and Decryption of all blocks can run simultaneously on multiple CPU/GPU cores!
  - **Random Access**: You can decrypt block #500 of a movie file directly without decrypting blocks 1 to 499 first.
  - No padding required and zero error propagation.
- **Disadvantages**:
  - Counter values must never be reused with the same key.
- **Application**: High-speed gigabit network security (**IPsec**, **AES-GCM** in TLS 1.3, and ATM networks).

---

## 7. Master Comparison Table of All 5 Modes

| Mode | Type | Identical Plaintext Hidden? | Parallel Encryption? | Parallel Decryption? | Padding Needed? | Best Application |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ECB** | Block | No (Weak!) | Yes | Yes | Yes | Single-block key transmission. |
| **CBC** | Block | Yes (Uses IV + Chain) | No | Yes | Yes | File/Disk encryption, CBC-MAC. |
| **CFB** | Stream | Yes | No | Yes | No | Real-time byte stream encryption. |
| **OFB** | Stream | Yes | No (Pre-computable) | No (Pre-computable) | No | Noisy satellite/radio links. |
| **CTR** | Stream | Yes (Uses Counter) | **Yes (Fastest!)** | **Yes (Fastest!)** | No | High-speed IPsec, TLS 1.3, Wi-Fi. |