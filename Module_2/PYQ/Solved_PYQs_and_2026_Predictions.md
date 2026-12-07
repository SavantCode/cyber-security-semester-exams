# Module II — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.2 (a) Write RSA algorithm. Perform encryption for $p = 11$, $q = 13$, $e = 11$, and $M = 7$.
**Answer:**

#### Part 1: The RSA Algorithm
1. **Key Generation:**
   * Choose two distinct prime numbers $p$ and $q$.
   * Calculate modulus $n = p \times q$.
   * Calculate Euler's Totient function $\phi(n) = (p - 1)(q - 1)$.
   * Select public exponent $e$ such that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$.
   * Calculate private exponent $d$ such that $(d \times e) \equiv 1 \pmod{\phi(n)}$.
   * **Public Key:** $PU = \{e, n\}$; **Private Key:** $PR = \{d, n\}$.
2. **Encryption Formula:** $C = M^e \bmod n$ (where $M < n$).
3. **Decryption Formula:** $M = C^d \bmod n$.

---

#### Part 2: Step-by-Step Numerical Calculation
**Given:** $p = 11$, $q = 13$, $e = 11$, $M = 7$.

* **Step 1: Compute $n$:**
  $$n = p \times q = 11 \times 13 = \mathbf{143}$$

* **Step 2: Compute $\phi(n)$:**
  $$\phi(n) = (p - 1)(q - 1) = (11 - 1)(13 - 1) = 10 \times 12 = \mathbf{120}$$

* **Step 3: Verify Public Key $e = 11$:**
  $$\gcd(11, 120) = 1 \quad (\text{Valid! Public Key } PU = \{11, 143\})$$

* **Step 4: Find Private Key $d$ (for completeness):**
  We need $(11 \times d) \equiv 1 \pmod{120}$.
  Notice that $11 \times 11 = 121 \equiv 1 \pmod{120}$.
  Therefore, **$d = 11$**, and Private Key $PR = \{11, 143\}$.

* **Step 5: Perform Encryption of $M = 7$:**
  $$C = M^e \bmod n = 7^{11} \bmod 143$$
  Let's break down $7^{11} \bmod 143$ using modular exponentiation:
  * $7^1 \bmod 143 = 7$
  * $7^2 \bmod 143 = 49$
  * $7^4 \bmod 143 = 49^2 \bmod 143 = 2401 \bmod 143 = 113$ *(since $143 \times 16 = 2288$, and $2401 - 2288 = 113$)*
  * $7^8 \bmod 143 = 113^2 \bmod 143 = (-30)^2 \bmod 143 = 900 \bmod 143 = 42$ *(since $143 \times 6 = 858$, and $900 - 858 = 42$)*
  * Now combine $7^{11} = 7^8 \times 7^2 \times 7^1 \pmod{143}$:
    $$C = (42 \times 49 \times 7) \bmod 143 = (42 \times 343) \bmod 143$$
    Since $343 \bmod 143 = 57$ ($343 - 286 = 57$):
    $$C = (42 \times 57) \bmod 143 = 2394 \bmod 143 = \mathbf{106}$$
    *(since $143 \times 16 = 2288$, and $2394 - 2288 = 106$).*

* **Step 6: Verify by Decryption (Bonus Check):**
  $$M = C^d \bmod n = 106^{11} \bmod 143 = \mathbf{7}$$

**Final Answer:**
* **Encrypted Ciphertext ($C$) = $106$**
* **Private Key ($d$) = $11$**

---

### Q.2 (b) Write Diffie-Hellman key exchange algorithm in C/C++/Java. Also find the shared secret key if the following values are given as: $q = 11$, Primitive root $\alpha = 2$, Public key of A: $Y_A = 9$, Public key of B: $Y_B = 3$.
**Answer:**

#### Part 1: C++ / Java Implementation of Diffie-Hellman Key Exchange

**C++ Program:**
```cpp
#include <iostream>
using namespace std;

// Function to compute (base^exp) % mod efficiently
long long powerMod(long long base, long long exp, long long mod) {
    long long result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1)
            result = (result * base) % mod;
        exp = exp >> 1;
        base = (base * base) % mod;
    }
    return result;
}

int main() {
    long long q = 11;     // Prime number
    long long alpha = 2;  // Primitive root of q

    long long Xa = 6;     // Private key of User A
    long long Xb = 8;     // Private key of User B

    // Compute Public Keys: Ya = alpha^Xa mod q, Yb = alpha^Xb mod q
    long long Ya = powerMod(alpha, Xa, q);
    long long Yb = powerMod(alpha, Xb, q);

    // Compute Shared Secret Keys: Ka = Yb^Xa mod q, Kb = Ya^Xb mod q
    long long Ka = powerMod(Yb, Xa, q);
    long long Kb = powerMod(Ya, Xb, q);

    cout << "Public Prime (q) = " << q << ", Primitive Root (alpha) = " << alpha << endl;
    cout << "User A Public Key (Ya) = " << Ya << endl;
    cout << "User B Public Key (Yb) = " << Yb << endl;
    cout << "Shared Secret Key calculated by A = " << Ka << endl;
    cout << "Shared Secret Key calculated by B = " << Kb << endl;

    return 0;
}
```

---

#### Part 2: Step-by-Step Numerical Solution
*(Note: This exact numerical also appeared in **April 2022 Q.4(b)**!)*

**Given:**
* Prime number $q = 11$
* Primitive root $\alpha = 2$
* Public key of User A: $Y_A = 9$
* Public key of User B: $Y_B = 3$

**Step 1: Find User A's Private Key ($X_A$):**
By the Diffie-Hellman public key formula:
$$Y_A = \alpha^{X_A} \bmod q \implies 9 = 2^{X_A} \bmod 11$$
Let's test powers of $2 \bmod 11$:
* $2^1 \bmod 11 = 2$
* $2^2 \bmod 11 = 4$
* $2^3 \bmod 11 = 8$
* $2^4 \bmod 11 = 16 \bmod 11 = 5$
* $2^5 \bmod 11 = 32 \bmod 11 = 10$
* **$2^6 \bmod 11 = 64 \bmod 11 = 9$**  *(since $11 \times 5 = 55$, and $64 - 55 = 9$)*
$$\therefore \text{User A's Private Key } X_A = \mathbf{6}$$

**Step 2: Find User B's Private Key ($X_B$) (for verification):**
$$Y_B = \alpha^{X_B} \bmod q \implies 3 = 2^{X_B} \bmod 11$$
* $2^7 \bmod 11 = 128 \bmod 11 = 7$
* **$2^8 \bmod 11 = 256 \bmod 11 = 3$**  *(since $11 \times 23 = 253$, and $256 - 253 = 3$)*
$$\therefore \text{User B's Private Key } X_B = \mathbf{8}$$

**Step 3: Find the Shared Secret Key ($K$):**
* Using User A's formula:
  $$K = (Y_B)^{X_A} \bmod q = 3^6 \bmod 11 = 729 \bmod 11 = \mathbf{3}$$
  *(since $11 \times 66 = 726$, and $729 - 726 = 3$).*
* Verification using User B's formula:
  $$K = (Y_A)^{X_B} \bmod q = 9^8 \bmod 11 = (-2)^8 \bmod 11 = 256 \bmod 11 = \mathbf{3}$$

**Final Answer:**
* **User A's Private Key ($X_A$) = $6$**
* **User B's Private Key ($X_B$) = $8$**
* **Shared Secret Key ($K$) = $3$**

---

### Q.2 (c) Write Digital Signature Standard (DSS) algorithm. What are various attacks which can be made on Digital Signature?
**Answer:** *(Refer to Section 7 of `Module_2/Detailed_Topics_Notes.md` for complete DSS/DSA architecture diagram, mathematical signing $(r, s)$ and verification $(w, u_1, u_2, v)$ equations, and the 7 types of attacks on Digital Signatures).*

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.3 (a) Perform encryption and decryption using the RSA algorithm for the following data: $P = 3, q = 11$ ($p$ and $q$ are prime numbers), $e = 7$ (encryption key), $m = 5$ (message). `[CO2]`
**Answer (Step-by-Step Numerical Solution):**

1. **Given Parameters:**
   * $p = 3$, $q = 11$, $e = 7$, Message $M = 5$.

2. **Step 1: Compute Modulus $n$:**
   $$n = p \times q = 3 \times 11 = \mathbf{33}$$

3. **Step 2: Compute Euler's Totient Function $\phi(n)$:**
   $$\phi(n) = (p - 1)(q - 1) = (3 - 1)(11 - 1) = 2 \times 10 = \mathbf{20}$$

4. **Step 3: Verify Public Encryption Key $e = 7$:**
   $$\gcd(7, 20) = 1 \quad (\text{Valid! Public Key } PU = \{7, 33\})$$

5. **Step 4: Calculate Private Decryption Key $d$:**
   We need $(e \times d) \equiv 1 \pmod{\phi(n)}$, i.e.:
   $$(7 \times d) \equiv 1 \pmod{20}$$
   Testing integer values of $d$:
   * For $d = 1$: $7 \times 1 = 7 \bmod 20 = 7$
   * For $d = 2$: $7 \times 2 = 14 \bmod 20 = 14$
   * **For $d = 3$: $7 \times 3 = 21 \bmod 20 = 1$**
   $$\therefore \text{Private Key } d = \mathbf{3} \quad (PR = \{3, 33\})$$

6. **Step 5: Perform Encryption ($C = M^e \bmod n$):**
   $$C = 5^7 \bmod 33$$
   * $5^2 \bmod 33 = 25$
   * $5^3 \bmod 33 = 125 \bmod 33 = 26$ *(since $33 \times 3 = 99$, and $125 - 99 = 26$)*
   * $5^6 \bmod 33 = 26^2 \bmod 33 = (-7)^2 \bmod 33 = 49 \bmod 33 = 16$
   * $5^7 \bmod 33 = (5^6 \times 5^1) \bmod 33 = (16 \times 5) \bmod 33 = 80 \bmod 33 = \mathbf{14}$ *(since $33 \times 2 = 66$, and $80 - 66 = 14$)*
   $$\therefore \text{Encrypted Ciphertext } C = \mathbf{14}$$

7. **Step 6: Perform Decryption ($M = C^d \bmod n$):**
   $$M = 14^3 \bmod 33 = 2744 \bmod 33$$
   * Since $33 \times 83 = 2739$, we have $2744 - 2739 = \mathbf{5}$.
   $$\therefore \text{Decrypted Plaintext } M = \mathbf{5} \quad (\text{Matches original message } m = 5!)$$

---

### Q.3 (b) What is meant by elliptic curve in cryptography? Is ECC better than RSA? Explain why. `[CO2]`
**Answer:** *(Refer to Section 8 of `Module_2/Detailed_Topics_Notes.md` for ECC definition, Weierstrass equation $y^2 \equiv x^3 + ax + b \pmod p$, ECDLP, and the NIST key-size comparison table showing why 256-bit ECC equals 3072-bit RSA).*

### Q.4 (a) What is the formula for Diffie-Hellman key exchange? How does Diffie-Hellman key exchange work? `[CO2]`
**Answer:** *(Refer to Section 6 of `Module_2/Detailed_Topics_Notes.md` for all Diffie-Hellman formulas, diagram, and step-by-step working).*

### Q.4 (b) What is hash function? Explain with an example of a hashing function in real life. `[CO2]`
**Answer:** *(Refer to Section 5 of `Module_2/Detailed_Topics_Notes.md` for Hash Function definition, diagram, properties, and real-life examples like password storage, SHA-256 file integrity checks, and blockchain).*

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.3 (a) Describe elliptic curve cryptography? `[CO2]`
**Answer:** *(Refer to Section 8 of `Module_2/Detailed_Topics_Notes.md`).*

### Q.3 (b) What is Diffie-Hellman key exchange? How is Diffie-Hellman key exchange used? `[CO2]`
**Answer:** *(Refer to Section 6 of `Module_2/Detailed_Topics_Notes.md`).*

### Q.4 (a) Explain Digital signature? `[CO2]`
**Answer:** *(Refer to Section 7 of `Module_2/Detailed_Topics_Notes.md`).*

### Q.4 (b) Consider a Diffie-Hellman scheme with a common prime $q = 11$ and a primitive root $\alpha = 2$: (i) If user A has public key $Y_A = 9$, what is A's private key $X_A$? (ii) If user B has public key $Y_B = 3$, what is the shared secret key? `[CO2]`
**Answer:** *(Solved step-by-step in April 2024 Q.2(b) above: (i) $X_A = 6$, (ii) Shared Secret Key $K = 3$).*

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.3 (a) Explain Diffie-Hellman key exchange in detail with an example. `[CO2]`
**Answer:** *(Refer to Section 6 of `Module_2/Detailed_Topics_Notes.md` + the solved numerical example with $q=11, \alpha=2$).*

### Q.3 (b) What is the primitive root of a number? `[CO2]`
**Answer:** *(Refer to Section 2.3 of `Module_2/Detailed_Topics_Notes.md` for definition and step-by-step example proving $\alpha = 2$ is a primitive root of $p = 11$).*

---

### Q.4 (a) Calculate Euler Totient Function of the following: (i) $\phi(35)$, (ii) $\phi(47)$, (iii) $\phi(21)$, (iv) $\phi(24)$. `[CO2]`
**Answer (Step-by-Step Numerical Solution):**

1. **(i) Calculate $\phi(35)$:**
   * Factorize $35$ into prime factors: $35 = 5 \times 7$ (both $5$ and $7$ are distinct primes).
   * Using the formula $\phi(p \times q) = (p - 1)(q - 1)$:
     $$\phi(35) = \phi(5 \times 7) = (5 - 1) \times (7 - 1) = 4 \times 6 = \mathbf{24}$$

2. **(ii) Calculate $\phi(47)$:**
   * Since $47$ is a **prime number**, all positive integers from $1$ to $46$ are coprime to $47$.
   * Using the formula $\phi(p) = p - 1$:
     $$\phi(47) = 47 - 1 = \mathbf{46}$$

3. **(iii) Calculate $\phi(21)$:**
   * Factorize $21$ into prime factors: $21 = 3 \times 7$ (both $3$ and $7$ are distinct primes).
   * Using the formula $\phi(p \times q) = (p - 1)(q - 1)$:
     $$\phi(21) = \phi(3 \times 7) = (3 - 1) \times (7 - 1) = 2 \times 6 = \mathbf{12}$$

4. **(iv) Calculate $\phi(24)$:**
   * Factorize $24$ into prime powers: $24 = 8 \times 3 = 2^3 \times 3^1$.
   * Using Euler's product formula $\phi(n) = n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)$:
     $$\phi(24) = 24 \times \left(1 - \frac{1}{2}\right) \times \left(1 - \frac{1}{3}\right) = 24 \times \frac{1}{2} \times \frac{2}{3} = \mathbf{8}$$
   * *(Verification: The 8 numbers less than 24 that are coprime to 24 are $\{1, 5, 7, 11, 13, 17, 19, 23\}$).*

---

### Q.4 (b) What are the principle elements of a public key cryptosystem? Specify the applications of a public key cryptosystem. `[CO1]`
**Answer:** *(Refer to Section 1 of `Module_2/Detailed_Topics_Notes.md` for the 6 principle elements [Plaintext, Encryption Algorithm, Public Key, Private Key, Ciphertext, Decryption Algorithm] and the 3 core applications [Encryption/Decryption, Digital Signatures, Key Exchange]).*

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.3 (a) Discuss the role of modulo arithmetic and GCD in cryptography. Calculate $\gcd(24140, 16762)$.
**Answer:**

#### Part 1: Role of Modulo Arithmetic and GCD in Cryptography
1. **Finite Field Arithmetic without Overflow:** Modulo arithmetic wraps arbitrarily large numbers into a finite range $\{0, 1, \dots, n-1\}$, allowing computers to perform encryption without floating-point rounding errors.
2. **One-Way Trapdoor Functions:** Modular exponentiation ($C = M^e \bmod n$) is easy to compute forward, but inverting it (finding discrete logarithms or $e$-th roots modulo $n$) is computationally infeasible without the secret key.
3. **Role of GCD:**
   * Tests whether two numbers are **relatively prime (coprime)** ($\gcd(a, b) = 1$).
   * Required in RSA to choose public key $e$ such that $\gcd(e, \phi(n)) = 1$.
   * Guarantees the existence of a unique **modular multiplicative inverse** $d = e^{-1} \bmod \phi(n)$.

---

#### Part 2: Step-by-Step Calculation of $\gcd(24140, 16762)$ using Euclidean Algorithm
Using $\gcd(a, b) = \gcd(b, a \bmod b)$:

1. **Step 1:** Divide $24140$ by $16762$:
   $$24140 = 1 \times 16762 + 7378 \implies \gcd(16762, 7378)$$
2. **Step 2:** Divide $16762$ by $7378$:
   $$16762 = 2 \times 7378 + 2006 \implies \gcd(7378, 2006)$$
3. **Step 3:** Divide $7378$ by $2006$:
   $$7378 = 3 \times 2006 + 1360 \implies \gcd(2006, 1360)$$
4. **Step 4:** Divide $2006$ by $1360$:
   $$2006 = 1 \times 1360 + 646 \implies \gcd(1360, 646)$$
5. **Step 5:** Divide $1360$ by $646$:
   $$1360 = 2 \times 646 + 68 \implies \gcd(646, 68)$$
6. **Step 6:** Divide $646$ by $68$:
   $$646 = 9 \times 68 + 34 \implies \gcd(68, 34)$$
7. **Step 7:** Divide $68$ by $34$:
   $$68 = 2 \times 34 + \mathbf{0} \implies \gcd(34, 0) = \mathbf{34}$$

Since the last non-zero remainder is $34$:
$$\therefore \gcd(24140, 16762) = \mathbf{34}$$

---

### Q.3 (b) Write RSA algorithm. In a public key system using RSA, you intercept the ciphertext $C = 10$ sent to a user whose public key is $e = 5, n = 35$. What is the plaintext $M$?
**Answer (Step-by-Step Numerical Solution):**

1. **Given:**
   * Ciphertext $C = 10$
   * Public exponent $e = 5$
   * Modulus $n = 35$

2. **Step 1: Factorize $n = 35$ into primes $p$ and $q$:**
   $$n = 35 = 5 \times 7 \implies p = 5,\; q = 7$$

3. **Step 2: Calculate Euler's Totient $\phi(n)$:**
   $$\phi(n) = (p - 1)(q - 1) = (5 - 1)(7 - 1) = 4 \times 6 = \mathbf{24}$$

4. **Step 3: Find Private Key $d$ such that $(e \times d) \equiv 1 \pmod{\phi(n)}$:**
   $$(5 \times d) \equiv 1 \pmod{24}$$
   Notice that $5 \times 5 = 25 \equiv 1 \pmod{24}$.
   $$\therefore \text{Private Key } d = \mathbf{5}$$

5. **Step 4: Decrypt Ciphertext $C = 10$ to find Plaintext $M$:**
   $$M = C^d \bmod n = 10^5 \bmod 35$$
   * $10^2 \bmod 35 = 100 \bmod 35 = 30 \equiv -5 \pmod{35}$
   * $10^4 \bmod 35 = (-5)^2 \bmod 35 = 25$
   * $10^5 \bmod 35 = (25 \times 10) \bmod 35 = 250 \bmod 35 = \mathbf{5}$ *(since $35 \times 7 = 245$, and $250 - 245 = 5$)*

$$\therefore \text{Plaintext } M = \mathbf{5}$$

---

### Q.4 (a) Write a note on elliptic curve cryptography (ECC).
**Answer:** *(Refer to Section 8 of `Module_2/Detailed_Topics_Notes.md`).*

---

### Q.4 (b) Explain Euclidean algorithm to find Greatest Common Divider. Find $\gcd(4655, 12075)$ using Euclidean algorithm.
**Answer:**

#### Step-by-Step Calculation of $\gcd(4655, 12075)$
Since $12075 > 4655$, we apply $\gcd(12075, 4655)$:

1. **Step 1:** Divide $12075$ by $4655$:
   $$12075 = 2 \times 4655 + 2765 \implies \gcd(4655, 2765)$$
2. **Step 2:** Divide $4655$ by $2765$:
   $$4655 = 1 \times 2765 + 1890 \implies \gcd(2765, 1890)$$
3. **Step 3:** Divide $2765$ by $1890$:
   $$2765 = 1 \times 1890 + 875 \implies \gcd(1890, 875)$$
4. **Step 4:** Divide $1890$ by $875$:
   $$1890 = 2 \times 875 + 140 \implies \gcd(875, 140)$$
5. **Step 5:** Divide $875$ by $140$:
   $$875 = 6 \times 140 + 35 \implies \gcd(140, 35)$$
6. **Step 6:** Divide $140$ by $35$:
   $$140 = 4 \times 35 + \mathbf{0} \implies \gcd(35, 0) = \mathbf{35}$$

Since the last non-zero remainder is $35$:
$$\therefore \gcd(4655, 12075) = \mathbf{35}$$