# PYQ 5: Write Short Notes on Uniform Resource Identifier (URI) and Uniform Resource Locators (URL)

**Module**: Module 5 (Web Security & Firewalls)  
**Asked in University Exam**:
- **April 2023 — Q.9 (iv) [3.5 Marks]**: *Write short note on: Uniform Resource Identifier (URI).*
- **April 2023 — Q.10 (ii) [3.5 Marks]**: *Write short note on: Uniform Resource Locators (URL).*

---

## Complete Exam Answer

---

### Part (i): Uniform Resource Identifier (URI)

#### 1. Definition of URI
> A **Uniform Resource Identifier (URI)** (defined in **RFC 3986**) is a standardized string of characters used to **uniquely identify** any abstract or physical resource on the Internet—either by its **location (URL)**, its **persistent name (URN)**, or both.

#### 2. Relationship Diagram: URI, URL, and URN
A URI is the **parent superset** divided into two subsets:
1. **URL (Uniform Resource Locator)**: Identifies a resource by its **network location and access protocol** (e.g., `https://www.rgpv.ac.in/index.html`).
2. **URN (Uniform Resource Name)**: Identifies a resource by a **permanent, location-independent name** within a formal namespace (e.g., `urn:isbn:978-0136097044`).

```
+-------------------------------------------------------------------------+
|                  URI (Uniform Resource Identifier)                      |
|            "Identifies any resource by Name, Location, or Both"         |
|                                                                         |
|    +---------------------------------+   +-------------------------+    |
|    |  URL (Uniform Resource Locator) |   |  URN (Uniform Resource  |    |
|    |  Specifies WHERE & HOW to       |   |       Name)             |    |
|    |  fetch the resource             |   |  Specifies persistent   |    |
|    |                                 |   |  NAME only              |    |
|    |  https://rgpv.ac.in/exam.pdf    |   |  urn:isbn:0-486-27557-4 |    |
|    +---------------------------------+   +-------------------------+    |
+-------------------------------------------------------------------------+
```
- **Key Rule**: *Every URL is a URI, and every URN is a URI, but not every URI is a URL.*

---

### Part (ii): Uniform Resource Locator (URL)

#### 1. Definition of URL
> A **Uniform Resource Locator (URL)** (colloquially called a **Web Address**) is a specific type of URI that specifies **where** a web resource resides on a computer network and **the exact protocol mechanism** (`http`, `https`, `ftp`) used to retrieve it.

#### 2. Anatomical Structure / Syntax Diagram of a URL

```
  https://www.rgpv.ac.in:443/academics/syllabus.pdf?branch=IT&sem=8#module5
  \___/   \____________/ \_/\_____________________/ \_____________/ \_____/
    |           |         |            |                   |           |
 1.Scheme     2.Host    3.Port       4.Path             5.Query    6.Fragment
(Protocol)   (Domain)             (File Route)        (Parameters)  (Anchor)
```

1. **Scheme (Protocol)**: Specifies the communication protocol (`http://`, `https://`, `ftp://`, `mailto:`).
2. **Host (Domain Name / IP)**: The DNS domain name (`www.rgpv.ac.in`) or IP address of the web server.
3. **Port Number (`:80` or `:443`)**: The TCP port on the server (default `80` for HTTP, `443` for HTTPS).
4. **Path (`/academics/syllabus.pdf`)**: The hierarchical directory and file location on the server.
5. **Query String (`?branch=IT&sem=8`)**: Key-value parameters sent to dynamic server scripts.
6. **Fragment (`#module5`)**: Scrolls to a specific section inside the webpage (processed purely in the browser).

---

### 3. Comparison Table: URI vs. URL

| S.No. | Parameter | Uniform Resource Identifier (URI) | Uniform Resource Locator (URL) |
| :--- | :--- | :--- | :--- |
| **1.** | **Scope** | Superset (includes both URLs and URNs). | Subset of URI focused on network location. |
| **2.** | **Purpose** | Uniquely **identifies** a resource. | **Locates** a resource and tells **how to fetch** it. |
| **3.** | **Protocol Required?** | Not mandatory (e.g., `urn:isbn:...`). | Mandatory (`http://`, `https://`, `ftp://`). |
| **4.** | **Example** | `urn:oasis:names:tc:SAML:2.0` | `https://www.rgpv.ac.in/Index.aspx` |

---

### 4. Security Issues with URLs
1. **Directory Traversal (`../`)**: Manipulating URL paths (`?file=../../../etc/passwd`) to read unauthorized server files.
2. **Sensitive Data in Query Strings**: Putting passwords or tokens in URL query parameters exposes them in browser history and server logs.
3. **Phishing / Typosquatting**: Using deceptive look-alike URLs (`www.rnicrosoft.com`) to trick users.