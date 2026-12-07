# Module III — Solved Previous Year Questions (2018–2024) & 2026 Exam Predictions

> **Note**: Every single question below now also has its own **dedicated, standalone, full-length `.md` file** in this `Module_3/PYQ/` folder! See [`List_of_Questions.md`](./List_of_Questions.md) for the complete index.

---

## Examination April 2024 (`IT801` | Paper Code: `BAK8601`)

### Q.3 (a) What is authentication? How does certificate-based authentication work? *(7 Marks)*
- **Standalone File**: [`01_What_is_Authentication_and_Certificate_Based_Authentication_2024.md`](./01_What_is_Authentication_and_Certificate_Based_Authentication_2024.md)
- **Summary**:
  - **Authentication**: Verifying the claimed identity of a user, client, or server before granting access, and verifying message origin.
  - **Certificate-Based Authentication Working**:
    1. **Enrollment**: User $A$ generates $(PU_A, PR_A)$ and gets an **X.509 Digital Certificate ($\text{Cert}_A$)** signed by a trusted **Certification Authority ($PR_{\text{CA}}$)**.
    2. **Presentation**: User $A$ sends $\text{Cert}_A$ to Server $B$.
    3. **Verification & Challenge**: Server $B$ verifies the CA signature using $PU_{\text{CA}}$, checks validity and revocation (CRL/OCSP), extracts $PU_A$, and sends a random **Challenge Nonce ($R_B$)**.
    4. **Proof of Possession**: User $A$ signs $R_B$ with her **Private Key ($PR_A$)**, and Server $B$ verifies it using $PU_A$.

---

### Q.3 (b) Explain IPsec architecture along with its two basic modes through which it can be used. *(7 Marks)*
- **Standalone File**: [`02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md`](./02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md)
- **Summary**:
  - **IPsec Architecture**: Layer 3 security framework consisting of **Authentication Header (AH — Protocol 51)**, **Encapsulating Security Payload (ESP — Protocol 50)**, **Security Associations (SA)** uniquely identified by `(SPI, Destination IP, AH/ESP ID)`, **SPD & SAD databases**, and **Internet Key Exchange (IKE)**.
  - **Two Basic Modes**:
    1. **Transport (Transfer) Mode**: Encrypts only the upper-layer payload (TCP/UDP + Data) and keeps the Original IP Header intact (used for **Host-to-Host**).
    2. **Tunnel Mode**: Encrypts the **entire original IP packet** and prepends a **New Outer IP Header** with VPN Gateway IPs (used for **Site-to-Site & Remote Access VPNs**).

---

### Q.3 (c) Write short notes on SSL and TSL (TLS). *(7 Marks)*
- **Standalone File**: [`03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md`](./03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md)
- **Summary**:
  - **SSL (Secure Socket Layer)** was developed by Netscape (v2.0, v3.0), and **TLS (Transport Layer Security)** is its standardized IETF successor (TLS 1.0, 1.2, 1.3).
  - **Protocol Stack**: Lower Layer (**Record Protocol** — Fragmentation, Compression, MAC, Encryption) and Upper Layer (**Handshake Protocol**, **Change Cipher Spec Protocol**, **Alert Protocol**).

---

## Examination April 2023 (`IT801` | Paper Code: `BAI8601`)

### Q.5 (a) What is asymmetric authentication? How can asymmetric encryption be used for authentication? *(7 Marks)*
- **Standalone File**: [`04_Asymmetric_Authentication_and_Public_Key_Authentication_2023_2018.md`](./04_Asymmetric_Authentication_and_Public_Key_Authentication_2023_2018.md)
- **Summary**:
  - **Method 1 (Signing Challenge Nonce)**: Verifier sends nonce $R_B \to$ Claimant signs with Private Key $S = E(PR_A, R_B) \to$ Verifier checks $D(PU_A, S) == R_B$.
  - **Method 2 (Decrypting Challenge Nonce)**: Verifier encrypts nonce with Claimant's Public Key $C = E(PU_A, R_B) \to$ Claimant decrypts with Private Key $PR_A$ and returns $R_B$.

---

### Q.5 (b) Where is Kerberos authentication used? Why do we need Kerberos authentication? *(7 Marks)*
- **Standalone File**: [`05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md`](./05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md)

---

### Q.6 (a) What is the importance of transport level security? Why is it called Transport Layer Security? *(7 Marks)*
- **Standalone File**: [`06_Importance_of_Transport_Level_Security_Why_Called_TLS_2023.md`](./06_Importance_of_Transport_Level_Security_Why_Called_TLS_2023.md)

---

### Q.6 (b) What are the 2 modes in IPsec? Explain encapsulating security payload (ESP). *(7 Marks)*
- **Standalone File**: [`07_Two_Modes_in_IPsec_and_Encapsulating_Security_Payload_ESP_2023.md`](./07_Two_Modes_in_IPsec_and_Encapsulating_Security_Payload_ESP_2023.md)

---

## Examination April 2022 (`IT801` | Paper Code: `BAG8601`)

### Q.5 (a) What are Kerberos? Write the working principle of Kerberos? *(7 Marks)*
- **Standalone File**: [`05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md`](./05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md)

### Q.5 (b) What are the application and benefits of IP-security? Explain the architecture of IP-security system? *(7 Marks)*
- **Standalone File**: [`02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md`](./02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md)

### Q.6 (a) Write short notes on: (i) Secure Socket Layer (SSL) (ii) Transport Layer Security (TLS) (iii) Kerberos *(7 Marks)*
- **Standalone Files**: [`03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md`](./03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md) and [`05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md`](./05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md)

### Q.6 (b) What is zero-day attack in cyber security? *(7 Marks)*
- **Standalone File**: [`08_Zero_Day_Attack_in_Cyber_Security_2022.md`](./08_Zero_Day_Attack_in_Cyber_Security_2022.md)

---

## Examination April 2019 (`IT8001` | Paper Code: `BGR8601`)

### Q.5 (a) What is message authentication? Define the classes of message authentication function. *(7 Marks)*
- **Standalone File**: [`09_Message_Authentication_and_Classes_of_Authentication_Functions_2019.md`](./09_Message_Authentication_and_Classes_of_Authentication_Functions_2019.md)

### Q.5 (b) What four requirements were defined by Kerberos? *(7 Marks)*
- **Standalone File**: [`05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md`](./05_Kerberos_Authentication_Working_Requirements_and_Uses_2023_2022_2019.md)

### Q.6 Explain Secure Socket Layer (SSL) and Transport Layer Security (TLS). *(14 Marks)*
- **Standalone File**: [`03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md`](./03_SSL_and_TLS_Protocol_Stack_Handshake_and_Comparison_2024_2022_2019.md)

---

## Examination April 2018 (`IT-32` | Paper Code: `BP8601`)

### Q.5 (a) What is the significance of authentication in the era of IT? How authentication can be achieved in public key cryptography? *(7 Marks)*
- **Standalone File**: [`04_Asymmetric_Authentication_and_Public_Key_Authentication_2023_2018.md`](./04_Asymmetric_Authentication_and_Public_Key_Authentication_2023_2018.md)

### Q.5 (b) What is Internet Key Exchange (IKE) protocol? Explain in brief. *(7 Marks)*
- **Standalone File**: [`10_Internet_Key_Exchange_IKE_Protocol_2018.md`](./10_Internet_Key_Exchange_IKE_Protocol_2018.md)

### Q.6 (a) Explain tunnel & transfer (transport) modes of IP security. *(7 Marks)*
- **Standalone File**: [`02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md`](./02_IPsec_Architecture_Applications_Benefits_and_Two_Modes_2024_2022_2018.md)

### Q.6 (b) SSL can also involve client-side authentication (using the client's digital certificate). Which is one way of certificate-based authentication, however, this is not full-proof. Why is this the case? *(7 Marks)*
- **Standalone File**: [`11_Client_Side_SSL_Certificate_Authentication_Why_Not_Foolproof_2018.md`](./11_Client_Side_SSL_Certificate_Authentication_Why_Not_Foolproof_2018.md)

---

## 2026 High-Probability Predicted Questions (Module 3)

### Predicted Q.1: Explain One-Way vs. Mutual Authentication, Password-Based vs. Shared Secret-Based Authentication, Centralized Authentication & Eavesdropping. *(7 Marks)*
- **Standalone File**: [`12_One_Way_vs_Mutual_Authentication_Shared_Secret_and_Centralized_Auth_2026.md`](./12_One_Way_vs_Mutual_Authentication_Shared_Secret_and_Centralized_Auth_2026.md)