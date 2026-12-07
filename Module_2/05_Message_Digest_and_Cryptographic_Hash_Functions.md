# Topic 5: Message Digest & Cryptographic Hash Functions (With Birthday Attack)

---

## 1. Simple Definition
A **Cryptographic Hash Function $H(M)$** is a mathematical algorithm that takes an input message **$M$ of arbitrary (any) length** and compresses it into a **fixed-length bit string** called a **Message Digest**, **Hash Value**, or **Digital Fingerprint**.

$$h = H(M)$$

### Easy Real-Life Analogy to Remember
Think of a **Human Thumbprint**:
- A human body has trillions of cells (Variable-length huge input $M$), while a thumbprint is a tiny fixed-size pattern (Fixed-length Message Digest $h$).
- Looking at a person, you can easily take their thumbprint (**One-Way**), but looking only at a thumbprint, you cannot reconstruct the entire human body (**Irreversible**)!
- No two people have the exact same thumbprint (**Collision Resistant**).

---

## 2. Neat Block Diagram of a Cryptographic Hash Function

```
+--------------------------------------------+
|   Arbitrary-Length Input Message (M)       |
|   (Could be 1 word or a 10 GB movie file)  |
+--------------------------------------------+
                      |
                      v
        +---------------------------+
        | Cryptographic Hash        |
        | Function  h = H(M)        |
        | (e.g., MD5, SHA-1, SHA256)|
        +---------------------------+
                      |
                      v
+--------------------------------------------+
|   Fixed-Length Message Digest (h)          |
|   (e.g., 128 bits in MD5, 160 bits in SHA1)|
+--------------------------------------------+
```

---

## 3. Six Essential Security Properties of a Cryptographic Hash Function (Asked in 2018 Q.3b)

For a hash function $H$ to be cryptographically secure, it must satisfy these **6 properties**:

| # | Property Name | Mathematical Meaning | Simple Explanation |
| :--- | :--- | :--- | :--- |
| **1** | **Variable Input Size** | $M$ can be of any size | Can hash a 1-byte password or a 50 GB ISO file. |
| **2** | **Fixed Output Size** | $H(M)$ has fixed length $n$ bits | Output is always the exact same length (e.g., 160 bits for SHA-1, 256 bits for SHA-256). |
| **3** | **Efficiency** | Easy to compute $H(M)$ | Computing the digest for any given message $M$ is very fast in software/hardware. |
| **4** | **Pre-Image Resistance (One-Way Property)** | Given $h$, infeasible to find $M$ such that $H(M) = h$ | You **cannot reverse** a hash digest back to the original plaintext message. |
| **5** | **Second Pre-Image Resistance (Weak Collision Resistance)** | Given $M_1$, infeasible to find $M_2 \neq M_1$ with $H(M_1) = H(M_2)$ | If an attacker has a valid document $M_1$, they cannot forge a fraudulent substitute $M_2$ that gives the same hash. |
| **6** | **Strong Collision Resistance** | Infeasible to find **any pair** $(M_1, M_2)$ such that $H(M_1) = H(M_2)$ | It is impossible to find *any* two different messages anywhere that produce the same hash digest. |

---

## 4. How Message Digest Verifies Message Integrity (Diagram)

```
  SENDER (ALICE)                                               RECEIVER (BOB)
+-----------------+                                          +-----------------+
|   Message (M)   | ---------------------------------------> |   Message (M')  |
+-----------------+                                          +-----------------+
         |                                                            |
         v                                                            v
+-----------------+                                          +-----------------+
| Hash Function H |                                          | Hash Function H |
+-----------------+                                          +-----------------+
         |                                                            |
         v                                                            v
+-----------------+      Sent securely / signed              +-----------------+
|   Digest (h)    | ---------------------------------------> |   Digest (h')   |
+-----------------+                                          +-----------------+
                                                                      |
                                                             +-----------------+
                                                             | Compare h == h' |
                                                             | Match? Intact!  |
                                                             +-----------------+
```

---

## 5. Birthday Attack on Hash Functions (Very Important Concept)

### What Is the Birthday Paradox?
- In probability theory, how many random people do you need in a room so there is at least a **50% chance** that two people share the **same birthday**?
- Intuitively people guess $365 / 2 = 183$, but mathematically the answer is **only 23 people** ($\approx \sqrt{365}$)!

### How Birthday Attack Works on Hash Functions
- Suppose a hash function produces an **$m$-bit Message Digest** (so there are $2^m$ possible digests).
- To break **Pre-Image Resistance** (finding a match for one specific digest), an attacker needs **$2^{m}$ operations**.
- However, to break **Strong Collision Resistance** (finding *any* two messages $M_1 \neq M_2$ with $H(M_1) = H(M_2)$), the Birthday Paradox states the attacker only needs:
  $$\text{Number of Hash Operations} \approx \sqrt{2^m} = \mathbf{2^{m/2}}$$
- **Exam Example**:
  - For a **64-bit hash**, an attacker only needs $2^{64/2} = 2^{32} \approx 4 \text{ billion}$ tries (solvable in seconds on a laptop!).
  - For **MD5 (128-bit hash)**, collision requires only $2^{64}$ tries (broken!).
  - That is why modern hashes like **SHA-256** use **256 bits** (requiring $2^{128}$ operations, which is completely safe).

### Step-by-Step Fraud Scenario Using Birthday Attack
1. Attacker Mallory prepares a **legitimate contract $M_{\text{good}}$** (paying ₹1,000) and a **fraudulent contract $M_{\text{bad}}$** (paying ₹10,000,000).
2. Mallory generates **$2^{m/2}$ invisible variations** of $M_{\text{good}}$ (by adding spaces/tabs/newlines) and hashes all of them.
3. Mallory generates **$2^{m/2}$ invisible variations** of $M_{\text{bad}}$ and hashes all of them.
4. By the Birthday Paradox, Mallory finds one version of $M_{\text{good}}$ and one version of $M_{\text{bad}}$ that produce the **exact same hash**:
   $$H(M_{\text{good}}) = H(M_{\text{bad}})$$
5. Mallory gets Alice to digitally sign $M_{\text{good}}$, and later attaches Alice's signature to $M_{\text{bad}}$!

---

## 6. Message Authentication Code (MAC) & HMAC
- **Difference between Hash and MAC**:
  - **Hash Function $h = H(M)$**: Uses **NO secret key**. Anyone can recompute the hash.
  - **MAC $tag = C_K(M)$**: Uses a **shared Secret Key $K$** along with the message. Only someone who possesses key $K$ can compute or verify the MAC tag!
- **HMAC (Hash-based MAC)**: Combines a cryptographic hash function (like SHA-256) with a secret key $K$.

---

## 7. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Extremely fast computation compared to public-key encryption.
  2. Avalanche effect ensures changing even **1 bit** of the file flips **$\approx 50\%$ of the digest bits**.
- **Disadvantages**:
  1. An unkeyed hash sent in plaintext along with the message can be replaced by an active attacker unless encrypted, signed, or keyed (HMAC).
  2. Older algorithms (MD5, SHA-1) are vulnerable to collision attacks.
- **Applications**:
  1. **Password Storage**: Databases store `SHA256(password + salt)` instead of plaintext passwords.
  2. **Digital Signatures**: Hashing a huge document before signing the small digest with RSA/DSA.
  3. **Software & File Integrity Verification**: Checking SHA-256 checksums when downloading Linux ISOs.
  4. **Blockchain & Git Commits**: Every Bitcoin block and Git commit is identified by its cryptographic hash.