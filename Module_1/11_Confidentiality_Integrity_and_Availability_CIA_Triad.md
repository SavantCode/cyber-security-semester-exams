# Topic 11: Confidentiality, Message Integrity, and Availability (CIA Triad)

**Module**: Module 1  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> The **CIA Triad** (**Confidentiality, Integrity, and Availability**) is the foundational model of Information and Cyber Security. Every security policy, cryptographic algorithm, and network defense system in the world is designed to protect one or more of these three core pillars.

---

## 2. Diagram of the CIA Security Triad

*(Always draw this triangle diagram when answering a question on Confidentiality, Integrity, or Availability)*

```
                              /\
                             /  \
                            /    \
                           /      \
                          /  C.I.A \
                         /  SECURITY\
                        /   TRIAD    \
                       /______________\
                      /                \
                     /  CONFIDENTIALITY \
                    /  (Secrecy / Privacy)\
                   /   [Encryption: AES]   \
                  /_________________________\
                 /\                         /\
                /  \                       /  \
               /    \                     /    \
              /      \                   /      \
             /MESSAGE \                 / AVAIL- \
            /INTEGRITY \               / ABILITY  \
           /(No Tamper) \             / (24x7 Up)  \
          /[Hash / MAC]  \           /[Firewall/DoS]\
         /________________\_________/________________\
```

---

## 3. Pillar 1: Confidentiality (Secrecy / Privacy)

### Definition
> **Confidentiality** is the assurance that sensitive information is accessed, read, or seen **only by authorized individuals** and remains completely hidden from unauthorized persons, hackers, or eavesdroppers.
- **Simple Rule**: *"Only the right people can read the data."*

### Threats / Attacks Against Confidentiality
1. **Eavesdropping & Packet Sniffing**: Listening to unencrypted Wi-Fi or LAN traffic using tools like Wireshark.
2. **Traffic Analysis**: Watching communication patterns between sender and receiver.
3. **Phishing & Keyloggers**: Stealing a user's login password or PIN.
4. **Shoulder Surfing & Dumpster Diving**: Looking over someone's shoulder at an ATM or stealing unencrypted hard drives.

### How Confidentiality is Achieved (Mechanisms)
1. **Symmetric & Asymmetric Encryption**: Encrypting files and network traffic using **DES, 3DES, AES, or RSA**.
2. **Access Control Lists (ACLs) & File Permissions**: Setting read/write permissions so only specific users can open files.
3. **Multi-Factor Authentication (MFA)**: Requiring password + OTP before showing private data.

---

## 4. Pillar 2: Message Integrity (Data Accuracy & Completeness)

### Definition
> **Message Integrity** (or **Data Integrity**) is the assurance that data has **not been altered, modified, deleted, or tampered with** in an unauthorized manner during storage or transmission between the sender and the receiver.
- **Simple Rule**: *"What the sender sent is 100% bit-for-bit identical to what the receiver received."*

### Diagram of Message Integrity Check (Using Hash / MAC)

```
+----------+     Message (M)     +------------------+
|  Sender  | ------------------> |                  |     Matches?
|  (Alice) |                     | Receiver (Bob)   | ---> YES: Integrity Intact!
|          | --> [Hash(M)=H] --> | Recomputes H(M') | ---> NO:  Message Tampered!
+----------+                     +------------------+
```

### Threats / Attacks Against Integrity
1. **Man-in-the-Middle (MITM) Modification**: Intercepting `"Transfer Rs. 500"` and changing it to `"Transfer Rs. 50,000"`.
2. **SQL Injection & Cross-Site Scripting (XSS)**: Injecting malicious commands to modify website database records.
3. **Viruses & Trojan Horses**: Malicious software that silently alters system files or corrupts documents.
4. **Replay Attack**: Re-sending an old message out of sequence.

### How Message Integrity is Achieved (Mechanisms)
1. **Cryptographic Hash Functions**: Computing a fixed-size fingerprint of the file using **SHA-256 or MD5**. Changing even 1 bit of the file changes the hash completely.
2. **Message Authentication Code (MAC / HMAC)**: Using a secret key + hash function to verify both integrity and sender authenticity.
3. **Digital Signatures**: Signing the hash of a document with the sender's Private Key (**RSA / DSS**).
4. **Version Control & Checksums**: Detecting accidental or malicious file changes.

---

## 5. Pillar 3: Availability (Uptime & Accessibility)

### Definition
> **Availability** is the assurance that computer systems, networks, websites, and data are **up, running, and accessible to authorized users whenever needed (24×7)** without unacceptable delays or downtime.
- **Simple Rule**: *"Authorized users can access the data whenever they need it."*

### Threats / Attacks Against Availability
1. **Denial of Service (DoS) & Distributed DoS (DDoS) Attacks**: Flooding a bank or university server with millions of fake packets so real students cannot check their exam results.
2. **Ransomware Attacks**: Malware (like WannaCry) that encrypts hospital computers and locks doctors out of patient records.
3. **Hardware Failures & Power Outages**: Hard disk crashes, server fires, or cut fiber-optic cables.
4. **SQL Slammer Worm**: Network worms that consume 100% of router bandwidth.

### How Availability is Achieved (Mechanisms)
1. **Firewalls & Intrusion Detection Systems (IDS/IPS)**: Filtering out malicious DDoS traffic before it crashes the server.
2. **Load Balancers & Redundant Servers**: Distributing website traffic across multiple backup servers.
3. **RAID Storage & Regular Offsite Backups**: Keeping copies of databases so systems can recover immediately after a crash or ransomware attack.
4. **Uninterruptible Power Supply (UPS) & Disaster Recovery Sites**.

---

## 6. Additional Security Services (Authentication & Non-Repudiation)

Along with the CIA Triad, the **ITU-T X.800 Security Architecture** defines three additional services often asked with CIA:
1. **Authentication**: Verifying that a user or computer is genuinely who they claim to be (prevents Masquerade attacks).
2. **Access Control**: Restricting what an authenticated user is allowed to do (e.g., a student can *view* marks, but only a professor can *edit* marks).
3. **Non-Repudiation**: Preventing either the sender or receiver from denying a transmitted message later (achieved via **Digital Signatures**).

---

## 7. Summary Table of the CIA Triad

| Security Goal | Core Question Answered | Main Attack / Threat | Main Defense / Tool | Real-Life Example |
| :--- | :--- | :--- | :--- | :--- |
| **Confidentiality** | *Who can read the data?* | Eavesdropping, Sniffing, Phishing | **Encryption** (AES, DES, RSA) | Encrypting WhatsApp chats so hackers cannot read them. |
| **Message Integrity** | *Was the data modified?* | MITM Tampering, Viruses, SQLi | **Hash Functions (SHA-256), MAC, Digital Signatures** | Checking that a bank transfer amount was not changed in transit. |
| **Availability** | *Is the system accessible right now?* | **DoS / DDoS Attacks**, Ransomware, Server Crash | **Firewalls, Load Balancers, RAID Backups, IDS** | Keeping IRCTC / Bank servers online during peak hours. |