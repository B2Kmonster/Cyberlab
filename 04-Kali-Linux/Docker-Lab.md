# 🧪 Docker Lab — Container Deployment

Quick reference for deploying all five vulnerable application containers on Kali Linux.

---

## Container Summary

| Container | Port | Image | Purpose |
|---|---|---|---|
| DVWA | `8080` | `vulnerables/web-dvwa` | Classic web vulnerabilities |
| Juice Shop | `3000` | `bkimminich/juice-shop` | Modern web app security |
| VAmPI | `5000` | `erev0s/vampi` | Vulnerable REST API |
| SpiderFoot | `5001` | Built from source | OSINT reconnaissance |
| MobSF | `8000` | `opensecurity/mobile-security-framework-mobsf` | Mobile app analysis |

---

## Deploy All Containers

### DVWA

```bash
docker run -d --name dvwa -p 8080:80 vulnerables/web-dvwa
```

**Access:** [http://localhost:8080](http://localhost:8080)
**Credentials:** `admin` / `password`

---

### OWASP Juice Shop

```bash
docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
```

**Access:** [http://localhost:3000](http://localhost:3000)

---

### VAmPI

```bash
docker run -d --name vampi -p 5000:5000 erev0s/vampi
```

**Access:** [http://localhost:5000](http://localhost:5000)

---

### SpiderFoot

SpiderFoot must be built from source (the Docker Hub image was removed):

```bash
# Clone the repository
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot

# Build the Docker image locally
docker build -t spiderfoot .

# Run the container
docker run -d --name spiderfoot -p 5001:5001 spiderfoot -l 0.0.0.0:5001
```

**Access:** [http://localhost:5001](http://localhost:5001)

---

### MobSF

```bash
docker run -d --name mobsf -p 8000:8000 opensecurity/mobile-security-framework-mobsf
```

**Access:** [http://localhost:8000](http://localhost:8000)

> **Note:** MobSF may report an "unhealthy" status in `docker ps`. The web interface typically works correctly regardless. Monitor with `docker logs mobsf`.

---

## Quick Start / Stop Commands

### Start All Containers

```bash
docker start dvwa juice-shop vampi spiderfoot mobsf
```

### Stop All Containers

```bash
docker stop dvwa juice-shop vampi spiderfoot mobsf
```

### Check Status

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## Access URLs

| Service | URL |
|---|---|
| DVWA | [http://localhost:8080](http://localhost:8080) |
| Juice Shop | [http://localhost:3000](http://localhost:3000) |
| VAmPI | [http://localhost:5000](http://localhost:5000) |
| SpiderFoot | [http://localhost:5001](http://localhost:5001) |
| MobSF | [http://localhost:8000](http://localhost:8000) |

---

## Container Details

For detailed information on each container (purpose, use cases, exercises), see:

- [DVWA](../08-Docker-Lab/DVWA.md)
- [Juice Shop](../08-Docker-Lab/Juice-Shop.md)
- [VAmPI](../08-Docker-Lab/VAmPI.md)
- [SpiderFoot](../08-Docker-Lab/SpiderFoot.md)
- [MobSF](../08-Docker-Lab/MobSF.md)

---

[← Docker Installation](Docker.md) · [Back to README →](../README.md)
