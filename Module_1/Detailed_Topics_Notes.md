# Module I — Detailed Syllabus Topics (Exam-Ready Notes)

---

## 1. Basics of Cryptography

### Definition
**Cryptography** (from Greek *kryptos* = "hidden" and *graphein* = "to write") is the science and art of transforming readable information (**Plaintext**) into an unreadable format (**Ciphertext**) using mathematical algorithms and keys so that only authorized parties can read it.

### Core Terminologies (Easy to Remember)
* **Plaintext ($P$ or $M$):** The original intelligible message that needs protection (e.g., `"HELLO"`).
* **Ciphertext ($C$):** The scrambled, unreadable message produced after encryption (e.g., `"KHOOR"`).
* **Encryption (Enciphering):** The process of converting Plaintext into Ciphertext: $C = E(K, P)$.
* **Decryption (Deciphering):** The reverse process of converting Ciphertext back into Plaintext: $P = D(K, C)$.
* **Cipher:** The mathematical algorithm used for encryption and decryption.
* **Key ($K$):** A secret value used by the cipher algorithm to control encryption and decryption.
* **Cryptanalysis:** The science of breaking ciphers and recovering plaintext without knowing the key.
* **Cryptology:** The umbrella branch of mathematics that includes both **Cryptography** and **Cryptanalysis**.

### Diagram: Basic Cryptographic System
```
                 Secret Channel (Key K)
              +-------------------------+
              |                         |
              v                         v
+-----------+    +------------+   Ciphertext   +------------+    +-----------+
| Plaintext |--->| Encryption |--------------->| Decryption |--->| Plaintext |
|    (P)    |    | Algorithm  |      (C)       | Algorithm  |    |    (P)    |
+-----------+    +------------+                +------------+    +-----------+
   Sender                                           |               Receiver
                                                    v
                                            +---------------+
                                            | Cryptanalyst  | (Attacker)
                                            +---------------+
```

### Advantages
1. Protects sensitive data from unauthorized eavesdroppers over public networks.
2. Ensures data integrity and sender authentication.
3. Complies with legal privacy standards (GDPR, HIPAA, PCI-DSS).

### Disadvantages
1. Adds computational overhead and processing latency.
2. Key management (storing and sharing keys securely) is complex.
3. If the private decryption key is lost, encrypted data may be permanently unrecoverable.

### Applications
* Secure web browsing (HTTPS/TLS), WhatsApp end-to-end encryption, ATM transactions, password storage, military communications.

---

## 2. Secret Key Cryptography (Symmetric Key Cryptography)

### Definition
**Secret Key Cryptography** (also called **Symmetric Encryption** or **Single-Key Encryption**) is a cryptographic method in which the **exact same secret key ($K$)** is used by both the sender for encryption and the receiver for decryption.

### Diagram: Secret Key Cryptosystem
```
                  Shared Secret Key (K)
             +-----------------------------+
             |                             |
             v                             v
+------+   +-------------------+    C    +-------------------+   +------+
|  P   |-->| Encryption E(K,P) |-------->| Decryption D(K,C) |-->|  P   |
+------+   +-------------------+         +-------------------+   +------+
```

### Five Ingredients of Symmetric Encryption
1. **Plaintext:** Original message.
2. **Encryption Algorithm:** Performs substitutions and transformations on plaintext (e.g., DES, AES).
3. **Secret Key:** Shared only between sender and receiver; independent of plaintext and algorithm.
4. **Ciphertext:** Scrambled output depending on plaintext and secret key.
5. **Decryption Algorithm:** Encryption algorithm run in reverse using the same secret key.

### Key Requirement Formula
For $n$ users to communicate privately with every other user using symmetric cryptography, the total number of distinct secret keys required is:
$$\text{Number of Keys} = \frac{n(n - 1)}{2}$$
*(Example: For 2 people, $\frac{2(1)}{2} = 1$ key. For 1000 people, $\frac{1000 \times 999}{2} = 499,500$ keys!)*

### Comparison: Symmetric (Secret Key) vs. Asymmetric (Public Key) Cryptography

| Feature | Secret Key (Symmetric) Cryptography | Public Key (Asymmetric) Cryptography |
| :--- | :--- | :--- |
| **Number of Keys** | **Single shared key** for both encryption & decryption. | **Two keys:** Public key (encrypt) & Private key (decrypt). |
| **Speed** | **Very fast** (low CPU usage). | **Slow** (complex modular exponentiation). |
| **Key Exchange** | Difficult; requires a secure channel to share the key. | Easy; public key can be shared openly with anyone. |
| **Key Scalability** | Requires $\frac{n(n-1)}{2}$ keys for $n$ users. | Requires only $2n$ keys for $n$ users. |
| **Size of Ciphertext** | Same size or slightly larger than plaintext. | Often larger than plaintext. |
| **Examples** | **DES, 3DES, AES, RC4, Blowfish** | **RSA, Diffie-Hellman, ECC, ElGamal, DSS** |

### Advantages of Secret Key Cryptography
1. Extremely fast and hardware-friendly.
2. Ideal for encrypting large volumes of data (e.g., gigabytes of disk storage or video streams).
3. Uses shorter key lengths (e.g., 128-bit or 256-bit AES) for high security.

### Disadvantages of Secret Key Cryptography
1. **Key Distribution Problem:** How do you send the secret key to the receiver over an insecure internet without an attacker intercepting it?
2. **No Non-Repudiation:** Since both sender and receiver have the same key, either party can create a message and claim the other sent it.
3. Poor scalability in large networks ($O(n^2)$ keys).

### Applications
* Full-disk encryption (BitLocker, FileVault), Wi-Fi encryption (WPA2/WPA3), bulk payload encryption in HTTPS/VPN sessions.

---

## 3. Security Goals (Confidentiality, Integrity, Availability — The CIA Triad)

### Definition
The **CIA Triad** represents the three fundamental pillars (security goals) of every information security system: **Confidentiality**, **Integrity**, and **Availability**.

### Diagram: The CIA Triad
```
                     /\
                    /  \
                   /    \
                  /  C   \        C = Confidentiality (Privacy)
                 /--------\
                /    /\    \      I = Integrity (Accuracy / No Tampering)
               / I  /  \  A \
              /____/____\____\    A = Availability (Uptime / Access)
```

### Detailed Explanation of the Three Core Goals

#### 1. Confidentiality (Secrecy / Privacy)
* **Meaning:** Ensuring that sensitive information is accessed **only by authorized individuals** and remains hidden from unauthorized users.
* **What threatens it?** Eavesdropping, snooping, traffic analysis, phishing, keyloggers.
* **How to achieve it?** **Encryption** (AES, RSA), Access Control Lists (ACLs), Multi-Factor Authentication (MFA).

#### 2. Integrity (Trustworthiness / Accuracy)
* **Meaning:** Ensuring that data is **not altered, modified, deleted, or tampered with** by unauthorized parties during storage or transit.
* **What threatens it?** Man-in-the-Middle (MitM) modification, SQL injection, salami attacks, malware.
* **How to achieve it?** **Cryptographic Hash Functions** (SHA-256), **Message Authentication Codes (MAC/HMAC)**, **Digital Signatures**.

#### 3. Availability (Reliability / Uptime)
* **Meaning:** Ensuring that information and computing resources are **accessible and usable whenever needed** by authorized users.
* **What threatens it?** Denial of Service (DoS), Distributed Denial of Service (DDoS), ransomware, hardware failure.
* **How to achieve it?** **Redundancy (RAID, Cloud Load Balancers)**, **Firewalls**, **DDoS protection**, regular backups.

*(Note: Per NIST & ITU-T X.800, two additional security services often accompany the CIA Triad: **Authentication** [verifying identity] and **Non-Repudiation** [preventing sender/receiver from denying a transmission].)*

### Which Security Goal is Most Important?
It depends on the context:
* **Military / Intelligence:** **Confidentiality** is #1 (leaking war plans is fatal).
* **Banking / Financial Transactions:** **Integrity** is #1 (changing a transfer from Rs. 100 to Rs. 1,00,000 is catastrophic).
* **Hospitals / Air Traffic Control / E-Commerce:** **Availability** is #1 (if life-support monitors go down, lives are lost).

---

## 4. Types of Attacks in Cryptography (Security Attacks)

### Definition
According to ITU-T X.800 (and William Stallings), security attacks are classified into two main categories: **Passive Attacks** (monitoring/stealing data without changing it) and **Active Attacks** (altering data or disrupting the system).

### Diagram: Taxonomy of Cryptographic Attacks
```
                        Security Attacks
                               |
         +---------------------+---------------------+
         |                                           |
  1. Passive Attacks                          2. Active Attacks
  (Only monitors data)                        (Modifies data / system)
         |                                           |
  +------+------+                     +--------------+--------------+
  |             |                     |         |         |         |
Release of    Traffic             Masquerade  Replay  Modification Denial of
Message       Analysis                                of Messages  Service (DoS)
Contents
```

### 1. Passive Attacks
The attacker eavesdrops on or monitors transmissions **without altering** the data.
* **(a) Release of Message Contents (Snooping / Eavesdropping):** The attacker intercepts a telephone conversation, email, or file transfer and reads the confidential message.
* **(b) Traffic Analysis:** Even if messages are encrypted, the attacker observes the **pattern of communication** (who is talking to whom, frequency, message length, timing) to guess the nature of the communication.
* **Key Characteristic:** Passive attacks are **very difficult to detect** (because they leave no trace), so the emphasis is on **prevention** (using strong encryption).

### 2. Active Attacks
The attacker actively **modifies the data stream** or **creates a false stream**.
* **(a) Masquerade (Spoofing):** One entity pretends to be a different authorized entity (e.g., an attacker steals a user's login credentials or IP address and acts as them).
* **(b) Replay Attack:** The attacker passively captures a valid data transmission (e.g., a payment authorization packet) and **retransmits it later** to produce an unauthorized effect (e.g., transferring money twice).
* **(c) Modification of Messages:** Some portion of a legitimate message is altered, delayed, or reordered (e.g., changing `"Allow John to read file"` to `"Allow Smith to read file"`).
* **(d) Denial of Service (DoS):** Prevents the normal use or management of communication facilities by flooding a server or network with bogus traffic until it crashes.
* **Key Characteristic:** Active attacks are **difficult to prevent completely**, so the emphasis is on **detection and recovery** (using IDS, firewalls, timestamps, and digital signatures).

### Comparison: Passive vs. Active Attacks

| Feature | Passive Attack | Active Attack |
| :--- | :--- | :--- |
| **Data Modification** | No modification of data occurs. | Data is altered, forged, or blocked. |
| **Security Goal Violated** | Violates **Confidentiality**. | Violates **Integrity, Availability, Authentication**. |
| **System Harm** | No direct damage to system resources. | Causes direct damage or disruption to system. |
| **Detection vs. Prevention** | Hard to detect; **easy to prevent** (encryption). | Easy to detect; **hard to prevent**. |
| **Examples** | Eavesdropping, Traffic Analysis. | Masquerade, Replay, Modification, DoS. |

---

## 5. Substitution Ciphers

### Definition
A **Substitution Cipher** is a classical encryption technique in which each letter (or group of letters/bits) in the plaintext is **replaced by another letter, number, or symbol** according to a fixed rule and key. The positions of the letters remain the same, but their identities change.

### Types of Substitution Ciphers

#### (a) Caesar Cipher (Shift Cipher)
* Proposed by Julius Caesar; shifts each alphabet letter by a fixed key $k$ (traditionally $k = 3$).
* **Formulas:**
  * Encryption: $C = (P + k) \bmod 26$
  * Decryption: $P = (C - k) \bmod 26$
* **Example ($k=3$):** `"ATTACK"` $\rightarrow$ `"DWWDFN"`.

#### (b) Monoalphabetic Substitution Cipher
* Instead of shifting all letters by the same $k$, any permutation of the 26 letters can be the key ($26! \approx 4 \times 10^{26}$ keys).
* **Weakness:** Vulnerable to **letter frequency analysis** (in English, `E`, `T`, `A`, `O`, `I`, `N` appear most frequently).

#### (c) Playfair Cipher (Digram Substitution)
* Uses a **$5 \times 5$ matrix** of letters constructed from a keyword (merging `I` and `J` into one cell) and encrypts **pairs of letters (digrams)** at a time:
  1. Same row $\rightarrow$ replace with letter to the right.
  2. Same column $\rightarrow$ replace with letter below.
  3. Rectangle $\rightarrow$ replace with letter in the same row but at the other corner of the rectangle.

#### (d) Polyalphabetic Cipher (Vigenère Cipher)
* Uses multiple monoalphabetic substitution rules cycled via a repeating **keyword**.
* **Formulas:** $C_i = (P_i + K_i) \bmod 26$ and $P_i = (C_i - K_i) \bmod 26$.
* Masks single-letter frequencies.

#### (e) Hill Cipher (Matrix-Based Polygraphic Cipher)
* Invented by Lester S. Hill (1929). Encrypts $m$ plaintext letters at a time using linear algebra and matrix multiplication modulo 26:
  * **Encryption:** $C = (K \cdot P) \bmod 26$
  * **Decryption:** $P = (K^{-1} \cdot C) \bmod 26$
  * Where $K^{-1} = (\det K)^{-1} \cdot \text{adj}(K) \bmod 26$.

#### (f) One-Time Pad (Vernam Cipher)
* Uses a truly random key that is **as long as the plaintext** and is **used only once** ($C_i = P_i \oplus K_i$).
* **Unbreakable** (achieves Shannon's *Perfect Secrecy*), but key distribution is impractical.

### Advantages of Substitution Ciphers
1. Simple to understand and implement.
2. Hill and Playfair ciphers hide single-letter frequency patterns.
3. Forms the foundational building block (S-Boxes) of modern ciphers like DES and AES.

### Disadvantages of Substitution Ciphers
1. Caesar and monoalphabetic ciphers are easily broken by brute force or frequency analysis.
2. Hill cipher is vulnerable to a **known-plaintext attack**.

---

## 6. Transposition Ciphers

### Definition
A **Transposition Cipher** (also called a **Permutation Cipher**) is an encryption method in which the letters of the plaintext are **rearranged (shuffled) in a different order** without changing the actual letters themselves.

### How a Transposition Cipher Works (Types & Examples)

#### 1. Rail Fence Cipher (Zig-Zag Cipher)
The plaintext is written downwards and upwards diagonally across $k$ "rails" (rows), and then read off row by row.
* **Example:** Encrypt `"MEET ME AFTER THE PARTY"` with depth $k = 2$ rails:
  ```
  Rail 1:  M   E   M   A   T   R   H   P   R   Y
  Rail 2:    E   T   E   F   E   T   E   A   T
  ```
* **Ciphertext (read row 1 then row 2):** `"MEMATRHTPRYETEFETEAT"`

#### 2. Columnar (Row-Column) Transposition Cipher
1. Write the plaintext row-by-row in a rectangle of fixed width defined by a keyword.
2. Read the ciphertext column-by-column in the alphabetical order of the keyword letters.
* **Example:** Plaintext = `"ATTACKPOSTPONEDUNTILTWOAM"`, Key = `4 3 1 2 5 6 7`
  ```
  Key:  4  3  1  2  5  6  7
  -------------------------
        A  T  T  A  C  K  P
        O  S  T  P  O  N  E
        D  U  N  T  I  L  T
        W  O  A  M  X  Y  Z   (X, Y, Z are padding letters)
  ```
* Read columns in order `1, 2, 3, 4, 5, 6, 7`:
  * Col 1: `TTNA`, Col 2: `APTM`, Col 3: `TSUO`, Col 4: `AODW`, Col 5: `COIX`, Col 6: `KNLY`, Col 7: `PETZ`
* **Ciphertext:** `"TTNAAPTMTSUOAODWCOIXKNLYPETZ"`

### Comparison: Substitution Cipher vs. Transposition Cipher

| Feature | Substitution Cipher | Transposition Cipher |
| :--- | :--- | :--- |
| **Core Mechanism** | Replaces each character with a **different** character. | **Rearranges the positions** of the existing characters. |
| **Character Identity** | Changes (e.g., `A` becomes `D`). | Remains the same (`A` stays `A`, just moves to a new position). |
| **Character Position** | Remains unchanged. | Changes according to a permutation key. |
| **Letter Frequency** | Altered across different symbols. | **Identical** to the original plaintext. |
| **Modern Equivalent** | **S-Boxes** (Substitution Boxes in DES/AES). | **P-Boxes** (Permutation Boxes in DES/AES). |
| **Examples** | Caesar, Playfair, Hill, Vigenère Cipher. | Rail Fence, Columnar Transposition Cipher. |

---

## 7. Block Ciphers and Stream Ciphers

### Definition
* **Block Cipher:** A symmetric key cipher that divides the plaintext into **fixed-size blocks** (e.g., 64 bits in DES, 128 bits in AES) and encrypts one entire block at a time using the shared key.
* **Stream Cipher:** A symmetric key cipher that encrypts plaintext **one bit or one byte at a time** continuously by XORing it with a pseudorandom keystream.

### Diagram: Block Cipher vs. Stream Cipher
```
BLOCK CIPHER:
+-------------------+      +--------------+      +-------------------+
| Plaintext Block   |----->| Block Cipher |----->| Ciphertext Block  |
| (64 or 128 bits)  |      | (DES / AES)  |      | (64 or 128 bits)  |
+-------------------+      +--------------+      +-------------------+
                                  ^
                                  | Key (K)

STREAM CIPHER:
  Key (K) ---> [ Keystream Generator ] ---> Keystream bit (k_i)
                                                  |
  Plaintext bit (p_i) -------------------------> (+) XOR ---> Ciphertext bit (c_i)
```

### Differences Between Block Cipher and Stream Cipher

| Parameter | Block Cipher | Stream Cipher |
| :--- | :--- | :--- |
| **Unit of Operation** | Encrypts a **fixed-size block** of bits (64 or 128 bits) at once. | Encrypts **1 bit or 1 byte** at a time continuously. |
| **Speed** | Comparatively slower (waits for full block). | **Very fast** and low latency (real-time). |
| **Padding Required?** | **Yes**, if the final block is smaller than the block size. | **No padding** required; ciphertext is exact length of plaintext. |
| **Cryptographic Principles** | Uses **both Confusion and Diffusion**. | Relies primarily on **Confusion** (XOR). |
| **Error Propagation** | 1-bit transmission error corrupts the **entire decrypted block**. | 1-bit transmission error affects **only that single bit**. |
| **Hardware Complexity** | Higher complexity and memory requirement. | Simpler hardware circuit. |
| **Key Reuse** | Same key can be reused safely with a new IV. | Never reuse the same keystream (vulnerable to XOR attack). |
| **Examples** | **DES, 3DES, AES, Blowfish, IDEA** | **RC4, Salsa20, ChaCha20, A5/1 (GSM)** |

---

## 8. Confusion and Diffusion (Shannon's Principles)

### Definition
In 1949, **Claude Shannon** introduced two fundamental building blocks for designing strong ciphers that defeat statistical cryptanalysis: **Confusion** and **Diffusion**.

### 1. Confusion
* **Definition:** Confusion makes the relationship between the **Ciphertext** and the **Secret Key** as complex and non-linear as possible.
* **Purpose:** Even if an attacker captures large amounts of ciphertext and studies its statistics, they cannot deduce the **Key**.
* **How it is achieved:** Using **Substitution** techniques (specifically non-linear **S-Boxes** in DES and AES).
* **Memory Trick:** **C**onfusion = **C**iphertext $\leftrightarrow$ **K**ey relationship is hidden via **S**ubstitution.

### 2. Diffusion
* **Definition:** Diffusion spreads the statistical structure of the **Plaintext** over the entire **Ciphertext** so that each plaintext bit influences many ciphertext bits.
* **Purpose:** Hides the relationship between the **Plaintext** and the **Ciphertext** (produces the **Avalanche Effect**: changing 1 bit of plaintext changes ~50% of the ciphertext bits).
* **How it is achieved:** Using **Transposition / Permutation** (specifically **P-Boxes** and bit shifts).
* **Memory Trick:** **D**iffusion = **D**isperses **P**laintext across **C**iphertext via **P**ermutation.

### Comparison Table: Confusion vs. Diffusion

| Feature | Confusion | Diffusion |
| :--- | :--- | :--- |
| **Relationship Obscured** | Between **Ciphertext and Key**. | Between **Plaintext and Ciphertext**. |
| **Technique Used** | **Substitution (S-Box)**. | **Transposition / Permutation (P-Box)**. |
| **Effect of 1-bit change** | Changing 1 bit of the key changes the entire ciphertext unpredictably. | Changing 1 bit of plaintext changes ~50% of the ciphertext (**Avalanche Effect**). |
| **Used In** | Stream ciphers and Block ciphers. | Primarily Block ciphers. |

---

## 9. Data Encryption Standard (DES) and Its Round Function

### Definition
**Data Encryption Standard (DES)** is a symmetric-key block cipher developed by IBM (based on Horst Feistel's *Lucifer* cipher) and adopted by NIST in 1977. It encrypts **64-bit plaintext blocks** using a **56-bit effective secret key** through **16 Feistel rounds**.

### Core Parameters of DES (Must Write in Exam!)
* **Block Size:** 64 bits
* **Initial Key Size:** 64 bits (8 bits are parity bits $\rightarrow$ **56 bits effective key**)
* **Number of Rounds:** 16 rounds
* **Subkey Size per Round:** 48 bits ($K_1, K_2, \dots, K_{16}$)
* **Structure:** Balanced Feistel Cipher Network

### Diagram 1: Overall DES Encryption Structure
```
                64-bit Plaintext
                       |
                       v
        +------------------------------+
        |   Initial Permutation (IP)   |
        +------------------------------+
                       |
            Split into 32-bit halves
               L_0 (32) | R_0 (32)
                       v
        +------------------------------+          64-bit Key
        |   Round 1  (uses 48-bit K1)  |<--- [PC-1: 56 bits]
        +------------------------------+          |
                       |                     [Left Circular Shifts]
                      ...                         |
                       v                     [PC-2: 48-bit Subkeys]
        +------------------------------+          |
        |   Round 16 (uses 48-bit K16) |<---------+
        +------------------------------+
                       |
          32-bit Swap (R_16 || L_16)
                       |
                       v
        +------------------------------+
        | Final Permutation (IP^-1)    |
        +------------------------------+
                       |
                       v
               64-bit Ciphertext
```

### Detailed Working of a Single DES Round (The Round Function)
In each round $i$ ($1 \le i \le 16$), the 64-bit input is divided into a Left half $L_{i-1}$ (32 bits) and a Right half $R_{i-1}$ (32 bits):
$$L_i = R_{i-1}$$
$$R_i = L_{i-1} \oplus F(R_{i-1}, K_i)$$

### Diagram 2: Inside One DES Round & Mangler Function $F(R_{i-1}, K_i)$
```
     L_{i-1} (32 bits)                     R_{i-1} (32 bits)
            |                                     |
            |                  +------------------+------------------+
            |                  |                                     |
            |                  v                                     |
            |      [ 1. Expansion P-Box (E) ] (32 bits -> 48 bits)   |
            |                  |                                     |
            |                  v                                     |
            |                 (+) <--- 2. XOR with 48-bit Subkey K_i |
            |                  |                                     |
            |                  v                                     |
            |      [ 3. Eight S-Boxes (S1..S8) ] (48 bits -> 32 bits)|
            |                  |                                     |
            |                  v                                     |
            |      [ 4. Straight P-Box ] (32 bits -> 32 bits)        |
            |                  |                                     |
            v                  |                                     |
           (+) <---------------+                                     |
            |                                                        |
            |          +---------------------------------------------+
            |          |
            v          v
      R_i (32 bits)  L_i (32 bits)
```

### The 4 Steps Inside the DES Round Function $F(R_{i-1}, K_i)$:
1. **Expansion Permutation ($E$-Table): 32 bits $\rightarrow$ 48 bits**
   * Since $R_{i-1}$ is 32 bits and the round subkey $K_i$ is 48 bits, $R_{i-1}$ is divided into eight 4-bit blocks, and each 4-bit block is expanded to 6 bits by duplicating outer bits ($8 \times 6 = 48$ bits).
2. **Key Mixing (XOR):**
   * The expanded 48-bit data is XORed with the 48-bit round subkey $K_i$: $E(R_{i-1}) \oplus K_i$.
3. **Substitution (8 S-Boxes): 48 bits $\rightarrow$ 32 bits**
   * Eight Substitution Boxes ($S_1, S_2, \dots, S_8$) each take a **6-bit input** and produce a **4-bit output** ($8 \times 4 = 32$ bits):
     * The **outer 2 bits** (bit 1 and bit 6) select the **Row** ($0$ to $3$).
     * The **inner 4 bits** (bits 2, 3, 4, 5) select the **Column** ($0$ to $15$).
   * S-Boxes provide non-linear **Confusion** and are the heart of DES security.
4. **Permutation (Straight P-Box): 32 bits $\rightarrow$ 32 bits**
   * The 32-bit output from the S-Boxes is permuted across bit positions to provide **Diffusion**.

### Can DES Be Broken? (Strength & Weakness of DES)
* **Yes!** DES has a **56-bit key**, meaning there are $2^{56} \approx 7.2 \times 10^{16}$ possible keys.
* In 1998, the Electronic Frontier Foundation's **"Deep Crack"** machine broke DES in **56 hours**; in 1999, it was broken in **22 hours and 15 minutes** via brute force.
* **Solution:** **Triple DES (3DES)** (uses two or three 56-bit keys for an effective 112-bit or 168-bit key) and **AES (Advanced Encryption Standard)** with 128, 192, or 256-bit keys.

---

## 10. Modes of Operation of Block Ciphers

### Definition
A block cipher encrypts only a fixed-size block (e.g., 64 or 128 bits). **Modes of Operation** define how to securely and repeatedly apply a block cipher's single-block operation to encrypt amounts of data larger than one block.

### The 5 Standard Modes of Operation

#### 1. Electronic Codebook Mode (ECB)
* **Working:** Plaintext is divided into independent blocks $P_1, P_2, \dots, P_N$, and each block is encrypted directly with the same key $K$:
  * Encryption: $C_i = E_K(P_i)$
  * Decryption: $P_i = D_K(C_i)$
* **Diagram:**
  ```
  P_1 ---> [ Encrypt (K) ] ---> C_1       P_2 ---> [ Encrypt (K) ] ---> C_2
  ```
* **Pros:** Simple, parallelizable, no error propagation across blocks.
* **Cons:** **Identical plaintext blocks produce identical ciphertext blocks** (does not hide visual/data patterns).
* **Application:** Encrypting a single short value (like a 64-bit key).

#### 2. Cipher Block Chaining Mode (CBC)
* **Working:** Each plaintext block $P_i$ is **XORed with the previous ciphertext block $C_{i-1}$** before encryption. For the first block $P_1$, an **Initialization Vector (IV)** is used.
  * Encryption: $C_i = E_K(P_i \oplus C_{i-1})$ (where $C_0 = IV$)
  * Decryption: $P_i = D_K(C_i) \oplus C_{i-1}$
* **Diagram:**
  ```
  IV -----> (+) ---> [ Encrypt (K) ] ---> C_1 -----> (+) ---> [ Encrypt (K) ] ---> C_2
             ^                             |          ^
             |                             +----------+
            P_1                                      P_2
  ```
* **Pros:** Identical plaintext blocks produce completely different ciphertext blocks.
* **Cons:** Encryption cannot be parallelized (each block waits for the previous block).
* **Application:** Bulk file encryption, SSL/TLS, IPsec.

#### 3. Cipher Feedback Mode (CFB)
* **Working:** Converts a **block cipher into a self-synchronizing stream cipher**. The IV is encrypted in a shift register, and the top $s$ bits are XORed with $s$ bits of plaintext $P_i$ to form $C_i$, which is then fed back into the shift register.
  * Encryption: $C_i = P_i \oplus \text{MSB}_s(E_K(\text{ShiftReg}))$
  * Decryption: $P_i = C_i \oplus \text{MSB}_s(E_K(\text{ShiftReg}))$
* **Application:** Real-time character/byte stream transmission.

#### 4. Output Feedback Mode (OFB)
* **Working:** Converts a block cipher into a **synchronous stream cipher**. Similar to CFB, except the **output of the encryption function itself** (before XORing with plaintext) is fed back into the shift register.
  * Keystream can be pre-computed in advance; bit errors **do not propagate**.
* **Application:** Noisy satellite and wireless channels where bit errors are common.

#### 5. Counter Mode (CTR)
* **Working:** Encrypts sequential values of a **Counter** ($\text{Counter}, \text{Counter}+1, \dots$) using key $K$ and XORs the resulting output with the plaintext block $P_i$:
  * Encryption: $C_i = P_i \oplus E_K(\text{Counter}_i)$
  * Decryption: $P_i = C_i \oplus E_K(\text{Counter}_i)$
* **Diagram:**
  ```
  Counter + 1 ---> [ Encrypt (K) ] ---> (+) ---> C_1
                                         ^
                                         |
                                        P_1
  ```
* **Pros:** Fully parallelizable, high speed, random access to any block.
* **Application:** High-speed gigabit network security (ATM, IPsec, AES-GCM).

### Crucial Exam Question: Why do some modes (CFB, OFB, CTR) only use the Encryption function $E_K$ even during Decryption?
In **ECB** and **CBC**, the plaintext $P_i$ passes directly *through* the block cipher box $E_K(\cdot)$, so to recover $P_i$ at the receiver, you must invert the box using the **Decryption function $D_K(\cdot)$**.  
However, in **CFB, OFB, and CTR**, the plaintext $P_i$ **never enters the block cipher box!** Instead, the block cipher $E_K(\cdot)$ is only used as a **Keystream Generator** to encrypt the IV/Shift Register/Counter, and its output is **XORed** ($\oplus$) with $P_i$. Since XOR is its own inverse ($P_i = C_i \oplus \text{Keystream}$), the receiver simply generates the exact same keystream using the **Encryption function $E_K(\cdot)$** and XORs it with $C_i$!

---

## 11. Cryptanalysis and Brute Force Attack

### Definition
* **Cryptanalysis:** Exploits mathematical characteristics of the encryption algorithm plus some knowledge of the general characteristics of the plaintext to deduce the plaintext or the secret key.
* **Brute Force Attack (Exhaustive Key Search):** The attacker tries **every possible key** one by one on a piece of ciphertext until an intelligible translation into plaintext is obtained.

### Five Types of Cryptanalytic Attacks (Ordered Weakest to Strongest)

| Type of Cryptanalytic Attack | What the Cryptanalyst Knows | Difficulty for Attacker |
| :--- | :--- | :--- |
| **1. Ciphertext-Only Attack (COA)** | Encryption algorithm + Ciphertext only. | **Hardest** for attacker (easiest to defend against). |
| **2. Known-Plaintext Attack (KPA)** | Algorithm + Ciphertext + One or more Plaintext–Ciphertext pairs. | Moderate. |
| **3. Chosen-Plaintext Attack (CPA)** | Algorithm + Ciphertext + Plaintext chosen by attacker together with its corresponding Ciphertext. | Easier for attacker (e.g., Differential Cryptanalysis). |
| **4. Chosen-Ciphertext Attack (CCA)** | Algorithm + Ciphertext + Ciphertext chosen by attacker together with its decrypted Plaintext. | Easier for attacker (used against early RSA). |
| **5. Chosen-Text Attack** | Combination of Chosen-Plaintext and Chosen-Ciphertext attacks. | **Easiest** for attacker. |

### Brute Force Attack Explained with Examples
* **How it works:** On average, an attacker must try **half of all possible keys** ($2^{k-1}$) to succeed.
* **Example 1 (Caesar Cipher):** Only **25 keys** exist. A human can try all 25 shifts in 2 minutes and find the readable English sentence.
* **Example 2 (4-Digit ATM PIN):** Only $10^4 = 10,000$ combinations (`0000` to `9999`). A script can test all 10,000 PINs in milliseconds unless rate-limiting locks the card after 3 attempts.
* **Example 3 (DES vs. AES-128):**
  * DES ($56$-bit key): $2^{56} \approx 7.2 \times 10^{16}$ keys (breakable in hours by specialized hardware).
  * AES ($128$-bit key): $2^{128} \approx 3.4 \times 10^{38}$ keys (would take billions of years even with supercomputers).