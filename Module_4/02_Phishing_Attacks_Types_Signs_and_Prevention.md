# Topic 2: Phishing Attacks — Meaning, Types, Warning Signs & Prevention

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **Phishing** is a social-engineering cyberattack in which an attacker **masquerades (disguises themselves) as a trusted, legitimate organization** (such as a bank, government portal, payment app, or IT department) using **disguised emails, SMS messages, and fake look-alike websites** to trick victims into revealing sensitive information like usernames, passwords, credit card numbers, or OTPs.

---

## 2. Why Is It Called "Phishing"? (Asked in RGPV April 2023 Q.8a)

There are **two exact reasons** behind the name **"Phishing"** (coined around 1995–1996):
1. **Analogy to "Fishing" in Water**:
   - Just like a fisherman throws a **baited hook** into the water hoping that at least a few fish will bite, a cybercriminal sends out thousands of **disguised emails (bait)** hoping that a few victims will click the link (**hook**) and get caught.
2. **Why Spelled with `"Ph"` Instead of `"F"`?**:
   - The `"Ph"` spelling is a tribute to **"Phone Phreaking"** (*Phreakers*), the earliest generation of 1970s hackers who manipulated telephone switches using audio tones. Early hackers routinely replaced the letter `"F"` with `"Ph"`.

---

## 3. Block Diagram: How a Phishing Attack Works (3 Stages)

```
+-------------------+       1. Sends Disguised Email       +-------------------+
|                   |   ("Urgent! Your SBI KYC Expired!    |                   |
|     ATTACKER      |    Click: http://sbi-kyc-update.xyz")|   VICTIM USER     |
| (Cybercriminal)   | -----------------------------------> | (Clicks the Link) |
+-------------------+                                      +-------------------+
          ^                                                          |
          |                                                          | 2. Opens Link
          | 4. Attacker Steals Credentials                           v
          |    & Logs into Real Bank!                      +-------------------+
          |                                                | MASQUERADED (FAKE)|
          +----------------------------------------------- | CLONED WEBSITE    |
                    3. Victim Enters Username,             | (Looks 100% like  |
                       Password, Card No. & OTP            |  Real Bank Page)  |
                                                           +-------------------+
```

### Step-by-Step Mechanism of Phishing:
1. **Stage 1 — The Lure / Bait (Disguised Message)**:
   - The attacker sends a spoofed email or SMS creating **fear, urgency, or greed** (e.g., *"Your bank account will be blocked in 2 hours"* or *"You won an iPhone refund"*).
2. **Stage 2 — The Hook (Masqueraded Website)**:
   - The message contains a hyperlink leading to a **masqueraded (cloned) website** controlled by the attacker (e.g., `https://hdfcbank-verify-login.com` instead of `hdfcbank.com`).
3. **Stage 3 — The Catch (Credential Harvesting & Abuse)**:
   - The victim types their login password, PIN, or OTP into the fake form. The attacker captures the credentials in real time and drains the victim's real account.

---

## 4. Seven Major Types of Phishing Attacks (Asked in RGPV April 2022 Q.7a)

```
                         +-----------------------------+
                         |     TYPES OF PHISHING       |
                         +-----------------------------+
                                        |
     +----------+----------+------------+-----------+----------+----------+
     |          |          |            |           |          |
     v          v          v            v           v          v          v
 [1.Bulk]   [2.Spear]  [3.Whaling]  [4.Clone]  [5.Vishing] [6.Smishing] [7.Pharming]
```

1. **Bulk / Deceptive Phishing (Spray-and-Pray)**:
   - Untargeted mass emails sent to millions of random users pretending to be a popular bank, Netflix, Amazon, or PayPal.
2. **Spear Phishing (Targeted Phishing)**:
   - Highly customized phishing aimed at **one specific individual or organization**. The attacker researches the victim on LinkedIn/social media and includes their real name, job title, and colleague names to make the email look 100% genuine.
3. **Whaling (CEO Fraud)**:
   - A special form of Spear Phishing targeting **"big fish"**—such as **CEOs, CFOs, Directors, or high-ranking officials**—to authorize huge wire transfers or leak corporate trade secrets.
4. **Clone Phishing**:
   - The attacker takes a **legitimate email** that the victim previously received, makes an almost identical copy (**clone**) of it, replaces the legitimate attachment or link with a malicious one, and re-sends it claiming *"Here is the updated invoice link."*
5. **Vishing (Voice Phishing)**:
   - Phishing conducted over **telephone voice calls** or VoIP (e.g., a scammer calling pretending to be from RBI/Bank Customer Care asking for your 6-digit OTP or CVV).
6. **Smishing (SMS Phishing)**:
   - Phishing conducted via **SMS text messages or WhatsApp** containing shortened malicious links (`bit.ly/...`) about fake electricity bill disconnection or parcel delivery.
7. **Pharming (Phishing without a Lure)**:
   - Instead of relying on the user to click a fake email link, the attacker poisons the **DNS server cache** or modifies the victim's local `hosts` file so that typing the real URL (`www.mybank.com`) automatically redirects to the attacker's fake IP address!

---

## 5. Warning Signs of Phishing Attacks (Asked in RGPV April 2022 Q.7a)

1. **Mismatched or Look-Alike Domain Names (Typosquatting)**:
   - Sender address or website URL uses subtle spelling tricks like `support@paypa1.com` (number `1` instead of `l`) or `sbi-online.security-verify.xyz`.
2. **Artificial Sense of Urgency or Threat**:
   - Phrases like *"Immediate Action Required: Your account will be suspended within 24 hours!"* designed to make the victim panic and act without thinking.
3. **Generic Greetings**:
   - Starting with *"Dear Valued Customer"* or *"Dear Account Holder"* instead of your registered name.
4. **Requests for Confidential Credentials**:
   - Asking for passwords, PINs, CVV numbers, or OTPs via email/phone (legitimate banks never ask for these).
5. **Suspicious Attachments or Shortened Hyperlinks**:
   - Hovering the mouse over the button shows a completely different destination URL than the text displayed, or includes `.exe`, `.scr`, or macro-enabled `.docm` attachments.
6. **Poor Grammar or Unusual Sender Address**:
   - Official-looking bank logo, but sent from a free `@gmail.com` or random foreign domain.

---

## 6. Phishing Prevention Techniques & Which Is Most Effective (Asked in RGPV April 2019 Q.7a)

### Four Layers of Phishing Prevention:
1. **Phishing-Resistant Multi-Factor Authentication (FIDO2 / WebAuthn / Passkeys)**:
   - Uses cryptographic hardware security keys (like YubiKey) or device passkeys bound strictly to the **exact domain name** in the browser.
2. **User Security Awareness & Simulated Phishing Training**:
   - Training employees and users to inspect URLs, never share OTPs, and verify urgent payment requests over a separate phone call.
3. **Email Authentication Protocols (SPF, DKIM, and DMARC)**:
   - **SPF** (Sender Policy Framework), **DKIM** (DomainKeys Identified Mail), and **DMARC** allow mail servers to cryptographically verify whether an email truly came from the claimed domain and block spoofed emails.
4. **Browser Anti-Phishing Filters & AI Email Gateways**:
   - Google Safe Browsing and Microsoft SmartScreen block newly registered masqueraded phishing domains in real time.

### Which Prevention Technique Is MOST Effective and Why?
> **Most Effective Defense**: **Cryptographic Domain-Bound Multi-Factor Authentication (FIDO2 / WebAuthn)** combined with **Continuous User Awareness Training**.
> - **Why?** Even if a human is tricked by a clever Spear Phishing email and clicks a masqueraded website, a **FIDO2 / Passkey authenticator checks the actual browser domain cryptographically** and **refuses to send the login token** to a fake domain (`fake-bank.com` $\neq$ `real-bank.com`), completely stopping the attack even when human judgment fails!