# PYQ 1: Write RSA Algorithm & Perform Encryption for $p=11, q=13, e=11, M=7$

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2024 (Q.2a)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of RSA Algorithm
The **RSA Algorithm** (named after its inventors **Ron Rivest, Adi Shamir, and Leonard Adleman**, 1977) is the most widely used **Public Key (Asymmetric) Cryptosystem**.
- It is an asymmetric block cipher where the plaintext $M$ and ciphertext $C$ are integers between $0$ and $n-1$ for some modulus $n$.
- Its security relies on the mathematical difficulty of the **Integer Factorization Problem**: multiplying two large prime numbers $p$ and $q$ to obtain $n = p \times q$ is easy, but factoring a large $n$ back into $p$ and $q$ is computationally infeasible.

---

### 2. Block Diagram of RSA Cryptosystem

```
+----------------------------------------------------------------------+
|                        RSA KEY GENERATION                            |
|  1. Select two distinct primes: p, q                                 |
|  2. Modulus:         n = p * q                                       |
|  3. Totient:         phi(n) = (p - 1) * (q - 1)                      |
|  4. Public Key e:    1 < e < phi(n) with gcd(e, phi(n)) = 1          |
|  5. Private Key d:   (d * e) mod phi(n) = 1                          |
|  ==> Public Key PU = {e, n}     |     Private Key PR = {d, n}        |
+----------------------------------------------------------------------+
                 |                                      |
                 v                                      v
+----------------------------------+    +------------------------------+
|         RSA ENCRYPTION           |    |        RSA DECRYPTION        |
|  Plaintext M (where M < n)       |    |  Ciphertext C                |
|  Formula:                        |--->|  Formula:                    |
|     C = (M ^ e) mod n            |    |     M = (C ^ d) mod n        |
+----------------------------------+    +------------------------------+
```

---

### 3. Step-by-Step RSA Algorithm

#### Phase 1: Key Generation
1. **Step 1**: Choose two large distinct prime numbers **$p$** and **$q$** ($p \neq q$).
2. **Step 2**: Compute the system modulus **$n$**:
   $$n = p \times q$$
3. **Step 3**: Compute Euler's Totient Function **$\phi(n)$**:
   $$\phi(n) = (p - 1) \times (q - 1)$$
4. **Step 4**: Choose a public encryption exponent **$e$** such that $1 < e < \phi(n)$ and $e$ is relatively prime (co-prime) to $\phi(n)$:
   $$\gcd(e, \phi(n)) = 1$$
5. **Step 5**: Determine the private decryption exponent **$d$** as the modular multiplicative inverse of $e$ modulo $\phi(n)$:
   $$(d \times e) \bmod \phi(n) = 1$$
   - **Public Key**: $PU = \{e, n\}$
   - **Private Key**: $PR = \{d, n\}$

#### Phase 2: Encryption (At Sender)
Given Plaintext integer $M$ ($M < n$) and Receiver's Public Key $PU = \{e, n\}$:
$$C = M^e \bmod n$$

#### Phase 3: Decryption (At Receiver)
Given Ciphertext $C$ and Receiver's Private Key $PR = \{d, n\}$:
$$M = C^d \bmod n$$

---

### 4. Solved Numerical: $p = 11$, $q = 13$, $e = 11$, $M = 7$

#### Given Data:
- First Prime number: $p = 11$
- Second Prime number: $q = 13$
- Public Key exponent: $e = 11$
- Plaintext Message: $M = 7$

---

#### Step 1: Calculate Modulus $n$
$$n = p \times q = 11 \times 13 = \mathbf{143}$$

#### Step 2: Calculate Euler's Totient Function $\phi(n)$
$$\phi(n) = (p - 1) \times (q - 1)$$
$$\phi(n) = (11 - 1) \times (13 - 1) = 10 \times 12 = \mathbf{120}$$

#### Step 3: Verify Public Exponent $e$
Given $e = 11$. Since $1 < 11 < 120$ and $\gcd(11, 120) = 1$, $e = 11$ is valid.
- **Public Key**: $PU = \{e, n\} = \mathbf{\{11, 143\}}$

#### Step 4: Calculate Private Exponent $d$
We need $d$ such that:
$$(d \times e) \bmod \phi(n) = 1 \implies (d \times 11) \bmod 120 = 1$$
Notice that $11 \times 11 = 121$, and $121 \bmod 120 = 1$.
Therefore:
$$\mathbf{d = 11}$$
- **Private Key**: $PR = \{d, n\} = \mathbf{\{11, 143\}}$

---

#### Step 5: Perform Encryption ($C = M^e \bmod n$)
Substitute $M = 7, e = 11, n = 143$:
$$C = 7^{11} \bmod 143$$
Let us break down the exponent $11 = 8 + 2 + 1$ using modular squaring:
1. $7^1 \bmod 143 = 7$
2. $7^2 \bmod 143 = 49$
3. $7^4 \bmod 143 = 49^2 \bmod 143 = 2401 \bmod 143$
   - Divide $2401$ by $143$: $143 \times 16 = 2288$
   - Remainder $= 2401 - 2288 = \mathbf{113}$
4. $7^8 \bmod 143 = 113^2 \bmod 143 = 12769 \bmod 143$
   - Divide $12769$ by $143$: $143 \times 89 = 12727$
   - Remainder $= 12769 - 12727 = \mathbf{42}$

Now multiply the parts for $7^{11} = 7^8 \times 7^2 \times 7^1 \pmod{143}$:
$$C = (42 \times 49 \times 7) \bmod 143$$
- First multiply $42 \times 49 = 2058$:
  $$2058 \bmod 143 = 56 \quad (\text{since } 143 \times 14 = 2002;\; 2058 - 2002 = 56)$$
- Next multiply $56 \times 7 = 392$:
  $$392 \bmod 143 = 106 \quad (\text{since } 143 \times 2 = 286;\; 392 - 286 = 106)$$
$$\mathbf{\text{Encrypted Ciphertext } C = 106}$$

---

#### Step 6: Perform Decryption ($M = C^d \bmod n$)
Substitute $C = 106, d = 11, n = 143$:
$$M = 106^{11} \bmod 143$$
1. $106^1 \bmod 143 = 106$
2. $106^2 \bmod 143 = 11236 \bmod 143 = 82 \quad (\text{since } 143 \times 78 = 11154)$
3. $106^4 \bmod 143 = 82^2 \bmod 143 = 6724 \bmod 143 = 3 \quad (\text{since } 143 \times 47 = 6721)$
4. $106^8 \bmod 143 = 3^2 \bmod 143 = 9$
5. Combine $106^{11} = (106^8 \times 106^2 \times 106^1) \bmod 143$:
   $$M = (9 \times 82 \times 106) \bmod 143 = (738 \bmod 143 \times 106) \bmod 143 = (23 \times 106) \bmod 143 = 2438 \bmod 143 = \mathbf{7}$$
*(since $143 \times 17 = 2431$, and $2438 - 2431 = 7$)*

### Final Answer Box:
- **Modulus $n$** = $143$, **Totient $\phi(n)$** = $120$, **Private Key $d$** = $11$
- **Encrypted Ciphertext ($C$)** = **$106$**
- **Decrypted Plaintext ($M$)** = **$7$**

---

### 5. Advantages, Disadvantages & Applications of RSA
- **Advantages**: Solves key distribution without a pre-shared key; provides both confidentiality and digital signatures.
- **Disadvantages**: 1000x slower than symmetric ciphers (DES/AES); requires large keys (2048+ bits).
- **Applications**: HTTPS/SSL certificates, SSH authentication, PGP email encryption, and digital signatures.