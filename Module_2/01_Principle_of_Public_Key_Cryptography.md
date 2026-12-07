# Topic 1: Principle of Public Key Cryptography (Asymmetric Cryptography)

---

## 1. Simple Definition
**Public Key Cryptography** (also called **Asymmetric Key Cryptography**) is a revolutionary cryptographic system invented by **Whitfield Diffie and Martin Hellman in 1976** that uses a **pair of mathematically related keys**—a **Public Key** (known to everyone) and a **Private Key** (kept secret by the owner)—instead of a single shared key.

- Whatever is locked with the **Public Key** can **only** be unlocked with the matching **Private Key**.
- Whatever is locked with the **Private Key** can **only** be unlocked with the matching **Public Key**.
- Even if an attacker knows the Public Key and the encryption algorithm, it is **computationally impossible** to calculate the Private Key.

### Easy Real-Life Analogy to Remember
Think of a **Street Postbox with a Mail Slot and a Keyed Door**:
- **Public Key = The Open Mail Slot**: Anyone on the street can drop a letter into the slot (Encrypt a message for you).
- **Private Key = The Brass Key in Your Pocket**: Only you have the physical key to open the postbox door and read the letters inside (Decrypt the message).

---

## 2. The 6 Principle Ingredients of a Public Key Cryptosystem
Every Public Key Cryptosystem consists of **6 essential components**:
1. **Plaintext ($M$ or $X$)**: The readable input message or data that needs protection.
2. **Encryption Algorithm ($E$)**: Performs mathematical transformations on the plaintext using a key.
3. **Public Key ($PU$)**: Announced publicly to the world; used for encryption or signature verification.
4. **Private Key ($PR$)**: Kept strictly secret by the owner; used for decryption or digital signature creation.
5. **Ciphertext ($C$ or $Y$)**: The scrambled output message produced by encryption.
6. **Decryption Algorithm ($D$)**: Accepts the ciphertext and the matching key to recover the original plaintext.

---

## 3. Two Fundamental Modes of Operation (With Block Diagrams)

Depending on **which key is used first**, Public Key Cryptography provides either **Confidentiality (Secrecy)** or **Authentication (Digital Signature)**:

### Mode A: Confidentiality Mode (Secrecy)
- **Goal**: Ensure only the intended receiver (Bob) can read the message.
- **Who Encrypts?** Sender (Alice) encrypts using **Receiver's Public Key ($PU_b$)**.
- **Who Decrypts?** Receiver (Bob) decrypts using **Receiver's Private Key ($PR_b$)**.
- **Formula**:
  $$C = E(PU_b, M) \quad \text{and} \quad M = D(PR_b, C)$$

```
                  Receiver Bob's                 Receiver Bob's
                 Public Key (PU_b)              Private Key (PR_b)
                 [Known to All]                 [Known ONLY to Bob]
                        |                                |
                        v                                v
+-----------+     +------------+                  +------------+     +-----------+
| Plaintext | --> | Encryption | -- Ciphertext -> | Decryption | --> | Plaintext |
|    (M)    |     | Algorithm  |       (C)        | Algorithm  |     |    (M)    |
+-----------+     +------------+                  +------------+     +-----------+
Sender (Alice)                                                       Receiver (Bob)
```

---

### Mode B: Authentication & Digital Signature Mode
- **Goal**: Prove that the message genuinely came from Alice and was not modified.
- **Who Encrypts (Signs)?** Sender (Alice) encrypts using **Sender's Private Key ($PR_a$)**.
- **Who Decrypts (Verifies)?** Receiver (Bob) decrypts using **Sender's Public Key ($PU_a$)**.
- **Formula**:
  $$C = E(PR_a, M) \quad \text{and} \quad M = D(PU_a, C)$$

```
                  Sender Alice's                 Sender Alice's
                 Private Key (PR_a)             Public Key (PU_a)
                [Known ONLY to Alice]            [Known to All]
                        |                                |
                        v                                v
+-----------+     +------------+                  +------------+     +-----------+
| Plaintext | --> | Encryption | -- Signed Msg -> | Decryption | --> | Plaintext |
|    (M)    |     | (Signing)  |       (C)        | (Verify)   |     |    (M)    |
+-----------+     +------------+                  +------------+     +-----------+
Sender (Alice)                                                       Receiver (Bob)
```

---

### Mode C: Combined Confidentiality AND Authentication
If Alice wants **both** secrecy and proof of identity:
1. Alice first signs the message with **Alice's Private Key ($PR_a$)**.
2. Alice then encrypts the result with **Bob's Public Key ($PU_b$)**.
   $$Z = E(PU_b, E(PR_a, M))$$
3. Bob first decrypts with **Bob's Private Key ($PR_b$)**, and then verifies with **Alice's Public Key ($PU_a$)**.
   $$M = D(PU_a, D(PR_b, Z))$$

---

## 4. Requirements for Public Key Cryptography (Diffie-Hellman Conditions)
For a Public Key algorithm to work securely, it must rely on a **Trapdoor One-Way Function** that satisfies these **6 mathematical requirements**:
1. It is **computationally easy** for a user $B$ to generate a key pair (Public Key $PU_b$ and Private Key $PR_b$).
2. It is **computationally easy** for a sender $A$, knowing the public key $PU_b$ and message $M$, to generate ciphertext: $C = E(PU_b, M)$.
3. It is **computationally easy** for the receiver $B$ to decrypt the ciphertext using their private key $PR_b$: $M = D(PR_b, C) = D(PR_b, E(PU_b, M))$.
4. It is **computationally infeasible** for an attacker, knowing the public key $PU_b$, to determine the private key $PR_b$.
5. It is **computationally infeasible** for an attacker, knowing the public key $PU_b$ and ciphertext $C$, to recover the original message $M$.
6. *(Optional but useful for RSA)* The two keys can be applied in **either order**:
   $$M = D(PU_b, E(PR_b, M)) = D(PR_b, E(PU_b, M))$$

---

## 5. Major Families of Public Key Algorithms
1. **Integer Factorization Schemes (e.g., RSA)**: Security depends on the extreme difficulty of factoring the product of two huge prime numbers ($n = p \times q$).
2. **Discrete Logarithm Schemes (e.g., Diffie-Hellman, ElGamal, DSA)**: Security depends on the difficulty of finding $x$ given $y = g^x \bmod p$.
3. **Elliptic Curve Schemes (e.g., ECC, ECDSA)**: Security depends on the Elliptic Curve Discrete Logarithm Problem (ECDLP).

---

## 6. Advantages of Public Key Cryptography
1. **No Secure Channel Needed for Key Exchange**: Public keys can be shared openly over the internet without fear of interception.
2. **High Scalability**: A network of $N$ users requires only **$2N$ keys** instead of $\frac{N(N-1)}{2}$ keys.
3. **Supports Digital Signatures & Non-Repudiation**: Because only the owner knows their private key, a signed message is legally binding proof of origin.
4. **Simplifies Session Key Distribution**: Can securely wrap and transport fast symmetric session keys (like AES keys).

---

## 7. Disadvantages of Public Key Cryptography
1. **Very Slow Speed**: Relies on heavy modular exponentiation of 1024-bit to 4096-bit numbers, making it **100 to 1,000 times slower** than symmetric encryption (DES/AES).
2. **Large Key Sizes**: Requires much larger keys (e.g., 2048-bit RSA) to achieve the same security level as a 128-bit AES key.
3. **Vulnerable to Public Key Spoofing / MITM**: If an attacker tricks Alice into using a fake public key, they can intercept messages unless a **Digital Certificate (PKI)** is used.
4. **High CPU & Battery Consumption**: Expensive for tiny IoT sensors unless ECC is used.

---

## 8. Real-Life Applications
1. **HTTPS / SSL / TLS Web Browsing**: Browsers use RSA or ECDHE to establish a secure session key with web servers.
2. **Digital Signatures on Documents & Software Updates**: PDF signing, Aadhaar e-Sign, Windows/Android app code signing.
3. **Secure Email (PGP and S/MIME)**: Encrypting and signing sensitive corporate emails.
4. **Cryptocurrencies (Bitcoin / Ethereum)**: Wallet addresses are derived from Public Keys, and transactions are authorized with Private Keys.