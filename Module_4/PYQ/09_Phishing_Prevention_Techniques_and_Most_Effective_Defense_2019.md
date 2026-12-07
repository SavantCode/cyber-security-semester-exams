# PYQ 9: Phishing Prevention Techniques & Which One Would Be Most Effective and Why?

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Asked in University Exam**:
- **April 2019 — Q.7 (a) [7 Marks]**: *Think and write about offering phishing prevention techniques. Which one of them would be most effective and why?*

---

## Complete Exam Answer

### 1. Brief Introduction to Phishing
**Phishing** is a social-engineering and technical spoofing attack that uses disguised emails and masqueraded (cloned) websites to trick users into divulging passwords, credit card numbers, or OTPs. Because phishing exploits both **technical spoofing** and **human psychology**, an effective defense requires multiple prevention techniques.

---

### 2. Five Major Phishing Prevention Techniques

```
                  +-----------------------------------------+
                  |     PHISHING PREVENTION ARCHITECTURE    |
                  +-----------------------------------------+
                                       |
     +----------------+----------------+----------------+----------------+
     |                |                |                |                |
     v                v                v                v                v
[1. FIDO2/WebAuthn] [2. User Security] [3. Email Auth:] [4. Browser & AI] [5. Zero-Trust]
[Hardware MFA     ] [Awareness Train.] [SPF/DKIM/DMARC] [Web Filtering  ] [URL Isolation]
```

#### 1. Cryptographic Multi-Factor Authentication (FIDO2 / WebAuthn / Passkeys)
- Requiring a second factor beyond a password—specifically **domain-bound hardware security keys (YubiKey) or Passkeys** that cryptographically verify the actual website URL before releasing credentials.

#### 2. User Security Awareness & Simulated Phishing Training
- Educating employees and users to recognize phishing red flags (urgent threats, mismatched URLs, generic greetings) and running regular simulated phishing drills.

#### 3. Email Authentication Protocols (`SPF`, `DKIM`, and `DMARC`)
- **SPF (Sender Policy Framework)**: Lists which IP addresses are authorized to send email for a domain.
- **DKIM (DomainKeys Identified Mail)**: Attaches a cryptographic digital signature to every outgoing email header.
- **DMARC**: Instructs receiving mail servers to **reject or quarantine** any email that fails SPF/DKIM checks, stopping domain spoofing.

#### 4. Browser Anti-Phishing Filters & Secure Email Gateways (SEG)
- Browsers (Google Safe Browsing, Microsoft SmartScreen) and AI email filters scan incoming links against real-time blacklists of newly registered typosquatted domains and block access with a red warning screen.

#### 5. Browser Isolation & Password Managers
- **Password Managers** only auto-fill passwords on the **exact registered domain** (they will never auto-fill your `sbi.co.in` password on `sbi-kyc.xyz`!).

---

### 3. Which Prevention Technique Is MOST Effective and Why?

> **Most Effective Technique**: **Phishing-Resistant Cryptographic Multi-Factor Authentication (FIDO2 / WebAuthn)** combined with **User Security Awareness Training**.

#### Why This Is the Most Effective Defense (4 Clear Reasons):
1. **Eliminates Human Error at the Moment of Login**:
   - Even well-trained humans can make a mistake when tired or stressed by a realistic Spear Phishing email. However, a **FIDO2 / WebAuthn authenticator (or Password Manager)** is a machine that checks the **exact cryptographic origin (domain name)** of the website. It **refuses** to authenticate on a masqueraded domain (`fake-bank.com` $\neq$ `real-bank.com`).
2. **Defeats Real-Time Man-in-the-Middle Phishing Proxies**:
   - Traditional SMS/Email OTPs can still be typed by the victim into a fake website and replayed by the attacker in real time. **FIDO2 cryptographic challenges are bound to the TLS channel and domain**, making replay impossible.
3. **Stops Zero-Day Phishing Sites Instantly**:
   - Blacklists and spam filters can miss a brand-new phishing site created 5 minutes ago, whereas domain-bound MFA and alert users spot the domain mismatch immediately.