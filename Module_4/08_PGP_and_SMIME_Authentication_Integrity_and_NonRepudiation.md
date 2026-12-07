# Topic 8: PGP and S/MIME — Achieving Authentication, Integrity, Non-Repudiation & Privacy

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definitions

### A. PGP (Pretty Good Privacy)
> **PGP (Pretty Good Privacy)**, created by **Phil Zimmermann in 1991** (standardized as **OpenPGP, RFC 4880**), is an end-to-end email and file security program that provides cryptographic **privacy** and **authentication** using a combination of hashing (SHA), data compression (ZIP), symmetric-key cryptography (AES/3DES), public-key cryptography (RSA/DSS/Diffie-Hellman), and Base64 (Radix-64) encoding.

### B. S/MIME (Secure/Multipurpose Internet Mail Extensions)
> **S/MIME** is an IETF standard for public-key encryption and digital signing of **MIME data** (multimedia emails with attachments). While standard MIME allows emails to carry PDFs, images, and HTML, **S/MIME** adds **X.509 Digital Certificates**, **RSA/ECDSA signatures**, and **AES encryption** directly into enterprise email clients like Microsoft Outlook and Apple Mail.

---

## 2. How S/MIME and PGP Achieve Authentication, Message Integrity & Non-Repudiation

*(Directly asked in RGPV April 2018 Q.8a: "How authentication and message integrity can be acquired using S/MIME scheme for E-mail security?")*

### Block Diagram: Authentication, Integrity & Non-Repudiation Mode

```
  SENDER SIDE (ALICE)                                        RECEIVER SIDE (BOB)
+----------------------+                                   +----------------------+
|   Email Message (M)  | --------------------------------> |   Email Message (M)  |
+----------------------+                                   +----------------------+
           |                                                          |
           v                                                          v
+----------------------+                                   +----------------------+
|  Hash Function (SHA) |                                   |  Hash Function (SHA) |
|      h = H(M)        |                                   |     h' = H(M)        |
+----------------------+                                   +----------------------+
           |                                                          |
           v                                                          |
+----------------------+                                              |
|  Encrypt Hash with   | <-- Alice's                                  |
|  Sender's PRIVATE    |     Private Key                              |
|  Key: E(PR_a, h)     |     (PR_a)                                   |
+----------------------+                                              |
           |                                                          v
           v                 Digital Signature (S)         +----------------------+
+----------------------+ --------------------------------> | Decrypt Signature    | <-- Alice's
| Digital Signature S  |  (Sent along with Email M +       | with Sender's PUBLIC |     Public Key
+----------------------+   Alice's X.509 Certificate)      | Key: D(PU_a, S) = h  |     (PU_a)
                                                           +----------------------+
                                                                      |
                                                                      v
                                                           +----------------------+
                                                           |   Compare: h == h'   |
                                                           |   Match -> Authentic |
                                                           |   & Integrity Intact!|
                                                           +----------------------+
```

### Step-by-Step Explanation:
1. **Step 1 (Message Hashing for Integrity)**:
   - Sender Alice passes her email message $M$ (including any MIME attachments) through a cryptographic hash function (**SHA-256**) to generate a fixed-size **Message Digest ($h = H(M)$)**.
2. **Step 2 (Signing with Sender's Private Key for Authentication & Non-Repudiation)**:
   - Alice encrypts the Message Digest $h$ using **Alice's own Private Key ($PR_a$)** via RSA or ECDSA to create a **Digital Signature**:
     $$S = E(PR_a, H(M))$$
3. **Step 3 (Packaging as S/MIME `multipart/signed`)**:
   - Alice attaches the Digital Signature $S$ and her **X.509 Digital Certificate** (containing her Public Key $PU_a$) to the email and sends it to Bob.
4. **Step 4 (Verification at Receiver Bob)**:
   - Bob's email client extracts Alice's Public Key $PU_a$ from her X.509 certificate and decrypts the signature $S$ to recover the original digest **$h = D(PU_a, S)$**.
   - Bob independently computes the SHA-256 hash of the received email: **$h' = H(M')$**.
5. **How Both Goals Are Guaranteed**:
   - **Authentication of the Source**: Since only Alice possesses her secret Private Key $PR_a$, successful decryption with $PU_a$ proves beyond doubt that **Alice is the true sender** (and provides **Non-Repudiation**).
   - **Message Integrity**: If an attacker modified even 1 character of the email in transit, $h'$ will not equal $h$ ($h' \neq h$), immediately alerting Bob that the email was tampered with!

---

## 3. How S/MIME and PGP Achieve Email Privacy (Confidentiality)

### Block Diagram: Email Privacy (Encryption Mode)

```
  SENDER SIDE (ALICE)                                        RECEIVER SIDE (BOB)
+----------------------+     +-----------------------+     +-----------------------+
|   Email Message (M)  | --> | Symmetric Encryption  | --> | Symmetric Decryption  | --> Email (M)
+----------------------+     | (AES with Key K_s)    |     | (AES with Key K_s)    |
                             +-----------------------+     +-----------------------+
                                         ^                             ^
                                         |                             |
                                One-Time Session Key          Recovered Session Key
                                       (K_s)                         (K_s)
                                         |                             |
                                         v                             |
                             +-----------------------+     +-----------------------+
  Receiver's Public Key ---> | Public-Key Encryption | --> | Public-Key Decryption | <-- Receiver's
         (PU_b)              |   E(PU_b, K_s)        |     |   D(PR_b, E(PU_b,Ks)) |     Private Key
                             +-----------------------+     +-----------------------+        (PR_b)
```

---

## 4. Complete 5-Operation Pipeline of PGP (Sign + Compress + Encrypt + Radix-64)

When a user sends an email with **both Signing and Encryption** enabled in PGP, 5 operations happen in this exact order:

```
Email (M) ---> [1. Sign Hash with PR_a] ---> [2. ZIP Compress] ---> [3. Encrypt with Session Key K_s] ---> [4. Wrap K_s with PU_b] ---> [5. Radix-64 (Base64) Encode]
```

1. **Signing First (Before Compression/Encryption)**: The signature is generated on the original uncompressed plaintext so the receiver can verify the signature even after decrypting and decompressing.
2. **Compression (ZIP)**: Compresses the signed message to save network bandwidth and remove linguistic redundancy (making cryptanalysis harder).
3. **Symmetric Encryption (AES/CAST-128/3DES)**: Encrypts the compressed data using a one-time session key $K_s$.
4. **Session Key Wrapping (RSA/ElGamal)**: Encrypts $K_s$ using the recipient's Public Key $PU_b$.
5. **Radix-64 (Base64) Conversion**: Converts the raw binary ciphertext into **printable 7-bit ASCII characters** so older SMTP mail servers do not corrupt binary bytes.

---

## 5. Comparison Table: PGP vs. S/MIME

| S.No. | Parameter | PGP (Pretty Good Privacy) | S/MIME (Secure/MIME) |
| :--- | :--- | :--- | :--- |
| **1.** | **Developer / Standard** | Phil Zimmermann (OpenPGP — RFC 4880). | RSA Security / IETF (RFC 8551). |
| **2.** | **Key Certification / Trust** | Decentralized **"Web of Trust"** (users sign each other's keys). | Centralized **X.509 Certificate Authority (CA)** hierarchy. |
| **3.** | **Built-in Client Support** | Usually requires a plugin (e.g., Enigmail, GPGTools) or ProtonMail. | Built natively into **Microsoft Outlook, Apple Mail, iOS, Gmail Enterprise**. |
| **4.** | **Compression** | Automatically compresses messages using **ZIP** before encryption. | Compression is optional/not applied by default. |
| **5.** | **ASCII Encoding** | Uses **Radix-64** encoding with a 24-bit CRC checksum. | Uses standard **MIME Base64** encoding. |
| **6.** | **Primary User Base** | Individual users, developers, cybersecurity professionals. | Corporations, banks, government organizations. |