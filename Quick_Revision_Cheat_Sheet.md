# Last-Minute Exam Morning Cheat Sheet — Information and Cyber Security (`IT-801`)

**Course:** B.Tech VIII Semester (IT-801, RGPV)  
**Purpose:** 15-Minute Rapid Revision of All Formulas, Numericals, Algorithm Numbers, Mnemonics, and Must-Draw Diagrams across **Modules 1 to 5**.

---

## PART 1: Master Numbers & Algorithm Parameters Table (Memorize!)

| Algorithm / Protocol | Type | Block Size | Key / Output Size | Rounds / Steps | Key Internal Structure |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **DES** | Symmetric Feistel Block Cipher | **64 bits** | **56 bits** effective (64-bit input with 8 parity bits) | **16 Rounds** | Sixteen **48-bit** subkeys ($K_1 \dots K_{16}$); **8 S-Boxes** (6 bits in $\to$ 4 bits out) |
| **Double DES (2DES)** | Symmetric Block Cipher | 64 bits | **112 bits** ($2 \times 56$) | $2 \times 16$ Rounds | Vulnerable to **Meet-in-the-Middle Attack** ($2^{57}$ complexity) |
| **Triple DES (3DES)** | Symmetric EDE Block Cipher | 64 bits | **112 bits** (2-key) or **168 bits** (3-key) | $3 \times 16 = 48$ Rounds | $C = E_{K_3}(D_{K_2}(E_{K_1}(P)))$ (Encrypt–Decrypt–Encrypt) |
| **AES** | Symmetric SPN Block Cipher | **128 bits** | **128 / 192 / 256 bits** | **10 / 12 / 14 Rounds** | `SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey` |
| **RSA** | Asymmetric Block Cipher | Variable ($< n$) | **1024 to 4096 bits** | 1 Modular Exp. | Based on **Integer Factorization** ($n = p \times q$) |
| **Diffie-Hellman** | Asymmetric Key Exchange | — | 2048+ bits | — | Based on **Discrete Logarithm Problem (DLP)**; vulnerable to **MITM** |
| **DSS / DSA** | Digital Signature Only | — | Signature $(r, s)$ = **320 bits** ($2 \times 160$) | — | Uses $p$ (512–1024b), $q$ (**160b**), $g$, Private $x < q$, Per-message $k < q$ |
| **ECC** | Asymmetric Elliptic Curve | — | **256-bit ECC $\approx$ 3072-bit RSA** | — | Curve $y^2 \equiv x^3 + ax + b \pmod p$ with $4a^3 + 27b^2 \neq 0$ |
| **MD5** | Cryptographic Hash | **512 bits** | **128-bit Digest** (32 hex) | **4 Rounds $\times$ 16 = 64 Steps** | **4 Registers ($A, B, C, D$)** of 32 bits; Little-Endian; Functions $F, G, H, I$ |
| **SHA-1** | Cryptographic Hash | **512 bits** | **160-bit Digest** (40 hex) | **4 Rounds $\times$ 20 = 80 Steps** | **5 Registers ($A, B, C, D, E$)** of 32 bits; Big-Endian; Expands 16 $\to$ **80 words** |
| **SHA-256** | Cryptographic Hash | **512 bits** | **256-bit Digest** (64 hex) | **64 Rounds** | **8 Registers ($A \dots H$)** of 32 bits |

---

## PART 2: All Mathematical Formulas & Numerical Recipes (Modules 1 & 2)

### 1. Alphabet Indexing ($A = 0 \dots Z = 25$) — Write on Rough Page First!
```
A=0   B=1   C=2   D=3   E=4   F=5   G=6   H=7   I=8   J=9   K=10  L=11  M=12
N=13  O=14  P=15  Q=16  R=17  S=18  T=19  U=20  V=21  W=22  X=23  Y=24  Z=25
```

### 2. Classical Ciphers Formulas (Module 1)
1. **Caesar Cipher**:
   $$C = (P + k) \pmod{26}, \qquad P = (C - k + 26) \pmod{26}$$
2. **Playfair Cipher ($5 \times 5$ Matrix, Combine `I/J`)**:
   - Split plaintext into pairs (insert `'X'` between identical letters in a pair; pad `'X'` at end if odd).
   - **Same Row**: Replace each letter with the letter to its **Immediate Right** (wrap around).
   - **Same Column**: Replace each letter with the letter **Immediately Below** (wrap around).
   - **Rectangle**: Replace each letter with the letter in its **Own Row** and the **Other Letter's Column**.
3. **Hill Cipher ($m \times m$ Matrix)**:
   - **Encryption**: $C = (K \times P) \pmod{26}$
   - **Decryption**: $P = (K^{-1} \times C) \pmod{26}$
4. **Vigenère Cipher**:
   $$C_i = (P_i + K_i) \pmod{26}, \qquad P_i = (C_i - K_i + 26) \pmod{26}$$
5. **Vernam Cipher / One-Time Pad (OTP)**:
   $$C_i = P_i \oplus K_i, \qquad P_i = C_i \oplus K_i$$

---

### 3. DES Formulas & S-Box Rule (Module 1)
- **Number of Symmetric Keys for $N$ Users**:
  $$\text{Total Keys} = \frac{N(N - 1)}{2} \qquad (\text{vs. } 2N \text{ keys in Public Key Cryptography})$$
- **One Round of Feistel / DES ($i = 1 \text{ to } 16$)**:
  $$L_i = R_{i-1}$$
  $$R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$$
- **4 Steps Inside DES Round Function $f(R_{i-1}, K_i)$**:
  1. **Expansion ($E$-Box)**: $32\text{ bits} \to 48\text{ bits}$
  2. **Key Mixing**: $E(R_{i-1}) \oplus K_i$ ($48\text{ bits}$)
  3. **8 S-Boxes ($S_1 \dots S_8$)**: $8 \times 6\text{ bits} \to 8 \times 4\text{ bits} = 32\text{ bits}$
     - For 6-bit input $b_1 b_2 b_3 b_4 b_5 b_6$: **Outer 2 bits ($b_1 b_6$)** select **Row (`0–3`)**; **Inner 4 bits ($b_2 b_3 b_4 b_5$)** select **Column (`0–15`)**.
  4. **Straight Permutation ($P$-Box)**: $32\text{ bits} \to 32\text{ bits}$.

---

### 4. Block Cipher Modes of Operation Formulas (Module 1)
| Mode | Encryption Formula | Decryption Formula | Key Property |
| :--- | :--- | :--- | :--- |
| **ECB** | $C_i = E_K(P_i)$ | $P_i = D_K(C_i)$ | Identical $P_i \implies$ Identical $C_i$ (Insecure for multi-block) |
| **CBC** | $C_i = E_K(P_i \oplus C_{i-1})$ | $P_i = D_K(C_i) \oplus C_{i-1}$ | Uses $C_0 = IV$; hides patterns; sequential encryption |
| **CFB** | $C_i = P_i \oplus \text{MSB}_s[E_K(\text{SR}_{i-1})]$ | $P_i = C_i \oplus \text{MSB}_s[E_K(\text{SR}_{i-1})]$ | Converts block cipher to **Self-Synchronizing Stream Cipher** |
| **OFB** | $C_i = P_i \oplus O_i$, where $O_i = E_K(O_{i-1})$ | $P_i = C_i \oplus O_i$ | **Synchronous Stream Cipher**; zero bit-error propagation |
| **CTR** | $C_i = P_i \oplus E_K(\text{Counter}_i)$ | $P_i = C_i \oplus E_K(\text{Counter}_i)$ | **100% Parallelizable** & random access |

---

### 5. RSA Algorithm 6-Step Numerical Recipe (Module 2)
1. **Given two primes**: $p$ and $q$
2. **Modulus**: $n = p \times q$
3. **Euler's Totient**: $\phi(n) = (p - 1)(q - 1)$
4. **Public Exponent $e$**: $1 < e < \phi(n)$ such that $\gcd(e, \phi(n)) = 1$
5. **Private Exponent $d$**: $(d \times e) \bmod \phi(n) = 1 \implies d = \frac{k \cdot \phi(n) + 1}{e}$
6. **Encryption & Decryption**:
   $$C = M^e \bmod n, \qquad M = C^d \bmod n$$
- **Quick Reference of Past RGPV RSA Numericals**:
  - **2024 Exam ($p=11, q=13, e=11, M=7$)**: $n = 143, \phi(n) = 120, d = 11 \implies \mathbf{C = 106}, M = 7$.
  - **2019 Exam ($p=7, q=17, e=5, M=10$)**: $n = 119, \phi(n) = 96, d = 77 \implies \mathbf{C = 40}, M = 10$.
  - **Standard Example ($p=3, q=11, e=7, M=2$)**: $n = 33, \phi(n) = 20, d = 3 \implies \mathbf{C = 29}, M = 2$.

---

### 6. Diffie-Hellman Key Exchange Recipe (Module 2)
- **Public Global Parameters**: Prime number $q$ and Primitive Root $\alpha < q$.
- **User A**: Chooses Private Key $X_A < q \implies$ Computes Public Key:
  $$Y_A = \alpha^{X_A} \bmod q$$
- **User B**: Chooses Private Key $X_B < q \implies$ Computes Public Key:
  $$Y_B = \alpha^{X_B} \bmod q$$
- **Shared Secret Key $K$**:
  $$K = (Y_B)^{X_A} \bmod q = (Y_A)^{X_B} \bmod q = \alpha^{X_A \cdot X_B} \bmod q$$
- **2024 Exam Numerical ($q=11, \alpha=2, Y_A=9, Y_B=3$)**:
  - $2^{X_A} \bmod 11 = 9 \implies \mathbf{X_A = 6}$ (since $2^6 = 64 \equiv 9 \pmod{11}$)
  - $2^{X_B} \bmod 11 = 3 \implies \mathbf{X_B = 8}$ (since $2^8 = 256 \equiv 3 \pmod{11}$)
  - Shared Key: $K = 3^6 \bmod 11 = 729 \bmod 11 = \mathbf{3}$.

---

### 7. Digital Signature Standard (DSS / DSA) Equations (Module 2)
- **Global Parameters**: Prime $p$, 160-bit prime divisor $q \mid (p-1)$, generator $g = h^{(p-1)/q} \bmod p$.
- **User Keys**: Private Key $0 < x < q$; Public Key $y = g^x \bmod p$.
- **Signing (with random per-message $0 < k < q$)**:
  $$r = (g^k \bmod p) \bmod q, \qquad s = \left[k^{-1}(H(M) + x \cdot r)\right] \bmod q$$
- **Verifying $(r', s')$**:
  $$w = (s')^{-1} \bmod q, \quad u_1 = [H(M') \cdot w] \bmod q, \quad u_2 = (r' \cdot w) \bmod q$$
  $$v = \left[(g^{u_1} \cdot y^{u_2}) \bmod p\right] \bmod q \implies \text{Valid if } \mathbf{v == r'}$$

---

### 8. MD5 & SHA-1 Padding & Buffer Initialization (Module 2)
- **Universal Padding Rule (Both MD5 and SHA-1)**:
  1. Pad message with `1000...0` (1 to 512 bits) so $\text{Length} \equiv \mathbf{448 \pmod{512}}$.
  2. Append **64-bit original message length** $\implies$ Total length becomes an exact multiple of **512 bits**.
- **Initial 32-Bit Hex Registers**:
  - $A = \text{0x67452301}$
  - $B = \text{0xEFCDAB89}$
  - $C = \text{0x98BADCFE}$
  - $D = \text{0x10325476}$
  - $E = \text{0xC3D2E1F0}$ *(5th register used in SHA-1 only)*

---

## PART 3: Module 3 Rapid Revision (Authentication, Kerberos, IPsec, IKE, SSL/TLS)

### 1. 3 Classes of Message Authentication Functions
1. **Message Encryption**: Ciphertext itself acts as authenticator.
2. **Message Authentication Code (MAC / HMAC)**: Keyed function $tag = C_K(M)$.
3. **Hash Function**: Unkeyed digest $h = H(M)$ combined with encryption/signing.

### 2. Kerberos at a Glance
- **4 Core Requirements of Kerberos**: **1. Secure, 2. Reliable, 3. Transparent (SSO), 4. Scalable**.
- **3 Entities**: **AS** (Authentication Server), **TGS** (Ticket Granting Server), **V** (Application Server).
- **6-Step Exchange**:
  - **Step 1**: $C \to AS$: Requests TGT ($\text{ID}_C \parallel \text{ID}_{TGS} \parallel TS_1$)
  - **Step 2**: $AS \to C$: Returns $K_{C,TGS}$ + **$\text{Ticket}_{TGS}$** encrypted with $K_C$
  - **Step 3**: $C \to TGS$: Sends $\text{ID}_V \parallel \text{Ticket}_{TGS} \parallel \text{Authenticator}_C$
  - **Step 4**: $TGS \to C$: Returns $K_{C,V}$ + **$\text{Ticket}_V$**
  - **Step 5**: $C \to V$: Sends $\text{Ticket}_V \parallel \text{Authenticator}_C$
  - **Step 6**: $V \to C$: Returns $E(K_{C,V}, TS_3 + 1)$ for mutual authentication.

### 3. IPsec Architecture & Modes
- **Security Association (SA)** is uniquely identified by **3 parameters**:
  1. **SPI (Security Parameters Index)**
  2. **Destination IP Address**
  3. **Security Protocol ID** (`AH = 51` or `ESP = 50`)
- **AH vs. ESP**:
  - **AH (Protocol 51)**: Authentication + Integrity **ONLY** (**NO encryption**).
  - **ESP (Protocol 50)**: **Confidentiality (Encryption)** + Authentication + Integrity.
- **Transport Mode vs. Tunnel Mode**:
  - **Transport Mode**: Encrypts **only TCP/UDP payload**; keeps **Original IP Header intact** (Host-to-Host).
  - **Tunnel Mode**: Encrypts **ENTIRE original IP packet** (IP Header + Payload) and adds a **New Outer IP Header** (Gateway-to-Gateway VPN).
- **IKE (Internet Key Exchange — UDP Port 500)**:
  - **Phase 1**: Establishes bidirectional **ISAKMP/IKE SA** (Main Mode = 6 messages; Aggressive Mode = 3 messages).
  - **Phase 2 (Quick Mode = 3 messages)**: Establishes unidirectional **IPsec SAs** for ESP/AH.

### 4. SSL / TLS Stack
- **Lower Layer**: **SSL/TLS Record Protocol** (Fragment $\to$ Compress $\to$ Add MAC $\to$ Encrypt $\to$ Add 5-byte Header).
- **Upper Layer (3 Protocols)**: **1. Handshake Protocol**, **2. Change Cipher Spec Protocol**, **3. Alert Protocol**.

---

## PART 4: Module 4 Rapid Revision (Vulnerabilities, Email Security & Malware)

### 1. Software Vulnerabilities Quick Summary
| Attack | Root Cause | Key Exam Example / Payload | Primary Defense |
| :--- | :--- | :--- | :--- |
| **Phishing** | Social engineering + spoofed emails/sites | Fake bank KYC email + cloned login page; `"Ph"` from *Phone Phreaking* | **FIDO2/WebAuthn Hardware MFA** + SPF/DKIM/DMARC + User training |
| **Buffer Overflow** | Unbounded C functions (`gets`, `strcpy`) | Overwriting **Saved Return Address (EIP/RIP)** on Call Stack with **Shellcode** address | **Stack Canaries**, **DEP/NX Bit**, **ASLR**, safe functions (`fgets`, `strncpy`) |
| **Format String** | `printf(user_input)` instead of `printf("%s", user_input)` | **`%x`** (leak stack), **`%s`** (read memory / crash DoS), **`%n`** (overwrite memory) | Always hardcode format string: `printf("%s", user_input)` |
| **XSS (Cross-Site Scripting)** | Unescaped user input rendered in victim's browser | **1. Stored XSS** (DB), **2. Reflected XSS** (URL), **3. DOM-Based XSS** (Client JS) | Context-aware **Output Encoding**, **CSP Header**, **`HttpOnly` Cookie** |
| **SQL Injection (SQLi)** | String concatenation in SQL queries | Input: **`admin' OR '1'='1' --`**; Tools: **`sqlmap`**, **Burp Suite**, **Havij** | **Parameterized Queries (Prepared Statements)** |

### 2. Email Security (PGP & S/MIME)
- **5 Email Security Services**: **1. Privacy (Confidentiality), 2. Authentication of Source, 3. Message Integrity, 4. Non-Repudiation of Origin, 5. Proof of Delivery**.
- **How S/MIME & PGP Work**:
  - **Authentication + Integrity + Non-Repudiation**: Hash email $h = \text{SHA256}(M)$ $\to$ Sign with **Sender's Private Key ($PR_A$)**.
  - **Privacy (Confidentiality)**: Encrypt email with one-time **Session Key ($K_s$)** using AES $\to$ Encrypt $K_s$ with **Receiver's Public Key ($PU_B$)**.
  - **Key Trust**: PGP uses decentralized **Web of Trust**; S/MIME uses centralized **X.509 CA Hierarchy**.

### 3. Malware Taxonomy
- **4 Phases of a Computer Virus**: **1. Dormant $\to$ 2. Propagation $\to$ 3. Triggering $\to$ 4. Execution**.
- **Virus vs. Worm**:
  - **Virus**: Needs a **host file (`.exe`)** and **human action** to spread.
  - **Worm**: **Standalone** program that self-replicates **automatically over networks** (e.g., **SQL Slammer Worm, 2003**: 376-byte UDP packet on **Port 1434** infecting 75,000+ MS SQL servers in 10 minutes).
- **Trap Door (Backdoor)**: Secret undocumented entry point bypassing normal authentication.
- **Ransomware**: Encrypts victim files (AES + RSA) and demands cryptocurrency ransom (e.g., **WannaCry**).

---

## PART 5: Module 5 Rapid Revision (Web Security, Pen Testing, Firewalls & IDS)

### 1. URI, URL, HTTP & Cookies
- **URL Syntax**: `scheme://user:pass@host:port/path?query#fragment` (Every URL is a URI).
- **5 Weaknesses of HTTP (Port 80)**: 1. Cleartext transmission, 2. No integrity check, 3. No server authentication, 4. Stateless session hijacking, 5. Header tampering. Fixed by **HTTPS (HTTP over TLS on Port 443)**.
- **3 Cookie Security Flags**: **`HttpOnly`** (blocks XSS `document.cookie`), **`Secure`** (HTTPS only), **`SameSite=Strict/Lax`** (blocks CSRF).

### 2. 5 Phases of Penetration Testing Methodology
$$\text{1. Planning \& Reconnaissance} \longrightarrow \text{2. Scanning \& Enumeration} \longrightarrow \text{3. Gaining Access (Exploitation)} \longrightarrow \text{4. Maintaining Access} \longrightarrow \text{5. Covering Tracks \& Reporting}$$

### 3. Firewalls
- **4 Firewall Design Principles**:
  1. All traffic from inside to outside (and vice versa) must pass through the firewall (choke point).
  2. Only traffic authorized by the local security policy is allowed to pass.
  3. The firewall itself must be immune to penetration (hardened trusted OS).
  4. Default-Deny posture (*"That which is not expressly permitted is prohibited"*).
- **Packet Filter vs. Application-Level Gateway (Proxy Firewall)**:
  - **Packet Filter (Layer 3/4)**: Inspects only IP/TCP headers (Src/Dst IP, Port, Protocol); **Direct TCP connection**; very fast; cannot inspect application payload.
  - **Application-Level Gateway / Proxy (Layer 7)**: **Breaks TCP connection in two** (Client $\leftrightarrow$ Proxy and Proxy $\leftrightarrow$ Server); inspects full application payload; hides internal IPs; slower.

### 4. Intruders, IDS & Honeypots
- **3 Classes of Intruders (Anderson's Taxonomy)**:
  1. **Masquerader**: Unauthorized **Outsider** who breaks into a legitimate user's account.
  2. **Misfeasor**: Authorized **Insider** who misuses privileges they already have (or accesses forbidden data).
  3. **Clandestine User**: Individual who seizes **supervisory/root control** to evade auditing and wipe logs.
- **IDS Types**:
  - **Location**: **NIDS** (Network-based) vs. **HIDS** (Host-based).
  - **Detection Method**: **Signature-Based** (known attacks, low false positives, misses zero-days) vs. **Anomaly-Based** (detects zero-days via baseline deviation, higher false positives).
- **Honeypot**: Decoy trap system with **zero production value**; any traffic touching a honeypot is **100% malicious by definition** (*Low-Interaction* vs. *High-Interaction Honeypots*).