# Topic 3: Types of Attacks in Cryptography

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Cryptographic Attack** (or **Security Attack**) is any deliberate action or mathematical method used by an attacker (cryptanalyst or hacker) to bypass security controls, discover the secret key, read confidential messages, or alter data traveling over a network.

In university exams, attacks in cryptography are divided into **two main categories**:
1. **Network Security Attacks (ITU-T X.800 Model)**: Passive Attacks vs. Active Attacks.
2. **Cryptanalytic Attacks (Based on What Information the Attacker Has)**: COA, KPA, CPA, CCA, CXA.

---

## 2. Classification Tree Diagram

*(Draw this clean hierarchy chart at the start of your exam answer)*

```
                        +----------------------------------+
                        |   ATTACKS IN CRYPTOGRAPHY        |
                        +----------------------------------+
                                         |
            +----------------------------+----------------------------+
            |                                                         |
            v                                                         v
+-------------------------------+                       +-----------------------------------+
| 1. GENERAL SECURITY ATTACKS   |                       | 2. CRYPTANALYTIC ATTACKS          |
|    (Network Level)            |                       |    (Algorithm/Key Breaking)       |
+-------------------------------+                       +-----------------------------------+
        |               |                                 |
        v               v                                 +--> (a) Ciphertext-Only (COA)
+---------------+ +---------------+                       +--> (b) Known-Plaintext (KPA)
|Passive Attacks| |Active Attacks |                       +--> (c) Chosen-Plaintext (CPA)
+---------------+ +---------------+                       +--> (d) Chosen-Ciphertext (CCA)
| - Release of  | | - Masquerade  |                       +--> (e) Chosen-Text (CXA)
|   Msg Content | | - Replay      |                       +--> (f) Brute-Force Attack
| - Traffic     | | - Modification|
|   Analysis    | | - Denial of   |
+---------------+ |   Service(DoS)|
                  +---------------+
```

---

## 3. Category 1: Passive Attacks vs. Active Attacks

### A. Passive Attacks (Spying / Eavesdropping)
**Definition**: In a passive attack, the attacker **only monitors, listens to, or copies** data traveling across the network **without changing or disturbing** the message.

```
+--------+                                              +----------+
| Sender | ------------------ Message ----------------> | Receiver |
| (Alice)|                       |                      |  (Bob)   |
+--------+                       | (Secretly Reads)     +----------+
                                 v
                           +-----------+
                           | Attacker  |
                           |   (Eve)   |
                           +-----------+
```

#### Two Types of Passive Attacks:
1. **Release of Message Contents**:
   - The attacker taps into a phone call, email, or file transfer and reads the confidential content inside.
2. **Traffic Analysis**:
   - Even if the message is encrypted so the attacker cannot read it, the attacker watches **who** is talking to **whom**, **how often**, and the **size/timing** of messages.
   - *Example*: Seeing heavy encrypted messages between two military commanders right before an attack tells the enemy something big is about to happen.

- **Key Rule for Exam**: Passive attacks are **very hard to detect** (because nothing is changed), so we focus on **Prevention** (using strong Encryption).

---

### B. Active Attacks (Modifying / Disrupting)
**Definition**: In an active attack, the attacker actively **alters, deletes, delays, replays, or injects fake data** into the communication stream.

```
+--------+     Message M     +-----------+   Modified M'    +----------+
| Sender | ----------------> | Attacker  | ---------------> | Receiver |
| (Alice)|                   | (Mallory) |                  |  (Bob)   |
+--------+                   +-----------+                  +----------+
```

#### Four Types of Active Attacks (Easy Mnemonic: **M-R-M-D**):
1. **Masquerade (Impersonation / Spoofing)**:
   - One entity pretends to be a different authorized entity.
   - *Example*: A hacker steals your login ID and sends a message to your bank pretending to be you.
2. **Replay Attack**:
   - The attacker captures a valid message sent earlier (like `"Pay Bob Rs. 1000"`) and sends that exact same message again later to duplicate the transaction.
3. **Modification of Messages**:
   - Some portion of a legitimate message is altered, delayed, or reordered to produce an unauthorized effect.
   - *Example*: Changing `"Allow John to read file"` to `"Allow Smith to read file"`.
4. **Denial of Service (DoS)**:
   - The attacker floods a server or network with millions of fake requests so that legitimate users cannot use the service.

- **Key Rule for Exam**: Active attacks are **easy to detect** (because data gets changed or blocked), so we focus on **Detection and Recovery** (using Digital Signatures, MAC, Firewalls).

### Quick Comparison: Passive vs. Active Attacks

| Feature | Passive Attack | Active Attack |
| :--- | :--- | :--- |
| **Attacker Action** | Only observes/reads data silently. | Modifies, deletes, or injects fake data. |
| **Security Goal Violated** | Violates **Confidentiality**. | Violates **Integrity** and **Availability**. |
| **Damage to Data** | Zero change to system or data. | Causes damage or corruption to data/system. |
| **Detection vs. Prevention** | Difficult to detect; easy to prevent. | Easy to detect; difficult to prevent completely. |

---

## 4. Category 2: Cryptanalytic Attacks (5 Standard Models)

When an attacker tries to break an encryption algorithm to find the Secret Key ($K$) or Plaintext ($P$), there are **5 standard attack models** ordered from **weakest to strongest** for the attacker:

### 1. Ciphertext-Only Attack (COA)
- **What the Attacker Has**: Only the encryption algorithm and some intercepted **Ciphertext ($C$)**.
- **How it Works**: The attacker uses letter frequency analysis (in English, `'E'`, `'T'`, `'A'` appear most often) to guess the plaintext or key.
- **Difficulty**: Hardest for the attacker. Any cipher that fails against COA is considered completely useless.

### 2. Known-Plaintext Attack (KPA)
- **What the Attacker Has**: Some intercepted Ciphertext ($C$) AND one or more matching **Plaintext-Ciphertext pairs $(P_1, C_1)$** captured earlier.
- **How it Works**: Many documents begin with predictable headers (like `"Dear Sir"`, `"<!DOCTYPE html>"`, or `"%PDF"`). Knowing both the original header and its encrypted version helps the attacker solve for the Secret Key ($K$).

### 3. Chosen-Plaintext Attack (CPA)
- **What the Attacker Has**: The attacker gets temporary access to the encryption machine/system. The attacker can **choose their own custom Plaintext ($P^*$)**, feed it into the system, and observe the resulting **Ciphertext ($C^*$)**.
- **How it Works**: By choosing clever plaintexts (like all zeros `00000000`), the attacker analyses how the key transforms bits and deduces the secret key ($K$).

### 4. Chosen-Ciphertext Attack (CCA)
- **What the Attacker Has**: The attacker has temporary access to the decryption machine. They can **choose custom Ciphertexts ($C^*$)** and obtain the corresponding **decrypted Plaintexts ($P^*$)** (without seeing the internal key).
- **How it Works**: Often used against Public Key systems like raw textbook RSA to extract the private key.

### 5. Chosen-Text Attack (CXA)
- **What the Attacker Has**: Combines both **Chosen-Plaintext (CPA)** and **Chosen-Ciphertext (CCA)**. The attacker can feed both chosen plaintexts into the encryptor and chosen ciphertexts into the decryptor.

### Summary Table of the 5 Cryptanalytic Attacks

| Attack Type | Short Name | What the Cryptanalyst Knows | Easiest for Attacker? |
| :--- | :--- | :--- | :--- |
| **1. Ciphertext-Only** | COA | Encryption Algorithm + Ciphertext ($C$) only. | Hardest for Attacker |
| **2. Known-Plaintext** | KPA | Algorithm + Ciphertext + Known pairs of $(P, C)$. | Moderate |
| **3. Chosen-Plaintext** | CPA | Algorithm + Ciphertext + Output $C^*$ for attacker's chosen $P^*$. | Easy for Attacker |
| **4. Chosen-Ciphertext** | CCA | Algorithm + Ciphertext + Output $P^*$ for attacker's chosen $C^*$. | Easier for Attacker |
| **5. Chosen-Text** | CXA | Both CPA + CCA capabilities combined. | Easiest for Attacker |

---

## 5. Other Important Cryptographic Attacks

1. **Brute-Force Attack (Exhaustive Key Search)**:
   - The attacker tries **every possible key** one by one until intelligible plaintext appears.
   - On average, half of all possible keys ($2^{k-1}$) must be tried.
2. **Man-in-the-Middle (MITM) Attack**:
   - The attacker sits secretly between Alice and Bob, intercepting messages and keys from both sides so both think they are talking directly to each other.
3. **Meet-in-the-Middle Attack**:
   - A specific mathematical attack against **Double DES** that reduces its security from $2^{112}$ down to $2^{57}$ operations.
4. **Birthday Attack**:
   - A mathematical probability attack against **Hash Functions** to find two different messages that produce the same hash value (Collision).

---

## 6. Advantages & Disadvantages of Studying Cryptographic Attacks

### Advantages (Why Security Engineers Study Attacks)
1. **Builds Stronger Algorithms**: Helps cryptographers find mathematical weaknesses in ciphers before hackers do.
2. **Determines Safe Key Sizes**: Helps decide whether a 56-bit key is too small (like DES) and when to upgrade to 128-bit or 256-bit keys (like AES).
3. **Guides Protocol Design**: Helps engineers add timestamps (to stop Replay attacks) and Digital Certificates (to stop MITM attacks).

### Disadvantages (Challenges in Defending Against Attacks)
1. **Increasing Computing Power**: Supercomputers and GPUs make Brute-Force attacks faster every year.
2. **Quantum Computing Threat**: Future quantum computers can break RSA and Diffie-Hellman using Shor's Algorithm.
3. **Human Factor**: Even if an algorithm is mathematically unbreakable, attackers can trick users via Phishing to steal passwords.

---

## 7. Real-Life Applications of Attack Defense

1. **Banking OTP & Timestamps**: Added specifically to prevent **Replay Attacks**.
2. **SSL/TLS Digital Certificates**: Used in web browsers (padlock icon) to prevent **Masquerade and Man-in-the-Middle Attacks**.
3. **Cloudflare & AWS Shield**: Used by websites to absorb and block **Denial of Service (DoS/DDoS) Attacks**.