# Sovereign Alternative Stack: Production Deployment Blueprint

This document provides the reference architecture and deployment manifests for deploying our top curated self-hosted alternatives using Docker Compose.

## Directory Structure

Create a centralized directory structure for your services:

```bash
/opt/homelab/
├── pocketbase/
├── outline/
├── kavita/
└── firefly/
```

## 1. PocketBase (Backend-as-a-Service)

PocketBase combines an SQLite database, real-time subscriptions, file storage, and a built-in admin dashboard into a single standalone executable.

```yaml
version: '3.8'

services:
  pocketbase:
    image: ghcr.io/muchobien/pocketbase:latest
    container_name: pocketbase
    restart: unless-stopped
    ports:
      - "8090:8090"
    volumes:
      - ./pb_data:/pb_data
    environment:
      - PB_ENCRYPTION_KEY=your-secure-encryption-key-here
    networks:
      - homelab_net

networks:
  homelab_net:
    external: true
```

## 2. Outline (Team Knowledge Base)

Outline is a blazing-fast, collaborative knowledge base built on Node.js and PostgreSQL, ideal for replacing commercial wiki tools.

```yaml
version: '3.8'

services:
  outline:
    image: outlinewiki/outline:latest
    container_name: outline
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - URL=https://wiki.local.net
      - PORT=3000
      - SECRET_KEY=generate-a-long-random-string
      - UTILS_SECRET=generate-another-long-string
      - PGSSLMODE=disable
      - DATABASE_URL=postgres://outline:db_password@postgres:5432/outline
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis
    networks:
      - homelab_net

  postgres:
    image: postgres:15-alpine
    container_name: outline_postgres
    restart: unless-stopped
    environment:
      - POSTGRES_DB=outline
      - POSTGRES_USER=outline
      - POSTGRES_PASSWORD=db_password
    volumes:
      - outline_pgdata:/var/lib/postgresql/data
    networks:
      - homelab_net

  redis:
    image: redis:7-alpine
    container_name: outline_redis
    restart: unless-stopped
    volumes:
      - outline_redisdata:/data
    networks:
      - homelab_net

volumes:

  outline_pgdata:
  outline_redisdata:

networks:
  homelab_net:
    external: true
```

## 3. Kavita (E-Book & Comic Server)

A high-performance, cross-platform reading solution built with .NET.

```yaml
version: '3.8'

services:
  kavita:
    image: kavitareader/kavita:latest
    container_name: kavita
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./config:/kavita/config
      - /mnt/nas/media/books:/books
    environment:
      - TZ=UTC
    networks:
      - homelab_net

networks:
  homelab_net:
    external: true
```

## Maintenance & Updates

To update all containers seamlessly utilizing Watchtower or manual scripts:

```bash
docker compose pull
docker compose up -d --remove-orphans
```