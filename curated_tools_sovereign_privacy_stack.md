# Curated Sovereign & Privacy-Focused Docker Stack

Deploy this modular Docker Compose stack to bootstrap a high-performance, private infrastructure right on your home server or NAS.

## Prerequisites
- Docker Engine 24.0+
- Docker Compose v2.20+
- Reverse proxy (e.g., Traefik or Caddy) configured for internal routing.

## `docker-compose.yml`

```yaml
version: '3.8'

networks
  homelab_net:
    external: true

services:
  dozzle:
    container_name: dozzle
    image: amir20/dozzle:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    ports:
      - "8080:8080"
    networks:
      - homelab_net
    restart: unless-stopped

  gatus:
    container_name: gatus
    image: twinProduction/gatus:latest
    volumes:
      - ./gatus/config:/config
    ports:
      - "8081:8080"
    networks:
      - homelab_net
    restart: unless-stopped

  whoogle:
    container_name: whoogle
    image: benbusby/whoogle-search:latest
    ports:
      - "5000:5000"
    environment:
      - WHOOGLE_ALT_OG=1
      - WHOOGLE_MINIMAL=1
    networks:
      - homelab_net
    restart: unless-stopped

  stirling-pdf:
    container_name: stirling-pdf
    image: frooodle/s-pdf:latest
    ports:
      - "8082:8080"
    environment:
      - DOCKER_ENABLE_SECURITY=false
    networks:
      - homelab_net
    restart: unless-stopped
```

## Management & Maintenance

To spin up the infrastructure in detached mode:
```bash
docker compose up -d
```

To monitor live container telemetry and resource consumption:
```bash
docker stats
```