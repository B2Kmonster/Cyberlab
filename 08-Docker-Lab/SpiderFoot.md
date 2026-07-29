# 🕷️ SpiderFoot

Detailed guide for running and using SpiderFoot in the Docker lab.

---

## Overview

| Property | Value |
|---|---|
| **Purpose** | OSINT reconnaissance and intelligence gathering |
| **Container Name** | `spiderfoot` |
| **Image** | Built from source |
| **Port** | `5001` |
| **URL** | [http://localhost:5001](http://localhost:5001) |

---

## Installation

SpiderFoot's Docker Hub image was removed. You must **build from source**:

### Clone the Repository

```bash
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
```

### Build the Docker Image

```bash
docker build -t spiderfoot .
```

### Run the Container

```bash
docker run -d --name spiderfoot -p 5001:5001 spiderfoot -l 0.0.0.0:5001
```

### Start / Stop

```bash
docker start spiderfoot
docker stop spiderfoot
```

---

## What is SpiderFoot?

SpiderFoot is an open-source intelligence (OSINT) automation tool that queries over **200 data sources** to gather information about:

- IP addresses
- Domain names
- Email addresses
- Usernames
- Organizations
- Phone numbers

---

## Using SpiderFoot

### Step 1 — Access the Web UI

Open [http://localhost:5001](http://localhost:5001)

### Step 2 — Create a New Scan

1. Click **New Scan**
2. Enter the scan target:
   - A domain name (e.g., `example.com`)
   - An IP address
   - An email address
   - A username
3. Select scan type:

| Scan Type | Description | Speed |
|---|---|---|
| **All** | Run all modules | Slow |
| **Footprint** | Basic reconnaissance | Fast |
| **Investigate** | Deeper analysis | Medium |
| **Passive** | No direct contact with target | Fast |

4. Click **Run Scan**

### Step 3 — Review Results

Results are organized by category:

| Category | Examples |
|---|---|
| **DNS** | Subdomains, MX records, NS records |
| **Network** | Open ports, services, BGP info |
| **Email** | Email addresses, breached credentials |
| **Social Media** | Account profiles, usernames |
| **Technology** | Frameworks, CMS, servers |
| **Geolocation** | Physical location data |
| **Dark Web** | Paste sites, breach databases |

---

## Data Sources

SpiderFoot integrates with many free and paid services:

### Free Sources (No API Key Required)

| Source | Data Type |
|---|---|
| DNS lookups | Subdomains, records |
| WHOIS | Domain registration |
| Shodan (limited) | Open ports, services |
| VirusTotal (limited) | Malware, reputation |
| Have I Been Pwned | Email breach check |

### Paid Sources (API Key Required)

| Source | Data Type |
|---|---|
| Shodan (full) | Comprehensive port/service data |
| VirusTotal (full) | Full malware analysis |
| SecurityTrails | Historical DNS data |
| Censys | Internet-wide scanning data |
| Hunter.io | Email verification |

### Configure API Keys

1. Go to **Settings** in the SpiderFoot UI
2. Enter API keys for services you have access to
3. Save settings

---

## Lab Use Cases

| Use Case | Target | Purpose |
|---|---|---|
| Domain Recon | `example.com` | Discover subdomains, email addresses, tech stack |
| IP Investigation | Lab VM IPs | Practice IP analysis (limited on internal IPs) |
| Email OSINT | Test emails | Find associated accounts and breaches |
| Pre-Engagement Recon | Test targets | Simulate real-world reconnaissance phase |

> **Note:** For lab practice, scan **your own domains or authorized test targets** only.

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| Image pull failed | Docker Hub image removed | Build from source (see Installation above) |
| Container won't start | Port conflict | Check if port 5001 is in use: `ss -tlnp \| grep 5001` |
| Scan returns no results | Target unreachable | Verify internet connectivity on Kali |

---

[← MobSF](MobSF.md) · [Back to README →](../README.md)
