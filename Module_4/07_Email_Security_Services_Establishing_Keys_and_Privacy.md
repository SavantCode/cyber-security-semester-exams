# Topic 7: Email Security — 5 Security Services, Establishing Keys & Privacy

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Why Standard Email (SMTP) Is Insecure

Standard internet email uses **SMTP (Simple Mail Transfer Protocol)**. By default, classic SMTP has **zero built-in security**:
1. Emails travel across intermediate mail relays as **unencrypted cleartext** (like a postcard that any postman can read).
2. There is **no sender authentication**—anyone can forge the `From:` header (`spoofing`) to pretend an email came from `ceo@company.com`.
3. There is **no integrity check**—an intermediate server can modify the email body or attachments without detection.

To solve these problems, two major end-to-end **Email Security Standards** are used:
1. **PGP (Pretty Good Privacy)** — Invented by Phil Zimmermann (1991).
2. **S/MIME (Secure/Multipurpose Internet Mail Extensions)** — IETF corporate standard based on X.509 certificates.

---

## 2. The Five Security Services of E-mail (Explicitly Listed in Syllabus!)

Every secure email architecture (PGP and S/MIME) is designed to provide **5 core security services**:

```
                      +----------------------------------------+
                      |    5 SECURITY SERVICES OF E-MAIL       |
                      +----------------------------------------+
                                          |
      +-----------------+-----------------+-----------------+-----------------+
      |                 |                 |                 |                 |
      v                 v                 v                 v                 v
+------------+   +--------------+  +--------------+  +--------------+  +--------------+
| 1. Privacy |   | 2. Source    |  | 3. Message   |  | 4. Non-      |  | 5. Proof of  |
| (Confiden- |   |    Authen-   |  |    Integrity |  |    Repudia-  |  |    Delivery  |
|  tiality)  |   |    tication  |  | (No Tamper)  |  |    tion      |  | / Submission |
+------------+   +--------------+  +--------------+  +--------------+  +--------------+
```

### 1. Privacy (Message Confidentiality)
- **Meaning**: Ensures that the email body and attachments can be read **only by the intended recipient** and remain completely unreadable to hackers, ISPs, or mail server administrators.
- **How Achieved**: By encrypting the email message using a fast **Symmetric Cipher (AES / 3DES)** with a one-time **Session Key ($K_s$)**, and encrypting $K_s$ with the **Receiver's Public Key ($PU_B$)**.

### 2. Authentication of the Source (Sender Authentication)
- **Meaning**: Proves to the recipient that the email genuinely came from the claimed sender (`Alice`) and not from an impersonator/phisher.
- **How Achieved**: The sender signs the email's hash digest using the **Sender's Private Key ($PR_A$)**, which the receiver verifies using the **Sender's Public Key ($PU_A$)**.

### 3. Message Integrity
- **Meaning**: Guarantees that not a single character of the email text or attachment was altered, modified, or corrupted while traveling across mail servers.
- **How Achieved**: Using a **Cryptographic Hash Function (SHA-256)**. If 1 bit of the email changes in transit, the recomputed hash at the receiver will not match the signed hash.

### 4. Non-Repudiation of Origin
- **Meaning**: Prevents the sender (`Alice`) from later denying in court or business disputes that she sent the email.
- **How Achieved**: Through **Digital Signatures**. Because **only Alice possesses her Private Key ($PR_A$)**, neither the receiver (`Bob`) nor anyone else could have forged Alice's signature on that email.

### 5. Proof of Submission & Proof of Delivery (Non-Repudiation of Receipt)
- **Meaning**: Provides cryptographic signed receipts confirming that the mail server accepted the message and that the recipient opened/received it.

---

## 3. Establishing Keys in Email Security (How Keys Are Created & Trusted)

Because email is a **store-and-forward (offline)** system—where Alice sends an email now and Bob might read it 10 hours later—Alice and Bob **cannot perform an interactive multi-step handshake** (unlike TLS). Therefore, **Establishing Keys** in email involves two levels:

### A. Establishing the One-Time Symmetric Session Key ($K_s$) (Hybrid Envelope)
Public key encryption (RSA) is too slow to encrypt a 20 MB email attachment directly. Instead, every email uses a **Digital Envelope**:
1. Alice's email client generates a random **128-bit or 256-bit One-Time Session Key ($K_s$)**.
2. The email message $M$ is encrypted rapidly using **AES** with $K_s$: $C = E(K_s, M)$.
3. The Session Key $K_s$ itself is encrypted using **Bob's Public Key ($PU_B$)**: $E(PU_B, K_s)$.
4. Both parts are sent together in the email. When Bob opens his email hours later, he uses his **Private Key ($PR_B$)** to unlock $K_s$, and then uses $K_s$ to decrypt the email!

```
  SENDER (ALICE)                                                RECEIVER (BOB)
+-----------------+     +--------------------+
| Email Message M | --> | AES Encrypt (K_s)  | ---------------> [ Encrypted Email ]
+-----------------+     +--------------------+                          |
                                  ^                                     v
                                  |                             +--------------------+
                        One-Time Session Key (K_s)              | AES Decrypt (K_s)  | --> Email M
                                  |                             +--------------------+
                                  v                                     ^
                        +--------------------+                          | (Recovers K_s)
   Bob's Public Key --> | RSA Encrypt (PU_B) | --> [Wrapped K_s] -> [RSA Decrypt (PR_B)] <-- Bob's Private
       (PU_B)           +--------------------+                                               Key (PR_B)
```

---

### B. Establishing Trust in Public Keys (PGP Web of Trust vs. S/MIME PKI)

How does Alice get Bob's authentic **Public Key ($PU_B$)** and know it does not belong to an attacker?

| Feature | 1. PGP Key Establishment ("Web of Trust") | 2. S/MIME Key Establishment (X.509 CA Hierarchy) |
| :--- | :--- | :--- |
| **Trust Model** | **Decentralized / Peer-to-Peer ("Web of Trust")** | **Centralized Hierarchical PKI (Certificate Authorities)** |
| **Who Signs Public Keys?** | Individual users sign each other's public keys at key-signing parties or via trusted introducers. | Official **Certification Authorities (CAs)** (e.g., DigiCert, GlobalSign, Enterprise CA) issue X.509 certificates. |
| **Key Rings Stored** | Each user maintains a **Private-Key Ring** (their own keys) and a **Public-Key Ring** (contacts' keys with trust levels: *Ultimate, Complete, Marginal, Untrusted*). | Uses standard OS/Browser **X.509 Certificate Stores** and CRL/OCSP revocation lists. |
| **Best Suited For** | Individual users, open-source developers, journalists. | Corporate enterprises, government agencies, Microsoft Outlook / Apple Mail. |

---

## 4. Advantages, Disadvantages & Applications of Email Security

- **Advantages**:
  1. Protects sensitive emails even if the email provider's server (Gmail/Yahoo/Exchange) is hacked, because messages remain encrypted end-to-end.
  2. Digital signatures completely eliminate **Email Spoofing and Spear Phishing** when verified.
- **Disadvantages**:
  1. **Metadata Remains Visible**: Email headers (`From:`, `To:`, `Subject:`, and timestamp) are still visible in cleartext so mail servers can route the email.
  2. **Key Management Complexity**: Users must manage public keys or install X.509 certificates on both their laptop and phone.
- **Applications**:
  1. **Corporate & Legal Communication (S/MIME in Microsoft Outlook)**.
  2. **Secure Whistleblowing, Journalism & Open-Source Software Signing (PGP / GPG)**.
  3. **Encrypted Email Providers (ProtonMail)** using automated OpenPGP in the browser.