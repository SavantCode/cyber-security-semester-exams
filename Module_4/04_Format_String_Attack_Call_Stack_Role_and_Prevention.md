# Topic 4: Format String Attack — Vulnerable Code, Role of Stack & Various Attacks

**Module**: Module 4  
**Subject**: Information and Cyber Security (IT-801)  

---

## 1. Simple Definition

> A **Format String Attack** is a software vulnerability in C/C++ programs that occurs when **unchecked user input is passed directly as the format string parameter** to formatting functions like `printf()`, `sprintf()`, `fprintf()`, or `syslog()`.
> - An attacker can inject special **format specifiers** (such as **`%x`**, **`%s`**, and **`%n`**) into the input string to **read secret data off the Call Stack**, **crash the program**, or **overwrite arbitrary memory addresses** to hijack program execution.

---

## 2. Safe Code vs. Vulnerable Code (Write This in Every Exam Answer!)

In C, `printf()` uses a **Format String** containing format specifiers (`%s`, `%d`, `%x`) to know how many arguments to read from the Call Stack and how to format them:

### A. Safe Code (Correct Usage)
```c
// SAFE: Format string "%s" is hardcoded by the programmer.
// If user_input contains "%x %x", it is printed literally as plain text "%x %x".
printf("%s", user_input);
```

### B. Vulnerable Code (Format String Bug!)
```c
// VULNERABLE: Programmer omitted "%s" and passed user_input directly as the format string!
// If user_input contains "%x %x %x %n", printf() interprets them as active commands!
printf(user_input);
```

---

## 3. Role of the Call Stack in a Format String Attack

*(Directly asked in RGPV April 2024 Q.4b: "What are various attacks of format string vulnerability? Discuss the role of stack in format string attack.")*

### How `printf()` Normally Uses the Stack
When a C program calls `printf("Age: %d, ID: %x", age, id);`, the compiler pushes the arguments onto the **Call Stack** in reverse order:
1. For every `%` specifier it encounters in the format string, `printf()` moves its **internal stack pointer** up by 4 bytes (or 8 bytes on 64-bit) to fetch the next argument from the Call Stack.

### What Happens When the Attacker Supplies Format Specifiers Without Arguments?
When the code is `printf(user_input);`, the programmer pushed **ZERO extra arguments** onto the stack—only the pointer to `user_input` is on the stack!
- However, if the attacker enters `user_input = "%x %x %x %x"`, `printf()` sees **four `%x` specifiers** and blindly assumes four integer arguments are waiting on the stack.
- `printf()` advances its internal stack pointer up the **Call Stack**, reading and printing whatever confidential local variables, passwords, cryptographic keys, frame pointers, and return addresses happen to be sitting in the caller's stack frame!

### Diagram: Role of the Call Stack in Format String Vulnerability

```
     LOW MEMORY ADDRESS
     +-------------------------------------------------------+
     | Top of Stack: Pointer to Format String (user_input)   | <-- printf() starts here
     +-------------------------------------------------------+
     | Stack Word 1: Local Variable (e.g., int secret_pin)   | <-- 1st "%x" reads & leaks this!
     +-------------------------------------------------------+
     | Stack Word 2: Pointer to Password String in Memory    | <-- 2nd "%x" (or "%s") reads this!
     +-------------------------------------------------------+
     | Stack Word 3: Saved Frame Pointer (EBP)               | <-- 3rd "%x" leaks EBP!
     +-------------------------------------------------------+
     | Stack Word 4: Saved Return Address (EIP)              | <-- 4th "%x" leaks Return Address!
     +-------------------------------------------------------+
     | Stack Word 5: User Input Buffer (`user_input[]`)      | <-- Attacker controls bytes here!
     +-------------------------------------------------------+
     HIGH MEMORY ADDRESS
```

---

## 4. Various Attacks of Format String Vulnerability (The 4 Core Attacks)

By injecting different format specifiers (`%x`, `%s`, `%n`), an attacker can launch **4 major types of attacks**:

### Attack 1: Viewing / Leaking Stack Memory (Information Disclosure using `%x` or `%p`)
- **Input Injected**: `"%08x.%08x.%08x.%08x.%08x"`
- **How It Works**: Each `%08x` instructs `printf()` to pop the next 4-byte word off the Call Stack and print it in hexadecimal.
- **Impact**: The attacker can dump local variables, authentication flags, passwords, encryption keys, **Stack Canaries**, and memory addresses (defeating **ASLR**!).

---

### Attack 2: Reading Arbitrary Memory Locations (Using `%s`)
- **Input Injected**: `"\x10\x20\x40\x08 %x %x %x %s"`
- **How It Works**:
  - Unlike `%x` (which prints a value directly on the stack), **`%s` treats the value on the stack as a memory pointer (address)** and prints the entire ASCII string stored at that memory address!
  - Since the attacker's own input string `user_input` is also stored on the stack, the attacker places a target memory address (e.g., `0x08402010`) at the start of their input, uses `%x` to walk the stack pointer up to their input buffer, and then uses **`%s`** to read secret data from `0x08402010`!

---

### Attack 3: Crashing the Program / Denial of Service (Using `%s%s%s%s%s%s%s%s`)
- **Input Injected**: `"%s%s%s%s%s%s%s%s%s%s"`
- **How It Works**:
  - Each `%s` forces `printf()` to treat the next 4-byte number on the stack as a memory address pointer and dereference it.
  - Very quickly, `printf()` encounters a number on the stack that is **not a valid mapped memory address** (e.g., `0x00000001` or unmapped kernel space).
- **Impact**: The operating system immediately kills the process with an **Illegal Memory Access / Segmentation Fault (`SIGSEGV`)**, causing a **Denial of Service (DoS)** crash of the server!

---

### Attack 4: Overwriting Arbitrary Memory / Remote Code Execution (Using `%n`)
- **What Does `%n` Do in C?**:
  - Unlike all other specifiers that *print* data, **`%n` writes data to memory**! Specifically, `%n` takes an integer pointer (`int *`) from the stack and **writes the total number of characters printed so far** into that memory address:
    ```c
    int count;
    printf("Hello%n", &count); // Writes 5 into the variable `count`!
    ```
- **How the Attacker Uses `%n`**:
  - The attacker places the address of the **Saved Return Address (EIP)** or **Global Offset Table (GOT)** inside their input string, pads the output length using width specifiers like `%100x`, and then uses **`%n`** to overwrite the Return Address with the address of their shellcode!
- **Impact**: Full **Remote Code Execution (RCE)** and complete system takeover.

---

## 5. Summary Table of Format Specifiers Used by Attackers

| Format Specifier | Normal Purpose in C | How Attacker Abuses It in Format String Attack |
| :---: | :--- | :--- |
| **`%x` / `%p`** | Prints an integer/pointer in Hexadecimal | **Leaks 4/8 bytes** of raw data from the Call Stack. |
| **`%s`** | Prints a string pointed to by `char *` | **Reads arbitrary memory** at a target address OR **crashes the program** (`%s%s%s%s`). |
| **`%d` / `%u`** | Prints signed/unsigned decimal integer | Advances stack pointer and leaks integer variables. |
| **`%n` / `%hn`** | Writes count of bytes printed so far into `int *` | **Overwrites arbitrary memory** (Return Address / GOT) to execute shellcode! |

---

## 6. How to Prevent Format String Attacks

1. **Always Specify Fixed Format Strings**:
   - **Never** write `printf(user_input);` or `syslog(user_input);`.
   - **Always** write `printf("%s", user_input);` or `fputs(user_input, stdout);`.
2. **Compiler Warnings (`-Wformat -Wformat-security`)**:
   - Modern GCC and Clang compilers automatically flag any `printf()` call where the format string is not a constant string literal.
3. **Disable `%n` in Standard Libraries (`FORTIFY_SOURCE`)**:
   - Modern Linux `glibc` with `_FORTIFY_SOURCE=2` blocks `%n` if the format string resides in writable memory.