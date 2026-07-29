# 📱 MobSF (Mobile Security Framework)

Detailed guide for running and using MobSF in the Docker lab.

---

## Overview

| Property | Value |
|---|---|
| **Purpose** | Mobile application static and dynamic analysis |
| **Container Name** | `mobsf` |
| **Image** | `opensecurity/mobile-security-framework-mobsf` |
| **Port** | `8000` |
| **URL** | [http://localhost:8000](http://localhost:8000) |

---

## Installation

### Pull the Image

```bash
docker pull opensecurity/mobile-security-framework-mobsf
```

### Run the Container

```bash
docker run -d --name mobsf -p 8000:8000 opensecurity/mobile-security-framework-mobsf
```

### Start / Stop

```bash
docker start mobsf
docker stop mobsf
```

> **Note:** MobSF may report an "unhealthy" status in `docker ps`. This is a Docker health check issue — the web interface typically works correctly. Monitor with `docker logs mobsf`.

---

## What is MobSF?

Mobile Security Framework (MobSF) is an automated, all-in-one mobile application security testing framework capable of:

- **Static Analysis** — Source code review, manifest analysis, permissions audit
- **Dynamic Analysis** — Runtime testing (requires emulator, not covered in this Docker setup)
- **API Security** — Backend API endpoint discovery

### Supported Platforms

| Platform | File Types | Analysis |
|---|---|---|
| Android | APK, XAPK, AAB | Static |
| iOS | IPA | Static |
| Windows | APPX | Static |
| Source Code | ZIP | Static |

---

## Using MobSF

### Step 1 — Access the Dashboard

Open [http://localhost:8000](http://localhost:8000) in your browser.

### Step 2 — Upload an Application

1. Click **Upload & Analyze**
2. Select an APK, IPA, or ZIP file
3. Wait for analysis to complete

### Step 3 — Review Results

The analysis report includes:

| Section | Details |
|---|---|
| **Application Info** | Package name, version, SDK version |
| **Signer Certificate** | Certificate details and validity |
| **Permissions** | Android permissions with risk classification |
| **Manifest Analysis** | Exported activities, services, receivers |
| **Code Analysis** | Hardcoded secrets, insecure functions |
| **File Analysis** | Sensitive files, configuration files |
| **Binary Analysis** | NX, PIE, RELRO, Stack Canary |
| **CVSS Score** | Overall security score |

---

## Finding Test APKs

| Source | Description |
|---|---|
| [DIVA (Damn Insecure and Vulnerable App)](https://github.com/payatu/diva-android) | Intentionally vulnerable Android app |
| [InsecureBankv2](https://github.com/dineshshetty/Android-InsecureBankv2) | Vulnerable banking app |
| [OWASP MSTG Apps](https://github.com/OWASP/owasp-mstg) | OWASP test applications |
| [InjuredAndroid](https://github.com/B3nac/InjuredAndroid) | CTF-style vulnerable app |

---

## API Access

MobSF provides a REST API for automation:

```bash
# Get API key from the dashboard
# API documentation: http://localhost:8000/api_docs

# Upload and scan via API
curl -F "file=@app.apk" http://localhost:8000/api/v1/upload \
  -H "Authorization: <API_KEY>"

# Get scan results
curl http://localhost:8000/api/v1/report_json \
  -H "Authorization: <API_KEY>" \
  -d "hash=<FILE_HASH>"
```

---

## Use Cases

| Use Case | Description |
|---|---|
| APK Analysis | Analyze Android applications for vulnerabilities |
| Permission Audit | Review requested permissions and risk levels |
| Secrets Detection | Find hardcoded API keys, passwords, tokens |
| Manifest Review | Identify exported components and insecure configurations |
| Compliance Check | Assess mobile app security posture |

---

[← VAmPI](VAmPI.md) · [Next: SpiderFoot →](SpiderFoot.md)
