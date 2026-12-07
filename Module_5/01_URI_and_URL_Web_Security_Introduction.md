# Topic 1: Web Security Introduction — URI, URL, and URN

**Module**: Module 5  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definitions

The World Wide Web (WWW) relies on a universal naming and addressing system defined by **RFC 3986** so that web browsers can locate and fetch billions of documents, images, and APIs across the Internet.

### A. Uniform Resource Identifier (URI)
> A **Uniform Resource Identifier (URI)** is a compact sequence of characters used to **uniquely identify** an abstract or physical resource on the Internet—either by its **location**, its **name**, or both.

### B. Uniform Resource Locator (URL)
> A **Uniform Resource Locator (URL)** is the most common **subset of a URI** that not only identifies a web resource, but also specifies **where it is located** on the network and **which protocol (access mechanism)** is used to retrieve it (e.g., `https://www.rgpv.ac.in/Index.aspx`).

### C. Uniform Resource Name (URN)
> A **Uniform Resource Name (URN)** is a subset of a URI that identifies a resource strictly by a **persistent, location-independent unique name** within a formal namespace (such as `urn:isbn:978-0136097044` for a book), without specifying where to find it on the internet.

---

## 2. Easy Real-Life Analogy to Remember

Think of finding a **Person**:
- **URN (Name Only)** = **Person's Aadhaar Number or Full Name** (*"Rahul Sharma, Aadhaar #1234-5678"*). It tells you **who** the person is permanently, even if he moves to a new city, but does not tell you how to reach his house.
- **URL (Location + How to Reach)** = **Street Address** (*"Take NH-46 Highway to House No. 42, MP Nagar, Bhopal"*). It tells you **where** the person is located and **which road (protocol)** to take to reach him.
- **URI (Parent Term)** = Any identifier that uniquely identifies the person (covers **both** Name [URN] and Address [URL]).
  - **Golden Rule for Exam**: *"Every URL is a URI, but not every URI is a URL!"*

---

## 3. Venn Diagram: Relationship Between URI, URL, and URN

*(Always draw this diagram when asked about URI or URL in the exam)*

```
+-------------------------------------------------------------------------+
|                  URI (Uniform Resource Identifier)                      |
|            "Identifies any resource by Name, Location, or Both"         |
|                                                                         |
|    +---------------------------------+   +-------------------------+    |
|    |  URL (Uniform Resource Locator) |   |  URN (Uniform Resource  |    |
|    |                                 |   |       Name)             |    |
|    |  Specifies WHERE & HOW to       |   |  Specifies persistent   |    |
|    |  fetch the resource             |   |  NAME independent of    |    |
|    |                                 |   |  location               |    |
|    |  Example:                       |   |  Example:               |    |
|    |  https://rgpv.ac.in/exam.pdf    |   |  urn:isbn:0-486-27557-4 |    |
|    +---------------------------------+   +-------------------------+    |
+-------------------------------------------------------------------------+
```

---

## 4. Anatomical Structure / Syntax of a URL

A complete URL consists of **7 distinct components**:

```
  https://student:pass123@www.rgpv.ac.in:443/results/btech.php?sem=8&branch=IT#top
  \___/   \_____________/ \____________/ \_/\________________/ \_____________/ \_/
    |            |              |         |         |                 |         |
 1.Scheme   2.User Info      3.Host    4.Port    5.Path            6.Query   7.Fragment
(Protocol) (Deprecated!)   (Domain/IP)          (File/Dir)       (Parameters) (Anchor)
```

### Detailed Breakdown of Each URL Component:
1. **Scheme (Protocol)**:
   - Indicates the network protocol the browser must use to fetch the resource.
   - *Examples*: `http://` (Unencrypted Web), `https://` (Encrypted Web over TLS), `ftp://` (File Transfer), `mailto:` (Email).
2. **User Info (`username:password@`)** *(Optional & Deprecated)*:
   - Historically used to pass login credentials directly in the URL. Now blocked by modern browsers because credentials appear in plaintext in browser history and server logs.
3. **Host (Domain Name or IPv4/IPv6 Address)**:
   - Identifies the specific web server hosting the resource (e.g., `www.rgpv.ac.in` or `192.168.1.10`). Resolved via **DNS (Domain Name System)**.
4. **Port Number (`:80`, `:443`)**:
   - The TCP port on the server listening for connections. Default is **Port 80** for HTTP and **Port 443** for HTTPS (usually omitted if default).
5. **Path (`/results/btech.php`)**:
   - Specifies the hierarchical directory and file route on the web server.
6. **Query String (`?sem=8&branch=IT`)**:
   - Starts with a question mark (`?`) and passes key-value pairs separated by ampersands (`&`) to dynamic server scripts.
7. **Fragment Identifier (`#top`)**:
   - Starts with a hash (`#`) and points to a specific section/anchor *inside* the downloaded HTML page. **Important Security Note**: The `#fragment` is processed purely inside the client browser and is **never sent to the web server**!

---

## 5. Comparison Table: URI vs. URL vs. URN

| S.No. | Parameter | URI (Uniform Resource Identifier) | URL (Uniform Resource Locator) | URN (Uniform Resource Name) |
| :--- | :--- | :--- | :--- | :--- |
| **1.** | **Full Form** | Uniform Resource Identifier | Uniform Resource Locator | Uniform Resource Name |
| **2.** | **Role** | Parent superset that identifies any resource. | Subset of URI that gives the **network location** and protocol. | Subset of URI that gives a **permanent name** independent of location. |
| **3.** | **Contains Protocol?** | May or may not contain a network retrieval protocol. | **Always** begins with a retrieval protocol (`http`, `https`, `ftp`). | Does **not** specify a network retrieval protocol (`urn:`). |
| **4.** | **Broken Link Risk** | Depends on whether it is a URL or URN. | If the file is moved to another server/folder, the URL breaks (`404 Not Found`). | Never changes even if the document moves to a different server. |
| **5.** | **Example** | `https://example.com` or `urn:ietf:rfc:3986` | `https://www.google.com:443/search?q=ics` | `urn:isbn:978-0133354690` |

---

## 6. Web Security Risks & Attacks Associated with URLs

Because users and web servers trust URLs to navigate and pass data, attackers frequently manipulate URLs to launch **5 major attacks**:

1. **Directory (Path) Traversal Attack (`../`)**:
   - An attacker modifies the file path parameter in a URL using dot-dot-slash (`../`) sequences to escape the web root folder and read confidential OS files:
     ```
     http://vulnerable-site.com/download.php?file=../../../../etc/passwd
     ```
2. **Sensitive Data Exposure in URL Query Strings**:
   - If developers pass passwords, session tokens, or credit card numbers inside `GET` query parameters (`?user=rahul&password=Secret123`), those secrets are permanently leaked in **browser history, proxy logs, Wi-Fi sniffers, and HTTP `Referer` headers**.
3. **Open Redirect Vulnerability**:
   - An attacker crafts a genuine-looking link on a trusted site that redirects the victim to a malicious phishing site:
     ```
     https://trusted-bank.com/login?redirect=https://evil-phishing-bank.com
     ```
4. **URL Spoofing, Typosquatting & Homograph Attacks**:
   - Attackers register look-alike domain names (e.g., `www.micr0soft.com` or Cyrillic `аpple.com`) to trick users into entering credentials on masqueraded websites.
5. **Reflected Cross-Site Scripting (XSS) & SQL Injection via URL**:
   - Injecting `<script>` tags or `' OR 1=1 --` directly into URL query parameters (`?id=1' OR '1'='1`).

---

## 7. Advantages, Disadvantages & Applications

### Advantages of URI / URL Addressing
1. **Universal Global Addressing**: Allows any browser on Earth to fetch any document using a simple text string.
2. **Human-Readable Hierarchy**: Domain names and folder paths are easy to read and organize.
3. **Protocol Agnostic**: Supports HTTP, HTTPS, FTP, Mailto, and WebSocket (`wss://`) in the same format.

### Disadvantages / Security Limitations
1. **Visible to Shoulder Surfing & Logs**: Everything in a URL is visible in the address bar and stored in server/proxy access logs even when using HTTPS!
2. **Easy to Obfuscate**: Attackers can hide malicious URLs using URL shorteners (`bit.ly`) or hex percent-encoding (`%3Cscript%3E`).

### Real-World Applications
1. **Web Browsing & Hyperlinks**: Navigating websites via HTML `<a href="...">` tags.
2. **RESTful Web APIs**: Mobile apps and microservices communicate with cloud backends using structured endpoint URLs.
3. **Digital Library & Publishing Cataloging**: Using URNs (`urn:isbn`, `doi:`) to permanently index research papers and books.