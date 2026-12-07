# Module V — Syllabus: Web Security, HTTP, Cookies, Penetration Testing, Firewalls & Intrusion Detection Systems

**Subject:** Information and Cyber Security (`IT-801`)  
**Module Number:** Module V

---

## Official RGPV Syllabus Text

> **Module V:**  
> Web Issue: Introduction, Uniform Resource Locator/uniform resource identify, HTTP, Cookies, Web security problem, Penetration Testing, Firewalls:- functionality, Polices and Access Control, Packet filters, Application level gateway, Encrypted tunnel, Security architecture, Introduction to intrusion detection system.

---

## Detailed Topic & Sub-Topic Checklist

1. **Web Security Introduction: URI & URL**
   - Uniform Resource Identifier (URI) vs. Uniform Resource Locator (URL) vs. URN
   - Structure/Syntax of a URL (`scheme://user:pass@host:port/path?query#fragment`)
   - Security risks in URLs (Open Redirects, Directory Traversal `../`, sensitive data in query strings)
2. **HTTP Protocol & Its Security Weaknesses**
   - How HTTP works (Stateless Request-Response protocol over TCP Port 80)
   - Security Weaknesses in HTTP (Cleartext transmission, lack of authentication, vulnerability to MitM, header manipulation)
   - Mitigation via HTTPS (HTTP over TLS on Port 443)
3. **Cookies and Web Cache**
   - What are HTTP Cookies? (Session Cookies vs. Persistent Cookies)
   - Security Risks with Cookies (Session Hijacking, XSS Cookie Theft, CSRF) & Secure Flags (`HttpOnly`, `Secure`, `SameSite`)
   - Web Cache & Cache Poisoning / Sensitive Data Caching
4. **Web Security Problems & Internet Security Problems**
   - Client-side threats, Server-side threats, and Network transit threats (OWASP Top 10 overview)
5. **Penetration Testing (Pen Testing)**
   - Definition, White-Box vs. Black-Box vs. Grey-Box Pen Testing
   - All 5 Phases of Penetration Testing Methodology (Reconnaissance, Scanning, Gaining Access/Exploitation, Maintaining Access, Covering Tracks & Reporting)
6. **Firewalls: Functionality, Design Principles, Policies & Types**
   - Definition & Working Principle of a Firewall
   - Firewall Design Principles (4 core principles)
   - Firewall Policies & Access Control Lists (Inbound/Outbound Rules, Default-Deny vs. Default-Allow)
   - **Types of Firewalls:**
     1. Packet-Filtering Firewall (Stateless Layer 3/4)
     2. Stateful Inspection Firewall
     3. Application-Level Gateway (Proxy Firewall — Layer 7)
     4. Circuit-Level Gateway
7. **Encrypted Tunnel & Security Architecture (DMZ / Screened Subnet)**
   - VPN Encrypted Tunneling
   - Demilitarized Zone (DMZ) / Screened Subnet Security Architecture
8. **Introduction to Intrusion Detection System (IDS), Intruders & Honeypots**
   - Classes of Intruders (Masquerader, Misfeasor, Clandestine User)
   - Intrusion Detection System (IDS): Host-based (HIDS) vs. Network-based (NIDS); Signature-based vs. Anomaly-based
   - Benefits & Applications of IDS
   - Honeypots (Low-interaction vs. High-interaction Honeypots)