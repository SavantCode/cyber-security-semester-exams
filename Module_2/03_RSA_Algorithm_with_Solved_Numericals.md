# Topic 3: RSA Algorithm (With Solved Exam Numericals & Code)

---

## 1. Simple Definition
The **RSA Algorithm** is the most widely used **Public Key (Asymmetric) Cryptosystem** in the world. It was invented in **1977** by **Ron Rivest, Adi Shamir, and Leonard Adleman** at MIT (named after their initials **R-S-A**).

- RSA is a **block cipher** in which the plaintext and ciphertext are integers between $0$ and $n - 1$ for some modulus $n$.
- Its security relies on the **Integer Factorization Problem**: multiplying two large prime numbers $p$ and $q$ to get $n = p \times q$ is very easy, but factoring a 2048-bit $n$ back into $p$ and $q$ is computationally infeasible.

---

## 2. Diagram of RSA Key Generation, Encryption & Decryption

```
+-------------------------------------------------------------------------+
|                    1. RSA KEY GENERATION (By Receiver)                  |
|                                                                         |
|  Choose two distinct primes: p and q                                    |
|  Compute Modulus:            n = p * q                                  |
|  Compute Euler's Totient:    phi(n) = (p - 1) * (q - 1)                 |
|  Choose Public Exponent e:   1 < e < phi(n) such that gcd(e, phi(n))=1  |
|  Compute Private Exponent d: (d * e) mod phi(n) = 1                     |
|                                                                         |
|  ==> PUBLIC KEY  PU = {e, n}   (Shared with everyone)                   |
|  ==> PRIVATE KEY PR = {d, n}   (Kept secret by receiver)                |
+-------------------------------------------------------------------------+
                 |                                      |
                 v                                      v
+----------------------------------+    +---------------------------------+
|   2. RSA ENCRYPTION (By Sender)  |    | 3. RSA DECRYPTION (By Receiver) |
|                                  |    |                                 |
|   Input Plaintext: M (M < n)     |    |   Input Ciphertext: C           |
|   Formula:                       |    |   Formula:                      |
|      C = (M ^ e) mod n           |--->|      M = (C ^ d) mod n          |
|                                  |    |                                 |
|   Output Ciphertext: C           |    |   Output Plaintext: M           |
+----------------------------------+    +---------------------------------+
```

---

## 3. Step-by-Step RSA Algorithm (5 Easy Steps to Memorize)

### Phase 1: Key Generation
1. **Step 1**: Select two large, distinct prime numbers **$p$** and **$q$** ($p \neq q$).
2. **Step 2**: Calculate the system modulus **$n$**:
   $$n = p \times q$$
3. **Step 3**: Calculate Euler's Totient function **$\phi(n)$**:
   $$\phi(n) = (p - 1) \times (q - 1)$$
4. **Step 4**: Select an integer **$e$** (Public Encryption Exponent) such that $1 < e < \phi(n)$ and **$e$ is co-prime to $\phi(n)$**:
   $$\gcd(e, \phi(n)) = 1$$
5. **Step 5**: Calculate **$d$** (Private Decryption Exponent) as the modular multiplicative inverse of $e$ modulo $\phi(n)$:
   $$d \times e \equiv 1 \pmod{\phi(n)} \implies d = \frac{k \times \phi(n) + 1}{e}$$
   - **Public Key**: $PU = \{e, n\}$
   - **Private Key**: $PR = \{d, n\}$

### Phase 2: Encryption (At Sender Side)
Given Plaintext integer $M$ (where $0 \le M < n$) and Receiver's Public Key $\{e, n\}$:
$$C = M^e \bmod n$$

### Phase 3: Decryption (At Receiver Side)
Given Ciphertext $C$ and Receiver's Private Key $\{d, n\}$:
$$M = C^d \bmod n$$

---

## 4. Solved University Exam Numericals

### Numerical 1 (Asked in RGPV April 2024 Q.2a)
> **Question**: Perform RSA encryption and decryption for **$p = 11$, $q = 13$, $e = 11$, and $M = 7$**.

#### Solution:
- **Step 1: Given primes**: $p = 11$, $q = 13$
- **Step 2: Compute $n$**:
  $$n = p \times q = 11 \times 13 = 143$$
- **Step 3: Compute $\phi(n)$**:
  $$\phi(n) = (p - 1)(q - 1) = (11 - 1)(13 - 1) = 10 \times 12 = 120$$
- **Step 4: Public key exponent $e$**:
  $$e = 11 \quad (\text{Check: } \gcd(11, 120) = 1 \text{, valid!})$$
- **Step 5: Compute Private key exponent $d$**:
  $$d \times 11 \equiv 1 \pmod{120}$$
  Since $11 \times 11 = 121$ and $121 \bmod 120 = 1$:
  $$d = 11$$
  - **Public Key**: $PU = \{11, 143\}$
  - **Private Key**: $PR = \{11, 143\}$
- **Step 6: Encryption of $M = 7$**:
  $$C = M^e \bmod n = 7^{11} \bmod 143$$
  Break down powers of $7 \bmod 143$:
  - $7^1 \bmod 143 = 7$
  - $7^2 \bmod 143 = 49$
  - $7^4 \bmod 143 = 49^2 \bmod 143 = 2401 \bmod 143 = 113 \quad (\text{since } 143 \times 16 = 2288;\; 2401 - 2288 = 113)$
  - $7^8 \bmod 143 = 113^2 \bmod 143 = 12769 \bmod 143 = 42 \quad (\text{since } 143 \times 89 = 12727;\; 12769 - 12727 = 42)$
  Now combine $7^{11} = 7^8 \times 7^2 \times 7^1$:
  $$C = (42 \times 49 \times 7) \bmod 143$$
  - First: $42 \times 49 = 2058 \implies 2058 \bmod 143 = 56 \quad (\text{since } 143 \times 14 = 2002)$
  - Next: $56 \times 7 = 392 \implies 392 \bmod 143 = 106 \quad (\text{since } 143 \times 2 = 286;\; 392 - 286 = 106)$
  $$\mathbf{C = 106}$$
- **Step 7: Decryption of $C = 106$**:
  $$M = C^d \bmod n = 106^{11} \bmod 143 = \mathbf{7} \quad (\text{Original Plaintext Recovered!})$$

---

### Numerical 2 (Classic textbook example — Very Easy to Write in Exam when Example is Open Choice)
> **Problem**: Let **$p = 3$, $q = 11$, $e = 7$, and Plaintext $M = 2$**.
1. $n = 3 \times 11 = 33$
2. $\phi(n) = (3 - 1)(11 - 1) = 2 \times 10 = 20$
3. Public exponent $e = 7$ ($\gcd(7, 20) = 1$)
4. Private exponent $d$: $7 \times d \equiv 1 \pmod{20} \implies 7 \times 3 = 21 \equiv 1 \pmod{20} \implies \mathbf{d = 3}$
5. **Encryption ($M = 2$)**:
   $$C = M^e \bmod n = 2^7 \bmod 33 = 128 \bmod 33 = \mathbf{29} \quad (\text{since } 33 \times 3 = 99;\; 128 - 99 = 29)$$
6. **Decryption ($C = 29$)**:
   $$M = C^d \bmod n = 29^3 \bmod 33 = (-4)^3 \bmod 33 = -64 \bmod 33 = \mathbf{2}$$

---

### Numerical 3 (Asked in RGPV April 2019 Q.3b)
> **Problem**: Find $d$ and perform RSA for **$p = 7$, $q = 17$, $e = 5$, and $M = 10$**.
1. $n = 7 \times 17 = 119$
2. $\phi(n) = (7 - 1)(17 - 1) = 6 \times 16 = 96$
3. Public exponent $e = 5$ ($\gcd(5, 96) = 1$)
4. Find $d$: $5 \times d \equiv 1 \pmod{96} \implies d = \frac{96k + 1}{5}$
   - For $k = 4$: $d = \frac{96 \times 4 + 1}{5} = \frac{385}{5} = \mathbf{77}$
5. **Encryption ($M = 10$)**:
   $$C = 10^5 \bmod 119 = 100000 \bmod 119 = \mathbf{40} \quad (\text{since } 119 \times 840 = 99960)$$
6. **Decryption ($C = 40$)**:
   $$M = 40^{77} \bmod 119 = \mathbf{10}$$

---

## 5. Simple C++ Program for RSA (For Coding Questions)

```cpp
#include <iostream>
using namespace std;

// Function to compute GCD
long long gcd(long long a, long long b) {
    return (b == 0) ? a : gcd(b, a % b);
}

// Function to compute (base^exp) % mod
long long powerMod(long long base, long long exp, long long mod) {
    long long result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1) result = (result * base) % mod;
        exp = exp / 2;
        base = (base * base) % mod;
    }
    return result;
}

int main() {
    long long p = 11, q = 13, e = 11, M = 7;
    long long n = p * q;                 // n = 143
    long long phi = (p - 1) * (q - 1);   // phi = 120

    // Find d such that (d * e) % phi == 1
    long long d = 1;
    while ((d * e) % phi != 1) {
        d++;
    }

    long long C = powerMod(M, e, n);     // Encryption
    long long decrypted = powerMod(C, d, n); // Decryption

    cout << "Public Key (e, n): (" << e << ", " << n << ")\n";
    cout << "Private Key (d, n): (" << d << ", " << n << ")\n";
    cout << "Ciphertext C: " << C << "\n";
    cout << "Decrypted Message M: " << decrypted << "\n";
    return 0;
}
```

---

## 6. Attacks on RSA & Countermeasures
1. **Brute-Force Key Search**: Trying all possible private keys $d$. Countered by using large keys ($\ge 2048$ bits).
2. **Mathematical Factorization Attack**: Factoring $n$ into $p \times q$ using the General Number Field Sieve (GNFS). Countered by choosing large random primes $p$ and $q$ that are far apart.
3. **Timing Attack**: Measuring how long the CPU takes to compute $C^d \bmod n$. Countered by **RSA Blinding** (multiplying by a random number before decryption).
4. **Chosen Ciphertext Attack (CCA)**: Exploiting the multiplicative property of raw RSA. Countered by using **OAEP (Optimal Asymmetric Encryption Padding)**.

---

## 7. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Supports **both** encryption (confidentiality) and digital signatures (authentication/non-repudiation).
  2. Solves the key distribution problem—no pre-shared secret key is needed.
- **Disadvantages**:
  1. Very slow compared to AES/DES; unsuitable for encrypting large files directly.
  2. Requires large 2048-bit to 4096-bit keys.
- **Applications**:
  1. SSL/TLS Digital Certificates (HTTPS websites).
  2. SSH key authentication for Linux servers.
  3. Secure email (PGP/GPG) and banking key exchange.