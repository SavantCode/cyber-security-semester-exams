# Topic 4: Shared Secret-Based (Symmetric) vs. Asymmetric-Based Authentication

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Part A: Shared Secret-Based Authentication (Symmetric Authentication)

### 1. Simple Definition
> **Shared Secret-Based Authentication** (also called **Symmetric Key Authentication**) is an authentication method in which both the Claimant (Client $A$) and the Verifier (Server $B$) share the **exact same pre-established secret key ($K_{AB}$)**. The claimant proves its identity by encrypting or computing a MAC over a fresh random challenge nonce using the shared secret key $K_{AB}$.

---

### 2. Block Diagram & Working of Shared Secret Challenge-Response

```
  CLAIMANT ALICE (Client A)                                  VERIFIER BOB (Server B)
  [Knows Shared Key K_AB]                                    [Knows Shared Key K_AB]
+---------------------------+                              +---------------------------+
| 1. "Hello, I am Alice"    | ------- (ID_A) ------------> | 2. Generates fresh random |
|                           |                              |    Challenge Nonce (R_B)  |
| 3. Computes Response:     | <------ (Nonce R_B) -------- |                           |
|    Resp = E(K_AB, R_B)    |                              | 4. Computes E(K_AB, R_B)  |
|    or HMAC(K_AB, R_B)     | ------- (Resp) ------------> |    and compares!          |
+---------------------------+                              |    Match -> Authenticated!|
                                                           +---------------------------+
```

#### Step-by-Step Working:
1. **Step 1 (Claim)**: Alice sends her identifier $\text{ID}_A$ to Bob.
2. **Step 2 (Challenge)**: Bob generates a fresh, unpredictable random number (**Nonce $R_B$**) and sends $R_B$ to Alice in plaintext.
3. **Step 3 (Response)**: Alice encrypts the nonce $R_B$ using their shared secret symmetric key $K_{AB}$ (e.g., using AES) or computes a keyed hash $\text{HMAC}_{K_{AB}}(R_B)$, and sends the result back to Bob:
   $$\text{Response} = E_{K_{AB}}(R_B) \quad \text{or} \quad \text{HMAC}_{K_{AB}}(R_B)$$
4. **Step 4 (Verification)**: Bob independently computes $E_{K_{AB}}(R_B)$ using his copy of $K_{AB}$. If his result matches Alice's response, Bob is sure it is Alice—because **nobody else knows $K_{AB}$**, and the secret key $K_{AB}$ was **never sent over the wire**!

---

### 3. Pros & Cons of Shared Secret Authentication
- **Advantages**:
  1. **Extremely Fast**: Symmetric encryption (AES) and HMAC run 1000x faster than public-key operations, making them ideal for low-power smart cards and IoT sensors.
  2. **Secret Key Never Travels on the Wire**: Eavesdroppers only see $R_B$ and $E_{K_{AB}}(R_B)$.
- **Disadvantages**:
  1. **$N(N-1)/2$ Key Distribution Problem**: Every pair of communicating entities needs a separate shared key unless a central **KDC (like Kerberos)** is used.
  2. **No Non-Repudiation**: Because Server $B$ also has the exact same key $K_{AB}$, $B$ can forge a message claiming it came from $A$.

---

## 2. Part B: Asymmetric-Based Authentication (Public Key Authentication)

*(Directly asked in RGPV April 2023 Q.5a: "What is asymmetric authentication? How can asymmetric encryption be used for authentication?" & April 2018 Q.5a)*

### 1. Simple Definition
> **Asymmetric-Based Authentication** is an authentication method based on **Public Key Cryptography** in which the claimant (Alice) possesses a **Private Key ($PR_A$)** kept strictly secret, while the verifier (Bob) possesses Alice's **Public Key ($PU_A$)**. Alice proves her identity by performing a private-key operation on a fresh challenge that Bob verifies using $PU_A$.

---

### 2. Two Methods to Use Asymmetric Encryption for Authentication

In university exams, always explain and draw **both methods** below:

#### Method 1: Digital Signature Challenge-Response (Signing the Nonce with $PR_A$)
In this method, the claimant **encrypts (signs)** the verifier's random challenge using the claimant's **Private Key ($PR_A$)**:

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

- **Step 1**: Verifier Bob generates a fresh random Nonce $R_B$ and sends it to Alice.
- **Step 2**: Alice encrypts (signs) the nonce (or $H(R_B)$) using **Alice's Private Key ($PR_A$)**:
  $$S = E(PR_A, R_B)$$
- **Step 3**: Bob decrypts $S$ using **Alice's Public Key ($PU_A$)**:
  $$R'_B = D(PU_A, S)$$
- **Step 4**: If $R'_B = R_B$, Alice is authenticated because **only Alice in the entire world possesses $PR_A$**.

---

#### Method 2: Encrypted Challenge-Response (Decrypting a Challenge with $PR_A$)
In this method, the verifier **encrypts** the random challenge using the claimant's **Public Key ($PU_A$)**, and challenges the claimant to **decrypt** it:

```
  CLAIMANT ALICE (Holds Secret PR_A)                         VERIFIER BOB (Knows Public PU_A)
+------------------------------------+                     +------------------------------------+
|                                    | <-- 1. Sends C ---- | 1. Picks random Nonce R_B and      |
| 2. Decrypts C with Private Key PR_A|    C = E(PU_A, R_B) |    encrypts with Alice's Public    |
|    R_B = D(PR_A, C)                |                     |    Key: C = E(PU_A, R_B)           |
| 3. Returns decrypted R_B (or H(RB))| --- 2. Sends R_B -> | 4. Compares returned R_B with      |
+------------------------------------+                     |    original R_B -> Valid Alice!    |
                                                           +------------------------------------+
```

- **Step 1**: Verifier Bob chooses a secret random Nonce $R_B$, encrypts it using **Alice's Public Key ($PU_A$)**, and sends the ciphertext $C = E(PU_A, R_B)$ to Alice.
- **Step 2**: Alice uses her secret **Private Key ($PR_A$)** to decrypt $C$ and recover the plaintext nonce:
  $$R_B = D(PR_A, C)$$
- **Step 3**: Alice sends the recovered $R_B$ (or a hash $H(R_B)$) back to Bob.
- **Step 4**: Since only the holder of $PR_A$ could possibly decrypt $C$ to find $R_B$, Bob is 100% sure he is talking to Alice!

---

## 3. Master Comparison Table of All 4 Authentication Methods

| S.No. | Parameter | Password-Based | Shared Secret (Symmetric) | Asymmetric (Public Key) | Certificate-Based (X.509) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.** | **Secret Held by User** | Human-memorized password. | High-entropy symmetric key $K_{AB}$. | Private Key ($PR_A$). | Private Key ($PR_A$) + CA-signed Certificate. |
| **2.** | **What Server Stores** | Salted password hash. | Copy of secret key $K_{AB}$ (Must be kept secret!). | User's Public Key ($PU_A$). | Only the **Root CA's Public Key ($PU_{\text{CA}}$)**! |
| **3.** | **Server Database Breach Impact** | Attacker runs offline dictionary cracking. | **Catastrophic**: Attacker gets $K_{AB}$ and can impersonate user! | **Safe**: Attacker only sees public keys $PU_A$. | **Safe**: No user secrets are stored on the server at all. |
| **4.** | **Scalability ($N$ Users)** | Good (1 hash per user per server). | Poor ($N(N-1)/2$ keys without KDC). | Good ($2N$ keys). | **Best** (Server trusts millions of users via 1 CA key). |
| **5.** | **Provides Non-Repudiation?** | No | No | **Yes** | **Yes** |
| **6.** | **Real-Life Example** | Website login forms. | SIM card (GSM/LTE), WPA2-PSK Wi-Fi, Kerberos. | SSH Public-Key login (`~/.ssh/authorized_keys`). | HTTPS (TLS), Smart Cards, mTLS APIs. |