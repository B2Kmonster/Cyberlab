# 🥤 OWASP Juice Shop

Detailed guide for running and using OWASP Juice Shop in the Docker lab.

---

## Overview

| Property | Value |
|---|---|
| **Purpose** | Modern web application security challenges |
| **Container Name** | `juice-shop` |
| **Image** | `bkimminich/juice-shop` |
| **Port** | `3000` |
| **URL** | [http://localhost:3000](http://localhost:3000) |

---

## Installation

### Pull the Image

```bash
docker pull bkimminich/juice-shop
```

### Run the Container

```bash
docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
```

### Start / Stop

```bash
docker start juice-shop
docker stop juice-shop
```

---

## What is Juice Shop?

OWASP Juice Shop is the most modern and sophisticated intentionally vulnerable web application. It covers the entire **OWASP Top 10** and includes:

- 100+ hacking challenges
- Score board to track progress
- Real-world web technologies (Angular, Node.js, SQLite)
- REST API vulnerabilities
- Modern authentication flaws

---

## Challenge Categories

| Category | Examples | Difficulty |
|---|---|---|
| **Injection** | SQL injection, NoSQL injection | ⭐ to ⭐⭐⭐⭐⭐ |
| **Broken Authentication** | Password brute force, JWT manipulation | ⭐⭐ to ⭐⭐⭐⭐ |
| **Sensitive Data Exposure** | Exposed credentials, confidential documents | ⭐ to ⭐⭐⭐ |
| **XXE** | XML External Entity attacks | ⭐⭐⭐ |
| **Broken Access Control** | Admin access, forged reviews | ⭐ to ⭐⭐⭐⭐ |
| **Security Misconfiguration** | Error handling, default configs | ⭐ to ⭐⭐⭐ |
| **XSS** | Reflected, stored, DOM-based | ⭐ to ⭐⭐⭐⭐ |
| **Insecure Deserialization** | Object manipulation | ⭐⭐⭐⭐ |
| **Vulnerable Components** | Known CVEs in dependencies | ⭐⭐⭐ |
| **Insufficient Logging** | Missing audit trails | ⭐⭐⭐⭐ |

---

## Getting Started

### Access the Score Board

The score board is hidden — finding it is the first challenge!

> **Hint:** Try navigating to `http://localhost:3000/#/score-board`

### Beginner Challenges

1. **Find the Score Board** — Navigate to the hidden score board page
2. **Give a Devastating Zero-Star Review** — Bypass client-side validation
3. **Access the Admin Section** — Find the admin panel
4. **View Another User's Shopping Basket** — Broken access control

---

## Using Burp Suite with Juice Shop

Juice Shop is ideal for practicing with Burp Suite:

1. Configure Burp Suite proxy (`127.0.0.1:8080`)
2. Set browser to use Burp as proxy
3. Browse Juice Shop through Burp
4. Intercept and modify requests
5. Use Burp's tools:
   - **Repeater** — Test modified requests
   - **Intruder** — Automate attacks
   - **Decoder** — Decode tokens and hashes

---

## Example: SQL Injection Login Bypass

1. Go to the login page
2. In the **Email** field, enter:
   ```
   ' OR 1=1--
   ```
3. Enter any password
4. Click **Log in**
5. You should be logged in as the admin user

---

## Use Cases

| Use Case | Description |
|---|---|
| Web App Pentesting | Practice real-world web vulnerabilities |
| Burp Suite Training | Intercept, modify, and replay HTTP requests |
| CTF Practice | Solve challenges and track progress on the score board |
| OWASP Top 10 Study | Hands-on experience with each category |
| API Security | Test REST API endpoints for vulnerabilities |

---

[← DVWA](DVWA.md) · [Next: VAmPI →](VAmPI.md)
