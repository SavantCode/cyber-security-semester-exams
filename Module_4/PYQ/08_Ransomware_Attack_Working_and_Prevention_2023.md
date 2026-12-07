# PYQ 8: Write Short Note on Ransomware Attack

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Asked in University Exam**:
- **April 2023 — Q.9 (ii) [3.5 / 7 Marks]**: *Write short note on: Ransomware attack.*

---

## Complete Exam Answer

### 1. Definition of Ransomware Attack
> **Ransomware** is a type of extortion malware that **prevents users from accessing their system or personal/corporate data**—typically by encrypting files on the hard drive and network shares using strong cryptography—and demands a **ransom payment** (usually in cryptocurrency like Bitcoin) in exchange for the decryption key.

---

### 2. Block Diagram: How a Ransomware Attack Works

```
+-------------------------------------------------------------------+
| STAGE 1: INFECTION / DELIVERY                                     |
| Phishing Email Attachment, Exposed RDP Port, or OS Exploit        |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| STAGE 2: HYBRID FILE ENCRYPTION                                   |
| - Encrypts documents/databases rapidly with Symmetric Key (AES)   |
| - Encrypts the AES Key with Attacker's Public RSA Key (PU_att)    |
| - Deletes Windows Volume Shadow Copies (`vssadmin delete shadows`)|
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
| STAGE 3: EXTORTION & RANSOM NOTE                                  |
| Displays countdown screen demanding Bitcoin for the Private Key   |
+-------------------------------------------------------------------+
```

---

### 3. Main Types of Ransomware

1. **Crypto-Ransomware (File-Encrypting Ransomware)**:
   - Encrypts valuable user files (`.docx`, `.pdf`, `.xlsx`, `.sql`, `.jpg`) so they cannot be opened without the attacker's private key.
2. **Locker Ransomware (Screen-Locking Ransomware)**:
   - Locks the entire Operating System screen/UI so the user cannot interact with the computer.
3. **Double-Extortion Ransomware**:
   - The attacker first **steals (exfiltrates)** sensitive company data before encrypting it, threatening to publish the stolen data online if the ransom is not paid.

---

### 4. Famous Real-Life Example: WannaCry Ransomware (2017)
- In May 2017, the **WannaCry** ransomware worm infected **200,000+ computers across 150 countries** (including the UK's National Health Service hospitals) by exploiting the Windows **EternalBlue (`MS17-010`) SMBv1 vulnerability**, demanding $300–$600 in Bitcoin.

---

### 5. Prevention & Mitigation Techniques
1. **3-2-1 Backup Strategy (Air-Gapped Offline Backups)**: Maintain offline/immutable backups so files can be restored without paying the ransom.
2. **Timely OS & Software Patching**: Close network vulnerabilities like SMBv1.
3. **Email Filtering & Disabling Office Macros**: Block phishing attachments at the mail gateway.
4. **Network Segmentation & Endpoint Detection (EDR)**: Stop lateral movement across corporate LANs.