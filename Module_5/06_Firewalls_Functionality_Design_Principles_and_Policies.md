# Topic 6: Firewalls — Functionality, Design Principles, Policies & Access Control

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Firewall** is a dedicated hardware device or software security system placed at the boundary (perimeter) between a **trusted internal network (Private LAN)** and an **untrusted external network (the Public Internet)** that monitors, filters, and controls all incoming and outgoing network traffic based on a predefined set of security rules (**Access Control Policy**).

### Easy Real-Life Analogy to Remember
Think of a **Security Guard at the Main Gate of a Gated University Campus**:
- There is a high boundary wall around the campus so nobody can jump over from the side; **everyone must enter and exit through the single Main Gate** (**Choke Point**).
- The guard holds a **Rulebook (Firewall Policy)**:
  - Students with valid college ID cards are **Allowed (`PERMIT`)**.
  - Unknown strangers or banned vehicles are **Blocked (`DENY / DROP`)**.

---

## 2. Block Diagram: Working Principle of a Firewall

*(Always draw this Choke-Point diagram in any Firewall question)*

```
+------------------------+            +----------------------+            +-------------------------+
|                        |            |       FIREWALL       |            |                         |
|   UNTRUSTED EXTERNAL   | ===> ====> |  (Perimeter Choke    | ===> ====> |    TRUSTED INTERNAL     |
|        NETWORK         |  Incoming  |        Point)        |  Permitted |        NETWORK          |
|   (Public Internet)    |  Traffic   |                      |  Traffic   |  (Corporate LAN / DBs)  |
|                        |            |  [Checks ACL Rules]  |            |                         |
+------------------------+            +----------------------+            +-------------------------+
                                                 |
                                                 | Malicious / Unauthorized Packets
                                                 v
                                       [ DROPPED / BLOCKED ]
                                       (Logged to Security Audit)
```

---

## 3. Core Functionality of a Firewall

1. **Single Choke Point Enforcement**: Funnels all traffic entering or leaving the internal network through a single inspection point so no packet can bypass security checks.
2. **Access Control & Packet Filtering**: Inspects IP addresses, TCP/UDP port numbers, connection states, and application payloads to `ALLOW` or `DENY` traffic.
3. **Network Address Translation (NAT)**: Hides the private IP addresses (`192.168.x.x` or `10.x.x.x`) of internal computers from the outside Internet so hackers cannot directly scan internal hosts.
4. **Security Event Logging & Auditing**: Records blocked connection attempts, port scans, and bandwidth spikes to alert network administrators.
5. **VPN Endpoint (Encrypted Tunneling)**: Terminates IPsec or SSL VPN tunnels for secure branch-office and remote-worker connectivity.

---

## 4. Four Firewall Design Principles (William Stallings Standard)

*(Directly asked in RGPV April 2022 Q.9a and April 2019 Q.9 — Memorize these 4 points word-for-word!)*

To be effective against network attacks, every firewall must be designed around **4 fundamental principles**:

1. **Principle 1 — All Traffic Must Pass Through the Firewall (Single Choke Point)**:
   - All traffic from inside to outside, and from outside to inside, **must physically or logically pass through the firewall**.
   - If an employee connects an unauthorized 5G modem or rogue Wi-Fi router behind the firewall, attackers can bypass the firewall completely!
2. **Principle 2 — Only Traffic Authorized by the Local Security Policy May Pass**:
   - The firewall must enforce the organization's formal security policy by inspecting every packet/connection and permitting **only** explicitly authorized traffic.
3. **Principle 3 — The Firewall Itself Must Be Immune to Penetration**:
   - Because the firewall sits directly on the hostile Internet perimeter, it is the #1 target for hackers.
   - Therefore, the firewall must run on a **hardened, minimal Trusted Operating System** with all unnecessary services turned off, no user accounts, and regular security patches.
4. **Principle 4 — Defense-in-Depth & Default-Deny Posture**:
   - The firewall should follow the principle of **Least Privilege (Default-Deny)**—blocking everything that is not explicitly needed for business operations.

---

## 5. Firewall Policies and Access Control Lists (ACLs)

### A. Two Fundamental Firewall Policy Postures
When a packet does not match any specific rule in the table, the firewall applies its **Default Policy** at the bottom of the list:

| Policy Type | Rule Philosophy | Security Level | Where Used |
| :--- | :--- | :--- | :--- |
| **1. Default-Deny Policy (Whitelisting / Restrictive)** | *"That which is NOT expressly permitted is prohibited."* Everything is blocked by default; admins open only specific required ports (e.g., Port 80, 443). | **Very High Security** (Industry Standard) | Banks, Enterprises, Cloud Servers, Government Networks. |
| **2. Default-Allow Policy (Blacklisting / Permissive)** | *"That which is NOT expressly prohibited is permitted."* Everything is allowed by default; admins block only known bad ports/IPs. | **Low Security** (Dangerous against new attacks) | Home routers, open university Wi-Fi. |

---

### B. Inbound vs. Outbound Access Control Rules
- **Inbound Filtering (Ingress Filtering)**: Controls traffic coming from the **External Internet $\rightarrow$ Internal LAN** (e.g., allowing public users to reach only the company's Web Server on Port 443, while blocking external access to the internal SQL Database on Port 3306).
- **Outbound Filtering (Egress Filtering)**: Controls traffic going from the **Internal LAN $\rightarrow$ External Internet** (e.g., blocking employees from using BitTorrent, blocking malware command-and-control callbacks, and preventing内部 hosts from sending packets with spoofed source IP addresses).

---

### C. Example of a Firewall Access Control List (ACL) Rule Table

*(Write this clean ACL table in the exam to illustrate Firewall Policies & Access Control)*

| Rule # | Direction | Source IP | Destination IP | Protocol | Dest Port | Action | Purpose |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | Inbound | `Any` | `203.0.113.10` (Web) | TCP | `443` (HTTPS) | **ALLOW** | Allow public users to visit company HTTPS website |
| **2** | Inbound | `Any` | `192.168.1.0/24` | TCP | `22` (SSH) | **DENY** | Block external hackers from SSH-ing into internal PCs |
| **3** | Outbound | `192.168.1.0/24` | `Any` | TCP | `80, 443` | **ALLOW** | Allow internal employees to browse the web |
| **4** | Both | `Any` | `Any` | Any | `Any` | **DENY** | **Implicit Default-Deny Rule** (Drops all other traffic) |

- **Top-Down First-Match Execution**: A firewall reads the ACL table sequentially from **Rule 1 downwards** and executes the **very first rule** that matches the packet.

---

## 6. Advantages & Disadvantages of Firewalls (What a Firewall Can and Cannot Do)

### Advantages (Capabilities of a Firewall)
1. **Blocks Unauthorized External Access**: Stops port scanners, network worms, and unauthorized remote logins (`Telnet`/`SSH`/`RDP`) at the perimeter.
2. **Centralized Security Management**: Easier to enforce security rules on one central perimeter firewall than configuring 5,000 individual desktop PCs.
3. **Centralized Logging & Alerting**: Provides a single audit trail of all incoming attack attempts.

### Disadvantages (Limitations — What a Firewall CANNOT Do!)
1. **Cannot Protect Against Malicious Insiders**: If an angry employee inside the LAN copies a database onto a USB pen drive, a perimeter firewall never sees that traffic.
2. **Cannot Stop Attacks That Bypass the Firewall**: Traffic over personal mobile hotspots or infected USB drives completely bypasses the firewall.
3. **Cannot Stop Application-Layer Logic Attacks over Allowed Ports**: If Port 443 (HTTPS) is open for a website, a basic network firewall will happily allow an **SQL Injection** packet through on Port 443 unless a **Web Application Firewall (WAF)** is used.
4. **Cannot Decrypt End-to-End Encrypted Malware without SSL Inspection**: Malware hidden inside encrypted HTTPS downloads cannot be scanned unless the firewall performs TLS inspection.

---

## 7. Real-World Applications
1. **Enterprise Perimeter Defense**: Hardware firewalls (Cisco ASA, Palo Alto, Fortinet FortiGate) protecting corporate headquarters.
2. **Cloud Security Groups**: AWS Security Groups and Azure Network Security Groups (NSGs) protecting cloud virtual machines.
3. **Host-Based Personal Firewalls**: Windows Defender Firewall and Linux `iptables` / `ufw` protecting individual laptops and servers.