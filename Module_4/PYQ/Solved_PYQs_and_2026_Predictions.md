# Module IV — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

Every question below also has its own **dedicated, standalone full-length `.md` file** inside this `Module_4/PYQ/` folder (see [`List_of_Questions.md`](./List_of_Questions.md)).

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.4 (a) You must be aware of masqueraded websites and disguised email messages. Kindly state the activity termed for such cases. Also explain this attack in short. *(7 Marks)*
- **Standalone File**: [`01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md`](./01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md)
- **Summary Answer**:
  - **Term**: **Phishing (Phishing Attack)**.
  - **Mechanism**:
    1. **Bait (Disguised Email)**: Attacker sends an urgent spoofed email (*"Your KYC has expired"*).
    2. **Hook (Masqueraded Website)**: Victim clicks the link and lands on a cloned look-alike login page.
    3. **Catch (Credential Theft)**: Victim enters username, password, card details, or OTP, which the attacker steals to hijack the real account.

---

### Q.4 (b) What are various attacks of format string vulnerability? Discuss the role of stack in format string attack. *(7 Marks)*
- **Standalone File**: [`02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md`](./02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md)
- **Summary Answer**:
  - Occurs when `printf(user_input)` is used instead of `printf("%s", user_input)`.
  - **Role of the Stack**: `printf()` advances its internal stack pointer by 4/8 bytes up the Call Stack for every `%` specifier it sees. When the attacker supplies specifiers without matching arguments, `printf()` walks up the Call Stack reading/writing local variables, canaries, EBP, and the **Saved Return Address (EIP)**.
  - **4 Attacks**:
    1. **Viewing Stack Memory (`%x` / `%p`)**
    2. **Reading Arbitrary Memory (`%s`)**
    3. **Crashing the Program / DoS (`%s%s%s%s%s`)**
    4. **Overwriting Arbitrary Memory / Code Execution (`%n`)**

---

### Q.4 (c) Write a note on Slammer worm and Trap Doors. *(7 Marks)*
- **Standalone File**: [`03_Slammer_Worm_and_Trap_Doors_Backdoors_2024.md`](./03_Slammer_Worm_and_Trap_Doors_Backdoors_2024.md)
- **Summary Answer**:
  - **SQL Slammer Worm (2003)**: Exploited a stack buffer overflow in MS SQL Server 2000 Resolution Service on **UDP Port 1434** using a **single 376-byte connectionless UDP packet**, infecting 75,000+ hosts in 10 minutes and living 100% in RAM.
  - **Trap Doors (Backdoors)**: Secret, undocumented entry points in software/OS that bypass normal authentication (created either as forgotten developer debugging hooks or planted by malware).

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.7 (a) What is XSS and explain different types of XSS? *(7 Marks)*
- **Standalone File**: [`04_Cross_Site_Scripting_XSS_and_Different_Types_of_XSS_2023_2019.md`](./04_Cross_Site_Scripting_XSS_and_Different_Types_of_XSS_2023_2019.md)
- **Summary Answer**: Covers Cross-Site Scripting cookie-theft workflow and **1. Stored (Persistent) XSS**, **2. Reflected (Non-Persistent) XSS**, and **3. DOM-Based XSS**.

### Q.7 (b) Which tool is used for SQL injection attack? Write a real-life example of SQL injection? *(7 Marks)*
- **Standalone File**: [`05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md`](./05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md)
- **Summary Answer**: Tools: **`sqlmap`**, **Burp Suite**, **Havij**, **OWASP ZAP**. Real-life login bypass: `admin' OR '1'='1' --`.

### Q.8 (a) What is phishing attack in cyber security? Why is it called phishing? *(7 Marks)*
- **Standalone File**: [`01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md`](./01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md)

### Q.8 (b) What is software vulnerability attack? Explain the cause of software vulnerability attack? *(7 Marks)*
- **Standalone File**: [`06_Software_Vulnerability_Attack_and_Causes_2023.md`](./06_Software_Vulnerability_Attack_and_Causes_2023.md)

### Q.9 (ii) & (iii) Write short notes on: (ii) Ransomware attack (iii) Viruses and worms. *(7 Marks)*
- **Standalone Files**: [`08_Ransomware_Attack_Working_and_Prevention_2023.md`](./08_Ransomware_Attack_Working_and_Prevention_2023.md) and [`07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md`](./07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md)

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.7 (a) What is meant by phishing attack? Explain types of phishing? Also explain signs of phishing attacks. *(7 Marks)*
- **Standalone File**: [`01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md`](./01_Phishing_Masqueraded_Websites_Why_Called_Phishing_and_Types_2024_2023_2022.md)

### Q.7 (b) Describe in detail SQL injection attack. *(7 Marks)*
- **Standalone File**: [`05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md`](./05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md)

### Q.8 (a) Explain Worms, Viruses and Malware in brief? *(7 Marks)*
- **Standalone File**: [`07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md`](./07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md)

### Q.8 (b) How does format string attack work? *(7 Marks)*
- **Standalone File**: [`02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md`](./02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md)

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.7 (a) Think and write about offering phishing prevention techniques. Which one of them would be most effective and why? *(7 Marks)*
- **Standalone File**: [`09_Phishing_Prevention_Techniques_and_Most_Effective_Defense_2019.md`](./09_Phishing_Prevention_Techniques_and_Most_Effective_Defense_2019.md)

### Q.7 (b) Explain worms and malware. *(7 Marks)*
- **Standalone File**: [`07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md`](./07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md)

### Q.8 Define the following attacks in detail: (i) Cross site scripting (XSS) (ii) Format string attack *(14 Marks)*
- **Standalone Files**: [`04_Cross_Site_Scripting_XSS_and_Different_Types_of_XSS_2023_2019.md`](./04_Cross_Site_Scripting_XSS_and_Different_Types_of_XSS_2023_2019.md) and [`02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md`](./02_Format_String_Vulnerability_Attacks_and_Role_of_Stack_2024_2022_2019.md)

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.7 (b) What are the trouble that an intruder or attacker can cause by SQL injection? *(7 Marks)*
- **Standalone File**: [`05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md`](./05_SQL_Injection_Attack_Tools_Real_Life_Example_and_Troubles_2023_2022_2018.md)

### Q.8 (a) How authentication and message integrity can be acquired using S/MIME scheme for E-mail security? *(7 Marks)*
- **Standalone File**: [`10_SMIME_Email_Authentication_and_Message_Integrity_2018.md`](./10_SMIME_Email_Authentication_and_Message_Integrity_2018.md)

### Q.8 (b) Write a note on malware. *(7 Marks)*
- **Standalone File**: [`07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md`](./07_Worms_Viruses_and_Malware_in_Detail_2022_2019_2018.md)

---

## 2026 Predicted High-Probability Questions (Module 4)

### Predicted Q.1: Explain Buffer Overflow Vulnerability in detail with Call Stack diagram and prevention techniques. *(7 Marks)*
- **Standalone File**: [`11_Buffer_Overflow_Vulnerability_Stack_Layout_and_Prevention_2026.md`](./11_Buffer_Overflow_Vulnerability_Stack_Layout_and_Prevention_2026.md)

### Predicted Q.2: Explain the five Security Services of E-mail, Establishing Keys, Privacy, Authentication, Integrity, and Non-Repudiation. *(7 Marks)*
- **Standalone File**: [`12_Email_Security_Five_Services_Establishing_Keys_Privacy_and_NonRepudiation_2026.md`](./12_Email_Security_Five_Services_Establishing_Keys_Privacy_and_NonRepudiation_2026.md)