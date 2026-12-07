# PYQ 5: Explain in Detail About Diffie-Hellman Key Exchange With an Example

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2023 (Q.3b)** & **April 2022 (Q.3b)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Diffie-Hellman Key Exchange
The **Diffie-Hellman Key Exchange Algorithm**, published by **Whitfield Diffie and Martin Hellman in 1976**, is a foundational asymmetric key agreement protocol.
- It allows two users (Alice and Bob) who have no prior contact to securely agree upon a **shared secret symmetric key ($K$)** over an untrusted public network.
- Once the shared key $K$ is established, both parties use it with a fast symmetric cipher (such as DES or AES) to encrypt their actual communication.
- Its security relies on the **Discrete Logarithm Problem (DLP)**: calculating $Y = \alpha^X \bmod q$ is easy, but finding $X$ from $Y, \alpha, q$ is computationally infeasible for large primes.

---

### 2. Architectural Diagram of Diffie-Hellman Key Exchange

```
             PUBLIC GLOBAL PARAMETERS (Known to Everyone):
        Prime Number (q)   and   Primitive Root of q (alpha)

  USER A (ALICE)                                        USER B (BOB)
+-----------------------------------+                 +-----------------------------------+
| 1. Select Secret Private Key:     |                 | 1. Select Secret Private Key:     |
|    X_A < q                        |                 |    X_B < q                        |
|                                   |                 |                                   |
| 2. Compute Public Key Y_A:        |                 | 2. Compute Public Key Y_B:        |
|    Y_A = (alpha ^ X_A) mod q      |                 |    Y_B = (alpha ^ X_B) mod q      |
|                                   |                 |                                   |
|        Send Public Key Y_A        | --------------> |                                   |
|                                   | <-------------- |        Send Public Key Y_B        |
|                                   |                 |                                   |
| 3. Compute Shared Secret Key K:   |                 | 3. Compute Shared Secret Key K:   |
|    K = (Y_B ^ X_A) mod q          |                 |    K = (Y_A ^ X_B) mod q          |
+-----------------------------------+                 +-----------------------------------+
                 \                                       /
                  \---> BOTH OBTAIN IDENTICAL KEY K <----/
                        K = alpha^(X_A * X_B) mod q
```

---

### 3. Step-by-Step Algorithm

1. **Step 1 (Public Parameter Selection)**:
   - Two global numbers are publicly agreed upon: a large prime number **$q$** and an integer **$\alpha$** which is a **primitive root** of $q$ ($\alpha < q$).
2. **Step 2 (User A Key Generation)**:
   - User A chooses a secret random integer **$X_A < q$** as her **Private Key**.
   - User A calculates her **Public Key $Y_A$**:
     $$Y_A = \alpha^{X_A} \bmod q$$
3. **Step 3 (User B Key Generation)**:
   - User B chooses a secret random integer **$X_B < q$** as his **Private Key**.
   - User B calculates his **Public Key $Y_B$**:
     $$Y_B = \alpha^{X_B} \bmod q$$
4. **Step 4 (Public Key Exchange)**:
   - User A sends $Y_A$ to User B, and User B sends $Y_B$ to User A over the open communication channel.
5. **Step 5 (Shared Secret Key Calculation)**:
   - User A computes:
     $$K = (Y_B)^{X_A} \bmod q$$
   - User B computes:
     $$K = (Y_A)^{X_B} \bmod q$$
   - **Proof of Equality**:
     $$(Y_B)^{X_A} \bmod q = (\alpha^{X_B} \bmod q)^{X_A} \bmod q = \alpha^{X_A \cdot X_B} \bmod q = (\alpha^{X_A} \bmod q)^{X_B} \bmod q = (Y_A)^{X_B} \bmod q$$

---

### 4. Complete Solved Numerical Example (Easy Numbers to Remember for Exam)

Let us take a simple numerical example with:
- **Prime number**: $q = 23$
- **Primitive root**: $\alpha = 5$

1. **User A (Alice) chooses Private Key $X_A = 6$**:
   - Alice computes her Public Key $Y_A$:
     $$Y_A = \alpha^{X_A} \bmod q = 5^6 \bmod 23 = 15625 \bmod 23 = \mathbf{8}$$
     *(since $23 \times 679 = 15617$, and $15625 - 15617 = 8$)*
2. **User B (Bob) chooses Private Key $X_B = 15$**:
   - Bob computes his Public Key $Y_B$:
     $$Y_B = \alpha^{X_B} \bmod q = 5^{15} \bmod 23 = \mathbf{19}$$
3. **Exchange of Public Keys**:
   - Alice sends **$Y_A = 8$** to Bob.
   - Bob sends **$Y_B = 19$** to Alice.
4. **Calculation of Shared Secret Key $K$**:
   - **Alice calculates**:
     $$K = (Y_B)^{X_A} \bmod q = 19^6 \bmod 23 = (-4)^6 \bmod 23 = 4096 \bmod 23 = \mathbf{2}$$
     *(since $23 \times 178 = 4094$, and $4096 - 4094 = 2$)*
   - **Bob calculates**:
     $$K = (Y_A)^{X_B} \bmod q = 8^{15} \bmod 23 = \mathbf{2}$$
- **Result**: Both Alice and Bob independently arrive at the exact same **Shared Secret Key $K = 2$**!

---

### 5. Vulnerability: Man-in-the-Middle (MITM) Attack
- Because basic Diffie-Hellman does not authenticate $Y_A$ and $Y_B$, an active attacker **Darth** can intercept $Y_A$ and $Y_B$, substitute his own public keys $Y_{D1}$ and $Y_{D2}$, and establish two separate keys ($K_1$ with Alice and $K_2$ with Bob).
- **Solution**: Authenticate public keys using **Digital Signatures** and **Digital Certificates**.

---

### 6. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Eliminates the need for pre-shared keys or physical key couriers.
  2. Ephemeral Diffie-Hellman (DHE) provides **Perfect Forward Secrecy (PFS)**.
- **Disadvantages**:
  1. Vulnerable to Man-in-the-Middle (MITM) attack without authentication.
  2. Computationally heavy modular exponentiation.
- **Applications**:
  1. **HTTPS (TLS 1.2 / TLS 1.3)** session key negotiation.
  2. **IPsec VPNs (Internet Key Exchange - IKE)**.
  3. **SSH** and **Signal / WhatsApp** end-to-end encryption.