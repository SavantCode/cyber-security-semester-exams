# Topic 4: Diffie-Hellman Key Exchange Algorithm & Man-in-the-Middle Attack

---

## 1. Simple Definition
The **Diffie-Hellman Key Exchange Algorithm**, invented by **Whitfield Diffie and Martin Hellman in 1976**, was the **first published Public Key algorithm**.

- **Important Exam Note**: Diffie-Hellman is **NOT an encryption algorithm** for sending text messages directly; instead, it is a **Key Agreement Protocol** that allows two users (Alice and Bob) who have never met before to establish a **shared secret session key ($K$)** over an insecure public network.
- Its security relies on the hardness of the **Discrete Logarithm Problem (DLP)**: computing $Y = \alpha^X \bmod q$ is easy, but finding $X$ given $Y, \alpha, q$ is computationally infeasible for large primes.

---

## 2. Easy Real-Life Analogy to Remember (Paint Mixing Analogy)
1. Alice and Bob publicly agree on a **Common Yellow Paint** ($q, \alpha$).
2. Alice picks a **Secret Red Paint** ($X_A$) and Bob picks a **Secret Blue Paint** ($X_B$).
3. Alice mixes Yellow + Red = **Orange** ($Y_A$) and sends it publicly to Bob.
4. Bob mixes Yellow + Blue = **Green** ($Y_B$) and sends it publicly to Alice.
5. Alice adds her **Secret Red** to Bob's Green $\implies$ **Brown Shared Paint ($K$)**.
6. Bob adds his **Secret Blue** to Alice's Orange $\implies$ **Exact Same Brown Shared Paint ($K$)**!
- An eavesdropper sees Yellow, Orange, and Green on the wire, but **cannot un-mix paint** to find the secret Red or Blue!

---

## 3. Diagram of Diffie-Hellman Key Exchange

```
             PUBLIC GLOBAL PARAMETERS (Known to Everyone):
        Prime Number (q)   and   Primitive Root of q (alpha)

  USER A (ALICE)                                        USER B (BOB)
+-----------------------------------+                 +-----------------------------------+
| 1. Choose Private Key: X_A < q    |                 | 1. Choose Private Key: X_B < q    |
|    (Kept Secret)                  |                 |    (Kept Secret)                  |
|                                   |                 |                                   |
| 2. Calculate Public Key Y_A:      |                 | 2. Calculate Public Key Y_B:      |
|    Y_A = (alpha ^ X_A) mod q      |                 |    Y_B = (alpha ^ X_B) mod q      |
|                                   |                 |                                   |
|        Send Public Key Y_A        | --------------> |                                   |
|                                   | <-------------- |        Send Public Key Y_B        |
|                                   |                 |                                   |
| 3. Compute Shared Secret Key K:   |                 | 3. Compute Shared Secret Key K:   |
|    K = (Y_B ^ X_A) mod q          |                 |    K = (Y_A ^ X_B) mod q          |
+-----------------------------------+                 +-----------------------------------+
                 \                                       /
                  \---> BOTH GET THE EXACT SAME KEY <----/
                        K = alpha^(X_A * X_B) mod q
```

---

## 4. Step-by-Step Diffie-Hellman Algorithm

1. **Step 1 (Global Public Elements)**:
   - Choose a large prime number **$q$**.
   - Choose an integer **$\alpha$** that is a **primitive root** of $q$ (where $\alpha < q$).
   - Both $q$ and $\alpha$ are publicly known.
2. **Step 2 (User A Key Generation)**:
   - User A selects a random secret integer **$X_A < q$** as their **Private Key**.
   - User A computes their **Public Key $Y_A$**:
     $$Y_A = \alpha^{X_A} \bmod q$$
3. **Step 3 (User B Key Generation)**:
   - User B selects a random secret integer **$X_B < q$** as their **Private Key**.
   - User B computes their **Public Key $Y_B$**:
     $$Y_B = \alpha^{X_B} \bmod q$$
4. **Step 4 (Exchange of Public Keys)**:
   - User A sends $Y_A$ to User B over the public channel.
   - User B sends $Y_B$ to User A over the public channel.
5. **Step 5 (Calculation of Shared Secret Key $K$)**:
   - **User A computes**:
     $$K = (Y_B)^{X_A} \bmod q$$
   - **User B computes**:
     $$K = (Y_A)^{X_B} \bmod q$$
   - **Mathematical Proof that both keys are equal**:
     $$(Y_B)^{X_A} \bmod q = (\alpha^{X_B} \bmod q)^{X_A} \bmod q = \alpha^{X_B \cdot X_A} \bmod q = (\alpha^{X_A} \bmod q)^{X_B} \bmod q = (Y_A)^{X_B} \bmod q$$

---

## 5. Solved University Exam Numerical (Asked in RGPV April 2024 Q.2b)

> **Question**: Find the shared secret key if the following values are given:
> - Prime number $q = 11$
> - Primitive root $\alpha = 2$
> - Public Key of A: $Y_A = 9$
> - Public Key of B: $Y_B = 3$

### Step-by-Step Solution:

1. **Find Private Key of A ($X_A$)**:
   We know that:
   $$Y_A = \alpha^{X_A} \bmod q \implies 9 = 2^{X_A} \bmod 11$$
   Let us test powers of $2 \bmod 11$:
   - $2^1 \bmod 11 = 2$
   - $2^2 \bmod 11 = 4$
   - $2^3 \bmod 11 = 8$
   - $2^4 \bmod 11 = 16 \bmod 11 = 5$
   - $2^5 \bmod 11 = 32 \bmod 11 = 10$
   - $2^6 \bmod 11 = 64 \bmod 11 = \mathbf{9}$
   Therefore, **Private Key of A is $X_A = 6$**.

2. **Find Private Key of B ($X_B$)**:
   We know that:
   $$Y_B = \alpha^{X_B} \bmod q \implies 3 = 2^{X_B} \bmod 11$$
   Continuing powers of $2 \bmod 11$:
   - $2^7 \bmod 11 = 128 \bmod 11 = 7$
   - $2^8 \bmod 11 = 256 \bmod 11 = \mathbf{3}$
   Therefore, **Private Key of B is $X_B = 8$**.

3. **Calculate Shared Secret Key $K$ at User A**:
   $$K = (Y_B)^{X_A} \bmod q = 3^6 \bmod 11 = 729 \bmod 11 = \mathbf{3}$$
   *(since $11 \times 66 = 726$, and $729 - 726 = 3$)*

4. **Verify Shared Secret Key $K$ at User B**:
   $$K = (Y_A)^{X_B} \bmod q = 9^8 \bmod 11 = (9^2)^4 \bmod 11 = (81 \bmod 11)^4 \bmod 11 = 4^4 \bmod 11 = 256 \bmod 11 = \mathbf{3}$$

**Answer**: Private keys are $X_A = 6, X_B = 8$, and the **Shared Secret Key is $K = 3$**.

---

## 6. C++ / Java Program for Diffie-Hellman (Asked in RGPV 2024 Q.2b)

```cpp
#include <iostream>
using namespace std;

// Function to calculate (base^exp) % mod
long long powerMod(long long base, long long exp, long long mod) {
    long long res = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1) res = (res * base) % mod;
        exp = exp / 2;
        base = (base * base) % mod;
    }
    return res;
}

int main() {
    long long q = 11;     // Prime number
    long long alpha = 2;  // Primitive root
    long long XA = 6;     // Private key of A
    long long XB = 8;     // Private key of B

    // Compute Public Keys
    long long YA = powerMod(alpha, XA, q); // YA = 9
    long long YB = powerMod(alpha, XB, q); // YB = 3

    // Compute Shared Secret Keys
    long long KA = powerMod(YB, XA, q);    // KA = 3
    long long KB = powerMod(YA, XB, q);    // KB = 3

    cout << "Public Key of A (YA): " << YA << endl;
    cout << "Public Key of B (YB): " << YB << endl;
    cout << "Shared Key computed by A: " << KA << endl;
    cout << "Shared Key computed by B: " << KB << endl;
    return 0;
}
```

---

## 7. Man-in-the-Middle (MITM) Attack on Diffie-Hellman

### Why Diffie-Hellman Is Vulnerable
Basic Diffie-Hellman **does NOT authenticate** the identity of the participants. Neither Alice nor Bob knows for sure whether the public key they received actually came from the other person or from an attacker (**Darth**) sitting in the middle!

### Diagram of Man-in-the-Middle Attack

```
  ALICE (User A)                    DARTH (Attacker)                     BOB (User B)
+----------------+              +----------------------+              +----------------+
| Private: X_A   |              | Chooses 2 secrets:   |              | Private: X_B   |
| Public:  Y_A   |              | X_D1 and X_D2        |              | Public:  Y_B   |
+----------------+              +----------------------+              +----------------+
        |                                  |                                  |
        | ------ 1. Sends Y_A -----------> | (Intercepts Y_A!)                |
        |                                  | ------ 2. Sends Y_D1 ----------> |
        |                                  | <----- 3. Sends Y_B ------------ |
        | <----- 4. Sends Y_D2 ----------- | (Intercepts Y_B!)                |
        |                                  |                                  |
+----------------+              +----------------------+              +----------------+
| Computes K1:   |              | Computes TWO Keys:   |              | Computes K2:   |
| K1=(Y_D2)^X_A  | <==========> | K1 = (Y_A)^X_D2      |              | K2=(Y_D1)^X_B  |
|                |  Shares K1   | K2 = (Y_B)^X_D1      | <==========> |                |
+----------------+              +----------------------+  Shares K2   +----------------+
```

### How the MITM Attack Works (Step-by-Step)
1. **Darth Prepares**: Attacker Darth generates two private keys $X_{D1}, X_{D2}$ and their corresponding public keys $Y_{D1}, Y_{D2}$.
2. **Interception 1**: Alice sends her public key $Y_A$ to Bob. Darth intercepts $Y_A$ and sends his own fake key $Y_{D1}$ to Bob instead.
3. **Interception 2**: Bob sends his public key $Y_B$ to Alice. Darth intercepts $Y_B$ and sends his fake key $Y_{D2}$ to Alice.
4. **Two Separate Shared Keys Formed**:
   - Alice and Darth share key **$K_1 = (Y_{D2})^{X_A} \bmod q = (Y_A)^{X_{D2}} \bmod q$**.
   - Bob and Darth share key **$K_2 = (Y_{D1})^{X_B} \bmod q = (Y_B)^{X_{D1}} \bmod q$**.
5. **Result**: When Alice sends encrypted data using $K_1$, Darth decrypts it, reads/modifies it, re-encrypts it using $K_2$, and forwards it to Bob!

### How to Prevent MITM Attack
- **Authenticated Diffie-Hellman**: Sign the public keys $Y_A$ and $Y_B$ using **Digital Signatures (RSA/DSA)** and verify them using **Digital Certificates (CA)**.

---

## 8. Advantages, Disadvantages & Applications
- **Advantages**:
  1. No prior shared secret is required to establish a secure symmetric key.
  2. Provides **Perfect Forward Secrecy (PFS)** when ephemeral keys (DHE/ECDHE) are generated fresh for every session.
- **Disadvantages**:
  1. Vulnerable to **Man-in-the-Middle (MITM)** attacks if used without authentication.
  2. Cannot be used directly to encrypt messages or create digital signatures.
- **Applications**:
  1. **TLS 1.3 (HTTPS)**: Uses Ephemeral Diffie-Hellman (DHE / ECDHE) for every website connection.
  2. **IPsec VPNs (IKE Protocol)**: Uses Diffie-Hellman to negotiate VPN session keys.
  3. **WhatsApp / Signal End-to-End Encryption**: Uses Extended Triple Diffie-Hellman (X3DH).