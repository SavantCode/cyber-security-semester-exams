# PYQ 4: What Do You Mean by Digital Signature? Explain All Steps Included in DSS

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2023 (Q.3a)** & **April 2022 (Q.4a)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Meaning & Definition of Digital Signature
A **Digital Signature** is an asymmetric cryptographic mechanism that binds a person's digital identity to the contents of an electronic message or document.
- In a Digital Signature scheme:
  - The **Sender signs** the message digest using the **Sender's Private Key ($PR_a$)**.
  - Any **Receiver verifies** the signature using the **Sender's Public Key ($PU_a$)**.
- **Three Core Goals of a Digital Signature**:
  1. **Message Authentication**: Confirms the identity of the sender.
  2. **Data Integrity**: Confirms that not a single bit of the document was changed in transit.
  3. **Non-Repudiation**: Prevents the sender from denying later that they signed the message.

---

### 2. General Working Diagram of a Digital Signature

```
  SENDER (SIGNING)                                      RECEIVER (VERIFYING)
+-------------------+                                 +-------------------+
|    Message (M)    | ------------------------------> |    Message (M)    |
+-------------------+                                 +-------------------+
          |                                                     |
          v                                                     v
+-------------------+                                 +-------------------+
| Hash Function H() |                                 | Hash Function H() |
+-------------------+                                 +-------------------+
          |                                                     |
          v                                                     v
     Digest (h)                                            Digest (h')
          |                                                     |
          v                                                     |
+-------------------+                                           |
| Sign with Sender  |                                           |
| Private Key (PRa) |                                           |
+-------------------+                                           |
          |                                                     v
          v                 Digital Signature         +-------------------+
   [ Signature S ] ---------------------------------> | Verify with Public|
                                                      | Key (PUa) -> (h)  |
                                                      +-------------------+
                                                                |
                                                                v
                                                       Compare (h == h')
```

---

### 3. Digital Signature Standard (DSS) & All Its Steps

The **Digital Signature Standard (DSS)** (NIST FIPS 186) uses the **Digital Signature Algorithm (DSA)** along with the **SHA Hash Function**. It consists of **4 main steps**:

#### Step 1: Selection of Global Public-Key Parameters $(p, q, g)$
These three numbers are public and shared by a group of users:
1. **Prime Modulus $p$**: A prime number of $L$ bits (where $512 \le L \le 1024$ bits and $L$ is divisible by 64; modern versions support 2048/3072 bits).
2. **Prime Divisor $q$**: A **160-bit prime number** that divides $(p - 1)$ evenly.
3. **Generator $g$**: Computed as:
   $$g = h^{(p-1)/q} \bmod p$$
   where $h$ is any integer with $1 < h < (p - 1)$ such that $g > 1$.

---

#### Step 2: Generation of User's Private and Public Keys $(x, y)$
Each user creates a long-term key pair:
1. **Private Key ($x$)**: Chosen randomly and kept strictly secret such that:
   $$0 < x < q$$
2. **Public Key ($y$)**: Computed and published openly:
   $$y = g^x \bmod p$$

---

#### Step 3: Signature Generation (Creating Signature $(r, s)$)
To sign a message $M$, the sender calculates two 160-bit numbers **$r$** and **$s$**:
1. Choose a **secret per-message random integer $k$** such that **$0 < k < q$**.
2. Compute **$r$** (which depends only on $k$ and global parameters, so it can be pre-computed):
   $$r = (g^k \bmod p) \bmod q$$
3. Compute the message hash **$H(M)$** using SHA-1 (160 bits).
4. Compute **$s$**:
   $$s = \left[ k^{-1} \cdot (H(M) + x \cdot r) \right] \bmod q$$
   *(where $k^{-1}$ is the modular inverse of $k$ modulo $q$, i.e., $k \cdot k^{-1} \equiv 1 \pmod{q}$)*.
5. **Output**: Send message $M$ together with the signature pair **$(r, s)$**.

---

#### Step 4: Signature Verification (Checking if $v = r'$)
The receiver gets $M'$ and $(r', s')$, checks that $0 < r' < q$ and $0 < s' < q$, and computes:
1. $$w = (s')^{-1} \bmod q$$
2. $$u_1 = \left[ H(M') \cdot w \right] \bmod q$$
3. $$u_2 = (r' \cdot w) \bmod q$$
4. $$v = \left[ \left( g^{u_1} \cdot y^{u_2} \right) \bmod p \right] \bmod q$$
5. **Verification Test**:
   $$\text{If } \mathbf{v = r'}, \text{ the signature is VALID! Otherwise, reject it.}$$

---

### 4. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Small 320-bit signature size ($r$ is 160 bits + $s$ is 160 bits) saves bandwidth.
  2. Pre-computation of $r = (g^k \bmod p) \bmod q$ makes signing very fast.
- **Disadvantages**:
  1. Verification requires two modular exponentiations ($g^{u_1} y^{u_2} \bmod p$), making verification slower than RSA.
  2. Reusing $k$ even once exposes the private key $x$.
- **Applications**:
  1. Digital certificates, e-Governance portals, legal contracts, and software package signing.