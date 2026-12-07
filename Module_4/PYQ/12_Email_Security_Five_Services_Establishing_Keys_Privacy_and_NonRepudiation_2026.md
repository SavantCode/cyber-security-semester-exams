# PYQ 12: Explain the Security Services of E-mail, Establishing Keys, Privacy, Authentication, Integrity & Non-Repudiation

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Exam Status**: **High-Probability 2026 Exam Question (Covers All Email Security Syllabus Keywords)**

---

## Complete Exam Answer

### 1. Introduction to E-Mail Security
Standard SMTP email transmits messages in cleartext without verifying sender identity. Secure email standards—**PGP (Pretty Good Privacy)** and **S/MIME (Secure/MIME)**—combine symmetric encryption, public-key cryptography, and cryptographic hash functions to secure electronic mail.

---

### 2. The Five Security Services of E-Mail (With Mechanisms)

```
+-----------------------------------------------------------------------+
|                   FIVE SECURITY SERVICES OF E-MAIL                    |
+-----------------------------------------------------------------------+
| 1. Privacy (Confidentiality)      --> AES/3DES Encryption + RSA Key   |
| 2. Authentication of the Source   --> Digital Signature (Sender PR_a) |
| 3. Message Integrity              --> Cryptographic Hash (SHA-256)    |
| 4. Non-Repudiation of Origin      --> Asymmetric Signature + Cert     |
| 5. Proof of Delivery / Submission --> Signed Delivery Receipts        |
+-----------------------------------------------------------------------+
```

1. **Privacy (Confidentiality)**:
   - Protects email content and attachments from unauthorized eavesdropping during transit and on mail servers.
   - *How Achieved*: Encrypting the message with a one-time symmetric **Session Key ($K_s$)** using **AES**, and wrapping $K_s$ with the **Receiver's Public Key ($PU_b$)**.
2. **Authentication of the Source**:
   - Proves that the email genuinely originated from the claimed sender (`Alice`) and prevents email spoofing.
   - *How Achieved*: Alice encrypts the message hash $H(M)$ with her **Private Key ($PR_a$)**; Bob verifies it using **Alice's Public Key ($PU_a$)**.
3. **Message Integrity**:
   - Ensures that not a single character of the email or attachment was modified in transit.
   - *How Achieved*: Using **SHA-256** message digests ($H(M) == H(M')$).
4. **Non-Repudiation of Origin**:
   - Prevents the sender from denying later that they sent the signed email, because only the sender possesses their secret Private Key ($PR_a$).
5. **Proof of Submission / Delivery**:
   - Signed receipts confirming message delivery to the recipient.

---

### 3. Establishing Keys in E-Mail Security

Because email is an offline store-and-forward system, keys are established at two levels:

#### A. Establishing One-Time Session Keys (Digital Envelope)
```
Email (M) ---> [ AES Encrypt with Random Session Key K_s ] ---> Encrypted Email Body
Session Key K_s ---> [ RSA Encrypt with Receiver Public Key PU_b ] ---> Wrapped Key Header
```
- A fresh random 128/256-bit **Session Key ($K_s$)** is generated for every email, encrypted with the recipient's Public Key ($PU_b$), and attached to the email header.

#### B. Establishing Trust in Public Keys (PGP vs. S/MIME)
1. **PGP "Web of Trust" (Decentralized)**: Users sign each other's public keys in a peer-to-peer Public-Key Ring and assign trust levels (*Ultimate, Complete, Marginal*).
2. **S/MIME X.509 PKI Hierarchy (Centralized)**: Trusted **Certification Authorities (CAs)** issue digitally signed X.509 certificates binding each user's email address to their Public Key.