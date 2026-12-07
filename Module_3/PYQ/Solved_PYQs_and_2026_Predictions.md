# Module III — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.3 (a) What is authentication? How does certificate-based authentication work?
**Answer:**

#### 1. What is Authentication?
**Authentication** is the process of verifying the claimed identity of a user, client, server, or device before granting access to resources, as well as verifying that a message genuinely originated from its stated sender.

#### 2. How Certificate-Based Authentication Works
**Certificate-Based Authentication** uses an **X.509 Digital Certificate** and **Public Key Infrastructure (PKI)** to authenticate users or servers without sending passwords.
1. **Enrollment & Issuance (By CA):**
   * The user/server generates a **Public-Private Key Pair ($PU_A, PR_A$)** and sends a Certificate Signing Request (CSR) containing $PU_A$ and identity details to a trusted **Certification Authority (CA)** (e.g., DigiCert, Let's Encrypt).
   * The CA verifies the identity and digitally signs the certificate using the **CA's Private Key ($PR_{\text{CA}}$)**:
     $$\text{Cert}_A = \text{Sign}_{PR_{\text{CA}}}(\text{ID}_A \parallel PU_A \parallel \text{Validity Period})$$
2. **Presenting the Certificate:**
   * When User $A$ connects to Server $B$, User $A$ sends $\text{Cert}_A$ to Server $B$.
3. **Verifying the Certificate:**
   * Server $B$ uses the **CA's pre-trusted Public Key ($PU_{\text{CA}}$)** to verify the CA's signature on $\text{Cert}_A$, checks that the certificate has not expired or been revoked (via CRL/OCSP), and extracts User $A$'s authentic Public Key $PU_A$.
4. **Challenge-Response Proof of Possession:**
   * Server $B$ sends a random challenge nonce $R_B$.
   * User $A$ signs $R_B$ using her **Private Key $PR_A$**.
   * Server $B$ verifies the signature using $PU_A$ from the certificate. Authentication is complete!

*(Include the Certificate-Based Authentication Diagram from Section 3.4 of `Module_3/Detailed_Topics_Notes.md`.)*

---

### Q.3 (b) Explain IPsec architecture along with its two basic modes through which it can be used.
**Answer:**
*(Refer to Section 5 of `Module_3/Detailed_Topics_Notes.md` for complete IPsec Architecture [AH, ESP, SA, SPD, SAD, IKE] and the detailed explanation, packet diagrams, and comparison table of **Transport Mode** vs. **Tunnel Mode**).*

---

### Q.3 (c) Write short notes on SSL and TSL (TLS).
**Answer:**
*(Refer to Section 6 of `Module_3/Detailed_Topics_Notes.md` for definitions of SSL and TLS, the SSL/TLS Protocol Stack diagram [Record, Handshake, Change Cipher Spec, Alert], the 4-Phase Handshake diagram, and the SSL vs. TLS comparison table).*

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.5 (a) What is asymmetric authentication? How can asymmetric encryption be used for authentication? `[CO3]`
**Answer:**

#### 1. Definition
**Asymmetric Authentication** is an entity/message authentication mechanism based on **Public Key Cryptography** in which a claimant proves its identity by demonstrating possession of its secret **Private Key ($PR_A$)**, which the verifier validates using the claimant's corresponding **Public Key ($PU_A$)**.

#### 2. Two Ways Asymmetric Encryption Is Used for Authentication

**Method 1: Signing a Challenge Nonce (Digital Signature Approach)**
1. Verifier $B$ generates a fresh random number (**Nonce $R_B$**) and sends it to Claimant $A$.
2. Claimant $A$ encrypts (signs) the nonce using **$A$'s own Private Key $PR_A$**:
   $$S = E(PR_A, R_B)$$
3. Verifier $B$ decrypts $S$ using **$A$'s Public Key $PU_A$**:
   $$R'_B = D(PU_A, S)$$
4. If $R'_B == R_B$, Verifier $B$ is certain he is communicating with $A$ because only $A$ knows $PR_A$.

**Method 2: Decrypting an Encrypted Challenge**
1. Verifier $B$ generates a random Nonce $R_B$, encrypts it using **Claimant $A$'s Public Key $PU_A$**, and sends $C = E(PU_A, R_B)$ to $A$.
2. Claimant $A$ decrypts $C$ using **$A$'s Private Key $PR_A$** to recover $R_B = D(PR_A, C)$ and sends $R_B$ back to $B$.
3. Since only $A$ could decrypt $C$, $B$ authenticates $A$.

```
Method 1 (Signing Challenge):
Verifier B ----(1. Random Nonce R_B)----> Claimant A
Verifier B <---(2. S = E(PR_A, R_B))----- Claimant A (Signs with Private Key)
Verifier B verifies D(PU_A, S) == R_B
```

---

### Q.5 (b) Where is Kerberos authentication used? Why do we need Kerberos authentication? `[CO3]`
**Answer:** *(Refer to Section 4 of `Module_3/Detailed_Topics_Notes.md` for real-world deployments [Windows Active Directory, Linux/UNIX SSO, Hadoop] and the 4 reasons why Kerberos is needed).*

---

### Q.6 (a) What is the importance of transport level security? Why is it called Transport Layer Security? `[CO3]`
**Answer:**

#### 1. Importance of Transport Level Security (TLS)
1. **End-to-End Confidentiality:** Encrypts HTTP, email (SMTP/IMAP), and FTP traffic using strong symmetric ciphers (AES-GCM) so ISPs, Wi-Fi hackers, and eavesdroppers cannot read passwords, credit cards, or personal messages.
2. **Data Integrity:** Uses HMAC / AEAD tags on every record so any tampering or packet injection in transit is immediately detected.
3. **Server & Client Authentication:** Uses X.509 digital certificates to prove to the user's browser that they are talking to the genuine bank/website (preventing DNS spoofing and Man-in-the-Middle attacks).
4. **Application Independence:** Secures any upper-layer application protocol transparently without redesigning the application protocol.

#### 2. Why Is It Called Transport Layer Security?
It is called **Transport Layer Security (TLS)** because architecturally it sits **at the top of the Transport Layer (TCP)** and provides a **secure, encrypted socket abstraction** to the Application Layer above it. Rather than securing individual IP packets at Layer 3 (like IPsec) or individual application messages at Layer 7 (like S/MIME), TLS secures the **reliable byte-stream transport channel (TCP connection)** itself.

---

### Q.6 (b) What are the 2 modes in IPsec? Explain encapsulating security payload (ESP). `[CO3]`
**Answer:** *(Refer to Section 5 of `Module_3/Detailed_Topics_Notes.md` for the 2 modes [Transport Mode and Tunnel Mode] with diagrams, and the detailed explanation + packet diagram of Encapsulating Security Payload [ESP]).*

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.5 (a) What are Kerberos? Write the working principle of Kerberos? `[CO2]`
**Answer:** *(Refer to Section 4 of `Module_3/Detailed_Topics_Notes.md` for Kerberos definition, 3-server architecture diagram [AS, TGS, Server V], and the 6-step ticket exchange working principle).*

### Q.5 (b) What are the application and benefits of IP-security? Explain the architecture of IP-security system? `[CO2]`
**Answer:** *(Refer to Section 5 of `Module_3/Detailed_Topics_Notes.md`).*

### Q.6 (a) Write short notes on: (i) Secure Socket Layer (SSL) (ii) Transport Layer Security (TLS) (iii) Kerberos `[CO3]`
**Answer:** *(Refer to Section 6 and Section 4 of `Module_3/Detailed_Topics_Notes.md`).*

---

### Q.6 (b) What is zero-day attack in cyber security? `[CO3]`
**Answer:**

#### 1. Definition
A **Zero-Day Attack** (or **0-Day Exploit**) is a cyberattack that exploits a previously **unknown software or hardware vulnerability** before the vendor/developer becomes aware of the flaw—meaning the developers have had **"zero days"** to write and release a security patch to fix it.

#### 2. Timeline Diagram of a Zero-Day Attack
```
[Vulnerability Introduced] ---> [Attacker Discovers Flaw] ---> [Zero-Day Exploit Launched!]
                                        |
                                        |<--- "Zero Days" to Prepare Defense --->|
                                                                                 v
                                        [Vendor Discovers Flaw] ---> [Patch Released & Applied]
```

#### 3. Key Terms
* **Zero-Day Vulnerability:** The undiscovered flaw in the software code (e.g., buffer overflow in a browser or OS kernel).
* **Zero-Day Exploit:** The malicious code/script written by hackers to take advantage of that unpatched flaw.
* **Zero-Day Attack:** The actual deployment of the exploit against live targets before a patch exists.

#### 4. Real-Life Examples
* **Stuxnet (2010):** Used 4 distinct Windows zero-day vulnerabilities to sabotage industrial centrifuges.
* **Log4Shell (2021) / EternalBlue:** Exploited before administrators could patch systems.

#### 5. How to Defend Against Zero-Day Attacks
Since traditional signature-based antivirus cannot detect an unknown zero-day exploit, organizations use:
1. **Behavior-Based / Anomaly-Based IDS & EDR:** Detects unusual process behavior (e.g., Word spawning PowerShell).
2. **Network Segmentation & Zero-Trust Architecture:** Limits lateral movement.
3. **Web Application Firewalls (WAF) & Sandboxing:** Runs untrusted attachments in an isolated virtual environment.

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.5 (a) What is message authentication? Define the classes of message authentication function. `[CO3]`
**Answer:** *(Refer to Section 1 of `Module_3/Detailed_Topics_Notes.md` for Message Authentication definition and the 3 classes: Message Encryption, Message Authentication Code [MAC], and Hash Function).*

### Q.5 (b) What four requirements were defined by Kerberos? `[CO3]`
**Answer:** *(Refer to Section 4 of `Module_3/Detailed_Topics_Notes.md` for the 4 requirements: **1. Secure, 2. Reliable, 3. Transparent, 4. Scalable**).*

### Q.6 Explain Secure Socket Layer (SSL) and Transport Layer Security (TLS). `[CO3]`
**Answer:** *(Refer to Section 6 of `Module_3/Detailed_Topics_Notes.md`).*

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.5 (a) What is the significance of authentication in the era of IT? How authentication can be achieved in public key cryptography?
**Answer:** *(Refer to Section 1 and Section 3.3 of `Module_3/Detailed_Topics_Notes.md`, plus April 2023 Q.5(a)).*

### Q.5 (b) What is Internet Key Exchange (IKE) protocol? Explain in brief.
**Answer:** *(Refer to Section 5 of `Module_3/Detailed_Topics_Notes.md` for IKE definition, UDP port 500, ISAKMP/Oakley/Diffie-Hellman foundation, and IKE Phase 1 & Phase 2).*

### Q.6 (a) Explain tunnel & transfer (transport) modes of IP security.
**Answer:** *(Refer to Section 5 of `Module_3/Detailed_Topics_Notes.md` for packet diagrams and comparison table of Transport vs. Tunnel mode).*

### Q.6 (b) SSL can also involve client-side authentication (using the client's digital certificate). Which is one way of certificate-based authentication, however, this is not full-proof. Why is this the case?
**Answer:** *(Refer to Section 3.4 of `Module_3/Detailed_Topics_Notes.md` for the 4 exact reasons why client-side SSL certificates are not 100% foolproof: endpoint malware stealing private keys, physical access to unlocked workstations, CRL/OCSP revocation delays, and compromised CAs).*