# Topic 1: Basics of Cryptography

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

**Cryptography** comes from two Greek words:
- **"Kryptos"** meaning *Hidden or Secret*
- **"Graphein"** meaning *To Write*

**Exam Definition**:  
> **Cryptography** is the science and art of transforming readable information (**Plaintext**) into an unreadable, scrambled format (**Ciphertext**) using mathematical algorithms and secret keys so that only authorized persons can read and process the message.

### Easy Real-Life Analogy to Remember
Imagine sending a secret diary letter to your friend through a postman you do not trust. Instead of sending the open letter, you put it inside a **locked metal box**. Only you and your friend have the **key** to that lock. Even if the postman steals the box, he cannot read the letter inside.
- **Open Letter** = Plaintext
- **Locking the Box** = Encryption
- **Locked Metal Box** = Ciphertext
- **Key** = Secret Key
- **Unlocking the Box** = Decryption

---

## 2.Neat Block Diagram of a Cryptographic System

*(Draw this diagram in every general Cryptography question in the exam)*

```
                        UNSECURE COMMUNICATION CHANNEL
                       (Internet / Wireless / LAN Wire)
                                      |
+----------+     +------------+       v       +------------+     +----------+
|          |     |            |  Ciphertext   |            |     |          |
| Original | --> | Encryption | ------------> | Decryption | --> | Original |
| Plaintext|     | Algorithm  |      (C)      | Algorithm  |     | Plaintext|
|   (P)    |     |   E(P, K)  |               |   D(C, K)  |     |   (P)    |
+----------+     +------------+               +------------+     +----------+
   Sender             ^                             ^              Receiver
  (Alice)             |                             |               (Bob)
                      |      Secure Key Channel     |
                      +-----------[ KEY ]-----------+
                                    (K)
                                     ^
                                     | (Tries to intercept C or K)
                             +---------------+
                             | Cryptanalyst  |
                             | (Attacker/Eve)|
                             +---------------+
```

---

## 3. Core Terminologies (7 Basic Building Blocks)

To write a high-scoring answer, always list and define these **7 basic terms**:

1. **Plaintext ($P$ or $M$)**:
   - The original, human-readable message or data before any security transformation is applied.
   - *Example*: `"TRANSFER RS 5000 TO ACCOUNT 102"` or `"HELLO WORLD"`.

2. **Ciphertext ($C$)**:
   - The scrambled, unreadable message produced as the output of the encryption algorithm. Looking at ciphertext gives no clue about the original message.
   - *Example*: `"KHOOR ZRUOG"`.

3. **Encryption (Enciphering)**:
   - The mathematical process of converting Plaintext ($P$) into Ciphertext ($C$) using an encryption algorithm ($E$) and a key ($K$).
   - **Formula**:
     $$C = E(K, P)$$

4. **Decryption (Deciphering)**:
   - The reverse mathematical process of converting Ciphertext ($C$) back into the original Plaintext ($P$) using a decryption algorithm ($D$) and a key ($K$).
   - **Formula**:
     $$P = D(K, C)$$

5. **Cipher (Cryptographic Algorithm)**:
   - The step-by-step mathematical rules or procedure used for encrypting and decrypting data (for example: Caesar Cipher, DES, AES, RSA).

6. **Key ($K$)**:
   - A secret value (number, word, or bit-string) used by the cipher to lock and unlock the message. Even if everyone knows the algorithm, the message stays safe as long as the key is secret.

7. **Cryptanalysis and Cryptology**:
   - **Cryptanalysis**: The art and science of breaking ciphers (recovering plaintext or key without knowing the secret key). The person who does this is called a **Cryptanalyst**.
   - **Cryptology**: The parent branch of mathematics that includes both **Cryptography** (making codes) and **Cryptanalysis** (breaking codes).

```
                        +--------------------+
                        |     CRYPTOLOGY     |
                        +--------------------+
                                  |
                 +----------------+----------------+
                 |                                 |
                 v                                 v
      +--------------------+             +--------------------+
      |    CRYPTOGRAPHY    |             |   CRYPTANALYSIS    |
      | (Code Making /     |             | (Code Breaking /   |
      |  Securing Data)    |             |  Attacking Ciphers)|
      +--------------------+             +--------------------+
```

---

## 4. Kerckhoffs's Principle in Cryptography

Formulated by Auguste Kerckhoffs in the 19th century:
> **"A cryptographic system should be secure even if everything about the system, except the key, is public knowledge."**

**Why is this important?**
- It is very difficult to keep a huge software algorithm secret when millions of people use it.
- If a key is leaked, you can easily generate a new key. If the algorithm itself was the secret and gets leaked, you have to redesign the entire software!

---

## 5. Classification of Cryptography

Cryptography is classified based on three criteria:

### A. Based on Number of Keys Used
1. **Secret Key (Symmetric) Cryptography**: Uses **1 single shared key** for both encryption and decryption (e.g., DES, 3DES, AES).
2. **Public Key (Asymmetric) Cryptography**: Uses **2 different keys**—a Public Key for encryption and a Private Key for decryption (e.g., RSA, ECC).
3. **Hash Functions (Keyless)**: Uses **0 keys** and converts arbitrary data into a fixed-size fingerprint called a hash value (e.g., SHA-256, MD5).

### B. Based on Type of Operations on Plaintext
1. **Substitution Ciphers**: Each letter/bit of plaintext is *replaced* by another letter/bit (e.g., Caesar Cipher).
2. **Transposition Ciphers**: Letters of plaintext are *rearranged* (shuffled) without changing the actual letters (e.g., Rail Fence Cipher).

### C. Based on How Plaintext is Processed
1. **Stream Ciphers**: Encrypts data **1 bit or 1 byte at a time** continuously (e.g., RC4).
2. **Block Ciphers**: Encrypts data in **fixed-size blocks** (such as 64 bits or 128 bits at a time, e.g., DES, AES).

---

## 6. Advantages of Cryptography

1. **Data Confidentiality**: Keeps sensitive information (passwords, bank details, military plans) secret from hackers and eavesdroppers.
2. **Data Integrity**: Detects if an attacker modified even a single bit of the message during transmission.
3. **Sender Authentication**: Proves the true identity of the sender so nobody can impersonate someone else.
4. **Non-Repudiation**: Prevents the sender from denying later that they sent the message (using Digital Signatures).
5. **Safe Communication Over Public Internet**: Allows billions of people to safely shop and bank over untrusted public Wi-Fi and internet lines.

---

## 7. Disadvantages of Cryptography

1. **Processing Overhead (Slower Speed)**: Encrypting and decrypting huge files requires heavy CPU mathematical calculations, which can slow down systems.
2. **Key Management Difficulty**: Securely generating, sharing, and storing secret keys for thousands of users is very difficult.
3. **Permanent Data Loss if Key is Lost**: If a user forgets or loses their decryption key, the encrypted data is lost forever and cannot be recovered.
4. **Cannot Stop Authorized Insiders**: Cryptography protects data in transit and storage, but if an authorized user intentionally leaks the decrypted data, cryptography cannot stop it.
5. **Vulnerable to Weak Implementation**: Even a strong algorithm can be hacked if programmers use weak keys or poor random number generators.

---

## 8. Real-World Applications of Cryptography

1. **WhatsApp & Messaging Apps**: End-to-End Encryption (E2EE) ensures only you and the receiver can read chats.
2. **Online Banking & E-Commerce (HTTPS/TLS)**: Protects credit card numbers, UPI PINs, and net-banking passwords when shopping on Amazon or Flipkart.
3. **ATM Machines & Smart Cards**: Encrypts your 4-digit ATM PIN from the ATM keypad all the way to the bank's central server using Triple-DES/AES.
4. **Password Storage in Databases**: Websites store hashed passwords (using SHA-256/bcrypt) instead of plain text passwords.
5. **Cryptocurrencies (Bitcoin/Blockchain)**: Uses Public Key Cryptography and SHA-256 hashing to verify digital currency transactions.
6. **Disk & File Encryption**: BitLocker (Windows) and FileVault (Mac) encrypt entire laptop hard drives in case the laptop is stolen.