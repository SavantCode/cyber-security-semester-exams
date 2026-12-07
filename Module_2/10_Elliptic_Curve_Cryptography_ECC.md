# Topic 10: Elliptic Curve Cryptography (ECC)

---

## 1. Simple Definition
**Elliptic Curve Cryptography (ECC)** is a modern, high-efficiency **Public Key (Asymmetric) Cryptosystem** proposed independently by **Neal Koblitz and Victor S. Miller in 1985**. It is based on the algebraic structure of **elliptic curves over finite fields**.

- **Why ECC is Famous (Key Exam Point)**: ECC provides the **exact same level of security as RSA with a much smaller key size**!
  - Example: A **256-bit ECC key** is just as secure as a **3072-bit RSA key** (12 times smaller!).

---

## 2. Mathematical Equation of an Elliptic Curve
Over real numbers or a prime finite field $\mathbb{Z}_p$, an **Elliptic Curve $E_p(a, b)$** is defined by the **Weierstrass cubic equation**:
$$y^2 = x^3 + ax + b \pmod{p}$$
subject to the **Non-Singularity Condition** (which ensures the curve is smooth with no sharp cusps or self-intersections):
$$4a^3 + 27b^2 \neq 0 \pmod{p}$$
Along with all points $(x, y)$ that satisfy the equation, the curve also includes a special point called the **Point at Infinity ($O$)**, which acts as the **additive identity** (like zero in normal addition: $P + O = P$).

---

## 3. Diagram of Elliptic Curve & Geometric Point Operations

```
        y ^
          |                  /
          |      ***        /  Line through P and Q
          |    *     *     /   intersects curve at -R
          |   *       Q   /
          |  *         * /
          |  *     P   /*
    ------+--*--------/-*--------*------> x
          |  *       /   *     -R
          |   *     /     *    * |
          |    *   /       *  *  | Reflect across x-axis
          |     * /         **   v
          |      *               R = P + Q
          |     /
```

### Abelian Group Rules on an Elliptic Curve
1. **Identity Element**: $P + O = P$ (where $O$ is the point at infinity).
2. **Negation of a Point**: If $P = (x, y)$, then its negative is $-P = (x, -y)$ (reflected across the $x$-axis), and $P + (-P) = O$.
3. **Point Addition ($P + Q = R$)**:
   - Draw a straight line passing through points $P$ and $Q$.
   - The line intersects the elliptic curve at a third point $(-R)$.
   - Reflect that third point across the $x$-axis to get **$R = P + Q$**.
4. **Point Doubling ($P + P = 2P$)**:
   - Draw a **tangent line** at point $P$, find where it intersects the curve, and reflect that point across the $x$-axis to get **$2P$**.
5. **Scalar Multiplication ($Q = k \cdot P$)**:
   - Adding a point $P$ to itself $k$ times:
     $$Q = k \cdot P = \underbrace{P + P + \dots + P}_{k \text{ times}}$$

---

## 4. The Hard Problem Behind ECC: ECDLP
- **Elliptic Curve Discrete Logarithm Problem (ECDLP)**:
  - Given a base point **$G$** on the curve and a scalar integer **$k$**, it is **very easy** to compute the point **$Q = k \cdot G$** (using rapid point doubling and addition).
  - However, given only the starting point **$G$** and the final point **$Q$**, it is **computationally impossible** to find the secret integer **$k$**!
  - Here, **$k$ is the Private Key** (an integer) and **$Q = k \cdot G$ is the Public Key** (a point $(x, y)$ on the curve).

---

## 5. Step-by-Step ECC Key Generation, Encryption & Decryption

### Phase 1: Global Domain Parameters
All users agree on:
- Prime modulus **$p$**
- Curve coefficients **$a$** and **$b$** for $y^2 \equiv x^3 + ax + b \pmod{p}$
- A **Base Point (Generator Point) $G = (x_G, y_G)$** on the curve of large prime order $n$.

### Phase 2: Key Generation (By Receiver Bob)
1. Bob selects a secret random integer **$n_B < n$** as his **Private Key**.
2. Bob computes his **Public Key $P_B$** (which is a point on the curve):
   $$P_B = n_B \cdot G$$

### Phase 3: Encryption (By Sender Alice)
Suppose Alice wants to send a plaintext message encoded as a point **$P_m$** on the curve to Bob:
1. Alice chooses a random secret integer **$k$**.
2. Alice computes the **Ciphertext Point Pair $C_m = \{C_1, C_2\}$**:
   $$C_1 = k \cdot G$$
   $$C_2 = P_m + k \cdot P_B$$
3. Alice sends $C_m = \{C_1, C_2\}$ to Bob.

### Phase 4: Decryption (By Receiver Bob)
To recover the plaintext point $P_m$, Bob multiplies the first point $C_1$ by his **Private Key $n_B$** and subtracts it from $C_2$:
$$P_m = C_2 - n_B \cdot C_1$$
- **Mathematical Proof that Decryption Works**:
  $$C_2 - n_B \cdot C_1 = (P_m + k \cdot P_B) - n_B \cdot (k \cdot G)$$
  Since $P_B = n_B \cdot G$:
  $$= P_m + k \cdot (n_B \cdot G) - n_B \cdot (k \cdot G) = \mathbf{P_m}$$

---

## 6. Key Size Comparison: ECC vs. RSA vs. AES (Must Write in Exam!)

Because there is no sub-exponential algorithm (like Number Field Sieve) to solve ECDLP, ECC keys are **dramatically smaller** than RSA keys for the exact same security strength:

| Symmetric Key Size (AES) | ECC Key Size (Bits) | RSA / Diffie-Hellman Key Size (Bits) | Key Size Ratio (ECC : RSA) |
| :---: | :---: | :---: | :---: |
| 80 bits | **160 bits** | 1024 bits | $1 : 6$ |
| 112 bits | **224 bits** | 2048 bits | $1 : 9$ |
| 128 bits | **256 bits** | 3072 bits | $1 : 12$ |
| 192 bits | **384 bits** | 7680 bits | $1 : 20$ |
| 256 bits | **521 bits** | 15360 bits | $1 : 30$ |

---

## 7. Advantages, Disadvantages & Applications of ECC
- **Advantages**:
  1. **Smaller Key Size**: A 256-bit ECC key equals a 3072-bit RSA key in security.
  2. **Faster Computation & Low Power**: Requires much less CPU processing, memory, and battery power.
  3. **Low Network Bandwidth**: Smaller public keys and certificates reduce TLS handshake size.
- **Disadvantages**:
  1. **Complex Mathematics**: Harder to implement securely without side-channel bugs compared to RSA.
  2. **Curve Parameter Trust**: Choosing weak or backdoored curve parameters (like Dual_EC_DRBG) compromises security; standard safe curves like **Curve25519** or **secp256k1** must be used.
- **Applications**:
  1. **Bitcoin & Ethereum Blockchains**: Use the **`secp256k1`** elliptic curve (ECDSA) for wallet signatures.
  2. **Modern HTTPS / TLS 1.3**: Uses **ECDHE** (Elliptic Curve Diffie-Hellman Ephemeral) and **ECDSA** certificates.
  3. **Smartcards, Mobile Devices, and IoT Sensors**: Where RAM and battery power are limited.
  4. **WhatsApp / Apple iMessage**: Uses **Curve25519** for end-to-end encryption.