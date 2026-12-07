# PYQ 4: What Is Asymmetric Authentication? How Can Asymmetric (Public Key) Cryptography Be Used for Authentication?

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exams**:
- **April 2023 — Q.5 (a) [7 Marks]**: *What is asymmetric authentication? How can asymmetric encryption be used for authentication?*
- **April 2018 — Q.5 (a) [7 Marks]**: *What is the significance of authentication in the era of IT? How authentication can be achieved in public key cryptography?*

---

## Complete Exam Answer

### 1. Significance of Authentication in the Era of IT
In modern Information Technology—where banking, e-commerce, cloud computing, and government services run over untrusted public networks—**Authentication is the first line of defense**:
1. **Prevents Impersonation (Masquerade Attacks)**: Ensures a hacker cannot log in pretending to be a legitimate bank customer or administrator.
2. **Protects Data Integrity & Origin**: Ensures received commands or financial transactions genuinely came from the claimed sender.
3. **Enables Access Control & Audit Accountability**: Authorization rules and audit logs only work after a user's identity is cryptographically verified.

---

### 2. Definition of Asymmetric Authentication
> **Asymmetric Authentication** (or **Public Key Authentication**) is an authentication mechanism based on **Public Key Cryptography** in which every user possesses a **Private Key ($PR_A$)** kept strictly secret and a **Public Key ($PU_A$)** shared openly. A claimant proves its identity by performing a mathematical operation with its secret **Private Key ($PR_A$)**, which any verifier validates using the claimant's **Public Key ($PU_A$)**.

---

### 3. Two Methods of Achieving Authentication Using Asymmetric Cryptography

*(Draw both diagrams below in the exam)*

#### Method 1: Digital Signature Challenge-Response (Signing a Random Nonce with $PR_A$)
In this method, the verifier sends a fresh random challenge nonce $R_B$, and the claimant **encrypts (signs)** it using her **Private Key ($PR_A$)**:

```
  CLAIMANT ALICE (Holds Secret PR_A)                         VERIFIER BOB (Knows Public PU_A)
+------------------------------------+                     +------------------------------------+
|                                    | <-- 1. Nonce R_B -- | 1. Generates random Challenge R_B  |
| 2. Signs R_B with Private Key PR_A:|                     |                                    |
|    S = E(PR_A, R_B)                | --- 2. Sends S ---> | 3. Decrypts S with Public Key PU_A:|
+------------------------------------+                     |    R'_B = D(PU_A, S)               |
                                                           |    If R'_B == R_B -> Valid Alice!  |
                                                           +------------------------------------+
```

- **Step 1**: Verifier Bob generates a fresh random number (**Nonce $R_B$**) and sends it to Claimant Alice.
- **Step 2**: Alice encrypts (signs) the nonce using **Alice's Private Key ($PR_A$)**:
  $$S = E(PR_A, R_B)$$
- **Step 3**: Bob decrypts $S$ using **Alice's Public Key ($PU_A$)**:
  $$R'_B = D(PU_A, S)$$
- **Step 4**: Since only Alice possesses $PR_A$, if $R'_B == R_B$, Bob is 100% certain he is communicating with Alice!

---

#### Method 2: Encrypted Challenge-Response (Decrypting a Challenge with $PR_A$)
In this method, the verifier **encrypts** the random challenge nonce using the claimant's **Public Key ($PU_A$)**, and asks the claimant to **decrypt** it:

```
  CLAIMANT ALICE (Holds Secret PR_A)                         VERIFIER BOB (Knows Public PU_A)
+------------------------------------+                     +------------------------------------+
|                                    | <-- 1. Sends C ---- | 1. Picks random Nonce R_B and      |
| 2. Decrypts C with Private Key PR_A|    C = E(PU_A, R_B) |    encrypts with Alice's Public    |
|    R_B = D(PR_A, C)                |                     |    Key: C = E(PU_A, R_B)           |
| 3. Returns decrypted R_B           | --- 2. Sends R_B -> | 4. Compares returned R_B with      |
+------------------------------------+                     |    original R_B -> Valid Alice!    |
                                                           +------------------------------------+
```

- **Step 1**: Verifier Bob generates a secret random Nonce $R_B$, encrypts it with **Alice's Public Key ($PU_A$)**, and sends $C = E(PU_A, R_B)$ to Alice.
- **Step 2**: Alice decrypts $C$ using **Alice's Private Key ($PR_A$)** to recover $R_B = D(PR_A, C)$ and sends $R_B$ back to Bob.
- **Step 3**: Because only the holder of $PR_A$ can decrypt $C$, returning the exact $R_B$ proves Alice's identity.

---

### 4. Advantages, Disadvantages & Applications

- **Advantages**:
  1. **Zero Secret Stored on the Server**: The server only stores Alice's **Public Key ($PU_A$)**, so even if the server database is hacked, no private keys are leaked.
  2. **Provides Non-Repudiation**: Alice cannot deny signing a challenge or message.
- **Disadvantages**:
  1. Slower than symmetric authentication due to modular exponentiation.
  2. Requires X.509 Digital Certificates (PKI) to bind $PU_A$ to Alice's real identity.
- **Applications**:
  1. **SSH Public-Key Login**, **HTTPS/TLS Handshake**, **FIDO2 Passkeys**, and **Smart Card Authentication**.