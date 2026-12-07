# PYQ 13: Explain Confidentiality, Message Integrity, and Availability (CIA Triad)

**Module**: Module 1  
**Exam Status**: **High-Probability 2026 Exam Question (Explicitly Listed at the End of Module 1 Syllabus)**

---

## Complete Exam Answer

### 1. Definition of the CIA Triad
> **Confidentiality, Message Integrity, and Availability**—universally known as the **CIA Triad**—are the three core security goals of Information and Cyber Security. Every cryptographic mechanism and network defense is designed to uphold one or more of these three pillars.

---

### 2. Diagram of the CIA Security Triad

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

### 3. Detailed Explanation of Each Pillar

#### I. Confidentiality (Data Secrecy)
- **Definition**: Ensures that private information is accessed and read **only by authorized users** and remains unreadable to unauthorized eavesdroppers.
- **Attacks That Violate Confidentiality**:
  - Passive Eavesdropping / Packet Sniffing (Wireshark)
  - Traffic Analysis
  - Phishing and Password Theft
- **Mechanisms to Achieve Confidentiality**:
  - **Symmetric & Asymmetric Encryption** (DES, 3DES, AES, RSA)
  - **Access Control & Multi-Factor Authentication (MFA)**

---

#### II. Message Integrity (Data Accuracy & Completeness)
- **Definition**: Ensures that data is **not altered, modified, deleted, or tampered with** by unauthorized parties during transmission or storage.
- **Attacks That Violate Integrity**:
  - Man-in-the-Middle (MITM) Message Modification
  - SQL Injection & Cross-Site Scripting (XSS)
  - Viruses, Worms, and Trojan Horses
- **Mechanisms to Achieve Message Integrity**:
  - **Cryptographic Hash Functions** (SHA-256, MD5)
  - **Message Authentication Codes (MAC / HMAC)**
  - **Digital Signatures** (RSA, DSS)

---

#### III. Availability (System Uptime & Accessibility)
- **Definition**: Ensures that computer systems, networks, and data are **operational and accessible to authorized users whenever needed (24×7)**.
- **Attacks That Violate Availability**:
  - **Denial of Service (DoS) & Distributed DoS (DDoS)** Attacks
  - Ransomware (encrypting hospital/corporate servers)
  - Network Worms (like SQL Slammer) consuming all bandwidth
- **Mechanisms to Achieve Availability**:
  - **Firewalls & Intrusion Detection/Prevention Systems (IDS/IPS)**
  - **Load Balancers, Server Redundancy, and RAID Disk Backups**

---

### 4. Comparison Summary Table

| Security Pillar | What It Protects Against | Primary Attack | Cryptographic / Security Tool |
| :--- | :--- | :--- | :--- |
| **Confidentiality** | Unauthorized **Reading / Disclosure** | Eavesdropping, Sniffing | **Encryption** (AES, DES, RSA) |
| **Message Integrity** | Unauthorized **Modification / Tampering** | MITM Alteration, Malware | **Hashes (SHA-256), MAC, Digital Signatures** |
| **Availability** | Unauthorized **Disruption / Downtime** | **DoS / DDoS**, Ransomware | **Firewalls, IDS, Backups, Load Balancers** |