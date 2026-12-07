# PYQ 10: What Is Internet Key Exchange (IKE) Protocol? Explain in Brief

**Module**: Module 3 (Authentication, Kerberos, IPsec, IKE, SSL & TLS)  
**Asked in University Exam**:
- **April 2018 — Q.5 (b) [7 Marks]**: *What is Internet Key Exchange (IKE) protocol? Explain in brief.*

---

## Complete Exam Answer

### 1. Definition of Internet Key Exchange (IKE) Protocol
> **Internet Key Exchange (IKE)** is the standard automated key management protocol used in the **IPsec architecture** (operating over **UDP Port 500**, and **UDP Port 4500** when NAT is present).
> - Its purpose is to **mutually authenticate** communicating IPsec peers, perform a **Diffie-Hellman key agreement**, and dynamically establish, negotiate, and refresh **IPsec Security Associations (SAs)** and symmetric session keys.

---

### 2. Why IKE Is Needed in IPsec
Before two VPN routers or hosts can encrypt packets using **ESP** or authenticate them using **AH**, they need to agree on encryption algorithms, integrity hashes, 32-bit SPIs, and shared secret keys.
- Manual key configuration does not scale and never rotates keys.
- **IKE automates the entire process**, generating fresh session keys via Diffie-Hellman and rotating keys periodically.

---

### 3. Three Protocols Combined in IKE (Architecture Diagram)

```
              +---------------------------------------------------+
              |      INTERNET KEY EXCHANGE (IKE) PROTOCOL         |
              |             (Runs on UDP Port 500)                |
              +---------------------------------------------------+
                                        |
         +------------------------------+------------------------------+
         |                              |                              |
         v                              v                              v
+-----------------------+    +-----------------------+    +-----------------------+
|      1. ISAKMP        |    |       2. OAKLEY       |    |       3. SKEME        |
| (Defines message      |    | (Defines Diffie-      |    | (Defines public-key / |
|  payload formats & SA |    |  Hellman groups,      |    |  PSK authentication & |
|  negotiation states)  |    |  cookies & nonces)    |    |  fast key refreshing) |
+-----------------------+    +-----------------------+    +-----------------------+
```

1. **ISAKMP (Internet Security Association and Key Management Protocol)**: Defines the packet formats, payloads, and state machine for creating and deleting SAs.
2. **Oakley Key Determination Protocol**: Uses the **Diffie-Hellman** algorithm enhanced with anti-clogging **Cookies** (to stop DoS attacks) and **Nonces** (to stop replay attacks).
3. **SKEME**: Provides mechanisms for peer authentication and rapid key refreshment.

---

### 4. Two-Phase Working of IKE (Phase 1 & Phase 2)

```
  VPN ROUTER A                                                VPN ROUTER B
+--------------+                                            +--------------+
|              | <=== IKE PHASE 1 (Main / Aggressive) ====> |              |
|              |      - Diffie-Hellman + Mutual Auth        |              |
|              |      ==> Creates Bidirectional IKE SA      |              |
|              |                                            |              |
|              | <=== IKE PHASE 2 (Quick Mode) ===========> |              |
|              |      - Runs inside encrypted Phase 1 SA    |              |
|              |      ==> Creates Two One-Way IPsec SAs     |              |
+--------------+                                            +--------------+
```

#### Phase 1: Establishing the IKE / ISAKMP SA
- **Goal**: Authenticate both VPN endpoints (using Pre-Shared Keys or X.509 Digital Certificates) and perform a Diffie-Hellman exchange to create a **bidirectional encrypted management channel (IKE SA)**.
- Operates in two modes in IKEv1:
  1. **Main Mode (6 messages)**: Encrypts peer identities to protect against eavesdropping.
  2. **Aggressive Mode (3 messages)**: Faster setup (fewer messages), but sends identities in cleartext before encryption starts.

#### Phase 2: Establishing the IPsec SAs (Quick Mode)
- **Goal**: Runs **inside the encrypted Phase 1 tunnel** (using **3 messages in Quick Mode**) to negotiate the actual **unidirectional IPsec SAs** (one inbound SA and one outbound SA) and generate fresh symmetric session keys for **ESP** or **AH** traffic.

---

### 5. Advantages & Applications
- **Advantages**:
  1. Eliminates manual key distribution; supports **Perfect Forward Secrecy (PFS)** and anti-DoS cookies.
  2. **IKEv2** reduces the entire setup from 9 messages down to **4 messages** and includes built-in NAT Traversal.
- **Applications**:
  1. **Site-to-Site Enterprise IPsec VPNs**, **Cloud VPC VPNs**, and **4G/5G Wi-Fi Calling (VoWiFi)**.