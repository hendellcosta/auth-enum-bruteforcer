# Authentication Enumeration & Brute-Force Tool

A lightweight Python CLI utility built to automate username enumeration and credential brute-forcing against login endpoints vulnerable to subtle response discrepancies (such as 1-byte error message differences, trailing whitespace, or non-uniform failure responses).

> **Disclaimer:** This tool was developed strictly for educational purposes and authorized security testing (e.g., PortSwigger Web Security Academy labs). Do not use against systems without explicit permission.

## How It Works

1. **URL Normalization:** Accepts either a base lab URL or a full `/login` endpoint and normalizes the target path automatically.
2. **Phase 1 — Username Enumeration:** Sends baseline `POST` requests with candidate usernames and a dummy password, flagging any response that deviates from the standard `"Invalid username or password."` error string.
3. **Phase 2 — Credential Brute-Force:** Uses a persistent `requests.Session()` with `allow_redirects=False` to test passwords against the identified username, catching the HTTP `302 Found` redirect immediately upon valid authentication.

## Setup & Usage

1. **Clone the repository and install dependencies:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/auth-enum-bruteforcer.git](https://github.com/YOUR-USERNAME/auth-enum-bruteforcer.git)
   cd auth-enum-bruteforcer
   pip install -r requirements.txt