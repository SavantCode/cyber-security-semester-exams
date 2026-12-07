# PYQ 2: Diffie-Hellman Key Exchange in C/C++/Java & Solved Numerical ($q=11, \alpha=2, Y_A=9, Y_B=3$)

- **Module**: Module 2 (Public Key Cryptography & Hash Functions)
- **Asked In**: RGPV B.Tech IT 8th Sem Exam — **April 2024 (Q.2b)**
- **Marks**: 7 Marks

---

## Complete Exam Answer

### 1. Definition of Diffie-Hellman Key Exchange
The **Diffie-Hellman Key Exchange** (invented by Whitfield Diffie and Martin Hellman in 1976) is a public-key cryptographic protocol that enables two communicating parties (User A and User B) to establish a **shared secret session key ($K$)** over an insecure communication channel without any prior shared secret.
- Its security relies on the hardness of the **Discrete Logarithm Problem (DLP)** in finite fields.

---

### 2. Diagram of Diffie-Hellman Key Exchange

```
       GLOBAL PUBLIC ELEMENTS: Prime (q = 11) and Primitive Root (alpha = 2)

  USER A (ALICE)                                            USER B (BOB)
+-----------------------------------+                     +-----------------------------------+
| 1. Secret Private Key: X_A < q    |                     | 1. Secret Private Key: X_B < q    |
| 2. Public Key:                    |                     | 2. Public Key:                    |
|    Y_A = (alpha ^ X_A) mod q      |                     |    Y_B = (alpha ^ X_B) mod q      |
|                                   |                     |                                   |
|         Send Y_A = 9              | ------------------> |                                   |
|                                   | <------------------ |         Send Y_B = 3              |
|                                   |                     |                                   |
| 3. Shared Secret Key:             |                     | 3. Shared Secret Key:             |
|    K = (Y_B ^ X_A) mod q          |                     |    K = (Y_A ^ X_B) mod q          |
+-----------------------------------+                     +-----------------------------------+
```

---

### 3. Solved Numerical ($q = 11, \alpha = 2, Y_A = 9, Y_B = 3$)

#### Given Values:
- Prime number: $q = 11$
- Primitive root: $\alpha = 2$
- Public Key of User A: $Y_A = 9$
- Public Key of User B: $Y_B = 3$

---

#### Step 1: Find the Private Key of User A ($X_A$)
By definition of User A's public key:
$$Y_A = \alpha^{X_A} \bmod q$$
Substitute $Y_A = 9, \alpha = 2, q = 11$:
$$9 = 2^{X_A} \bmod 11$$
Let us compute successive powers of $2 \bmod 11$:
- For $X_A = 1$: $2^1 \bmod 11 = 2$
- For $X_A = 2$: $2^2 \bmod 11 = 4$
- For $X_A = 3$: $2^3 \bmod 11 = 8$
- For $X_A = 4$: $2^4 \bmod 11 = 16 \bmod 11 = 5$
- For $X_A = 5$: $2^5 \bmod 11 = 32 \bmod 11 = 10$
- For $X_A = 6$: $2^6 \bmod 11 = 64 \bmod 11 = \mathbf{9}$  *(since $11 \times 5 = 55$, and $64 - 55 = 9$)*

$$\therefore \mathbf{\text{Private Key of User A } (X_A) = 6}$$

---

#### Step 2: Find the Private Key of User B ($X_B$)
By definition of User B's public key:
$$Y_B = \alpha^{X_B} \bmod q$$
Substitute $Y_B = 3, \alpha = 2, q = 11$:
$$3 = 2^{X_B} \bmod 11$$
Continue computing powers of $2 \bmod 11$:
- For $X_B = 7$: $2^7 \bmod 11 = 128 \bmod 11 = 7$
- For $X_B = 8$: $2^8 \bmod 11 = 256 \bmod 11 = \mathbf{3}$  *(since $11 \times 23 = 253$, and $256 - 253 = 3$)*

$$\therefore \mathbf{\text{Private Key of User B } (X_B) = 8}$$

---

#### Step 3: Calculate Shared Secret Key ($K$)
- **At User A's Side**:
  $$K = (Y_B)^{X_A} \bmod q = 3^6 \bmod 11$$
  $$3^6 = 729 \implies 729 \bmod 11 = \mathbf{3} \quad (\text{since } 11 \times 66 = 726;\; 729 - 726 = 3)$$
- **At User B's Side (Verification)**:
  $$K = (Y_A)^{X_B} \bmod q = 9^8 \bmod 11$$
  Since $9^2 = 81$ and $81 \bmod 11 = 4$:
  $$9^8 \bmod 11 = (9^2)^4 \bmod 11 = 4^4 \bmod 11 = 256 \bmod 11 = \mathbf{3}$$

### Final Numerical Answer Box:
- **Private Key of A ($X_A$)** = **$6$**
- **Private Key of B ($X_B$)** = **$8$**
- **Shared Secret Key ($K$)** = **$3$**

---

### 4. Program for Diffie-Hellman Key Exchange (in C++ and Java)

#### Option A: C++ Program
```cpp
#include <iostream>
using namespace std;

// Modular exponentiation function: computes (base^exp) % mod
long long powerMod(long long base, long long exp, long long mod) {
    long long result = 1;
    base = base % mod;
    while (exp > 0) {
        if (exp % 2 == 1)
            result = (result * base) % mod;
        exp = exp / 2;
        base = (base * base) % mod;
    }
    return result;
}

int main() {
    long long q = 11;      // Prime number
    long long alpha = 2;   // Primitive root of q

    // Private keys of User A and User B
    long long XA = 6;
    long long XB = 8;

    // Step 1: Generate Public Keys YA and YB
    long long YA = powerMod(alpha, XA, q);
    long long YB = powerMod(alpha, XB, q);

    cout << "Prime (q): " << q << ", Primitive Root (alpha): " << alpha << endl;
    cout << "Public Key of A (YA): " << YA << endl;
    cout << "Public Key of B (YB): " << YB << endl;

    // Step 2: Calculate Shared Secret Key K at both ends
    long long secretKeyA = powerMod(YB, XA, q);
    long long secretKeyB = powerMod(YA, XB, q);

    cout << "Shared Secret Key calculated by A: " << secretKeyA << endl;
    cout << "Shared Secret Key calculated by B: " << secretKeyB << endl;

    return 0;
}
```

#### Option B: Java Program
```java
public class DiffieHellman {
    // Function to calculate (base^exp) % mod
    public static long powerMod(long base, long exp, long mod) {
        long result = 1;
        base = base % mod;
        while (exp > 0) {
            if (exp % 2 == 1) result = (result * base) % mod;
            exp /= 2;
            base = (base * base) % mod;
        }
        return result;
    }

    public static void main(String[] args) {
        long q = 11, alpha = 2;
        long XA = 6, XB = 8; // Private keys

        long YA = powerMod(alpha, XA, q); // YA = 9
        long YB = powerMod(alpha, XB, q); // YB = 3

        long keyA = powerMod(YB, XA, q);  // keyA = 3
        long keyB = powerMod(YA, XB, q);  // keyB = 3

        System.out.println("Shared Secret Key at A: " + keyA);
        System.out.println("Shared Secret Key at B: " + keyB);
    }
}
```

---

### 5. Advantages, Disadvantages & Applications
- **Advantages**: Establishes shared session keys over untrusted networks; supports Perfect Forward Secrecy (PFS).
- **Disadvantages**: Vulnerable to **Man-in-the-Middle (MITM)** attacks if public keys are not authenticated with digital signatures.
- **Applications**: HTTPS/TLS 1.3 handshake, IPsec VPNs (IKE), and SSH session key agreement.