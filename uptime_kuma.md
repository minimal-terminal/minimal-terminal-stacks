# Uptime Kuma Self-Hosted Stack Blueprint

Uptime Kuma is an easy-to-use self-hosted monitoring tool that tracks HTTP(s), TCP, Ping, DNS, and Docker container health with real-time status pages.

## Prerequisites

- Docker Engine (v20.10+)
- Docker Compose (v2.0+)
- Persistent storage path on host (e.g., `/opt/uptime-kuma/data`)

## Production Docker Compose Configuration

```yaml
version: "3.8"

services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - /opt/uptime-kuma/data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - TZ=UTC
    healthcheck:
      test: ["CMD", "node", "extra/healthcheck.js"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true
```

## Deployment Instructions

1. Create the persistent data directory on your host:
   ```bash
   sudo mkdir -p /opt/uptime-kuma/data
   sudo chown -R 1000:1000 /opt/uptime-kuma/data
   ```

2. Create an external Docker network if using a reverse proxy:
   ```bash
   docker network create proxy-net
   ```

3. Deploy the stack:
   ```bash
   docker compose up -d
   ```

4. Access your dashboard at `http://<server-ip>:3001` and complete the initial administrator setup.