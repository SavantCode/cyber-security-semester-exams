# PYQ 3: Write Digital Signature Standard (DSS) Algorithm & Various Attacks on Digital Signature

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2024 (Q.2c)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Digital Signature Standard (DSS)
The **Digital Signature Standard (DSS)** is a Federal Information Processing Standard (**FIPS 186**) published by **NIST (National Institute of Standards and Technology) in 1991**.
- DSS uses the **Secure Hash Algorithm (SHA)** together with the **Digital Signature Algorithm (DSA)** to generate and verify digital signatures.
- Unlike RSA (which does both encryption and signatures), **DSS is used strictly and exclusively for Digital Signatures** and relies on the hardness of the **Discrete Logarithm Problem (DLP)**.

---

### 2. Block Diagram of Digital Signature Standard (DSS)

```
                    Sender's Private Key (x)
                    & Random Secret (k)
                             |
                             v
+-------------+     +----------------+     +------------------+
| Message (M) | --> | Hash Function  | --> |   DSA Signing    | === Signature (r, s) ===+
+-------------+     |    SHA H(M)    |     |    Algorithm     |                         |
       |            +----------------+     +------------------+                         |
       |                                                                                v
       |                                   +------------------+     +----------------------+
       +---------------------------------> |  Hash Function   | --> |   DSA Verification   |
                                           |    SHA H(M')     |     |   Checks if (v == r) |
                                           +------------------+     +----------------------+
                                                                                ^
                                                                                |
                                                                    Sender's Public Key (y)
                                                                    & Global Params (p, q, g)
```

---

### 3. Complete Digital Signature Standard (DSS / DSA) Algorithm

#### Phase 1: Global Public-Key Components $(p, q, g)$
1. **$p$**: A large prime number of length $L$ bits (where $512 \le L \le 1024$ or $2048$ bits, multiple of 64).
2. **$q$**: A **160-bit prime factor** of $(p - 1)$, such that $q$ divides $(p - 1)$ evenly.
3. **$g$**: A generator of order $q$ calculated as:
   $$g = h^{(p-1)/q} \bmod p \quad \text{where } 1 < h < (p - 1) \text{ and } g > 1$$

#### Phase 2: User Key Generation (Private Key $x$, Public Key $y$)
1. **Private Key ($x$)**: A random or pseudorandom integer chosen secretly such that:
   $$0 < x < q$$
2. **Public Key ($y$)**: Calculated as:
   $$y = g^x \bmod p$$

#### Phase 3: Signature Creation (Produces Signature Pair $(r, s)$)
To sign a message $M$:
1. Generate a **per-message random secret integer $k$** such that $0 < k < q$.
2. Compute **$r$**:
   $$r = (g^k \bmod p) \bmod q$$
3. Compute **$s$**:
   $$s = \left[ k^{-1} \cdot (H(M) + x \cdot r) \right] \bmod q$$
   where $H(M)$ is the 160-bit SHA-1 hash of message $M$, and $k^{-1}$ is the multiplicative inverse of $k \bmod q$.
4. The **Digital Signature** transmitted with message $M$ is the pair **$(r, s)$**.

#### Phase 4: Signature Verification (Checks if $v = r'$)
Upon receiving message $M'$ and signature $(r', s')$, the verifier calculates:
1. $w = (s')^{-1} \bmod q$
2. $u_1 = [H(M') \cdot w] \bmod q$
3. $u_2 = (r' \cdot w) \bmod q$
4. $v = \left[ (g^{u_1} \cdot y^{u_2}) \bmod p \right] \bmod q$
5. **Decision Rule**: If **$v = r'$**, the signature is **Valid and Authentic**!

---

### 4. Various Attacks Which Can Be Made on Digital Signature
*(Classified by gold-standard Goldwasser, Micali, and Rivest taxonomy)*

#### Category A: Based on Information Available to the Attacker ($C, K, G, A$)
1. **Key-Only Attack**:
   - The attacker knows **only the signer's Public Key ($y$)** and attempts to forge a valid signature on a message.
2. **Known-Message Attack**:
   - The attacker knows the Public Key **plus** a list of previously signed messages and their valid signatures: $(M_1, Sig_1), (M_2, Sig_2), \dots$
3. **Generic Chosen-Message Attack**:
   - The attacker chooses a list of messages and tricks the victim into signing them *before* targeting a specific public key.
4. **Adaptive Chosen-Message Attack**:
   - The attacker is allowed to use the signer as an interactive "oracle," asking the signer to sign messages chosen dynamically based on previously seen signatures.

---

#### Category B: Based on Severity of Forgery Achieved ($T, U, S, E$)
1. **Total Break (Private Key Recovery)**:
   - The attacker computes the signer's secret **Private Key ($x$)**, allowing complete impersonation forever.
   - *Example*: Reusing the random number $k$ in two DSA signatures immediately reveals $x$.
2. **Universal Forgery**:
   - The attacker discovers an equivalent signing method that can forge a valid signature for **any message**.
3. **Selective Forgery**:
   - The attacker can forge a valid signature on **one specific message** of the attacker's choice (e.g., *"Pay ₹10 Lakh to Attacker"*).
4. **Existential Forgery**:
   - The attacker creates at least one valid $(M, Sig)$ pair where $M$ was never signed by the legitimate user, even if the attacker cannot control the meaning of $M$.

---

#### Category C: Practical Protocol Attacks
1. **Hash Collision / Birthday Attack**: Finding two documents $M_1$ (harmless) and $M_2$ (malicious) with the same hash $H(M_1) = H(M_2)$, getting the victim to sign $M_1$, and pasting the signature onto $M_2$.
2. **Replay Attack**: Re-transmitting a captured valid signed message a second time.

---

### 5. Advantages, Disadvantages & Applications of DSS
- **Advantages**: Produces very compact 320-bit signatures; faster signature generation; cannot be misused for unlawful encryption.
- **Disadvantages**: Cannot encrypt data; requires a cryptographically secure random number generator for $k$ on every signature.
- **Applications**: U.S. Federal government e-governance, SSH authentication, and OpenPGP digital signing.