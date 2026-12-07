# Topic 6: SQL Injection (SQLi) Attack — Real-Life Example, Tools, Types & Prevention

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> **SQL Injection (SQLi)** is a critical server-side web security vulnerability in which an attacker inserts malicious **Structured Query Language (SQL)** statements into user input fields (such as login forms, search boxes, or URL parameters).
> - Because the application concatenates untrusted user input directly into a dynamic SQL query string, the database mistakes the user's input for executable SQL commands—allowing the attacker to **bypass login authentication**, **steal the entire database**, **modify/delete tables**, or **execute OS commands**.

---

## 2. Block Diagram of a SQL Injection Attack

```
+----------------+   1. Enters Username:           +-------------------+   2. Runs Altered Query:      +----------------+
|                |      `admin' OR '1'='1' --`     |                   |   `SELECT * FROM users WHERE  |                |
|    ATTACKER    | ------------------------------> |  VULNERABLE WEB   |    user='admin' OR '1'='1'--` |  SQL DATABASE  |
|   (Browser)    |                                 |  APPLICATION      | ----------------------------> |  (MySQL/Oracle)|
+----------------+                                 +-------------------+                               +----------------+
        ^                                                    ^                                                 |
        | 4. Logged in as ADMIN without Password!            | 3. Condition `'1'='1'` is ALWAYS TRUE!          |
        +----------------------------------------------------+    Database returns Admin Row! <----------------+
```

---

## 3. Step-by-Step Real-Life Example of SQL Injection (Login Bypass)

*(Directly asked in RGPV April 2023 Q.7b: "Which tool is used for SQL injection attack? Write a real-life example of SQL injection?")*

### Scenario: Online Banking / Admin Portal Login Page
Suppose a web application verifies a user's login using the following vulnerable PHP/Java/Python SQL query that concatenates `username` and `password` directly:

```sql
SELECT * FROM users WHERE username = '$user_input' AND password = '$password_input';
```

### How the Attacker Exploits It:
In the **Username** box on the website, instead of typing a normal name, the attacker types:
```sql
admin' OR '1'='1' --
```
*(and types anything random in the Password box)*.

### What the Database Actually Executes:
When the web server substitutes `admin' OR '1'='1' --` into `$user_input`, the SQL query becomes:

```sql
SELECT * FROM users WHERE username = 'admin' OR '1'='1' --' AND password = 'xyz';
```

### Why This Bypasses Authentication (3 Magic Pieces):
1. **Single Quote (`'`)**: Closes the `$user_input` string early right after `'admin'`.
2. **`OR '1'='1'`**: Adds a boolean condition that is **ALWAYS TRUE** ($1 = 1$). Since `FALSE OR TRUE` evaluates to `TRUE`, the `WHERE` clause becomes unconditionally true!
3. **Double Dash (`--` or `#`)**: In SQL, `--` is the **comment operator**. It tells the database to completely **ignore the rest of the query** (so the `AND password = '...'` check is deleted!).
4. **Result**: The query returns the very first row matching `admin`, and the attacker is **logged straight into the Administrator account without knowing the password!**

---

## 4. Destructive Second Example: Stacked Query (`DROP TABLE`)
If an attacker enters:
```sql
admin'; DROP TABLE users; --
```
The database executes two queries back-to-back:
```sql
SELECT * FROM users WHERE username = 'admin'; DROP TABLE users; --';
```
This **permanently deletes the entire `users` table** from the company's database!

---

## 5. Popular Tools Used for SQL Injection Attacks (Asked in RGPV April 2023 Q.7b)

Security testers and attackers use automated tools to detect and exploit SQL Injection flaws:

| Tool Name | Description & How It Is Used |
| :--- | :--- |
| **1. `sqlmap`** *(Most Famous!)* | An open-source, automated Python command-line tool (`sqlmap -u "http://site.com/item.php?id=1" --dbs`) that automatically detects SQLi flaws and dumps entire databases, tables, and password hashes. |
| **2. Burp Suite** | Industry-standard web proxy and vulnerability scanner used to intercept HTTP requests and fuzz parameters with SQLi payloads. |
| **3. Havij** | An automated GUI-based SQL Injection tool that helps testers find and exploit SQLi vulnerabilities easily. |
| **4. OWASP ZAP (Zed Attack Proxy)** | Free open-source web application security scanner that automatically tests URLs and forms for SQL Injection. |
| **5. jSQL Injection** | Lightweight Java-based GUI tool for testing database injection across MySQL, Oracle, PostgreSQL, and MS SQL Server. |

---

## 6. Three Major Types of SQL Injection

1. **In-Band SQLi (Classic SQLi)**:
   - The attacker uses the **same communication channel** to launch the attack and see the dumped results directly on the web page.
   - **Sub-types**:
     - **Error-Based SQLi**: Forces the database to print verbose SQL error messages revealing table names and version info.
     - **UNION-Based SQLi**: Uses the `UNION SELECT` operator (`' UNION SELECT username, password FROM users --`) to append stolen table rows onto the normal page output.
2. **Inferential SQLi (Blind SQLi)**:
   - The web application does **not** display database errors or data on screen. The attacker asks the database **True/False questions** and infers the answer one character at a time:
     - **Boolean-Based Blind SQLi**: Observes whether the page loads normally (`TRUE`) or blank (`FALSE`).
     - **Time-Based Blind SQLi**: Injects `SLEEP(5)` or `WAITFOR DELAY '0:0:5'`. If the page takes 5 seconds to respond, the guessed character is correct!
3. **Out-of-Band (OOB) SQLi**:
   - Forces the database server to make an external **DNS or HTTP request** to an attacker-controlled server to exfiltrate stolen data.

---

## 7. Troubles / Damages an Attacker Can Cause by SQL Injection

*(Directly asked in RGPV April 2018 Q.7b: "What are the trouble that an intruder or attacker can cause by SQL injection?")*

1. **Authentication Bypass (Impersonation)**: Logging into any user or administrator account (`admin' OR '1'='1' --`) without knowing passwords.
2. **Confidentiality Breach (Mass Data Theft)**: Extracting millions of customer credit card numbers, Aadhaar/SSN details, emails, and password hashes using `UNION SELECT`.
3. **Integrity Violation (Unauthorized Data Modification)**: Changing bank account balances, altering student grades, or inserting a fake admin account into the database (`UPDATE` / `INSERT`).
4. **Availability Loss (Data Destruction / DoS)**: Deleting entire database tables (`DROP TABLE`) or wiping records (`DELETE FROM users WHERE 1=1`).
5. **Full Server Operating System Takeover (RCE)**: Using database features like MS SQL Server's **`xp_cmdshell`** or MySQL's **`LOAD_FILE()` / `INTO OUTFILE`** to read `/etc/passwd`, upload a web shell, and execute OS commands!

---

## 8. How to Prevent SQL Injection Attacks

1. **Parameterized Queries / Prepared Statements (100% Effective Primary Defense!)**:
   - Instead of concatenating strings, use **Prepared Statements** with `?` placeholders (`PDO` in PHP, `PreparedStatement` in Java):
     ```java
     PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE username = ? AND password = ?");
     stmt.setString(1, userInput);
     stmt.setString(2, passInput);
     ```
   - **Why it works**: The database compiles the SQL structure **first**, and treats the user input strictly as a **literal data value** (never as executable SQL code).
2. **Stored Procedures** (when properly parameterized).
3. **Input Validation & Whitelisting**: Ensure integer IDs (`?id=5`) are strictly cast to integers before querying.
4. **Principle of Least Privilege on Database Accounts**: Never connect the web app to the database as `root` or `sa`; restrict the web user to only `SELECT/INSERT/UPDATE` on required tables (no `DROP TABLE` or `xp_cmdshell`).
5. **Web Application Firewall (WAF)**: Detects and blocks common SQLi signatures at the network edge.