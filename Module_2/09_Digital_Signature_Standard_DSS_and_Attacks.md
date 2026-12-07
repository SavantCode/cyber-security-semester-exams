# Topic 9: Digital Signature Standard (DSS / DSA) & Attacks on Digital Signatures

---

## 1. Simple Definition
The **Digital Signature Standard (DSS)** is a U.S. Federal Government standard (**FIPS 186**) published by **NIST in 1991** that specifies the **Digital Signature Algorithm (DSA)** along with the **Secure Hash Algorithm (SHA)** exclusively for creating and verifying digital signatures.

- **Key Difference between RSA Signature and DSS**:
  - **RSA** can be used for **both** Encryption and Digital Signatures.
  - **DSS (DSA)** is designed **strictly and exclusively for Digital Signatures** (it cannot be used for encrypting messages).
- Its security is based on the difficulty of the **Discrete Logarithm Problem (DLP)** in prime fields.

---

## 2. Diagram Comparing RSA Approach vs. DSS Approach

```
(A) RSA SIGNATURE APPROACH:
                              Private Key (PR_a)                 Public Key (PU_a)
                                      |                                  |
                                      v                                  v
Message (M) ---> [ Hash (SHA) ] ---> [ Encrypt (RSA) ] --- Sig ---> [ Decrypt (RSA) ] ---> Compare Hashes!
                       |                                                                          ^
                       +--------------------------------------------------------------------------+


(B) NIST DSS (DSA) APPROACH:
                   Private Key (x)
                   & Random (k)
                        |
                        v
Message (M) ---> [ Hash (SHA) ] ---> [ Signing Function ] === Sig (r, s) ===> [ Verify Function ] <-- Compare (v == r)
  |                                                                                 ^       ^
  +------------------------------------> [ Hash (SHA) ] ----------------------------+       |
                                                                                    Public Key (y)
                                                                                    & Global (p, q, g)
```

---

## 3. Step-by-Step Digital Signature Algorithm (DSA / DSS)
*(Asked in RGPV April 2024 Q.2c, April 2023 Q.3a, April 2022 Q.4a)*

### Step 1: Global Public-Key Components $(p, q, g)$
Three parameters are shared publicly across a group of users:
1. **$p$**: A large prime number of length $L$ bits (e.g., 1024 to 3072 bits).
2. **$q$**: A **160-bit prime divisor** of $(p - 1)$, i.e., $q$ divides $(p - 1)$ evenly.
3. **$g$**: A generator of order $q$ calculated as:
   $$g = h^{(p-1)/q} \bmod p \quad \text{where } 1 < h < (p - 1) \text{ and } g > 1$$

---

### Step 2: User's Private and Public Key Generation
Each user generates their own key pair:
1. **Private Key ($x$)**: A random or pseudorandom integer chosen secretly such that:
   $$0 < x < q$$
2. **Public Key ($y$)**: Computed from the private key $x$ as:
   $$y = g^x \bmod p$$

---

### Step 3: Signing a Message $M$ (Generates Signature Pair $(r, s)$)
To sign a message $M$, the sender performs the following steps:
1. Choose a **per-message secret random integer $k$** such that **$0 < k < q$** *(Note: $k$ must be newly generated for every single signature and destroyed immediately after)*.
2. Compute signature component **$r$**:
   $$r = (g^k \bmod p) \bmod q$$
3. Compute signature component **$s$**:
   $$s = \left[ k^{-1} \cdot \left(H(M) + x \cdot r\right) \right] \bmod q$$
   where $H(M)$ is the SHA hash digest of message $M$, and $k^{-1}$ is the modular multiplicative inverse of $k \bmod q$.
4. The **Digital Signature** sent along with message $M$ is the pair:
   $$\text{Signature} = (r, s)$$

---

### Step 4: Verifying the Signature $(r, s)$ (At Receiver Side)
The receiver receives Message $M'$ and Signature $(r', s')$, and computes four values using the sender's Public Key $y$:
1. $$w = (s')^{-1} \bmod q$$
2. $$u_1 = \left[ H(M') \cdot w \right] \bmod q$$
3. $$u_2 = (r' \cdot w) \bmod q$$
4. $$v = \left[ \left( g^{u_1} \cdot y^{u_2} \right) \bmod p \right] \bmod q$$
5. **Verification Test**:
   $$\text{If } \mathbf{v = r'}, \text{ then the Digital Signature is VALID!}$$

---

## 4. Various Attacks on Digital Signatures (Asked in RGPV April 2024 Q.2c)

### A. Types of Attackers (Based on Information Available to Attacker)
1. **Key-Only Attack**:
   - The attacker **only knows the signer's Public Key ($PU_a$)**. They try to mathematically derive the private key or forge a signature from scratch.
2. **Known-Message Attack**:
   - The attacker has access to the **Public Key** plus a **collection of valid previously signed messages** $(M_1, Sig_1), (M_2, Sig_2), \dots$
3. **Generic Chosen-Message Attack**:
   - The attacker tricks the victim into signing a list of messages chosen by the attacker *before* even knowing the victim's public key.
4. **Adaptive Chosen-Message Attack** *(Strongest Attack)*:
   - The attacker knows the victim's public key and can interactively ask the victim (acting as a signing oracle) to sign arbitrary messages chosen dynamically based on previous signatures.

---

### B. Types of Forgery Results (What the Attacker Achieves)
1. **Total Break (Key Recovery)**:
   - The attacker recovers the signer's **Private Key ($x$)**. For example, in DSA, if the signer accidentally reuses the same random number **$k$** for two different messages (as happened in the famous **Sony PlayStation 3 hack**), an attacker can immediately calculate the private key $x$!
2. **Universal Forgery**:
   - The attacker finds an equivalent signing algorithm that allows them to forge a valid signature on **any arbitrary message** of their choice.
3. **Selective Forgery**:
   - The attacker can forge a valid signature on **one specific message** chosen in advance by the attacker.
4. **Existential Forgery** *(Least Severe)*:
   - The attacker manages to forge a valid signature $(M, Sig)$ for **at least one random message $M$**, even though the attacker has no control over what $M$ says (it might be random gibberish).

---

### C. Practical Implementation Attacks on Digital Signatures
1. **Hash Collision / Birthday Attack**: Finding two contracts $M_{\text{good}}$ and $M_{\text{bad}}$ with $H(M_{\text{good}}) = H(M_{\text{bad}})$ and swapping the signature.
2. **Nonce ($k$) Reuse Attack in DSA**: Using the same $k$ twice reveals private key $x$:
   $$k = \frac{H(M_1) - H(M_2)}{s_1 - s_2} \bmod q \implies x = \frac{s_1 \cdot k - H(M_1)}{r} \bmod q$$
3. **Replay Attack**: Re-sending an old valid signed transaction (e.g., *"Transfer ₹500 to Bob"*) multiple times. Prevented by adding **Timestamps** and **Sequence Numbers / Nonces**.

---

## 5. Advantages, Disadvantages & Applications of DSS
- **Advantages**:
  1. **Faster Signature Generation** and **Much Smaller Signature Size** (only 320 bits: two 160-bit numbers $r$ and $s$) compared to 2048-bit RSA signatures.
  2. Export-friendly because it cannot be misused for secret message encryption.
- **Disadvantages**:
  1. Signature **verification** is slightly slower than RSA verification (because RSA uses a small public exponent like $e = 65537$).
  2. Catastrophically vulnerable if the random number generator for $k$ is weak or repeats values.
- **Applications**:
  1. **Government & Military Document Authentication** (FIPS 186 standard).
  2. **OpenSSH (`ssh-dss` / `ecdsa`)** server and client authentication.