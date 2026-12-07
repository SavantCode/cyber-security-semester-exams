

## [2.5.0] - 2025-05-15

### Added
- **Root Quick Revision Cheat Sheet (`Quick_Revision_Cheat_Sheet.md`)**:
  - Created a comprehensive 15-minute exam-morning revision guide in the root folder covering all algorithm parameters (DES, 3DES, AES, RSA, Diffie-Hellman, DSS, ECC, MD5, SHA-1, SHA-256), classical & public-key numerical recipes (with solved 2019–2024 answers), block cipher mode formulas, Kerberos 6-step summary, IPsec/IKE/TLS tables, software vulnerability payloads & defenses, and firewall/IDS/intruder quick tables.
- Linked `Quick_Revision_Cheat_Sheet.md` at the top of `README.md`.

---

## [2.4.0] - 2025-05-15

### Added
- **Module 3 Standalone Syllabus Topic Files (`Module_3/01_...` to `10_...`)**:
  - Created 10 detailed, self-contained `.md` topic files covering Authentication Fundamentals & the 3 Classes of Message Authentication Functions, One-Way vs. Mutual Authentication & Reflection Attack, Password-Based vs. Certificate-Based Authentication (X.509 & PKI), Shared Secret vs. Asymmetric Authentication, Authentication & Key Agreement (AKA) + Centralized Authentication + Eavesdropping, Kerberos Authentication Protocol (4 Requirements, 3 Entities & 6-Step Ticket Exchange), IPsec Architecture (SA, SPI, SPD, SAD, AH & ESP Packet Format), IPsec Transport Mode vs. Tunnel Mode, Internet Key Exchange (IKE Phase 1 & Phase 2), and SSL/TLS Protocol Stack & 4-Phase Handshake.
- **Module 3 Standalone Solved PYQ Files (`Module_3/PYQ/01_...` to `12_...` + `List_of_Questions.md`)**:
  - Created `Module_3/PYQ/List_of_Questions.md` and 12 individual self-contained solved question files covering every Module 3 question from April 2024, April 2023, April 2022, April 2019, April 2018, and 2026 Predictions.
- **Updated Master `README.md`**:
  - Added full clickable navigation links to all 51 standalone topic files and 65 standalone solved PYQ files across `Module_1` through `Module_5`.

---

## [2.3.0] - 2025-05-15

### Added
- **Module 4 Standalone Syllabus Topic Files (`Module_4/01_...` to `10_...`)**:
  - Created 10 detailed, self-contained topic `.md` files covering Software Vulnerabilities Overview & 6 Root Causes, Phishing Attacks (Meaning, Why Called Phishing, 7 Types, Warning Signs & Prevention), Buffer Overflow Vulnerability (Call Stack Layout, Stack Smashing & 4 Defenses), Format String Attack (Role of Call Stack & `%x`, `%s`, `%n` Attacks), Cross-Site Scripting (Stored, Reflected & DOM-Based XSS), SQL Injection (Real-Life Login Bypass, Tools `sqlmap`/Burp/Havij, Types & Prepared Statements), Email Security Services & Establishing Keys (PGP Web of Trust vs. S/MIME X.509 PKI), PGP & S/MIME Signing/Encryption Pipelines, Computer Viruses (4 Phases & Types) & Worms (**SQL Slammer Worm** Case Study), and Malware Taxonomy (Ransomware, Trojans, **Trap Doors / Backdoors**, Logic Bombs & Rootkits).
- **Module 4 Standalone Solved PYQ Files (`Module_4/PYQ/01_...` to `12_...` + `List_of_Questions.md`)**:
  - Updated `Module_4/Syllabus.md`, `Module_4/PYQ/Solved_PYQs_and_2026_Predictions.md`, and created `Module_4/PYQ/List_of_Questions.md` along with 12 self-contained solved exam question files covering every Module 4 question from April 2024, April 2023, April 2022, April 2019, April 2018, and 2026 Predictions.

---

## [2.2.0] - 2025-05-15

### Added
- **Module 5 Standalone Syllabus Topic Files (`Module_5/01_...` to `10_...`)**:
  - Created 10 detailed, self-contained `.md` topic files covering URI vs. URL vs. URN & URL Attacks, HTTP Protocol & Its 5 Security Weaknesses (plus HTTPS), HTTP Cookies (`HttpOnly`, `Secure`, `SameSite`) & Web Cache Security, Web Security Problems vs. Internet Security Problems, Penetration Testing (Black/White/Grey-Box & All 5 Phases), Firewalls Functionality, 4 Design Principles & ACL Policies, All 4 Types of Firewalls (Packet Filter, Stateful, Circuit-Level, Application-Level Gateway), Deep-Dive Comparison of Filter-Based vs. Proxy-Based Firewalls, Encrypted VPN Tunnels & DMZ (Screened Subnet) Security Architecture, and Intrusion Detection Systems (IDS), 3 Classes of Intruders (Masquerader, Misfeasor, Clandestine User) & Honeypots.
- **Module 5 Standalone Solved PYQ Files (`Module_5/PYQ/01_...` to `13_...` + `List_of_Questions.md`)**:
  - Created `Module_5/PYQ/List_of_Questions.md` and 13 individual self-contained solved question files for every Module 5 university exam question from April 2024, April 2023, April 2022, April 2019, April 2018, and 2026 Predictions, and updated `Module_5/Syllabus.md` and `Module_5/PYQ/Solved_PYQs_and_2026_Predictions.md`.

---

## [2.1.0] - 2025-05-15

### Added
- **Module 2 Standalone Syllabus Topic Files (`Module_2/01_...` to `10_...`)**:
  - Created 10 detailed, self-contained topic `.md` files covering Principle of Public Key Cryptography, Number Theory & Euler's Totient Function, RSA Algorithm with 3 Solved Numericals & C++ Code, Diffie-Hellman Key Exchange & Man-in-the-Middle Attack, Message Digest & Cryptographic Hash Functions (with Birthday Attack), MD5 Algorithm, Secure Hash Algorithm (SHA-1/SHA-2), Digital Signatures, Digital Signature Standard (DSS) & Attacks, and Elliptic Curve Cryptography (ECC).
- **Module 2 Standalone Solved PYQ Files (`Module_2/PYQ/01_...` to `14_...` + `List_of_Questions.md`)**:
  - Created `Module_2/PYQ/List_of_Questions.md` and 14 individual solved question files for every Module 2 question from April 2024, April 2023, April 2022, April 2019, April 2018, and 2026 Predictions.

---

## [2.0.0] - 2025-05-15

### Added
- Rebuilt **Module 1** into completely self-contained, individual `.md` files for every single syllabus topic and every single PYQ question (zero cross-references, written in simple, exam-ready English with Definitions, ASCII Diagrams, Step-by-Step Working, Advantages, Disadvantages, and Applications):
  - **Module 1 Syllabus & Topic Index**: `Module_1/Syllabus.md`
  - **11 Standalone Module 1 Topic Files**:
    - `Module_1/01_Basics_of_Cryptography.md`
    - `Module_1/02_Secret_Key_vs_Public_Key_Cryptography.md`
    - `Module_1/03_Types_of_Attacks_in_Cryptography.md`
    - `Module_1/04_Substitution_Ciphers.md`
    - `Module_1/05_Transposition_Ciphers.md`
    - `Module_1/06_Block_Ciphers_and_Stream_Ciphers.md`
    - `Module_1/07_Confusion_and_Diffusion.md`
    - `Module_1/08_Data_Encryption_Standard_DES.md`
    - `Module_1/09_DES_Round_Function_and_S_Box.md`
    - `Module_1/10_Block_Cipher_Modes_of_Operation.md`
    - `Module_1/11_Confidentiality_Integrity_and_Availability_CIA_Triad.md`
  - **Module 1 PYQ Index & 14 Standalone Solved Question Files (`Module_1/PYQ/`)**:
    - `Module_1/PYQ/List_of_Questions.md`
    - `Module_1/PYQ/01_Types_of_Attacks_in_Cryptography_2024_2023_2018.md` through `14_DES_Round_Function_Double_DES_and_Triple_DES_2026.md`

---

## [1.0.0] - 2025-05-15

### Added
- Created complete RGPV `IT-801` (Information and Cyber Security) university exam study repository organized into `Module_1` through `Module_5`.
- Added `Syllabus.md` inside each module folder (`Module_1` to `Module_5`) with the official RGPV syllabus text and a detailed sub-topic checklist.
- Added `Detailed_Topics_Notes.md` inside each module folder covering every syllabus topic in exam-ready format (Simple Definition, ASCII Block/Flow Diagrams, Working Steps, Advantages, Disadvantages, Real-World Applications, and Comparison Tables).
- Added `PYQ/Solved_PYQs_and_2026_Predictions.md` inside each module folder (`Module_1/PYQ` to `Module_5/PYQ`) with complete solved answers to all questions from April 2024, April 2023, April 2022, April 2019, and April 2018 RGPV papers, including step-by-step solved numericals (Hill Cipher, RSA, Diffie-Hellman, Euler's Totient Function, Euclidean GCD) and C++/Java implementations.
- Added root `README.md` master navigation guide and `.gitignore`.
