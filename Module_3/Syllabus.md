# Module III — Syllabus: Authentication, Kerberos, IPsec, IKE, SSL & TLS

**Subject:** Information and Cyber Security (`IT-801`)  
**Module Number:** Module III

---

## Official RGPV Syllabus Text

> **Module III:**  
> Authentication: One way Authentication, password based, certificate based, Mutual Authentication, shared secret based, Asymmetric based, Authentication and key agreement, centralized Authentication, eavesdropping, Kerberos, IP security overview:- security association & Encapsulating security payload, tunnel and transfer modes, internet key exchange protocol, Secure Socket Layer(SSL), Transport Layer Security (TLS).

---

## Detailed Topic & Sub-Topic Checklist

1. **Authentication Fundamentals**
   - Definition of Entity Authentication vs. Message Authentication
   - Classes of Message Authentication Functions (Message Encryption, MAC, Hash Function)
2. **One-Way Authentication vs. Mutual Authentication**
   - One-Way Authentication (only client or only server authenticates)
   - Mutual (Two-Way) Authentication (both parties verify each other)
   - Reflection Attack & Challenge-Response with Nonces
3. **Authentication Methods**
   - **Password-Based Authentication:** Cleartext, Hashed + Salted, Dictionary/Rainbow Table Attacks
   - **Certificate-Based Authentication:** X.509 Digital Certificates, Certificate Authority (CA), PKI, Client-Side SSL Limitations
   - **Shared Secret-Based (Symmetric) Authentication:** Challenge-Response using shared key $K_{AB}$
   - **Asymmetric-Based Authentication:** Challenge-Response using Public/Private Key pairs
4. **Authentication and Key Agreement (AKA), Centralized Authentication & Eavesdropping**
   - Establishing fresh session keys during authentication
   - Centralized Authentication (KDC, RADIUS, TACACS+, Kerberos)
   - Eavesdropping & Man-in-the-Middle resistance
5. **Kerberos Authentication Protocol**
   - Why Kerberos is needed & the 4 Core Requirements defined by Kerberos
   - 3 Key Entities: Authentication Server (AS), Ticket Granting Server (TGS), Application Server (V)
   - 6-Step Kerberos Ticket Exchange Diagram
6. **IP Security (IPsec) Overview & Architecture**
   - Applications & Benefits of IPsec
   - Security Association (SA), Security Parameter Index (SPI), SAD & SPD
   - Authentication Header (AH) vs. Encapsulating Security Payload (ESP)
   - **Two Modes of IPsec:** Transport (Transfer) Mode vs. Tunnel Mode
7. **Internet Key Exchange (IKE) Protocol**
   - Phase 1 (Main Mode / Aggressive Mode — ISAKMP SA) and Phase 2 (Quick Mode — IPsec SA)
8. **Secure Socket Layer (SSL) & Transport Layer Security (TLS)**
   - Why it is called Transport Layer Security
   - SSL/TLS Protocol Stack (Record Protocol, Handshake Protocol, Change Cipher Spec, Alert Protocol)
   - 4-Phase SSL/TLS Handshake Diagram
   - Comparison: SSL vs. TLS