# 🐳 Docker Installation on Kali Linux

Guide to installing and configuring Docker on Kali Linux to run vulnerable application containers.

---

## Why Docker on Kali?

Docker allows running multiple vulnerable applications in isolated containers on the attack machine itself. Benefits:

- **Isolation** — Each application runs in its own container
- **Portability** — Easy to start, stop, and reset
- **Resource efficiency** — Containers use fewer resources than full VMs
- **Reproducibility** — Same environment every time

---

## Step 1 — Install Docker

### Update Package Index

```bash
sudo apt update
```

### Install Docker

```bash
sudo apt install -y docker.io
```

### Start and Enable Docker Service

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

### Add User to Docker Group

This allows running Docker commands without `sudo`:

```bash
sudo usermod -aG docker $USER
```

> **Important:** Log out and log back in for the group change to take effect.

---

## Step 2 — Verify Installation

```bash
# Check Docker version
docker --version

# Verify Docker is running
sudo systemctl status docker

# Run test container
docker run hello-world
```

Expected output from `hello-world`:
```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

---

## Step 3 — Essential Docker Commands

| Command | Purpose |
|---|---|
| `docker pull <image>` | Download an image |
| `docker run <image>` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker start <name>` | Start a stopped container |
| `docker stop <name>` | Stop a running container |
| `docker rm <name>` | Remove a container |
| `docker images` | List downloaded images |
| `docker rmi <image>` | Remove an image |
| `docker logs <name>` | View container logs |
| `docker exec -it <name> bash` | Open a shell inside a container |

---

## Step 4 — Pull Lab Container Images

```bash
# DVWA
docker pull vulnerables/web-dvwa

# OWASP Juice Shop
docker pull bkimminich/juice-shop

# VAmPI
docker pull erev0s/vampi

# MobSF
docker pull opensecurity/mobile-security-framework-mobsf
```

> **Note:** SpiderFoot requires building from source. See [Docker Lab](Docker-Lab.md) for details.

---

## Docker Storage

Docker images and containers are stored at `/var/lib/docker/`. Monitor disk usage:

```bash
docker system df
```

Clean up unused resources:

```bash
# Remove stopped containers, unused networks, dangling images
docker system prune

# Remove all unused images (not just dangling)
docker system prune -a
```

---

## Troubleshooting

| Issue | Cause | Solution |
|---|---|---|
| "Permission denied" | User not in docker group | Run `sudo usermod -aG docker $USER` and re-login |
| Docker service not starting | System resource issue | Check `journalctl -u docker` for errors |
| Image pull fails | No internet connection | Verify NAT adapter connectivity |
| Disk space issues | Too many images/containers | Run `docker system prune -a` |

---

[← Kali Installation](Installation.md) · [Next: Docker Lab →](Docker-Lab.md)
