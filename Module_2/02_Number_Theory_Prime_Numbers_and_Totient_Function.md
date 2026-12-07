# Topic 2: Number Theory — Prime Numbers, Modular Arithmetic & Euler's Totient Function

---

## 1. Simple Definition
**Number Theory** is the branch of pure mathematics that studies the properties of integers, prime numbers, and modular arithmetic. It forms the **mathematical backbone** of all Public Key Cryptosystems (RSA, Diffie-Hellman, DSA, and ECC).

---

## 2. Core Concepts & Easy Definitions

### A. Modular Arithmetic ($a \bmod n$)
- **Definition**: If $a$ is an integer and $n$ is a positive integer, then **$a \bmod n$** is the **remainder** when $a$ is divided by $n$.
- **Formula**:
  $$a = q \times n + r \quad \text{where } 0 \le r < n$$
- **EasyAnalogy**: Modular arithmetic is called **"Clock Arithmetic"** because a 12-hour clock wraps around after 12 (e.g., $15 \bmod 12 = 3$ o'clock).
- **Examples**:
  - $17 \bmod 5 = 2$ (since $17 = 3 \times 5 + 2$)
  - $27 \bmod 26 = 1$
  - $-3 \bmod 26 = 23$ (since $-3 = (-1) \times 26 + 23$)

---

### B. Prime Numbers vs. Composite Numbers
- **Prime Number ($p$)**: An integer $p > 1$ that has **only two positive divisors**: $1$ and $p$ itself.
  - Examples: $2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31 \dots$
- **Composite Number**: An integer greater than $1$ that is not prime (can be factored into smaller prime numbers).
  - Examples: $4, 6, 8, 9, 10, 12, 15 \dots$
- **Fundamental Theorem of Arithmetic**: Every integer $n > 1$ can be factored uniquely into a product of prime numbers.

---

### C. Greatest Common Divisor (GCD) & Relatively Prime (Co-Prime) Numbers
- **Greatest Common Divisor $\gcd(a, b)$**: The largest positive integer that divides both $a$ and $b$ without a remainder.
  - Determined quickly using **Euclid's Algorithm**: $\gcd(a, b) = \gcd(b, a \bmod b)$.
- **Relatively Prime (Co-Prime) Numbers**: Two integers $a$ and $b$ are said to be **relatively prime** (or **co-prime**) if they share **no common factors other than 1**, i.e.:
  $$\gcd(a, b) = 1$$
- **Example**:
  - Are $8$ and $15$ relatively prime?
    - Factors of $8$: $1, 2, 4, 8$
    - Factors of $15$: $1, 3, 5, 15$
    - Common factor is only $1 \implies \gcd(8, 15) = 1$. Yes, **$8$ and $15$ are co-prime** (even though neither is prime!).

---

## 3. Euler's Totient Function $\phi(n)$ (Very Important for RSA)

### Definition
**Euler's Totient Function**, written as **$\phi(n)$**, is defined as the **number of positive integers less than $n$ that are relatively prime (co-prime) to $n$**.

### Three Formulas to Memorize for Exams

| Case | Condition on $n$ | Formula for $\phi(n)$ | Solved Example |
| :--- | :--- | :--- | :--- |
| **Case 1** | $n = p$ is a **Prime Number** | $$\phi(p) = p - 1$$ | If $p = 7$: $\phi(7) = 7 - 1 = 6$<br>*(Numbers $1, 2, 3, 4, 5, 6$ are all co-prime to $7$)* |
| **Case 2** | $n = p \times q$ (Product of two distinct primes $p$ and $q$, used in **RSA**) | $$\phi(n) = (p - 1)(q - 1)$$ | If $p = 3, q = 11 \implies n = 33$:<br>$\phi(33) = (3 - 1)(11 - 1) = 2 \times 10 = 20$ |
| **Case 3** | $n = p^k$ (Prime power) | $$\phi(p^k) = p^k - p^{k-1}$$ | If $n = 8 = 2^3$:<br>$\phi(8) = 2^3 - 2^2 = 8 - 4 = 4$<br>*(Co-primes to 8 are: $1, 3, 5, 7$)* |

---

## 4. Fermat's Little Theorem & Euler's Theorem

### A. Fermat's Little Theorem
- **Statement**: If $p$ is a prime number and $a$ is a positive integer not divisible by $p$, then:
  $$a^{p-1} \equiv 1 \pmod{p}$$
- **Example**: Let $a = 2, p = 7$.
  $$2^{7-1} = 2^6 = 64 \quad \text{and} \quad 64 \bmod 7 = 1 \quad (\text{since } 64 = 9 \times 7 + 1)$$

### B. Euler's Theorem
- **Statement**: For every integer $a$ and $n$ that are relatively prime ($\gcd(a, n) = 1$):
  $$a^{\phi(n)} \equiv 1 \pmod{n}$$
- **Why It Matters**: Euler's theorem is the exact mathematical proof behind why **RSA Decryption** recovers the original message $M$ from $C^d \bmod n$.

---

## 5. Primitive Roots & Discrete Logarithms (Used in Diffie-Hellman)

### Definition of Primitive Root
An integer $\alpha$ (or $g$) is called a **Primitive Root** of a prime number $p$ if the powers of $\alpha$ modulo $p$:
$$\alpha^1 \bmod p, \; \alpha^2 \bmod p, \; \alpha^3 \bmod p, \; \dots, \; \alpha^{p-1} \bmod p$$
are **all distinct** and generate every integer from $1$ to $p-1$ in some permutation.

### Solved Example: Show that $\alpha = 2$ is a Primitive Root of $p = 11$
Let us compute $2^k \bmod 11$ for $k = 1$ to $10$:
- $2^1 \bmod 11 = 2$
- $2^2 \bmod 11 = 4$
- $2^3 \bmod 11 = 8$
- $2^4 \bmod 11 = 16 \bmod 11 = 5$
- $2^5 \bmod 11 = 32 \bmod 11 = 10$
- $2^6 \bmod 11 = 64 \bmod 11 = 9$
- $2^7 \bmod 11 = 128 \bmod 11 = 7$
- $2^8 \bmod 11 = 256 \bmod 11 = 3$
- $2^9 \bmod 11 = 512 \bmod 11 = 6$
- $2^{10} \bmod 11 = 1024 \bmod 11 = 1$

The outputs are $\{2, 4, 8, 5, 10, 9, 7, 3, 6, 1\}$, which covers **all integers from $1$ to $10$**. Hence, **$2$ is a primitive root of $11$**.

---

## 6. Advantages, Disadvantages & Applications in Cryptography
- **Advantages**:
  1. Modular arithmetic keeps numbers bounded within a fixed bit size ($0$ to $n-1$), preventing integer overflow during encryption.
  2. Provides **one-way mathematical trapdoors** (easy to multiply primes or compute $g^x \bmod p$, practically impossible to reverse).
- **Disadvantages**:
  1. Generating 2048-bit prime numbers requires probabilistic primality tests (like the **Miller-Rabin Test**), which takes computational time.
  2. Poor choice of prime numbers (e.g., primes too close together) allows Fermat's factorization attack.
- **Applications**:
  1. **RSA Algorithm**: Uses prime numbers $p, q$, Euler's Totient $\phi(n) = (p-1)(q-1)$, and modular inverse $d \equiv e^{-1} \bmod \phi(n)$.
  2. **Diffie-Hellman & ElGamal**: Uses large prime $q$ and primitive root $\alpha$.