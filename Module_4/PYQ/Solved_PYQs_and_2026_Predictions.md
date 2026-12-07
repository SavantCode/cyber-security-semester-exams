# Module IV — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.4 (a) You must be aware of masqueraded websites and disguised email messages. Kindly state the activity termed for such cases. Also explain this attack in short.
**Answer:**

#### 1. Name of the Activity
The activity involving masqueraded (fake look-alike) websites and disguised email messages to steal sensitive user credentials is termed **Phishing** (a **Phishing Attack**).

#### 2. Explanation of Phishing Attack
* **Definition:** Phishing is a social-engineering and technical spoofing attack where cybercriminals impersonate a legitimate, trustworthy organization (such as a bank, payment gateway, government portal, or corporate IT helpdesk) via disguised emails, SMS, or messages.
* **How It Works (Step-by-Step):**
  1. **Bait (Disguised Email):** The attacker sends an urgent email (e.g., *"Your bank account KYC has expired; verify immediately"*) containing a hyperlink.
  2. **Hook (Masqueraded Website):** When the victim clicks the link, they are directed to a cloned, masqueraded website (e.g., `https://secure-hdfcbank-login.com`) that looks visually identical to the genuine website.
  3. **Catch (Credential Harvesting):** The victim enters their username, password, credit card number, or OTP, which is immediately captured by the attacker's server and used to hijack the victim's real account.
* **Types:** Spear Phishing (targeted), Whaling (targeting executives), Clone Phishing, Vishing (voice), Smishing (SMS).
* **Countermeasures:** Multi-Factor Authentication (FIDO2/WebAuthn), SPF/DKIM/DMARC email verification, browser anti-phishing filters, and user awareness.

*(Include the Phishing Attack Diagram from Section 2 of `Module_4/Detailed_Topics_Notes.md`.)*

---

### Q.4 (b) What are various attacks of format string vulnerability? Discuss the role of stack in format string attack.
**Answer:**
*(Refer to Section 4 of `Module_4/Detailed_Topics_Notes.md` for complete explanation of `printf(user_input)`, the Call Stack diagram showing how `printf` walks up the stack when format specifiers are injected without arguments, and the 4 attacks: **1. Viewing Stack Memory (`%x`), 2. Reading Arbitrary Memory (`%s`), 3. Program Crash / DoS (`%s%s%s%s`), and 4. Overwriting Arbitrary Memory (`%n`)**).*

---

### Q.4 (c) Write a note on Slammer worm and Trap Doors.
**Answer:**
*(Refer to Section 8.3 and Section 8.5 of `Module_4/Detailed_Topics_Notes.md` for detailed notes on the **SQL Slammer Worm** [2003, 376-byte single UDP packet on Port 1434 exploiting MS SQL Server buffer overflow, infecting 75,000 hosts in 10 minutes] and **Trap Doors / Backdoors** [undocumented secret entry points bypassing authentication, developer debugging hooks vs. malware backdoors, and prevention]).*

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.7 (a) What is XSS and explain different types of XSS? `[CO4]`
**Answer:** *(Refer to Section 5 of `Module_4/Detailed_Topics_Notes.md` for Cross-Site Scripting definition, architecture diagram, and detailed explanation of **1. Stored (Persistent) XSS, 2. Reflected (Non-Persistent) XSS, and 3. DOM-Based XSS**, plus prevention methods).*

---

### Q.7 (b) Which tool is used for SQL injection attack? Write a real-life example of SQL injection? `[CO4]`
**Answer:** *(Refer to Section 6 of `Module_4/Detailed_Topics_Notes.md` for SQLi tools [`sqlmap`, Burp Suite, Havij, OWASP ZAP] and the step-by-step real-life login bypass example using `admin' OR '1'='1' --`).*

---

### Q.8 (a) What is phishing attack in cyber security? Why is it called phishing? `[CO4]`
**Answer:** *(Refer to Section 2 of `Module_4/Detailed_Topics_Notes.md` for Phishing definition, diagram, and the two reasons why it is called "Phishing" [fishing with bait/lures + "Ph" from Phone Phreaking]).*

---

### Q.8 (b) What is software vulnerability attack? Explain the cause of software vulnerability attack? `[CO4]`
**Answer:** *(Refer to Section 1 of `Module_4/Detailed_Topics_Notes.md` for Software Vulnerability definition and the 5 root causes: lack of input validation, unsafe memory management [buffer overflow], broken authentication, improper access control, and misconfigurations).*

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.7 (a) What is meant by phishing attack? Explain types of phishing? Also explain signs of phishing attacks. `[CO3]`
**Answer:** *(Refer to Section 2 of `Module_4/Detailed_Topics_Notes.md` for definition, 7 types of phishing [Bulk, Spear, Whaling, Clone, Vishing, Smishing, Pharming], and 5 warning signs of phishing).*

### Q.7 (b) Describe in detail SQL injection attack. `[CO3]`
**Answer:** *(Refer to Section 6 of `Module_4/Detailed_Topics_Notes.md`).*

### Q.8 (a) Explain Worms, Viruses and Malware in brief? `[CO4]`
**Answer:** *(Refer to Section 8 of `Module_4/Detailed_Topics_Notes.md`, including the 4 virus phases and the Virus vs. Worm comparison table).*

### Q.8 (b) How does format string attack work? `[CO3]`
**Answer:** *(Refer to Section 4 of `Module_4/Detailed_Topics_Notes.md`).*

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.7 (a) Think and write about offering phishing prevention techniques. Which one of them would be most effective and why? `[CO4]`
**Answer:** *(Refer to Section 2 of `Module_4/Detailed_Topics_Notes.md` for the 4 prevention techniques and why **Phishing-Resistant MFA (FIDO2 / WebAuthn)** + **User Awareness** is the most effective defense).*

### Q.7 (b) Explain worms and malware. `[CO4]`
**Answer:** *(Refer to Section 8 of `Module_4/Detailed_Topics_Notes.md`).*

### Q.8 Define the following attacks in detail: (i) Cross site scripting (XSS) (ii) Format string attack `[CO4]`
**Answer:** *(Refer to Section 5 and Section 4 of `Module_4/Detailed_Topics_Notes.md`).*

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.7 (b) What are the trouble that an intruder or attacker can cause by SQL injection?
**Answer:** *(Refer to Section 6 of `Module_4/Detailed_Topics_Notes.md` for the 4 major damages: Authentication Bypass, Data Exfiltration/Theft, Data Tampering/Deletion (`DROP TABLE`), and Remote OS Command Execution).*

### Q.8 (a) How authentication and message integrity can be acquired using S/MIME scheme for E-mail security?
**Answer:** *(Refer to Section 7 of `Module_4/Detailed_Topics_Notes.md` for S/MIME step-by-step diagram showing how hashing the email with SHA-256 and signing it with the Sender's Private Key $PR_A$ achieves both **Authentication of Source** and **Message Integrity**).*

### Q.8 (b) Write a note on malware.
**Answer:** *(Refer to Section 8 of `Module_4/Detailed_Topics_Notes.md`).*