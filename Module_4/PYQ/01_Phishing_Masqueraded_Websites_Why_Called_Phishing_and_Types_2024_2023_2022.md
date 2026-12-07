# PYQ 1: Phishing Attack — Masqueraded Websites, Why It Is Called Phishing, Types & Warning Signs

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Asked in University Exams**:
- **April 2024 — Q.4 (a) [7 Marks]**: *You must be aware of masqueraded websites and disguised email messages. Kindly state the activity termed for such cases. Also explain this attack in short.*
- **April 2023 — Q.8 (a) [7 Marks]**: *What is phishing attack in cyber security? Why is it called phishing?*
- **April 2022 — Q.7 (a) [7 Marks]**: *What is meant by phishing attack? Explain types of phishing? Also explain signs of phishing attacks.*

---

## Complete Exam Answer

### 1. Name of the Activity & Definition
> The activity involving **masqueraded (fake look-alike) websites** and **disguised email messages** to trick users into revealing confidential credentials is termed **Phishing** (a **Phishing Attack**).

**Definition**:  
**Phishing** is a social-engineering and technical spoofing cyberattack in which an attacker impersonates a trustworthy, legitimate institution (such as a bank, payment gateway, e-commerce site, or government portal) to steal sensitive user information like **usernames, passwords, credit/debit card numbers, PINs, or OTPs**.

---

### 2. Why Is It Called "Phishing"? (Asked in April 2023 Q.8a)
1. **"Fishing" with Bait Analogy**:
   - Just like an angler throws a **baited hook** into the water hoping fish will bite, a cybercriminal sends out thousands of **disguised emails (bait)** hoping victims will click the link (**hook**) and submit their passwords (**catch**).
2. **Why `"Ph"` Instead of `"F"`?**:
   - Coined around 1996, the `"Ph"` spelling is a tribute to **"Phone Phreaking"** (*Phreakers*)—the earliest 1970s hackers who manipulated telecommunication networks and traditionally replaced the letter `"F"` with `"Ph"`.

---

### 3. Block Diagram: How a Phishing Attack Works

```
+-------------------+       1. Disguised Email (The Bait)  +-------------------+
|                   |   ("Urgent! Your Bank KYC Expired!   |                   |
|     ATTACKER      |    Click: http://sbi-kyc-login.xyz") |   VICTIM USER     |
| (Cybercriminal)   | -----------------------------------> | (Clicks the Link) |
+-------------------+                                      +-------------------+
          ^                                                          |
          |                                                          | 2. Redirected to
          | 4. Attacker Steals Credentials                           v
          |    & Logs into Real Bank Account!              +-------------------+
          |                                                | MASQUERADED (FAKE)|
          +----------------------------------------------- | CLONED WEBSITE    |
                    3. Victim Enters Username,             | (Looks Identical  |
                       Password, Card No. & OTP            |  to Real Bank)    |
                                                           +-------------------+
```

---

### 4. Seven Major Types of Phishing Attacks (Asked in April 2022 Q.7a)

1. **Bulk / Deceptive Phishing**:
   - Untargeted mass emails sent to millions of random users pretending to be a major bank, Amazon, or Netflix.
2. **Spear Phishing (Targeted Phishing)**:
   - Customized phishing aimed at **one specific person or company**, using the victim's real name, job role, and department details gathered from social media (LinkedIn).
3. **Whaling (CEO Fraud)**:
   - A high-value Spear Phishing attack targeting **senior executives ("big fish")** such as CEOs, CFOs, or company directors to authorize fraudulent wire transfers.
4. **Clone Phishing**:
   - The attacker copies a **legitimate email** previously sent to the victim, replaces the legitimate link or attachment with a malicious one, and re-sends it as an *"Updated Link"*.
5. **Vishing (Voice Phishing)**:
   - Phishing carried out over **phone calls / VoIP**, where scammers impersonate bank support or tech support to ask for OTPs or CVV numbers.
6. **Smishing (SMS Phishing)**:
   - Phishing conducted via **SMS text messages or WhatsApp** containing malicious shortened URLs (`bit.ly/...`).
7. **Pharming**:
   - Poisoning a **DNS server** or modifying the victim's `hosts` file so that typing the real website address automatically redirects to a masqueraded phishing IP.

---

### 5. Warning Signs of Phishing Attacks (Asked in April 2022 Q.7a)

1. **Look-Alike / Spoofed Domain Names**: URLs like `paypa1.com`, `hdfcbank-secure-update.com`, or mismatched sender email addresses.
2. **Urgent Threats or Panic Language**: *"Your account will be blocked in 2 hours unless you verify now!"*
3. **Generic Salutations**: *"Dear Customer"* instead of your actual name.
4. **Requests for Sensitive Data**: Asking for passwords, PINs, or OTPs via email/link.
5. **Mismatched Hyperlinks**: Hovering the cursor over the link reveals a strange external web address.

---

### 6. Prevention / Countermeasures
1. **Phishing-Resistant Multi-Factor Authentication (FIDO2 / WebAuthn / Passkeys)**.
2. **Email Authentication Protocols (`SPF`, `DKIM`, and `DMARC`)** to block spoofed domains.
3. **Browser Anti-Phishing Filters** (Google Safe Browsing / SmartScreen) and **User Security Awareness**.