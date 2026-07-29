# 🐳 Docker Troubleshooting

Common Docker issues encountered during the lab build and their solutions.

---

## Problem: SpiderFoot Docker Image Pull Failed

| Detail | Description |
|---|---|
| **Symptom** | `docker pull spiderfoot` returned "image not found" or "manifest unknown" |
| **Cause** | The official SpiderFoot Docker Hub image was removed by the maintainers |
| **Solution** | Built the image locally from the official GitHub repository |

### Fix Steps

```bash
# Clone the repository
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot

# Build the image locally
docker build -t spiderfoot .

# Run the locally built image
docker run -d --name spiderfoot -p 5001:5001 spiderfoot -l 0.0.0.0:5001
```

> **Lesson:** Docker Hub images can be removed at any time. Always have a fallback plan to build from source.

---

## Problem: MobSF Container Reported "Unhealthy"

| Detail | Description |
|---|---|
| **Symptom** | `docker ps` showed MobSF container status as `(unhealthy)` |
| **Cause** | Docker health check did not pass even though the application started successfully |
| **Solution** | Verified the web interface worked and continued using the container while monitoring logs |

### Fix Steps

1. Check if the web interface is accessible:
   - Navigate to [http://localhost:8000](http://localhost:8000)
   - If the page loads, the application is working despite the health check

2. Monitor container logs:
   ```bash
   docker logs mobsf
   docker logs -f mobsf    # Follow logs in real-time
   ```

3. If needed, restart the container:
   ```bash
   docker restart mobsf
   ```

> **Note:** The "unhealthy" status is a health check issue, not necessarily an application failure. MobSF typically works correctly regardless.

---

## Problem: Docker Service Won't Start

| Detail | Description |
|---|---|
| **Symptom** | `sudo systemctl start docker` fails |
| **Cause** | Various — disk space, broken installation, kernel issues |
| **Solution** | Diagnose with system logs |

### Fix Steps

```bash
# Check Docker logs
sudo journalctl -u docker --no-pager -n 50

# Check disk space
df -h

# Reinstall if necessary
sudo apt remove docker.io
sudo apt install docker.io

# Start and enable
sudo systemctl start docker
sudo systemctl enable docker
```

---

## Problem: "Permission Denied" When Running Docker

| Detail | Description |
|---|---|
| **Symptom** | `docker ps` returns "permission denied" error |
| **Cause** | Current user is not in the `docker` group |
| **Solution** | Add user to the docker group and re-login |

### Fix Steps

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and log back in, or run:
newgrp docker

# Verify
docker ps
```

---

## Problem: Port Already in Use

| Detail | Description |
|---|---|
| **Symptom** | `docker run` fails with "port is already allocated" |
| **Cause** | Another process or container is using the same port |
| **Solution** | Find and stop the conflicting process or use a different port |

### Fix Steps

```bash
# Find what's using the port
sudo ss -tlnp | grep <PORT>

# If it's another Docker container
docker ps
docker stop <conflicting_container>

# If it's a system process, use a different port
docker run -d --name myapp -p <NEW_PORT>:<CONTAINER_PORT> <IMAGE>
```

---

## Problem: Container Starts But Immediately Exits

| Detail | Description |
|---|---|
| **Symptom** | Container runs for a second then stops; `docker ps` shows nothing |
| **Cause** | Application crash, missing environment variables, or configuration error |
| **Solution** | Check logs and run interactively to debug |

### Fix Steps

```bash
# Check container logs
docker logs <container_name>

# Run interactively to see errors
docker run -it <image> /bin/bash

# Check exit code
docker inspect <container_name> --format='{{.State.ExitCode}}'
```

---

## Docker Management Reference

### Cleanup Commands

```bash
# Remove all stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove everything unused (containers, networks, images, cache)
docker system prune -a

# Check disk usage
docker system df
```

### Container Lifecycle

```text
docker run    →  Create + Start
docker start  →  Start existing
docker stop   →  Graceful stop
docker kill   →  Force stop
docker rm     →  Remove container
docker rmi    →  Remove image
```

---

[← Wazuh Troubleshooting](Wazuh.md) · [Back to README →](../README.md)
