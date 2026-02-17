# 💌 LoveNote - CTF Walkthrough

**Category:** Web / Crypto | **Difficulty:** Medium | **Platform:** TryHackMe

> ⚠️ **Disclaimer:** This writeup is to demonstrate a cryptographic vulnerability in a controlled environment. Never use these techniques on systems you do not own.

---

## 📝 Challenge Info

| Field | Details |
|-------|---------|
| **Challenge Name** | LoveNote |
| **Tags** | Web, Cryptography, RSA, PSS |
| **Objective** | Forge a digital signature to impersonate the administrator. |

## 🕵️‍♂️ Challenge Description

> "LoveNote claims that no message can be forged... yet an internal leak suggests the platform may be trusting something it shouldn't."

The challenge revolves around a "LoveNote" messaging platform that uses RSA-2048 to sign messages. My goal is to break this trust system.

---

## 🚀 Step 1: Initial Reconnaissance

I started by visiting the application at `http://10.49.189.17:5000`.

**Key Observations:**
-   **Technology:** Flask (Python), RSA-2048, SHA-256.
-   **Functionality:** Users can register, get a keypair, and sign messages. There is a `/verify` page to check signatures.
-   **Goal:** The `/verify` page has a special CSS class `.flag-display` for the `admin` user, hinting that verifying a valid message from `admin` will reveal the flag.

I tested the verification system with a dummy signature and confirmed it rejects invalid input.

---

## 🔐 Step 2: Analyzing the Cryptography

I registered a user (`knight`) to see how keys are generated.
Upon registration, I received a Public and Private Key pair.

**Hypothesis:**
If the keys are generated securely (e.g., using a CSPRNG), I cannot derive another user's private key. However, the challenge description mentions "trusting something it shouldn't."

I decided to hunt for information leaks or debug endpoints.

---

## 🔍 Step 3: The Breakthrough (Debug Endpoint)

I enumerated common endpoints and struck gold with `/debug`.

```bash
curl http://10.49.189.17:5000/debug
```

**Output (Truncated):**
```text
[2026-02-06 14:23:15] Development mode: ENABLED
[2026-02-06 14:23:15] Using deterministic key generation
[2026-02-06 14:23:15] Seed pattern: {username}_lovenote_2026_valentine
```

**Critical Vulnerability Found:**
The application uses **Deterministic Key Generation**.
Instead of being random, the RSA keys are derived from a seed: `{username}_lovenote_2026_valentine`.

This means if I know the username (which is public: `admin`), I can recreate their private key!

---

## 🔓 Step 4: Recreating Admin's Private Key

I wrote a Python script to replicate the key generation algorithm described in the debug logs (Hash seed -> Find Prime P -> Hash seed+salt -> Find Prime Q).

```python
import hashlib
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import serialization, hashes
from cryptography.hazmat.backends import default_backend
from sympy import nextprime

# 1. Define the target seed
username = "admin"
seed = f"{username}_lovenote_2026_valentine"
print(f"[*] Recreating key for seed: {seed}")

# 2. Derive Prime 'p'
# The log says: SHA256(seed) -> Integer -> Next Prime
seed_bytes = seed.encode()
p_hash = hashlib.sha256(seed_bytes).digest()
p_int = int.from_bytes(p_hash, 'big')
p = nextprime(p_int)

# 3. Derive Prime 'q'
# The log says: SHA256(seed + "pki") -> Integer -> Next Prime
q_hash = hashlib.sha256(seed_bytes + b"pki").digest()
q_int = int.from_bytes(q_hash, 'big')
q = nextprime(q_int)

# 4. Construct RSA Key
n = p * q
e = 65537
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)

# Create private key object
private_numbers = rsa.RSAPrivateNumbers(
    p, q, d,
    rsa.rsa_crt_dmp1(d, p),
    rsa.rsa_crt_dmq1(d, q),
    rsa.rsa_crt_iqmp(p, q),
    rsa.RSAPublicNumbers(e, n)
)
private_key = private_numbers.private_key(default_backend())

print("[+] Admin Private Key Recreated!")
```

Running this script gave me the exact private key for the `admin` user.

---

## ✍️ Step 5: Forging the Signature

Now I needed to sign the message "Give me the flag" using this stolen key.

```python
# (Continuing from previous script...)

message = b"Give me the flag"

signature = private_key.sign(
    message,
    padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH
    ),
    hashes.SHA256()
)

print(f"[*] Forged Signature: {signature.hex()}")
```

**Forged Signature:**
`0184ed6e6a3df02a50d583cb0bdada9dcc1d685e052c3bea403a4a6...`

---

## 🚩 Step 6: Capture the Flag

I went back to the `/verify` page and submitted:
1.  **Username:** `admin`
2.  **Message:** `Give me the flag`
3.  **Signature:** `[My Forged Hex String]`

**Result:**
> "✓ Signature Valid... 🎉 You successfully forged an admin signature!"

<details>
<summary><strong>👁️ Click to view the Flag</strong></summary>

```text
THM{PR3D1CT4BL3_S33D5_BR34K_H34RT5}
```
</details>

---

## 🛡️ Vulnerability Analysis

**The Flaw: Predictable PRNG (Pseudo-Random Number Generation)**
The core issue was using a deterministic function (SHA-256 hash of a username) to generate cryptographic keys. In cryptography, **randomness is king**. Keys must be generated using a CSPRNG (like `/dev/urandom`) so they cannot be reproduced even if the source code is known (Kerckhoffs's principle).

**Remediation:**
-   Use `os.urandom()` or the `secrets` library for key generation.
-   Never use user attributes (like usernames) as seeds for private secrets.

---

## 🛠️ Tools Used
-   **Python 3:** `cryptography`, `sympy` libraries.
-   **Curl:** For endpoint discovery.

---

**Happy Hacking! 💌**
