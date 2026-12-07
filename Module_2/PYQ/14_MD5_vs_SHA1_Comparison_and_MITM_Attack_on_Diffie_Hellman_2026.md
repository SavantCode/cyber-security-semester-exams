# PYQ 14: Compare MD5 and SHA-1 in Detail & Explain Man-in-the-Middle Attack on Diffie-Hellman

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: **2026 Predicted High-Probability Question** (Synthesis of Module 2 Core Topics)
- **Marks**: 7 Marks

---

## Complete Exam Answer

---

### Part A: Detailed Comparison Between MD5 and SHA-1

Both **MD5** and **SHA-1** are iterative cryptographic hash functions derived from the MD4 design that process inputs in **512-bit blocks**, padding the message to $448 \pmod{512}$ and appending a **64-bit length field**. However, they differ in the following key architectural and security aspects:

| # | Feature / Parameter | MD5 (Message Digest 5) | SHA-1 (Secure Hash Algorithm 1) |
| :--- | :--- | :--- | :--- |
| **1** | **Designer & Year** | Ron Rivest (1991) | NSA & NIST (1995) |
| **2** | **Output Digest Length** | **128 bits** (32 hex digits) | **160 bits** (40 hex digits) |
| **3** | **Input Block Size** | 512 bits | 512 bits |
| **4** | **Internal Buffer Registers** | **4 Registers ($A, B, C, D$)** of 32 bits each | **5 Registers ($A, B, C, D, E$)** of 32 bits each |
| **5** | **Number of Rounds & Steps** | **4 Rounds $\times$ 16 Steps = 64 Steps** | **4 Rounds $\times$ 20 Steps = 80 Steps** |
| **6** | **Word Processing per Block** | Uses the sixteen 32-bit words directly in each round | Expands 16 words into **80 words ($W_0 \dots W_{79}$)** |
| **7** | **Additive Constants** | 64 unique constants $T[1 \dots 64]$ based on $\sin(i)$ | 4 constants ($K_1, K_2, K_3, K_4$) based on $\sqrt{2}, \sqrt{3}, \sqrt{5}, \sqrt{10}$ |
| **8** | **Byte Ordering** | **Little-Endian** | **Big-Endian** |
| **9** | **Pre-Image Brute-Force Cost** | $2^{128}$ operations | $2^{160}$ operations ($2^{32}$ times stronger) |
| **10** | **Birthday Collision Cost** | $2^{64}$ operations | $2^{80}$ operations ($2^{16}$ times stronger) |
| **11** | **Processing Speed** | Faster (fewer steps & buffers) | ~25% slower than MD5 |

---

### Part B: Man-in-the-Middle (MITM) Attack on Diffie-Hellman Key Exchange

#### 1. Why Diffie-Hellman Is Vulnerable
The basic Diffie-Hellman protocol exchanges public values $Y_A = \alpha^{X_A} \bmod q$ and $Y_B = \alpha^{X_B} \bmod q$ without **authenticating** who sent them. An active attacker (**Darth**) can intercept both public keys and substitute his own keys.

#### 2. Diagram of Man-in-the-Middle Attack

```
  ALICE (User A)                    DARTH (Attacker)                     BOB (User B)
+----------------+              +----------------------+              +----------------+
| Private: X_A   |              | Generates 2 secrets: |              | Private: X_B   |
| Public:  Y_A   |              | X_D1 and X_D2        |              | Public:  Y_B   |
+----------------+              +----------------------+              +----------------+
        |                                  |                                  |
        | ------ 1. Sends Y_A -----------> | (Intercepts Y_A)                 |
        |                                  | ------ 2. Sends Y_D1 ----------> |
        |                                  | <----- 3. Sends Y_B ------------ |
        | <----- 4. Sends Y_D2 ----------- | (Intercepts Y_B)                 |
        |                                  |                                  |
+----------------+              +----------------------+              +----------------+
| Computes K1:   |              | Computes BOTH Keys:  |              | Computes K2:   |
| K1=(Y_D2)^X_A  | <==========> | K1 = (Y_A)^X_D2      |              | K2=(Y_D1)^X_B  |
|                |  Key K1      | K2 = (Y_B)^X_D1      | <==========> |                |
+----------------+              +----------------------+  Key K2      +----------------+
```

#### 3. Step-by-Step Execution of the Attack
1. **Step 1**: Attacker Darth generates two random private keys $X_{D1}$ and $X_{D2}$, and computes their public keys $Y_{D1} = \alpha^{X_{D1}} \bmod q$ and $Y_{D2} = \alpha^{X_{D2}} \bmod q$.
2. **Step 2**: Alice sends $Y_A$ to Bob. Darth intercepts $Y_A$ and instead forwards $Y_{D1}$ to Bob.
3. **Step 3**: Bob sends $Y_B$ to Alice. Darth intercepts $Y_B$ and instead forwards $Y_{D2}$ to Alice.
4. **Step 4**:
   - Alice computes shared key **$K_1 = (Y_{D2})^{X_A} \bmod q$**, which Darth also computes as **$K_1 = (Y_A)^{X_{D2}} \bmod q$**.
   - Bob computes shared key **$K_2 = (Y_{D1})^{X_B} \bmod q$**, which Darth also computes as **$K_2 = (Y_B)^{X_{D1}} \bmod q$**.
5. **Result**: Alice and Bob believe they share a direct secret key with each other, but in reality Darth decrypts every message from Alice using $K_1$, reads/alters it, and re-encrypts it for Bob using $K_2$!

#### 4. Countermeasure (Defense)
- Sign the Diffie-Hellman public keys $Y_A$ and $Y_B$ using **Digital Signatures (RSA/ECDSA)** verified by **Digital Certificates (PKI)**.