# PYQ 12: Explain RSA Algorithm & Perform Encryption and Decryption for $p=7, q=17, e=5, M=10$

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2019 (Q.3b)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of RSA Algorithm
The **RSA Algorithm** (invented by **Rivest, Shamir, and Adleman** in 1977) is an asymmetric block cipher that uses a **Public Key $PU = \{e, n\}$** for encryption and a **Private Key $PR = \{d, n\}$** for decryption. Its security is based on the hardness of factoring a large composite number $n$ into its two prime factors $p$ and $q$.

---

### 2. Step-by-Step RSA Algorithm
1. **Step 1**: Choose two distinct prime numbers **$p$** and **$q$**.
2. **Step 2**: Compute the modulus **$n = p \times q$**.
3. **Step 3**: Compute Euler's Totient Function **$\phi(n) = (p - 1)(q - 1)$**.
4. **Step 4**: Select Public Key exponent **$e$** such that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$.
5. **Step 5**: Compute Private Key exponent **$d$** such that $(d \times e) \bmod \phi(n) = 1$.
6. **Encryption**: $C = M^e \bmod n$
7. **Decryption**: $M = C^d \bmod n$

---

### 3. Solved Numerical: $p = 7$, $q = 17$, $e = 5$, $M = 10$

#### Given Values:
- Prime $p = 7$
- Prime $q = 17$
- Public exponent $e = 5$
- Plaintext Message $M = 10$

---

#### Step 1: Compute Modulus $n$
$$n = p \times q = 7 \times 17 = \mathbf{119}$$

#### Step 2: Compute Euler's Totient $\phi(n)$
$$\phi(n) = (p - 1) \times (q - 1) = (7 - 1) \times (17 - 1) = 6 \times 16 = \mathbf{96}$$

#### Step 3: Verify Public Exponent $e$
Given $e = 5$. Since $1 < 5 < 96$ and $\gcd(5, 96) = 1$, $e = 5$ is valid.
- **Public Key**: $PU = \{e, n\} = \mathbf{\{5, 119\}}$

#### Step 4: Calculate Private Exponent $d$
We need $d$ such that:
$$(d \times e) \bmod \phi(n) = 1 \implies (d \times 5) \bmod 96 = 1$$
Using the formula $d = \frac{96k + 1}{5}$ for integer $k = 1, 2, 3, 4 \dots$:
- For $k = 1$: $(96 + 1)/5 = 97/5$ (not an integer)
- For $k = 2$: $(192 + 1)/5 = 193/5$ (not an integer)
- For $k = 3$: $(288 + 1)/5 = 289/5$ (not an integer)
- For $k = 4$: $(384 + 1)/5 = 385/5 = \mathbf{77}$ (Exact integer!)
$$\therefore \mathbf{d = 77}$$
- **Private Key**: $PR = \{d, n\} = \mathbf{\{77, 119\}}$

---

#### Step 5: Perform Encryption ($C = M^e \bmod n$)
Substitute $M = 10, e = 5, n = 119$:
$$C = 10^5 \bmod 119 = 100000 \bmod 119$$
Divide $100000$ by $119$:
- $119 \times 840 = 99960$
- Remainder $= 100000 - 99960 = \mathbf{40}$
$$\therefore \mathbf{\text{Encrypted Ciphertext } C = 40}$$

---

#### Step 6: Perform Decryption ($M = C^d \bmod n$)
Substitute $C = 40, d = 77, n = 119$:
$$M = 40^{77} \bmod 119$$
Break down the exponent $77 = 64 + 8 + 4 + 1$ using successive squaring modulo $119$:
1. $40^1 \bmod 119 = 40$
2. $40^2 \bmod 119 = 1600 \bmod 119 = 53 \quad (\text{since } 119 \times 13 = 1547;\; 1600 - 1547 = 53)$
3. $40^4 \bmod 119 = 53^2 \bmod 119 = 2809 \bmod 119 = 72 \quad (\text{since } 119 \times 23 = 2737;\; 2809 - 2737 = 72)$
4. $40^8 \bmod 119 = 72^2 \bmod 119 = 5184 \bmod 119 = 67 \quad (\text{since } 119 \times 43 = 5117;\; 5184 - 5117 = 67)$
5. $40^{16} \bmod 119 = 67^2 \bmod 119 = 4489 \bmod 119 = 86 \quad (\text{since } 119 \times 37 = 4403;\; 4489 - 4403 = 86)$
6. $40^{32} \bmod 119 = 86^2 \bmod 119 = 7396 \bmod 119 = 18 \quad (\text{since } 119 \times 62 = 7378;\; 7396 - 7378 = 18)$
7. $40^{64} \bmod 119 = 18^2 \bmod 119 = 324 \bmod 119 = 86 \quad (\text{since } 119 \times 2 = 238;\; 324 - 238 = 86)$

Now multiply for $40^{77} = (40^{64} \times 40^8 \times 40^4 \times 40^1) \bmod 119$:
$$M = (86 \times 67 \times 72 \times 40) \bmod 119$$
- $86 \times 67 = 5762 \implies 5762 \bmod 119 = 50 \quad (\text{since } 119 \times 48 = 5712)$
- $50 \times 72 = 3600 \implies 3600 \bmod 119 = 30 \quad (\text{since } 119 \times 30 = 3570)$
- $30 \times 40 = 1200 \implies 1200 \bmod 119 = \mathbf{10} \quad (\text{since } 119 \times 10 = 1190)$

$$\therefore \mathbf{\text{Decrypted Plaintext } M = 10}$$

### Final Answer Box:
- **Modulus $n$** = $119$, **Totient $\phi(n)$** = $96$, **Private Key $d$** = **$77$**
- **Ciphertext ($C$)** = **$40$**, **Decrypted Message ($M$)** = **$10$**