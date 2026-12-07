# PYQ 1: Types of Attacks in Cryptography

**Module**: Module 1  
**Asked in University Exams**:
- **April 2024 — Q.1 (a) [2 Marks]**: *What are various types of attacks in cryptography?*
- **April 2023 — Q.2 (b) [7 Marks]**: *Illustrate the various types of attacks in detail.*
- **April 2018 — Q.1 (a) [7 Marks]**: *Also describe types of attack in cryptographic systems.*

---

## Complete Exam Answer

### 1. Definition of Cryptographic Attack
A **Cryptographic Attack** is any intentional action or mathematical technique used by an attacker (cryptanalyst or hacker) to break a security system, discover the secret key ($K$), read confidential plaintext ($P$), or tamper with messages traveling across a network.

In cryptography, attacks are classified in **two main ways**:
1. **Based on Network Action**: **Passive Attacks** vs. **Active Attacks**.
2. **Based on Cryptanalysis (What Information the Attacker Knows)**: **COA, KPA, CPA, CCA, and CXA**.

---

### 2. Classification Diagram of Attacks in Cryptography

*(Draw this diagram in the exam)*

```
                        +----------------------------------+
                        |   ATTACKS IN CRYPTOGRAPHY        |
                        +----------------------------------+
                                         |
            +----------------------------+----------------------------+
            |                                                         |
            v                                                         v
+-------------------------------+                       +-----------------------------------+
| 1. NETWORK SECURITY ATTACKS   |                       | 2. CRYPTANALYTIC ATTACKS          |
|    (Based on Attacker Action) |                       |    (Based on Known Information)   |
+-------------------------------+                       +-----------------------------------+
        |               |                                 |
        v               v                                 +--> 1. Ciphertext-Only (COA)
+---------------+ +---------------+                       +--> 2. Known-Plaintext (KPA)
|Passive Attacks| |Active Attacks |                       +--> 3. Chosen-Plaintext (CPA)
+---------------+ +---------------+                       +--> 4. Chosen-Ciphertext (CCA)
| - Release of  | | - Masquerade  |                       +--> 5. Chosen-Text (CXA)
|   Msg Content | | - Replay      |                       +--> 6. Brute-Force Attack
| - Traffic     | | - Modification|
|   Analysis    | | - Denial of   |
+---------------+ |   Service(DoS)|
                  +---------------+
```

---

### 3. Part A: Network Security Attacks (Passive vs. Active)

#### I. Passive Attacks (Spying / Eavesdropping)
- **Definition**: In a passive attack, the attacker silently **monitors, intercepts, or copies** messages passing over the channel **without modifying** any data or disturbing system operations.
- **Diagram**:
```
+--------+                                              +----------+
| Sender | ------------------ Message ----------------> | Receiver |
+--------+                       |                      +----------+
                                 | (Secretly Listens)
                                 v
                           +-----------+
                           | Attacker  |
                           +-----------+
```
- **Types of Passive Attacks**:
  1. **Release of Message Contents**: The attacker taps a communication line and reads the private content of an email, file, or phone call.
  2. **Traffic Analysis**: Even when messages are encrypted, the attacker observes the sender/receiver identities, frequency, and length of messages to guess the nature of communication.
- **Key Exam Note**: Passive attacks violate **Confidentiality**. They are very **difficult to detect** (since nothing is altered), so the defense is **Prevention** using strong encryption.

---

#### II. Active Attacks (Tampering / Disrupting)
- **Definition**: In an active attack, the attacker actively **modifies, deletes, delays, replays, or injects fake messages** into the network stream.
- **Diagram**:
```
+--------+     Message M     +-----------+   Modified M'    +----------+
| Sender | ----------------> | Attacker  | ---------------> | Receiver |
+--------+                   +-----------+                  +----------+
```
- **Four Types of Active Attacks (Easy Mnemonic: M-R-M-D)**:
  1. **Masquerade (Impersonation)**: An attacker pretends to be an authorized user (e.g., spoofing a bank's email address or stealing login credentials).
  2. **Replay Attack**: The attacker captures a valid data transmission (such as `"Pay Rs. 5000"`) and re-transmits it later to produce an unauthorized duplicate effect.
  3. **Modification of Messages**: The attacker alters part of a legitimate message before forwarding it to the receiver.
  4. **Denial of Service (DoS)**: The attacker overloads a server or network with huge fake traffic so legitimate users cannot access the service.
- **Key Exam Note**: Active attacks violate **Integrity and Availability**. They are **easy to detect** (using hashes, MACs, and digital signatures), though hard to prevent completely.

---

### 4. Part B: Cryptanalytic Attacks (5 Standard Models)

When a cryptanalyst tries to break an encryption algorithm to recover the Secret Key ($K$) or Plaintext ($P$), there are **5 classic attack models**:

1. **Ciphertext-Only Attack (COA)**:
   - The attacker knows **only the encryption algorithm and some intercepted Ciphertext ($C$)**.
   - They use statistical letter frequency analysis to guess the plaintext. This is the hardest attack for the hacker.
2. **Known-Plaintext Attack (KPA)**:
   - The attacker has some Ciphertext ($C$) plus **one or more past Plaintext-Ciphertext pairs $(P, C)$** (such as standard email headers like `"Dear Sir"`).
3. **Chosen-Plaintext Attack (CPA)**:
   - The attacker can **choose their own custom Plaintext ($P^*$)**, feed it into the encryption box, and examine the resulting Ciphertext ($C^*$) to figure out the secret key.
4. **Chosen-Ciphertext Attack (CCA)**:
   - The attacker can **select custom Ciphertext ($C^*$)**, feed it into the decryption box, and observe the resulting Plaintext ($P^*$) to deduce the secret key.
5. **Chosen-Text Attack (CXA)**:
   - The most powerful attack combining both Chosen-Plaintext (CPA) and Chosen-Ciphertext (CCA) access.

*(Also mention **Brute-Force Attack**, where the attacker systematically tries every possible key out of $2^k$ keys until readable plaintext is found.)*

---

### 5. Advantages & Disadvantages of Studying Attacks

- **Advantages (For Security Designers)**:
  1. Helps test and prove the strength of ciphers like AES and RSA before deployment.
  2. Helps determine minimum safe key sizes (e.g., upgrading from 56-bit DES to 128/256-bit AES).
- **Disadvantages (Security Challenges)**:
  1. Fast GPUs and quantum computers continuously make brute-force attacks easier for hackers.
  2. Active attacks like DDoS can still take down websites even if encryption is unbreakable.

---

### 6. Applications of Attack Countermeasures
1. **Timestamps & OTPs** in UPI/Net-banking prevent **Replay Attacks**.
2. **Digital Certificates & HTTPS** in browsers prevent **Masquerade and MITM Attacks**.
3. **Firewalls & Load Balancers** protect servers against **Denial of Service (DoS) Attacks**.