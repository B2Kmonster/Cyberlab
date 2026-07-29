# 🧛 VAmPI (Vulnerable API)

Detailed guide for running and using VAmPI in the Docker lab.

---

## Overview

| Property | Value |
|---|---|
| **Purpose** | Vulnerable REST API for API security testing |
| **Container Name** | `vampi` |
| **Image** | `erev0s/vampi` |
| **Port** | `5000` |
| **URL** | [http://localhost:5000](http://localhost:5000) |

---

## Installation

### Pull the Image

```bash
docker pull erev0s/vampi
```

### Run the Container

```bash
docker run -d --name vampi -p 5000:5000 erev0s/vampi
```

### Start / Stop

```bash
docker start vampi
docker stop vampi
```

---

## What is VAmPI?

VAmPI (Vulnerable API) is a deliberately vulnerable REST API built with Flask. It implements vulnerabilities from the **OWASP API Security Top 10**:

| # | OWASP API Top 10 | VAmPI Implementation |
|---|---|---|
| API1 | Broken Object Level Authorization (BOLA) | Access other users' data |
| API2 | Broken Authentication | Weak JWT, no rate limiting |
| API3 | Excessive Data Exposure | User data in responses |
| API5 | Broken Function Level Authorization | Admin endpoints accessible |
| API6 | Mass Assignment | Modify user role via extra parameters |

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/users/v1/register` | Register a new user |
| `POST` | `/users/v1/login` | Login and get JWT token |
| `GET` | `/users/v1` | List all users |
| `GET` | `/users/v1/<username>` | Get user details |
| `PUT` | `/users/v1/<username>` | Update user |
| `DELETE` | `/users/v1/<username>` | Delete user |
| `GET` | `/books/v1` | List all books |
| `POST` | `/books/v1` | Add a book |
| `GET` | `/books/v1/<book_title>` | Get book details |

---

## Getting Started

### Register a User

```bash
curl -X POST http://localhost:5000/users/v1/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser", "password":"testpass", "email":"test@test.com"}'
```

### Login

```bash
curl -X POST http://localhost:5000/users/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser", "password":"testpass"}'
```

Save the returned JWT token for authenticated requests.

### Authenticated Request

```bash
curl http://localhost:5000/users/v1 \
  -H "Authorization: Bearer <JWT_TOKEN>"
```

---

## Vulnerability Labs

### BOLA (Broken Object Level Authorization)

Access another user's data without authorization:

```bash
# Register as user A, then access user B's data
curl http://localhost:5000/users/v1/admin \
  -H "Authorization: Bearer <USER_A_TOKEN>"
```

### Mass Assignment

Elevate privileges by including extra fields:

```bash
curl -X PUT http://localhost:5000/users/v1/testuser \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"username":"testuser", "email":"test@test.com", "admin":true}'
```

### Excessive Data Exposure

The user listing endpoint may return sensitive fields:

```bash
curl http://localhost:5000/users/v1 \
  -H "Authorization: Bearer <TOKEN>"
```

---

## Tools for API Testing

| Tool | Purpose |
|---|---|
| `curl` | Command-line HTTP requests |
| Postman | GUI API client |
| Burp Suite | Proxy and modify API requests |
| OWASP ZAP | Automated API scanning |
| `ffuf` | API endpoint fuzzing |

---

## Use Cases

| Use Case | Description |
|---|---|
| API Pentesting | Test REST APIs for OWASP API Top 10 |
| Postman Training | Practice building API request collections |
| JWT Analysis | Decode, modify, and forge JWT tokens |
| Authorization Testing | Test broken access controls |
| Automated Scanning | Practice API fuzzing and scanning |

---

[← Juice Shop](Juice-Shop.md) · [Next: MobSF →](MobSF.md)
