# 🕵️ Burp Suite — Web Application Testing Lab

Guide to using Burp Suite for web application security testing in the cybersecurity lab.

---

## Overview

| Property | Value |
|---|---|
| **Tool** | Burp Suite Community Edition |
| **Category** | Web Application Security Testing Proxy |
| **Installed On** | Kali Linux |
| **Targets** | DVWA, Juice Shop, VAmPI |

---

## Setup

### Launch Burp Suite

```bash
burpsuite
```

Or from the Kali menu: **Applications → Web Application Analysis → Burp Suite**

### Configure Proxy

1. In Burp Suite, go to **Proxy → Proxy Settings**
2. Verify the proxy listener:
   - **Interface:** `127.0.0.1:8080`
   - **Running:** ✅

> **Note:** Since DVWA also runs on port 8080, you may need to change Burp's proxy port to `8081`:
> - Proxy Settings → Edit listener → Change port to `8081`

### Configure Browser

1. Open Firefox on Kali
2. Go to **Settings → Network Settings → Manual proxy configuration**
3. Set:
   - HTTP Proxy: `127.0.0.1`
   - Port: `8081` (or whatever port Burp is listening on)
   - ✅ Also use this proxy for HTTPS
4. Click **OK**

### Install Burp CA Certificate

1. With the proxy configured, navigate to `http://burp`
2. Download the **CA Certificate**
3. In Firefox: **Settings → Privacy & Security → Certificates → View Certificates**
4. Import the Burp CA certificate
5. Check **Trust this CA to identify websites**

---

## Core Tools

### Proxy (Intercept)

Intercept and modify HTTP requests in real-time:

1. Enable **Intercept is on** in the Proxy tab
2. Browse to the target application
3. Each request will be paused in Burp
4. Options:
   - **Forward** — Send the request as-is
   - **Drop** — Block the request
   - **Edit** — Modify before forwarding

### Repeater

Manually modify and resend HTTP requests:

1. In Proxy → HTTP History, right-click a request
2. Select **Send to Repeater**
3. Modify the request parameters
4. Click **Send**
5. Analyze the response

### Intruder

Automate attacks (brute force, fuzzing):

1. Send a request to Intruder
2. Mark payload positions with `§` markers
3. Configure payload sets
4. Start the attack
5. Analyze results by status code, length, etc.

### Decoder

Encode/decode data:

- Base64, URL encoding, HTML encoding
- Hashing (MD5, SHA-1, SHA-256)

---

## Lab Exercises

### Exercise 1 — Intercept DVWA Login

1. Navigate to `http://localhost:8080/login.php`
2. Enable intercept in Burp
3. Enter credentials and click Login
4. Observe the intercepted POST request
5. Note the parameters: `username`, `password`, `Login`
6. Forward the request

### Exercise 2 — SQL Injection via Repeater

1. In DVWA, go to **SQL Injection**
2. Submit a normal ID (e.g., `1`)
3. In Burp HTTP History, find the request
4. Send to Repeater
5. Modify the `id` parameter:
   ```
   1' OR '1'='1
   ```
6. Click Send and observe the response

### Exercise 3 — Brute Force with Intruder

1. In DVWA, go to **Brute Force**
2. Submit a login attempt
3. Send the request to Intruder
4. Mark the `password` field as a payload position
5. Load a wordlist as the payload
6. Start the attack
7. Look for responses with different lengths (indicating success)

### Exercise 4 — Juice Shop API Testing

1. Browse Juice Shop through Burp
2. Observe API calls in HTTP History
3. Find REST API endpoints
4. Send interesting requests to Repeater
5. Try modifying:
   - User IDs for BOLA attacks
   - JWT tokens for authentication bypass
   - Request bodies for injection

### Exercise 5 — VAmPI API Fuzzing

1. Register and login to VAmPI through Burp
2. Capture the JWT token
3. Send API requests to Repeater
4. Test for:
   - BOLA by changing resource IDs
   - Mass assignment by adding extra JSON fields
   - Injection by modifying parameter values

---

## Useful Burp Features

| Feature | Purpose |
|---|---|
| **Target → Site Map** | Visual map of discovered application structure |
| **Proxy → HTTP History** | Full log of all proxied requests |
| **Comparer** | Diff two responses to identify differences |
| **Logger** | Detailed request/response logging |
| **Extensions** | Install additional tools from BApp Store |

---

## Recommended Extensions

| Extension | Purpose |
|---|---|
| **Logger++** | Enhanced logging and filtering |
| **JSON Beautifier** | Format JSON request/response bodies |
| **JWT Editor** | Decode and modify JWT tokens |
| **Autorize** | Automated authorization testing |
| **Param Miner** | Discover hidden parameters |

---

[← Hydra](Hydra.md) · [Next: Metasploit →](Metasploit.md)
