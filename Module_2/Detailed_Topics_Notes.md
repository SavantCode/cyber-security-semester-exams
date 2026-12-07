# Module II — Detailed Syllabus Topics (Exam-Ready Notes)

---

## 1. Public Key Cryptography (Asymmetric Cryptography)

### Definition
Proposed by **Whitfield Diffie and Martin Hellman (1976)**, **Public Key Cryptography** is an asymmetric cryptographic system that uses a **pair of mathematically related keys**—a **Public Key ($PU$)** known to everyone and a **Private Key ($PR$)** kept secret by the owner—such that it is computationally infeasible to determine the private key from the public key.

### Principle Elements (6 Ingredients) of a Public Key Cryptosystem
1. **Plaintext ($M$):** The readable input message.
2. **Encryption Algorithm ($E$):** Performs mathematical transformations on the plaintext.
3. **Public Key ($PU$):** Shared openly; used for encryption (confidentiality) or signature verification (authentication).
4. **Private Key ($PR$):** Kept secret by the owner; used for decryption (confidentiality) or signing (authentication).
5. **Ciphertext ($C$):** The scrambled message produced as output.
6. **Decryption Algorithm ($D$):** Recovers the original plaintext from the ciphertext using the matching key.

### Two Modes of Operation (With Diagrams)

#### Mode A: Secrecy / Confidentiality (Encrypted with Receiver's Public Key)
Anyone can encrypt a message using Receiver $B$'s Public Key ($PU_B$), but **only Receiver $B$** can decrypt it using $B$'s Private Key ($PR_B$).
```
                           Receiver B's                 Receiver B's
                         Public Key (PU_B)            Private Key (PR_B)
                                |                             |
                                v                             v
+-------------+         +---------------+      C      +---------------+         +-------------+
| Plaintext M |-------->| Encrypt E(PU_B)|----------->| Decrypt D(PR_B)|------->| Plaintext M |
+-------------+         +---------------+             +---------------+         +-------------+
   Sender A                                                                        Receiver B
```
* **Formula:** $C = E(PU_B, M)$ and $M = D(PR_B, C)$

#### Mode B: Authentication / Digital Signature (Encrypted with Sender's Private Key)
Sender $A$ encrypts a message using **$A$'s own Private Key ($PR_A$)**. Anyone can verify it using $A$'s Public Key ($PU_A$), proving the message came from $A$.
```
                           Sender A's                   Sender A's
                         Private Key (PR_A)           Public Key (PU_A)
                                |                             |
                                v                             v
+-------------+         +---------------+      C      +---------------+         +-------------+
| Plaintext M |-------->| Encrypt E(PR_A)|----------->| Decrypt D(PU_A)|------->| Plaintext M |
+-------------+         +---------------+             +---------------+         +-------------+
   Sender A                                                                        Receiver B
```
* **Formula:** $C = E(PR_A, M)$ and $M = D(PU_A, C)$

### Three Core Applications of Public Key Cryptosystems
1. **Encryption / Decryption:** Sender encrypts a message with the recipient's public key (RSA, ElGamal, ECC).
2. **Digital Signatures:** Sender "signs" a message with their private key to provide authentication and non-repudiation (RSA, DSS, ECDSA).
3. **Key Exchange:** Two parties cooperate to establish a shared session key over an insecure channel (Diffie-Hellman, ECDH).

---

## 2. Modulo Arithmetic, Prime Numbers, Euler's Totient & Primitive Roots

### 1. Modulo Arithmetic
If $a$ is an integer and $n$ is a positive integer, we define **$a \bmod n$** to be the **remainder** when $a$ is divided by $n$:
$$a = q \cdot n + r \qquad (0 \le r < n)$$
Two integers $a$ and $b$ are **congruent modulo $n$**, written $a \equiv b \pmod n$, if $(a - b)$ is divisible by $n$.

**Properties of Modular Arithmetic:**
1. $[(a \bmod n) + (b \bmod n)] \bmod n = (a + b) \bmod n$
2. $[(a \bmod n) - (b \bmod n)] \bmod n = (a - b) \bmod n$
3. $[(a \bmod n) \times (b \bmod n)] \bmod n = (a \times b) \bmod n$

### 2. Euler's Totient Function $\phi(n)$
**Definition:** Euler's Totient Function $\phi(n)$ is the number of positive integers less than $n$ that are **relatively prime (coprime)** to $n$ (i.e., $\gcd(k, n) = 1$).

**Three Easy Rules to Calculate $\phi(n)$ in Exams:**
1. **If $p$ is a prime number:**
   $$\phi(p) = p - 1$$
   *(Example: Since 47 is prime, $\phi(47) = 47 - 1 = 46$.)*
2. **If $n = p \times q$ (product of two distinct primes $p$ and $q$):**
   $$\phi(n) = (p - 1)(q - 1)$$
   *(Example: $\phi(35) = \phi(5 \times 7) = (5 - 1)(7 - 1) = 4 \times 6 = 24$.)*
3. **If $n = p_1^{k_1} \cdot p_2^{k_2} \cdots$ (general composite number):**
   $$\phi(n) = n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)\cdots$$
   *(Example: $\phi(24) = \phi(2^3 \times 3) = 24 \times (1 - \frac{1}{2}) \times (1 - \frac{1}{3}) = 24 \times \frac{1}{2} \times \frac{2}{3} = 8$.)*

### 3. Primitive Root of a Number
**Definition:** An integer $\alpha$ is called a **Primitive Root** of a prime number $p$ if the powers of $\alpha$ modulo $p$, namely:
$$\alpha^1 \bmod p,\; \alpha^2 \bmod p,\; \alpha^3 \bmod p,\; \dots,\; \alpha^{p-1} \bmod p$$
are **all distinct** and generate every integer from $1$ to $p-1$ in some permutation.
* **Example:** Check if $\alpha = 2$ is a primitive root of $p = 11$:
  * $2^1 \bmod 11 = 2$
  * $2^2 \bmod 11 = 4$
  * $2^3 \bmod 11 = 8$
  * $2^4 \bmod 11 = 5$
  * $2^5 \bmod 11 = 10$
  * $2^6 \bmod 11 = 9$
  * $2^7 \bmod 11 = 7$
  * $2^8 \bmod 11 = 3$
  * $2^9 \bmod 11 = 6$
  * $2^{10} \bmod 11 = 1$
  * Since the outputs $\{2, 4, 8, 5, 10, 9, 7, 3, 6, 1\}$ cover **all numbers from $1$ to $10$ without repetition**, $\alpha = 2$ is a primitive root of $11$.

---

## 3. Greatest Common Divisor (GCD) & Euclidean Algorithm

### Definition
The **Greatest Common Divisor** of two integers $a$ and $b$, denoted $\gcd(a, b)$, is the largest positive integer that divides both $a$ and $b$ without leaving a remainder. Two integers are **relatively prime (coprime)** if $\gcd(a, b) = 1$.

### Euclidean Algorithm
The **Euclidean Algorithm** is a fast, recursive method for finding $\gcd(a, b)$ based on the theorem that for any non-negative integer $a$ and positive integer $b$:
$$\gcd(a, b) = \gcd(b,\; a \bmod b)$$
We repeat the division $r_{k-1} = q_k \cdot r_k + r_{k+1}$ until the remainder becomes **$0$**. The **last non-zero remainder** is the GCD!

### Role of GCD & Euclidean Algorithm in Cryptography
1. **RSA Public Key Validation:** Used to verify that the public exponent $e$ is coprime to $\phi(n)$, i.e., $\gcd(e, \phi(n)) = 1$.
2. **Finding Private Key ($d$):** The **Extended Euclidean Algorithm** computes the modular multiplicative inverse $d \equiv e^{-1} \pmod{\phi(n)}$ efficiently in $O(\log n)$ steps.

---

## 4. The RSA Algorithm

### Definition
Invented in 1977 by **Ron Rivest, Adi Shamir, and Leonard Adleman (RSA)** at MIT, **RSA** is the most widely used public-key block cipher. Its security is based on the mathematical difficulty of **factoring the product of two large prime numbers (the Integer Factorization Problem)**.

### Diagram: RSA Key Generation, Encryption & Decryption
```
+-------------------------------------------------------------------+
| 1. RSA KEY GENERATION                                             |
|   Step 1: Choose two distinct prime numbers p and q               |
|   Step 2: Compute modulus n = p * q                               |
|   Step 3: Compute Euler's Totient phi(n) = (p - 1)(q - 1)         |
|   Step 4: Choose public key e such that 1 < e < phi(n)            |
|           and gcd(e, phi(n)) = 1                                  |
|   Step 5: Compute private key d such that (d * e) mod phi(n) = 1  |
|                                                                   |
|   Public Key  PU = {e, n}       Private Key PR = {d, n}           |
+-------------------------------------------------------------------+
                 |                                 |
                 v                                 v
        +-----------------+               +-----------------+
        | 2. ENCRYPTION   |  Ciphertext C | 3. DECRYPTION   |
  M --->| C = M^e mod n   |-------------->| M = C^d mod n   |---> M
        +-----------------+               +-----------------+
```

### Quick Numerical Example (Memorize for Theory Answers!)
Let $p = 3$, $q = 11$, $e = 7$, and message $M = 5$:
1. $n = p \times q = 3 \times 11 = 33$
2. $\phi(n) = (p-1)(q-1) = 2 \times 10 = 20$
3. Public exponent $e = 7$ (valid since $\gcd(7, 20) = 1$).
4. Find private key $d$ such that $(7 \times d) \bmod 20 = 1$:
   * Since $7 \times 3 = 21 \equiv 1 \pmod{20}$, we get **$d = 3$**.
5. **Encryption:** $C = M^e \bmod n = 5^7 \bmod 33 = 78125 \bmod 33 = \mathbf{14}$.
6. **Decryption:** $M = C^d \bmod n = 14^3 \bmod 33 = 2744 \bmod 33 = \mathbf{5}$ (Original message recovered!).

### Advantages of RSA
1. Solves the symmetric key distribution problem completely.
2. Supports both **Confidentiality (Encryption)** and **Authentication (Digital Signatures)**.

### Disadvantages of RSA
1. **100 to 1000 times slower** than symmetric ciphers like AES due to large modular exponentiation.
2. Requires large key sizes (**2048-bit to 4096-bit**) to resist modern factoring algorithms.

---

## 5. Cryptographic Hash Functions & Attack on Collision Resistance

### Definition
A **Cryptographic Hash Function** $H$ is a mathematical algorithm that takes an arbitrary-length input message $M$ and condenses it into a **fixed-length output** called a **Hash Value**, **Message Digest**, or **Digital Fingerprint**:
$$h = H(M)$$

### Diagram: Cryptographic Hash Function
```
+-----------------------------------+
| Arbitrary Length Message (M)      |      +---------------+      +-----------------------+
| (Could be 5 bytes or 50 GB file)  |----->| Hash Function |----->| Fixed-Size Digest (h) |
+-----------------------------------+      |  (SHA-256)    |      | (e.g., 256 bits)      |
                                           +---------------+      +-----------------------+
```

### Essential Properties of a Cryptographic Hash Function
1. **Variable Input Size, Fixed Output Size:** Accepts input of any length and always outputs a fixed-length digest (e.g., 256 bits for SHA-256).
2. **Pre-Image Resistance (One-Way Property):** Given a hash $h$, it is computationally infeasible to find any input $x$ such that $H(x) = h$.
3. **Second Pre-Image Resistance (Weak Collision Resistance):** Given a specific message $x$, it is computationally infeasible to find a different message $y \ne x$ such that $H(y) = H(x)$.
4. **Strong Collision Resistance:** It is computationally infeasible to find **any pair** of distinct messages $(x, y)$ with $x \ne y$ such that $H(x) = H(y)$.
5. **Avalanche Effect:** Changing even 1 bit of the input message changes more than 50% of the output hash bits.

### Attack on Collision Resistance (The Birthday Attack)
* **What is a Collision?** A collision occurs when two different inputs $M_1 \ne M_2$ produce the **exact same hash output**: $H(M_1) = H(M_2)$.
* **What is the Birthday Attack?** Based on the **Birthday Paradox** in probability theory (in a room of just **23 people**, there is a **50% chance** two people share the same birthday out of 365 days $\approx \sqrt{365}$).
* **Mathematical Complexity:**
  * If a hash function produces an **$m$-bit message digest**, there are $2^m$ possible digests.
  * To break **Weak Collision Resistance**, an attacker needs $2^m$ operations.
  * However, to break **Strong Collision Resistance** using the **Birthday Attack**, an attacker only needs to hash **$2^{m/2}$** random variations of a legitimate contract and $2^{m/2}$ variations of a fraudulent contract to find a collision with $>50\%$ probability!
* **How an Attacker Exploits a Collision:**
  1. Attacker prepares a fair contract $M_{\text{good}}$ and a fraudulent contract $M_{\text{bad}}$.
  2. Using the Birthday Attack ($2^{m/2}$ steps), the attacker finds minor spacing/formatting variations such that $H(M_{\text{good}}) = H(M_{\text{bad}})$.
  3. The victim signs $H(M_{\text{good}})$. The attacker then attaches that valid signature to $M_{\text{bad}}$!
* **Defense:** Use hash functions with at least a **256-bit output** (SHA-256 or SHA-3), so $2^{256/2} = 2^{128}$ operations (impossible to brute-force).

### Real-Life Examples & Applications of Hashing
1. **Password Storage in Databases:** Websites store `SHA256(password + salt)` instead of plaintext passwords.
2. **File Integrity Verification:** Checking the SHA-256 checksum of a downloaded Linux ISO to ensure it wasn't tampered with.
3. **Digital Signatures & Blockchain:** Bitcoin and Ethereum hash transaction blocks using SHA-256 / Keccak-256.

---

## 6. Diffie-Hellman Key Exchange Algorithm

### Definition
Invented by **Whitfield Diffie and Martin Hellman (1976)**, the **Diffie-Hellman Key Exchange** is a public-key protocol that enables two users (Alice and Bob) who have no prior knowledge of each other to **jointly establish a shared secret key over an insecure communication channel**. Its security relies on the difficulty of computing **Discrete Logarithms**.

### Step-by-Step Formula & Working

1. **Global Public Parameters:** Alice and Bob publicly agree on two numbers:
   * A large prime number **$q$**
   * A primitive root **$\alpha$** of $q$ (where $\alpha < q$)
2. **User A (Alice) Key Generation:**
   * Selects a secret private key $X_A < q$.
   * Calculates public key:
     $$Y_A = \alpha^{X_A} \bmod q$$
3. **User B (Bob) Key Generation:**
   * Selects a secret private key $X_B < q$.
   * Calculates public key:
     $$Y_B = \alpha^{X_B} \bmod q$$
4. **Exchange of Public Keys:** Alice sends $Y_A$ to Bob; Bob sends $Y_B$ to Alice over the public channel.
5. **Shared Secret Key Calculation:**
   * Alice computes:
     $$K = (Y_B)^{X_A} \bmod q$$
   * Bob computes:
     $$K = (Y_A)^{X_B} \bmod q$$
   * Both arrive at the exact same shared secret key $K = \alpha^{X_A \cdot X_B} \bmod q$!

### Diagram: Diffie-Hellman Key Exchange
```
  Publicly Known: Prime number (q) and Primitive root (alpha)

  USER A (Alice)                                       USER B (Bob)
+-------------------------------+                    +-------------------------------+
| 1. Choose private key X_A < q |                    | 1. Choose private key X_B < q |
| 2. Compute Public Key:        |                    | 2. Compute Public Key:        |
|    Y_A = alpha^(X_A) mod q    |                    |    Y_B = alpha^(X_B) mod q    |
+-------------------------------+                    +-------------------------------+
                |                     Send Y_A                       |
                |--------------------------------------------------->|
                |                     Send Y_B                       |
                |<---------------------------------------------------|
                v                                                    v
+-------------------------------+                    +-------------------------------+
| 3. Compute Shared Secret Key: |                    | 3. Compute Shared Secret Key: |
|    K = (Y_B)^(X_A) mod q      |                    |    K = (Y_A)^(X_B) mod q      |
+-------------------------------+                    +-------------------------------+
```

### Vulnerability: Man-in-the-Middle (MitM) Attack
Because basic Diffie-Hellman **does not authenticate** the participants, an active attacker (Darth) can intercept $Y_A$ and $Y_B$, substitute his own public keys, and establish two separate shared keys ($K_1$ with Alice and $K_2$ with Bob).
* **Solution:** Authenticate the exchanged public keys using **Digital Signatures** or **Public Key Certificates (Station-to-Station / IKE / TLS)**.

---

## 7. Digital Signature & Digital Signature Standard (DSS)

### Definition
A **Digital Signature** is an authentication mechanism that enables the creator of a message to attach a cryptographic code (generated by encrypting the message's hash with the **sender's Private Key**) that acts as a signature—guaranteeing **Source Authentication, Data Integrity, and Non-Repudiation**.

### Digital Signature Standard (DSS) & Digital Signature Algorithm (DSA)
Published by **NIST as FIPS 186**, the **Digital Signature Standard (DSS)** uses the **Secure Hash Algorithm (SHA)** and defines the **Digital Signature Algorithm (DSA)** (a variant of the ElGamal and Schnorr signature schemes). Unlike RSA, **DSA is used strictly for Digital Signatures** (it cannot be used for encryption or key exchange).

### Diagram: DSS Signing and Verification Process
```
SENDER (SIGNING):
  Message (M) ---> [ Hash Function (SHA) ] ---> Hash H(M)
                                                   |
                                                   v
                   Private Key (PR_a = x) ---> [ Signing Algorithm ] ---> Signature (r, s)
                   Random Nonce (k) ---------> | (DSS / DSA)       |

RECEIVER (VERIFICATION):
  Message (M') --> [ Hash Function (SHA) ] ---> Hash H(M') --------+
                                                                   v
  Signature (r, s) --------------------------> [ Verification  ] -> Compare: v == r ?
  Public Key (PU_a = y) ---------------------> | Algorithm     |    (If Yes -> Valid!)
```

### Mathematical Steps of the DSS / DSA Algorithm
1. **Global Public Key Components $(p, q, g)$:**
   * $p$: A prime number where $2^{L-1} < p < 2^L$ ($L = 512$ to $3072$ bits).
   * $q$: A 160-bit (or 256-bit) prime divisor of $(p - 1)$.
   * $g = h^{(p-1)/q} \bmod p$, where $h$ is an integer with $1 < h < (p-1)$ such that $g > 1$.
2. **User's Private & Public Keys:**
   * **Private Key ($x$):** Random integer with $0 < x < q$.
   * **Public Key ($y$):** $y = g^x \bmod p$.
3. **Signing a Message $M$ (Generates Signature Pair $(r, s)$):**
   * Choose a random per-message secret number $k$ with $0 < k < q$.
   * Compute:
     $$r = (g^k \bmod p) \bmod q$$
     $$s = \left[k^{-1} (H(M) + x \cdot r)\right] \bmod q$$
   * The signature is the pair **$(r, s)$**.
4. **Verifying the Signature $(r', s')$ on Received Message $M'$:**
   * Compute:
     $$w = (s')^{-1} \bmod q$$
     $$u_1 = [H(M') \cdot w] \bmod q$$
     $$u_2 = (r' \cdot w) \bmod q$$
     $$v = \left[(g^{u_1} \cdot y^{u_2}) \bmod p\right] \bmod q$$
   * **Test:** If **$v = r'$**, the signature is **valid and authentic**!

### Attacks on Digital Signatures
1. **Key-Only Attack:** Attacker only knows the signer's public key $PU_A$.
2. **Known-Message Attack:** Attacker has valid signatures for a set of messages known to the attacker.
3. **Chosen-Message Attack (Adaptive / Generic):** Attacker tricks the signer into signing specially crafted messages.
4. **Existential Forgery:** Attacker creates at least one valid $(M, \text{Signature})$ pair (even if $M$ is random gibberish).
5. **Selective Forgery:** Attacker creates a valid signature for a specific message chosen by the attacker.
6. **Total Break (Private Key Recovery):** Attacker recovers the signer's private key $x$ (e.g., if the random nonce $k$ in DSA is ever reused across two messages, the private key $x$ can be immediately calculated!).
7. **Hash Collision Attack (Birthday Attack):** Finding $M_1 \ne M_2$ with $H(M_1) = H(M_2)$.

---

## 8. Elliptic Curve Cryptography (ECC)

### Definition
Introduced by **Neal Koblitz and Victor Miller (1985)**, **Elliptic Curve Cryptography (ECC)** is an asymmetric public-key cryptosystem based on the algebraic structure of **elliptic curves over finite fields**.

### Mathematical Equation of an Elliptic Curve
Over a prime finite field $\mathbb{Z}_p$, an elliptic curve $E_p(a, b)$ is defined by the cubic **Weierstrass equation**:
$$y^2 \equiv x^3 + ax + b \pmod p$$
subject to the non-singularity condition (no repeated roots):
$$4a^3 + 27b^2 \not\equiv 0 \pmod p$$
together with a special point $\mathcal{O}$ called the **Point at Infinity** (which acts as the zero/identity element).

### How ECC Works (Key Generation & Security)
1. **Point Addition ($P + Q = R$):** Drawing a straight line through two points $P$ and $Q$ on the curve intersects the curve at a third point $-R$, which is reflected across the $x$-axis to get $R$.
2. **Point Doubling ($P + P = 2P$):** Drawing a tangent line at point $P$.
3. **Scalar Multiplication & Key Generation:**
   * Choose a public base generator point **$G$** on the curve.
   * Choose a random integer **$d$** as the **Private Key**.
   * Compute the **Public Key $Q$** as a point on the curve by adding $G$ to itself $d$ times:
     $$Q = d \cdot G = \underbrace{G + G + \dots + G}_{d \text{ times}}$$
4. **Hard Mathematical Problem (ECDLP):**
   * Given $d$ and $G$, it is easy to compute $Q = d \cdot G$.
   * However, given the curve points $Q$ and $G$, finding the integer private key $d$ is the **Elliptic Curve Discrete Logarithm Problem (ECDLP)**, which is exponentially harder to solve than integer factorization in RSA!

### Is ECC Better Than RSA? Explain Why! (Crucial Exam Comparison)
**Yes, ECC is significantly better and more efficient than RSA** because it provides the **same level of cryptographic security using much smaller key sizes**.
* RSA is vulnerable to sub-exponential factoring algorithms (General Number Field Sieve), whereas the best known attack on ECDLP (Pollard's Rho) is fully exponential.

#### Equivalent Key Size Comparison Table (NIST Standard)

| Symmetric Key Size (AES) | **ECC Key Size (Bits)** | **RSA / Diffie-Hellman Key Size (Bits)** | Key Size Ratio (ECC : RSA) |
| :---: | :---: | :---: | :---: |
| 80 bits | **160 bits** | **1024 bits** | $1 : 6$ |
| 112 bits | **224 bits** | **2048 bits** | $1 : 9$ |
| **128 bits** | **256 bits** | **3072 bits** | **$1 : 12$** |
| 192 bits | **384 bits** | **7680 bits** | $1 : 20$ |
| 256 bits | **512 / 521 bits** | **15360 bits** | $1 : 30$ |

#### Advantages of ECC Over RSA
1. **Much Smaller Keys:** A **256-bit ECC key** gives the exact same security as a **3072-bit RSA key**.
2. **Faster Computation:** Key generation and signing are much faster, saving CPU cycles.
3. **Lower Battery & Memory Consumption:** Ideal for smartphones, IoT sensors, and smartcards.
4. **Lower Network Bandwidth:** Smaller keys and smaller digital signatures mean faster TLS handshakes.