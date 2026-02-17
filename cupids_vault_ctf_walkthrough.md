# 💘 Cupid's Vault - CTF Walkthrough

**Category:** Web | **Difficulty:** Easy | **Platform:** TryHackMe

> ⚠️ **Disclaimer:** This writeup is for educational purposes only. I performed these attacks in a controlled CTF environment.

---

## 📝 Challenge Info

| Field | Details |
|-------|---------|
| **Challenge Name** | Cupid's Vault |
| **Target** | `http://10.48.163.133:5000` |
| **Objective** | Uncover hidden secrets in the vault before the holiday deadline. |

## 🕵️‍♂️ Challenge Description

> "Cupid's Vault was designed to protect secrets meant to stay hidden forever. Unfortunately, Cupid underestimated how determined attackers can be..."

The challenge hints at "unintentional vulnerabilities" and mentions a web application running on port 5000. My goal was to exploit these flaws to retrieve the flag.

---

## 🚀 Step 1: Reconnaissance

I started by scanning the target to understand the attack surface using `nmap`.

```bash
nmap -sV -sC 10.48.163.133
```

**Key Findings:**
- **Port 22:** SSH (OpenSSH 8.9p1) - Always good to know, but usually not the initial entry point.
- **Port 5000:** HTTP (Flask/Werkzeug) - This is where the web app lives.
- **Robots.txt:** Nmap helpfully pointed out a disallowed entry: `/cupids_secret_vault/*`.

---

## 🔍 Step 2: Information Disclosure (robots.txt)

Since `nmap` flagged `robots.txt`, I checked it immediately. This file is often a goldmine for hidden paths.

```bash
curl http://10.48.163.133:5000/robots.txt
```

**Output:**
```text
User-agent: *
Disallow: /cupids_secret_vault/*
# cupid_arrow_2026!!!
```

**Discovery:**
1. **Hidden Path:** `/cupids_secret_vault/`
2. **Leaked Credential:** A comment `# cupid_arrow_2026!!!` which looks suspiciously like a password.

> **Lesson:** Developers often leave comments or old configs in `robots.txt` thinking no one looks there. They are wrong.

---

## 🌐 Step 3: Enumeration & Discovery

I visited the main page (`/`), but it was just a static landing page ("Love Letters Anonymous"). I then turned my attention to the hidden path I found.

I used `gobuster` to see what was hiding inside `/cupids_secret_vault/`:

```bash
gobuster dir -u http://10.48.163.133:5000/cupids_secret_vault/ \
  -w /usr/share/wordlists/dirb/common.txt -t 50
```

**Result:**
- `/administrator` (Status: 200)

Visiting `http://10.48.163.133:5000/cupids_secret_vault/administrator` presented me with a **Login Form**.

---

## 🔓 Step 4: Cracking the Login

I had a password (`cupid_arrow_2026!!!`) from `robots.txt`, but I was missing the username.

### Attempt 1: Manual Guessing
I tried common usernames like `admin`, `cupid`, `administrator` with the known password.
*Note: When using `curl` or CLI tools, I had to be careful with the `!` characters in the password, as they trigger history expansion in bash.*

### Attempt 2: SQL Injection
I tested for basic SQL injection (e.g., `' OR 1=1 --`), but the application didn't bulge. It seemed to handle inputs securely against SQLi.

### Attempt 3: Brute Forcing with Hydra
Since I had the password, the weak link had to be the username. I created a small wordlist of potential usernames:

```bash
cat > usernames.txt << EOF
admin
cupid
administrator
root
user
...
EOF
```

Then I used **Hydra** to pair these usernames with the password I found.

```bash
hydra -L usernames.txt -p 'cupid_arrow_2026!!!' \
  -s 5000 10.48.163.133 \
  http-post-form "/cupids_secret_vault/administrator:username=^USER^&password=^PASS^:Invalid credentials"
```

**Success!**
Hydra found a match:
- **Username:** `admin`
- **Password:** `cupid_arrow_2026!!!`

It turns out my manual attempts likely failed due to shell escaping issues or typos. Automation for the win!

---

## 🚩 Step 5: Capture the Flag

Armed with valid credentials, I logged in.

```bash
curl -i -c cookies.txt -X POST \
  http://10.48.163.133:5000/cupids_secret_vault/administrator \
  -d 'username=admin&password=cupid_arrow_2026!!!' \
  --header "Content-Type: application/x-www-form-urlencoded"
```

**Response:**
> "Congratulations! You've discovered Cupid's secret vault..."

<details>
<summary><strong>👁️ Click to view the Flag</strong></summary>

```text
THM{l0v3_is_in_th3_r0b0ts_txt}
```
</details>

The flag pun "love is in the robots txt" confirms that checking `robots.txt` was the critical step.

---

## 🛡️ Vulnerability Analysis

For this showcase, I've broken down the specific flaws I exploited:

1.  **Information Disclosure (Critical):**
    -   **Issue:** Sensitive data (password and hidden path) was left in `robots.txt`.
    -   **Fix:** Never store credentials in public files. Use environment variables and proper access controls.

2.  **Weak Authentication:**
    -   **Issue:** The default `admin` username was used, and there was no rate limiting on the login form, allowing me to brute-force it easily.
    -   **Fix:** Implement account lockouts, use unpredictable usernames, and add MFA.

---

## 🛠️ Tools Used
-   **Nmap:** Network discovery.
-   **Curl:** Interacting with web endpoints.
-   **Gobuster:** Directory brute-forcing.
-   **Hydra:** Credential brute-forcing.

---

**Happy Hacking! 💘**
