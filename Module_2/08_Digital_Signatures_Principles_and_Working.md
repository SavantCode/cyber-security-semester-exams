# Topic 8: Digital Signatures — Principles, Working & Types

---

## 1. Simple Definition
A **Digital Signature** is a mathematical scheme based on **Public Key Cryptography** and **Cryptographic Hash Functions** used to verify the **authenticity (origin)**, **data integrity**, and **non-repudiation** of a digital message or document.

- It is the electronic equivalent of a handwritten signature or stamped seal, but it is **much more secure** because a digital signature changes for every single document and cannot be copied-and-pasted onto another file.
- **Golden Rule to Memorize**:
  - **Signing** is done using the **Sender's PRIVATE Key ($PR_a$)**.
  - **Verification** is done using the **Sender's PUBLIC Key ($PU_a$)**.

---

## 2. Neat Block Diagram of Digital Signature Creation & Verification

```
  SENDER SIDE (ALICE SIGNS)                          RECEIVER SIDE (BOB VERIFIES)
+---------------------------+                      +---------------------------+
|   Original Message (M)    | -------------------> |   Received Message (M)    |
+---------------------------+                      +---------------------------+
              |                                                  |
              v                                                  v
+---------------------------+                      +---------------------------+
|   Hash Function H(M)      |                      |   Hash Function H(M)      |
|   (e.g., SHA-256)         |                      |   (e.g., SHA-256)         |
+---------------------------+                      +---------------------------+
              |                                                  |
              v                                                  v
      Message Digest (h)                               Computed Digest (h')
              |                                                  |
              v                                                  |
+---------------------------+                                    |
|   Sign (Encrypt Digest)   | <-- Alice's                        |
|   Using Alice's PRIVATE   |     Private Key                    |
|   Key (PR_a)              |     (PR_a)                         |
+---------------------------+                                    |
              |                                                  |
              v                                                  v
+---------------------------+     Sent over Net    +---------------------------+
|  Digital Signature (Sig)  | -------------------> |  Verify (Decrypt Sig)     | <-- Alice's
+---------------------------+                      |  Using Alice's PUBLIC     |     Public Key
                                                   |  Key (PU_a) -> Gets (h)   |     (PU_a)
                                                   +---------------------------+
                                                                 |
                                                                 v
                                                   +---------------------------+
                                                   |   Compare: Is h == h' ?   |
                                                   |   YES -> Valid Signature! |
                                                   |   NO  -> Forged/Tampered! |
                                                   +---------------------------+
```

---

## 3. Why Do We Hash the Message First Instead of Signing the Whole Message?
1. **Efficiency & Speed**: Public-key encryption (RSA) is very slow on large files. Hashing a 50 MB PDF into a tiny 256-bit digest and signing only those 256 bits takes **less than 1 millisecond**.
2. **Fixed Block Size**: Public-key algorithms require inputs smaller than modulus $n$. A hash function compresses any file size into a small fixed-size number.
3. **Integrity Protection**: If even a single comma in the 50 MB PDF is altered, the hash $h'$ changes completely and verification immediately fails.

---

## 4. Security Services Provided by Digital Signatures
1. **Source Authentication**: Proves that the message genuinely came from Alice, because only Alice possesses her Private Key $PR_a$.
2. **Data Integrity**: Proves that the message was not modified in transit ($h = h'$).
3. **Non-Repudiation**: Alice **cannot deny** later in court that she signed and sent the message, because nobody else (not even Bob!) has Alice's Private Key $PR_a$ to create that signature.
*(Note: A basic Digital Signature does **NOT** provide Confidentiality/Secrecy unless the message is also encrypted with the receiver's Public Key).*

---

## 5. Categories of Digital Signatures

### A. Direct Digital Signature
- Involves **only the two communicating parties** (Sender Alice and Receiver Bob).
- Assumes Bob already knows Alice's authentic Public Key $PU_a$.
- **Weakness**: If Alice later claims *"My private key was stolen yesterday before this contract was signed!"*, there is no trusted third party to verify the exact timestamp.

### B. Arbitrated Digital Signature
- Introduces a **Trusted Third Party (Arbiter $T$)** between Sender Alice and Receiver Bob.
- Every signed message from Alice first goes to Arbiter $T$, who verifies its origin, attaches a trusted **Timestamp**, and forwards it to Bob.
- Prevents Alice from falsely claiming her private key was compromised earlier.

---

## 6. Comparison: Handwritten Signature vs. Digital Signature

| Feature | Handwritten Signature | Digital Signature |
| :--- | :--- | :--- |
| **Binding to Document** | Physically part of the paper; same signature on every page | Mathematically bound to message bits; **different for every document** |
| **Creation Method** | Written by hand with a pen | Computed using Hash Function + Sender's Private Key |
| **Verification Method** | Visual comparison by human eye (error-prone) | Mathematical verification using Sender's Public Key (100% accurate) |
| **Forgery / Copying** | Can be scanned, traced, or forged | Impossible to copy to another document because hash changes |

---

## 7. Advantages, Disadvantages & Applications
- **Advantages**:
  1. Provides legally recognized **Non-Repudiation** (under the Indian IT Act 2000).
  2. Detects any unauthorized modification to the signed document.
  3. Eliminates paper handling and courier delays.
- **Disadvantages**:
  1. Requires a **Public Key Infrastructure (PKI)** and Certificate Authority (CA) to distribute and verify public keys.
  2. If the user's Private Key is stolen (e.g., from an unsecured USB token), an attacker can forge signatures until the certificate is revoked.
- **Applications**:
  1. **Income Tax e-Filing, MCA Corporate Filings, and e-Tendering**.
  2. **Software Code Signing** (Windows Drivers, Android APK signing, Apple App Store).
  3. **Cryptocurrency Transactions** (authorizing Bitcoin/Ethereum transfers).