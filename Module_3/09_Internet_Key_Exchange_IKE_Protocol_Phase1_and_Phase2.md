# Topic 9: Internet Key Exchange (IKE) Protocol — Architecture, Phase 1 & Phase 2

**Module**: Module 3  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition of IKE

*(Directly asked in RGPV April 2018 Q.5b: "What is Internet Key Exchange (IKE) protocol? Explain in brief.")*

> **Internet Key Exchange (IKE)** is the automated key management protocol used in the **IPsec architecture** (running over **UDP Port 500**, or **UDP Port 4500** for NAT Traversal) to mutually authenticate communicating peers, perform a **Diffie-Hellman key exchange**, and dynamically establish and refresh **IPsec Security Associations (SAs)** and symmetric session keys.

---

## 2. Why Do We Need IKE in IPsec?

Before IPsec can encrypt packets using ESP or authenticate packets using AH, the two routers/hosts must agree on:
- Which encryption algorithm to use (`AES-256`, `3DES`, `ChaCha20`)?
- Which integrity hash to use (`HMAC-SHA256`)?
- What is the 32-bit **SPI** number and the shared **Secret Session Key**?

There are two ways to set up an IPsec SA:
1. **Manual Keying**: The network administrator manually types the SPI and hex secret keys into both routers. This is impractical for more than 2 or 3 routers and insecure because keys never rotate automatically.
2. **Automated Keying via IKE (Standard)**: **IKE** automatically authenticates both peers, negotiates algorithms, generates fresh keys via **Diffie-Hellman**, and periodically re-keys the tunnel every few hours!

---

## 3. Three Protocols Combined Inside IKE (Hybrid Protocol)

IKE (specifically IKEv1) is a hybrid protocol built by combining **three protocols**:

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
| (Defines packet format|    | (Defines Diffie-      |    | (Defines how peers    |
|  & mechanics of how   |    |  Hellman groups & key |    |  authenticate & share |
|  messages are sent)   |    |  determination modes) |    |  key material fast)   |
+-----------------------+    +-----------------------+    +-----------------------+
```

1. **ISAKMP (Internet Security Association and Key Management Protocol)**:
   - Provides the framework, message packet formats, and state-machine payloads for negotiating SAs, **but does not dictate a specific key exchange algorithm by itself**.
2. **Oakley Key Determination Protocol**:
   - A key exchange protocol based on the **Diffie-Hellman algorithm** with added security features: **Cookies** (to prevent DoS/clogging attacks), **Nonces** (to prevent replay attacks), and predefined prime groups (**Oakley Groups**).
3. **SKEME**:
   - A versatile key exchange technique that supports rapid key refreshment and authentication using either public-key certificates or pre-shared keys.

---

## 4. Two-Phase Working of IKE (IKE Phase 1 and IKE Phase 2)

*(Draw this 2-Phase diagram in the exam)*

```
  VPN PEER A (Initiator)                                       VPN PEER B (Responder)
+------------------------+                                   +------------------------+
|                        | <===============================> |                        |
|                        |   IKE PHASE 1:                    |                        |
|                        |   - Mutual Authentication         |                        |
|                        |     (PSK or X.509 Certificates)   |                        |
|                        |   - Diffie-Hellman Exchange       |                        |
|                        |   ==> Creates Bidirectional       |                        |
|                        |       ISAKMP / IKE SA (Control)   |                        |
|                        |                                   |                        |
|                        |   +---------------------------+   |                        |
|                        |   | IKE PHASE 2 (Quick Mode)  |   |                        |
|                        |   | Runs INSIDE encrypted     |   |                        |
|                        |   | Phase 1 Tunnel!           |   |                        |
|                        |   | ==> Creates Two One-Way   |   |                        |
|                        |   |     IPsec SAs (In & Out)  |   |                        |
|                        |   +---------------------------+   |                        |
|                        |                                   |                        |
|                        | ======= IPsec ESP Traffic ======> |                        |
|                        | <====== IPsec ESP Traffic ======= |                        |
+------------------------+                                   +------------------------+
```

---

### Phase 1: Establishing the IKE / ISAKMP SA (Secure Management Tunnel)
- **Goal**: Authenticate both VPN peers and establish a **single bidirectional secure control channel** (called the **IKE SA** or **ISAKMP SA**) that will protect Phase 2 negotiations.
- **Steps Performed in Phase 1**:
  1. Negotiate the Phase 1 cryptographic policy (Encryption, Hash, Authentication method, and Diffie-Hellman Group).
  2. Perform a **Diffie-Hellman Key Exchange** ($g^x \bmod p$ and $g^y \bmod p$) to derive shared keying material.
  3. Perform **Mutual Authentication** of both peers (using a **Pre-Shared Key [PSK]**, **RSA Digital Signatures / X.509 Certificates**, or **EAP**).
- **Two Modes of IKEv1 Phase 1**:
  - **Main Mode (6 Messages — 3 Round Trips)**:
    - Messages 1–2 negotiate crypto algorithms; Messages 3–4 exchange Diffie-Hellman public values and nonces; Messages 5–6 authenticate identities **inside the newly encrypted channel** (protects peer identities from eavesdroppers!).
  - **Aggressive Mode (3 Messages — 1.5 Round Trips)**:
    - Packs proposals, Diffie-Hellman values, nonces, and identities into the very first two messages. **Faster**, but **does not hide peer identities** because identities are sent before encryption starts.

---

### Phase 2: Establishing the IPsec SAs (Quick Mode)
- **Goal**: Use the encrypted Phase 1 channel to negotiate the actual **unidirectional IPsec SAs** (one inbound SA and one outbound SA) that will encrypt user traffic with **ESP** or **AH**.
- **Works in Quick Mode (3 Messages)**:
  1. All Phase 2 messages are **encrypted and authenticated** by the Phase 1 IKE SA.
  2. Peers agree on the IPsec protocol (**ESP** or **AH**), encapsulation mode (**Tunnel** or **Transport**), traffic selectors (which subnets/ports to protect), and **32-bit SPIs**.
  3. Optionally performs a fresh Diffie-Hellman exchange for **Perfect Forward Secrecy (PFS)** and derives the symmetric session keys for ESP/AH.

---

## 5. Comparison: IKEv1 vs. IKEv2

| Feature | IKEv1 (RFC 2409) | IKEv2 (RFC 7296 — Modern Standard) |
| :--- | :--- | :--- |
| **Messages Needed to Establish Tunnel** | **9 Messages** (6 in Main Mode + 3 in Quick Mode) or 6 in Aggressive Mode. | **Only 4 Messages** (`IKE_SA_INIT` [2 msgs] + `IKE_AUTH` [2 msgs]). |
| **Complexity & Bandwidth** | Heavy, complex, multiple modes. | Streamlined, faster, lower latency. |
| **Built-in NAT Traversal & Dead Peer Detection** | Added later as optional extensions. | **Built-in natively** along with MOBIKE (mobile IP roaming). |
| **DoS Protection** | Basic cookies. | Strong stateless cookie puzzle before DH computation. |

---

## 6. Advantages, Disadvantages & Applications

- **Advantages**:
  1. Automates key generation, distribution, and periodic key rotation for thousands of VPN tunnels.
  2. Provides strong mutual authentication and Perfect Forward Secrecy (PFS).
- **Disadvantages**:
  1. Initial handshake adds a few milliseconds of connection setup latency.
  2. Misconfigured policies between multi-vendor firewalls can cause Phase 1/Phase 2 negotiation failures.
- **Applications**:
  1. **Site-to-Site Enterprise IPsec VPNs**, **4G/5G Wi-Fi Calling (ePDG)**, and **Cloud VPN Gateways**.