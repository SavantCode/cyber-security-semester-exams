# Topic 2: Secret Key Cryptography vs. Public Key Cryptography

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Secret Key Cryptography (Symmetric Key Cryptography)

### Definition
> **Secret Key Cryptography** (also called **Symmetric Encryption** or **Single-Key Encryption**) is a cryptographic technique in which the **exact same secret key ($K$)** is used by both the sender to encrypt the plaintext and the receiver to decrypt the ciphertext.

### Easy Analogy to Remember
Think of your **house door lock**. You have a key to lock the door when leaving, and your family member uses a duplicate of the **exact same key** to unlock the door when coming home.

### Block Diagram of Secret Key Cryptography

```
                        UNSECURE CHANNEL
                               |
+-----------+    +------------+ v  +------------+    +-----------+
| Plaintext |--->| Encryption |--->| Decryption |--->| Plaintext |
|    (P)    |    |  Algorithm | C  |  Algorithm |    |    (P)    |
+-----------+    +------------+    +------------+    +-----------+
  Sender (A)           ^                 ^            Receiver (B)
                       |                 |
                       +---[ SAME KEY ]--+
                          Shared Key (K)
                   (Sent via Secure Channel)
```

### Mathematical Formulas
- **Encryption**: $C = E_K(P)$
- **Decryption**: $P = D_K(C)$

### How Secret Key Cryptography Works (Step-by-Step)
1. **Key Sharing**: Before sending any message, Sender (Alice) and Receiver (Bob) agree on a single secret key ($K$) and share it through a private, secure method (like meeting in person or a secure courier).
2. **Encryption**: Alice feeds her Plaintext ($P$) and the shared Secret Key ($K$) into the encryption algorithm (e.g., AES or DES) to create Ciphertext ($C$).
3. **Transmission**: Alice sends the Ciphertext ($C$) over the open internet to Bob.
4. **Decryption**: Bob receives Ciphertext ($C$) and inputs it along with the **same Secret Key ($K$)** into the decryption algorithm to get back the original Plaintext ($P$).

### The $N(N-1)/2$ Key Distribution Problem
If there are $N$ users in a company who all want to communicate privately with each other using Secret Key Cryptography, every pair of users needs a separate unique key:
$$\text{Total Keys Required} = \frac{N(N - 1)}{2}$$
- For **10 users**: $\frac{10 \times 9}{2} = 45\text{ keys}$
- For **1,000 users**: $\frac{1000 \times 999}{2} = 4,99,500\text{ keys!}$  
Managing half a million secret keys is a huge drawback of symmetric cryptography.

### Examples of Secret Key Algorithms
- **DES** (Data Encryption Standard)
- **3DES** (Triple DES)
- **AES** (Advanced Encryption Standard)
- **Blowfish, Twofish, RC4, IDEA**

---

## 2. Public Key Cryptography (Asymmetric Key Cryptography)

### Definition
> **Public Key Cryptography** (also called **Asymmetric Encryption**) is a cryptographic method invented by Diffie and Hellman that uses a **pair of two mathematically linked keys** for every user:
> 1. **Public Key ($PU$)**: Shared openly with the whole world.
> 2. **Private Key ($PR$)**: Kept strictly secret by the owner.
>
> Whatever is encrypted with one key can **only** be decrypted by the other matching key.

### Easy Analogy to Remember
Think of a **Street Postbox (Letterbox)** with a slot on top and a locked door at the bottom:
- **Public Key (The Open Slot)**: Anyone in the world can walk up and drop a letter into the slot (Encrypt).
- **Private Key (Postmaster's Key)**: Once the letter is inside, nobody on the street can take it out. Only the Postmaster who holds the Private Key can unlock the bottom door and read the letters (Decrypt).

### Block Diagram of Public Key Cryptography

```
                    Bob's Public Key (PU_B)
                  (Known to Everyone in World)
                              |
                              v
+-----------+    +------------+    +------------+    +-----------+
| Plaintext |--->| Encryption |--->| Decryption |--->| Plaintext |
|    (P)    |    |  Algorithm | C  |  Algorithm |    |    (P)    |
+-----------+    +------------+    +------------+    +-----------+
  Sender (A)                             ^            Receiver (B)
                                         |
                               Bob's Private Key (PR_B)
                             (Known ONLY to Receiver Bob)
```

### Mathematical Formulas
1. **For Confidentiality (Secrecy)**:
   - Encryption using Receiver's Public Key: $C = E(PU_B, P)$
   - Decryption using Receiver's Private Key: $P = D(PR_B, C)$
2. **For Authentication (Digital Signature)**:
   - Signing using Sender's Private Key: $S = E(PR_A, P)$
   - Verification using Sender's Public Key: $P = D(PU_A, S)$

### Examples of Public Key Algorithms
- **RSA** (Rivest-Shamir-Adleman)
- **Diffie-Hellman** Key Exchange
- **ECC** (Elliptic Curve Cryptography)
- **ElGamal** and **DSS** (Digital Signature Standard)

---

## 3. Complete Comparison: Secret Key vs. Public Key Cryptography

*(Memorize this table—it is directly asked in 2018, 2022, and 2024 exams!)*

| S.No. | Feature / Parameter | Secret Key (Symmetric) Cryptography | Public Key (Asymmetric) Cryptography |
| :--- | :--- | :--- | :--- |
| **1.** | **Number of Keys** | Uses **1 single shared key** for both encryption and decryption. | Uses **2 separate keys** (Public Key and Private Key). |
| **2.** | **Key Sharing** | Secret key must be shared secretly before communication starts. | Public key is shared openly; Private key is never shared with anyone. |
| **3.** | **Total Keys for $N$ Users** | Requires $\frac{N(N-1)}{2}$ keys (scales quadratically). | Requires only $2N$ keys (scales linearly—1 pair per user). |
| **4.** | **Speed of Execution** | **Very Fast** (uses simple bitwise XOR, substitution, permutation). | **Very Slow** (uses heavy modular exponentiation on huge primes). |
| **5.** | **Size of Data Handled** | Best for encrypting **large volumes of data** (files, databases, video streams). | Best for encrypting **small data** (session keys, digital signatures). |
| **6.** | **Typical Key Length** | Smaller keys: **56 bits (DES), 128/192/256 bits (AES)**. | Much larger keys: **1024 to 4096 bits (RSA)**. |
| **7.** | **Non-Repudiation** | **Does NOT provide non-repudiation** (both sender and receiver have the same key, so either could have created the message). | **Provides strong non-repudiation** (only the sender has their Private Key to sign a message). |
| **8.** | **Computational Cost** | Low CPU and memory usage. | High CPU and memory usage. |
| **9.** | **Main Security Risk** | Key interception during initial key exchange. | Man-in-the-Middle (MITM) fake public key spoofing if Digital Certificates are not used. |
| **10.** | **Examples** | DES, 3DES, AES, Blowfish, RC4. | RSA, Diffie-Hellman, ECC, ElGamal, DSA. |

---

## 4. Advantages & Disadvantages

### Advantages of Secret Key Cryptography
1. **Extremely High Speed**: Can encrypt gigabytes of data per second.
2. **Low Hardware Requirement**: Easily runs on small IoT devices and smart cards.
3. **No Ciphertext Expansion**: Output ciphertext is roughly the same size as input plaintext.

### Disadvantages of Secret Key Cryptography
1. **Key Distribution Problem**: How do you send the secret key over the internet if the internet is not secure yet?
2. **Too Many Keys**: Large networks need $\frac{N(N-1)}{2}$ keys.
3. **No Digital Signatures**: Cannot prove to a third-party judge who sent the message.

### Advantages of Public Key Cryptography
1. **Solves Key Distribution Problem**: No need to ever send your secret Private Key over the network.
2. **Easy Authentication & Digital Signatures**: Signing with a Private Key proves identity and provides Non-Repudiation.
3. **Fewer Keys to Manage**: 1,000 users only need $2 \times 1000 = 2000$ keys total instead of 4,99,500 keys.

### Disadvantages of Public Key Cryptography
1. **100x to 1000x Slower**: Too slow to encrypt huge movies or databases directly.
2. **Larger Keys Required**: Needs 2048-bit RSA keys to match the security of a 128-bit AES key.

---

## 5. Applications (How Both Work Together in Real Life)

In the real world (such as **HTTPS / SSL / TLS** websites):
1. **Public Key Cryptography (RSA/Diffie-Hellman)** is used **first** at the beginning of a connection to authenticate the server and safely exchange a temporary **Session Key**.
2. **Secret Key Cryptography (AES)** is then used with that temporary Session Key to rapidly encrypt the actual web pages, photos, and videos!
- This combination is called **Hybrid Cryptography**.