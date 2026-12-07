# Topic 3: Password-Based Authentication & Certificate-Based Authentication (X.509)

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Part A: Password-Based Authentication

### 1. Simple Definition
> **Password-Based Authentication** is the most common entity authentication method in which a user claims an identity (**Username / User ID**) and proves it by supplying a shared secret string of characters (**Password / Passphrase**) known only to the user and verified by the server.

---

### 2. Evolution of Password Storage & Verification

#### Stage 1: Cleartext Passwords (Completely Insecure)
- Early protocols (`Telnet`, `FTP`, `HTTP Basic Auth`) sent passwords in plain text over the wire and stored them in plain text in a database table.
- **Flaw**: Any network packet sniffer (Wireshark) or database SQL Injection leak immediately exposes every user's password!

#### Stage 2: Simple Hashed Passwords (`H(Password)`)
- Instead of storing the password, the server stores its one-way cryptographic hash: $h = \text{SHA256}(\text{Password})$.
- **Flaw**: If two users choose the same password `"welcome123"`, their hashes will be identical! Attackers pre-compute giant lookup tables of millions of common password hashes (**Rainbow Tables**) to reverse unsalted hashes in milliseconds.

#### Stage 3: Salted & Key-Stretched Password Hashing (Modern Standard)
- A **Salt** is a unique, random 128-bit string generated for each user and stored alongside their record.
- Before hashing, the server combines the user's password with their unique salt and runs a slow, memory-hard hashing algorithm (**`bcrypt`**, **`PBKDF2`**, or **`Argon2`**):
  $$\text{Stored Hash} = \text{Hash}(\text{Password} \parallel \text{Random Salt})$$

```
  USER LOGIN INPUT                                 DATABASE RECORD FOR "alice"
+------------------+                             +-----------------------------+
| Password:        |                             | Salt: "9f8a2b..." (Random)  |
| "Secret@123"     |                             | Stored_Hash: "7c4e19..."    |
+------------------+                             +-----------------------------+
         |                                                |            |
         +-----------------------+------------------------+            |
                                 | (Combine Password + Salt)           |
                                 v                                     v
                     +-----------------------+             +-----------------------+
                     | Slow Hash Function    | ----------> | Compare H == Stored   |
                     | (bcrypt / Argon2)     |  Computed H | Match -> Login OK!    |
                     +-----------------------+             +-----------------------+
```

---

### 3. Major Attacks on Password-Based Authentication & Defenses

| Attack Name | How the Attack Works | Defense / Countermeasure |
| :--- | :--- | :--- |
| **1. Brute-Force Attack** | Systematically tries every possible character combination (`aaaa`, `aaab`...). | Enforce minimum length ($\ge 12$ chars) + **Account Lockout / Rate Limiting**. |
| **2. Dictionary Attack** | Tries a wordlist of millions of common words and leaked passwords (`rockyou.txt`). | Reject weak/leaked passwords; use Multi-Factor Authentication (MFA). |
| **3. Rainbow Table Attack** | Uses pre-computed hash chains to reverse unsalted password hashes instantly. | Add a unique **Random Salt** to every password before hashing. |
| **4. Eavesdropping / Sniffing** | Capturing login packets over unencrypted HTTP or Wi-Fi. | Always transmit logins over **HTTPS (TLS)** or Challenge-Response. |
| **5. Phishing & Keyloggers** | Tricking users into typing passwords on fake sites or infecting PCs with spyware. | Use **Hardware MFA (FIDO2)** or **Certificate-Based Authentication**. |

---

## 2. Part B: Certificate-Based Authentication (X.509 & PKI)

*(Directly asked in RGPV April 2024 Q.3a: "What is authentication? How does certificate-based authentication work?")*

### 1. Simple Definition
> **Certificate-Based Authentication** is an asymmetric cryptographic authentication mechanism in which a user, client device, or server proves its identity by presenting an **X.509 Digital Certificate** issued by a trusted **Certification Authority (CA)** and proving possession of the matching **Private Key ($PR_A$)**.

### Easy Real-Life Analogy to Remember
Think of an **Official Government Passport**:
- Anyone can print a visiting card claiming *"I am Rahul"*, just like anyone can generate a raw Public Key.
- A **Digital Certificate** is like a **Passport** stamped and signed by the Government Passport Office (**Certification Authority — CA**). It binds your **Name/Identity** to your **Photograph (Public Key $PU_A$)** with an unforgeable **Hologram Stamp (CA's Digital Signature)**.

---

### 2. Structure of an X.509 Digital Certificate

```
+-------------------------------------------------------------------+
|                   X.509 DIGITAL CERTIFICATE (Cert_A)              |
+-------------------------------------------------------------------+
|  1. Version Number          (e.g., X.509 v3)                      |
|  2. Serial Number           (Unique ID assigned by the CA)        |
|  3. Signature Algorithm ID  (e.g., SHA256withRSA)                 |
|  4. Issuer Name             (Trusted CA: e.g., DigiCert / Let's)  |
|  5. Validity Period         (Not Before Date  -->  Not After Date)|
|  6. Subject Name            (Owner ID: e.g., Alice / sbi.co.in)   |
|  7. Subject's PUBLIC KEY    (Owner's Public Key: PU_A)            |
+-------------------------------------------------------------------+
|  8. CA's DIGITAL SIGNATURE:                                       |
|     Sign_PR_CA( Hash(Fields 1 to 7) )                             |
+-------------------------------------------------------------------+
```

Mathematical formula of a Certificate issued by a CA to User $A$:
$$\text{Cert}_A = \text{Info}_A \parallel \text{Sign}_{PR_{\text{CA}}}\left(H(\text{Info}_A)\right)$$
where $\text{Info}_A = (\text{ID}_A \parallel PU_A \parallel \text{Validity} \parallel \text{Issuer}_{\text{CA}})$.

---

### 3. Step-by-Step Working of Certificate-Based Authentication

*(Draw this 4-step diagram in the exam)*

```
                  +---------------------------------------+
                  |   TRUSTED CERTIFICATION AUTHORITY     |
                  |     (Holds Private Key PR_CA)         |
                  +---------------------------------------+
                       /                             \
   1. Issues Signed Cert_A                     Pre-installed Root CA
      containing Alice's PU_A                  Public Key (PU_CA)
                     /                                 \
                    v                                   v
          +-------------------+               +-------------------+
          |   CLIENT ALICE    |               |    SERVER BOB     |
          | (Holds Private    |               | (Verifier)        |
          |  Key PR_A & CertA)|               |                   |
          +-------------------+               +-------------------+
                    |                                   |
                    | --- 2. Sends Certificate Cert_A ->| (Verifies CA signature
                    |                                   |  using PU_CA & extracts PU_A)
                    | <-- 3. Sends Random Nonce (R_B) --|
                    |                                   |
                    | --- 4. Sends Signed Nonce: ------>| (Verifies Signature using
                    |        S = Sign_PR_A(R_B)         |  PU_A -> Alice Authenticated!)
```

1. **Step 1 — Enrollment & Certificate Issuance (One-Time Setup)**:
   - User $A$ (Alice) generates an asymmetric key pair: **Public Key ($PU_A$)** and **Private Key ($PR_A$)**.
   - Alice keeps $PR_A$ secret and sends a **Certificate Signing Request (CSR)** containing her identity and $PU_A$ to a trusted **Certification Authority (CA)**.
   - The CA verifies Alice's identity and signs her certificate $\text{Cert}_A$ using the **CA's Private Key ($PR_{\text{CA}}$)**.
2. **Step 2 — Presenting the Certificate**:
   - When Alice wants to log into Server $B$, she sends her Digital Certificate $\text{Cert}_A$ to Server $B$.
3. **Step 3 — Certificate Validation & Challenge**:
   - Server $B$ verifies the CA's digital signature on $\text{Cert}_A$ using the **CA's trusted Public Key ($PU_{\text{CA}}$)**.
   - Server $B$ checks that the current date is within the certificate's **Validity Period** and that the certificate has **not been revoked** (using **CRL** — Certificate Revocation List or **OCSP** — Online Certificate Status Protocol).
   - Server $B$ extracts Alice's authentic Public Key **$PU_A$** from the certificate and sends a fresh random **Challenge Nonce ($R_B$)** to Alice.
4. **Step 4 — Proof of Possession of Private Key ($PR_A$)**:
   - Why is sending $\text{Cert}_A$ alone not enough? Because a certificate is public—anyone can copy $\text{Cert}_A$!
   - Alice must prove she owns $\text{Cert}_A$ by signing the random challenge $R_B$ with her **Private Key ($PR_A$)**:
     $$S = \text{Sign}_{PR_A}(R_B)$$
   - Server $B$ decrypts/verifies $S$ using $PU_A$ from the certificate. If valid, **Alice is authenticated without ever typing a password!**

---

### 4. Why Client-Side SSL Certificate Authentication Is NOT 100% Foolproof

*(Directly asked in RGPV April 2018 Q.6b)*

Even though client-side digital certificates are much stronger than passwords, they are **not 100% foolproof** for 4 practical reasons:
1. **Endpoint Malware / Private Key Theft**: If a user stores their client certificate and Private Key ($PR_A$) as a software file (`.pfx` / `.p12`) on their laptop hard drive without a hardware smartcard/TPM, malware or a trojan on the PC can steal the private key file.
2. **Authenticates the Machine/Browser, Not Always the Human**: If an employee installs a client certificate in their browser and leaves their laptop unlocked at their desk, anyone sitting at that laptop can access the server.
3. **Certificate Revocation Delays (CRL Caching)**: If a user's laptop is stolen today, there can be a time delay before the revoked certificate appears on cached **Certificate Revocation Lists (CRLs)**, creating a window of vulnerability.
4. **Compromised or Rogue Certificate Authority (CA)**: If a trusted CA is hacked (like the DigiNotar breach) and tricks into issuing a fraudulent certificate for a user, the server will accept the fake certificate.

---

## 3. Advantages, Disadvantages & Applications

- **Advantages of Certificate-Based Authentication**:
  1. Eliminates password phishing, dictionary attacks, and password reuse.
  2. Provides strong cryptographic non-repudiation.
- **Disadvantages**:
  1. High administrative cost of managing a Public Key Infrastructure (PKI), certificate renewals, and revocation (CRL/OCSP).
- **Applications**:
  1. **HTTPS Server Authentication**, **Corporate VPNs**, **Smart Card Employee Badges**, and **Mutual TLS (mTLS) Banking APIs**.