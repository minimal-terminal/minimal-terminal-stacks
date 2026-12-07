# Curated Privacy & Productivity Stack Blueprint

Deploy these independent services using Docker Compose to build your own sovereign infrastructure.

```yaml
version: '3.8'

services:
  pocketbase:
    image: ghcr.io/pocketbase/pocketbase:latest
    container_name: pocketbase
    restart: unless-stopped
    command: ["serve", "--http=0.0.0.0:8090"]
    ports:
      - "8090:8090"
    volumes:
      - pb_data:/pb_data

  cyberchef:
    image: mpepping/cyberchef:latest
    container_name: cyberchef
    restart: unless-stopped
    ports:
      - "8080:80"

  stirling-pdf:
    image: frooodle/s-pdf:latest
    container_name: stirling-pdf
    restart: unless-stopped
    ports:
      - "8081:8080"
    environment:
      - DOCKER_ENABLE_SECURITY=false
    volumes:
      - spdf_training:/configs

volumes:
  pb_data:
  spdf_training:
```

## Quick Start

1. Save the configuration above as `docker-compose.yml` on your Docker host.
2. Run `docker compose up -d` to spin up the containerized stack.
3. Access PocketBase at port `8090`, CyberChef at port `8080`, and Stirling-PDF at port `8081`.