# PYQ 9: Discuss the Following: (i) Elliptic Curve Cryptography (ECC) (ii) Secure Hash Algorithm (SHA)

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2022 (Q.4b)**
- **Marks**: 7 Marks (3.5 Marks each)

---

## Complete Exam Answer

---

### Part (i): Elliptic Curve Cryptography (ECC)

#### 1. Definition
**Elliptic Curve Cryptography (ECC)**, introduced by **Neal Koblitz and Victor Miller in 1985**, is an asymmetric public-key cryptosystem based on the algebraic structure of **elliptic curves over finite fields**.
- **Main Advantage over RSA**: ECC offers the **exact same cryptographic strength as RSA using dramatically smaller key sizes** (a **256-bit ECC key** equals a **3072-bit RSA key**).

#### 2. Mathematical Equation & Diagram
An elliptic curve $E_p(a, b)$ over a prime field $\mathbb{Z}_p$ is defined by the cubic equation:
$$y^2 \equiv x^3 + ax + b \pmod{p}$$
where the coefficients $a$ and $b$ satisfy the non-singularity condition:
$$4a^3 + 27b^2 \neq 0 \pmod{p}$$

```
        y ^
          |      ***       / Line through P and Q
          |    *     Q    /
          |   *     / *  /
    ------+--*-----P---*--------*------> x
          |   *   /     *      -R
          |    * /       *    * | Reflect across x-axis
          |     *         *  *  v
          |                **   R = P + Q
```

#### 3. Working of ECC Encryption & Decryption
1. **Global Parameters**: Prime $p$, curve parameters $a, b$, and a base generator point **$G$** on the curve.
2. **Key Generation (Receiver Bob)**:
   - Bob picks a secret integer **$n_B$** as his **Private Key**.
   - Bob calculates his **Public Key point $P_B = n_B \cdot G$**.
3. **Encryption (Sender Alice)**:
   - To encrypt a message point $P_m$, Alice chooses a random integer $k$ and sends the ciphertext point pair **$C_m = \{C_1, C_2\}$**:
     $$C_1 = k \cdot G \quad \text{and} \quad C_2 = P_m + k \cdot P_B$$
4. **Decryption (Receiver Bob)**:
   - Bob multiplies $C_1$ by his private key $n_B$ and subtracts it from $C_2$:
     $$P_m = C_2 - n_B \cdot C_1 = (P_m + k \cdot n_B \cdot G) - n_B(k \cdot G) = \mathbf{P_m}$$

#### 4. Key Size Comparison & Applications of ECC
- **Key Size Ratio**: 160-bit ECC $\approx$ 1024-bit RSA; **256-bit ECC $\approx$ 3072-bit RSA**.
- **Advantages**: Low CPU usage, fast execution, low battery consumption, and small certificates.
- **Applications**: Bitcoin/Ethereum wallets (`secp256k1`), TLS 1.3 (ECDHE), smartcards, and IoT devices.

---

### Part (ii): Secure Hash Algorithm (SHA / SHA-1)

#### 1. Definition
**SHA (Secure Hash Algorithm)** is a family of cryptographic hash functions published by **NIST and NSA (FIPS 180)**. **SHA-1** takes a message of length $< 2^{64}$ bits, processes it in **512-bit blocks**, and produces a **160-bit Message Digest**.

#### 2. The 5 Steps of SHA-1
1. **Step 1 (Append Padding Bits)**:
   - Pad the message with `1000...0` so its length is congruent to **$448 \pmod{512}$**.
2. **Step 2 (Append 64-Bit Length)**:
   - Append the **64-bit Big-Endian integer** representing original message length, making total length a multiple of **512 bits**.
3. **Step 3 (Initialize 160-Bit Buffer)**:
   - Initialize **five 32-bit registers ($A, B, C, D, E$)**:
     - $A = \text{0x67452301}$, $B = \text{0xEFCDAB89}$, $C = \text{0x98BADCFE}$, $D = \text{0x10325476}$, $E = \text{0xC3D2E1F0}$.
4. **Step 4 (Process 512-Bit Block in 4 Rounds $\times$ 20 Steps = 80 Steps)**:
   - Expand the sixteen 32-bit words ($W_0 \dots W_{15}$) into **80 words ($W_0 \dots W_{79}$)** via:
     $$W_t = (W_{t-16} \oplus W_{t-14} \oplus W_{t-8} \oplus W_{t-3}) \lll 1$$
   - Run 80 steps across 4 rounds using non-linear functions $f_1, f_2, f_3, f_4$ and constants $K_1, K_2, K_3, K_4$:
     $$\text{TEMP} = (A \lll 5) + f_t(B,C,D) + E + W_t + K_t$$
5. **Step 5 (Output)**:
   - Add block outputs to registers $A, B, C, D, E$ to produce the final **160-bit Message Digest**.

#### 3. Advantages, Disadvantages & Applications of SHA
- **Advantages**: High collision resistance and strong avalanche effect.
- **Disadvantages**: SHA-1 is slower than MD5 and superseded by **SHA-256**.
- **Applications**: Digital Signature Standard (DSS), Git version control, SSL/TLS, and password hashing.