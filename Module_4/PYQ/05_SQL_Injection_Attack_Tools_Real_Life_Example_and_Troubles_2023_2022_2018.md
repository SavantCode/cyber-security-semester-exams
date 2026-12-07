# PYQ 5: SQL Injection Attack — Tools Used, Real-Life Example & Troubles Caused

**Module**: Module 4 (Software Vulnerabilities, Email Security & Malware)  
**Asked in University Exams**:
- **April 2023 — Q.7 (b) [7 Marks]**: *Which tool is used for SQL injection attack? Write a real-life example of SQL injection?*
- **April 2022 — Q.7 (b) [7 Marks]**: *Describe in detail SQL injection attack.*
- **April 2018 — Q.7 (b) [7 Marks]**: *What are the trouble that an intruder or attacker can cause by SQL injection?*

---

## Complete Exam Answer

### 1. Definition of SQL Injection (SQLi)
> **SQL Injection (SQLi)** is a critical server-side web security vulnerability in which an attacker inserts malicious **SQL (Structured Query Language)** statements into user-supplied input fields (such as login forms, search bars, or URL parameters) to manipulate the backend database.

---

### 2. Block Diagram of a SQL Injection Attack

```
+--------------+   1. Inputs: `admin' OR '1'='1' --`   +-------------------+   2. Runs Modified SQL Query   +--------------+
|   ATTACKER   | ------------------------------------> |  VULNERABLE WEB   | -----------------------------> | SQL DATABASE |
|  (Browser)   |                                       |  APPLICATION      |                                |   SERVER     |
+--------------+                                       +-------------------+                                +--------------+
       ^                                                         ^                                                 |
       | 4. Logs in as Admin / Dumps Database!                   | 3. Condition `'1'='1'` is ALWAYS TRUE!          |
       +---------------------------------------------------------+    Returns Admin Account / All Rows <-----------+
```

---

### 3. Real-Life Example of SQL Injection (Login Authentication Bypass)

*(Directly answers April 2023 Q.7b)*

Suppose an e-commerce or banking login page verifies credentials using a dynamically concatenated SQL query:
```sql
SELECT * FROM users WHERE username = '$user' AND password = '$password';
```
- **Attacker's Input**: In the Username field, the attacker enters:
  ```sql
  admin' OR '1'='1' --
  ```
- **Resulting SQL Query Executed by Database**:
  ```sql
  SELECT * FROM users WHERE username = 'admin' OR '1'='1' --' AND password = '123';
  ```
- **How It Works**:
  1. The single quote (`'`) closes the username string literal.
  2. **`OR '1'='1'`** injects a condition that is **always TRUE**.
  3. **`--`** (SQL comment operator) comments out the entire `AND password = '...'` check!
  4. **Result**: The query evaluates to `TRUE` and logs the attacker directly into the **`admin`** account without knowing the password!

---

### 4. Tools Used for SQL Injection Attack (Directly answers April 2023 Q.7b)

1. **`sqlmap` (Most Widely Used Tool)**:
   - An open-source automated Python tool (`sqlmap -u "http://site.com/page.php?id=1" --dbs --dump`) that automatically detects SQLi vulnerabilities and dumps database tables and password hashes.
2. **Burp Suite**:
   - Web security proxy and scanner used to intercept HTTP requests and inject SQL payloads.
3. **Havij**:
   - Automated GUI-based SQL Injection tool for extracting database schemas and rows.
4. **OWASP ZAP (Zed Attack Proxy)** and **jSQL Injection**.

---

### 5. Troubles / Damages an Attacker Can Cause by SQL Injection

*(Directly answers April 2018 Q.7b)*

1. **Authentication Bypass (Impersonation)**:
   - Logging in as any user or administrator without knowing their password (`' OR '1'='1' --`).
2. **Confidential Data Theft (Breach of Confidentiality)**:
   - Using `UNION SELECT` to steal millions of customer credit card numbers, passwords, personal records, and trade secrets.
3. **Unauthorized Data Modification (Breach of Integrity)**:
   - Altering account balances, changing product prices, or inserting rogue administrator accounts using `UPDATE` and `INSERT`.
4. **Database Destruction / Denial of Service (Breach of Availability)**:
   - Permanently deleting tables or wiping entire databases using stacked queries (`'; DROP TABLE users; --`).
5. **Operating System Takeover (Remote Code Execution)**:
   - Reading sensitive server files (`/etc/passwd`) or executing OS shell commands via database features like MS SQL Server's **`xp_cmdshell`**.

---

### 6. Prevention / Defense Against SQL Injection
1. **Parameterized Queries (Prepared Statements)**: Separates SQL code from user data using `?` placeholders so input is never executed as SQL commands.
2. **Input Validation & Whitelisting**.
3. **Principle of Least Privilege** on database accounts (restricting `DROP` and `xp_cmdshell`).