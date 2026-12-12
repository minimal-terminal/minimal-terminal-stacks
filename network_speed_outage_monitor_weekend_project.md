# Automated Network Speed & Outage Monitor Blueprint

Transform your homelab into an observability powerhouse this weekend by deploying an automated internet performance monitor. This stack tests your bandwidth and latency at regular intervals, logs the metrics to a time-series database, and visualizes uptime and degradation over time.

## Architecture Overview

- **Speedtest Engine**: Executes scheduled Ookla Speedtest CLI binaries.
- **InfluxDB**: High-performance time-series database storing download, upload, ping, and jitter metrics.
- **Grafana**: Beautiful analytics platform rendering historical performance trends and alerting on outages.

---

## Prerequisites

Ensure your deployment host has Docker and Docker Compose installed:

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin
```

---

## 1. Directory Structure

Create a dedicated project directory on your host:

```bash
mkdir -p ~/homelab/speedtest-monitor/{config,data}
cd ~/homelab/speedtest-monitor
```

---

## 2. Docker Compose Manifest

Create a `docker-compose.yml` file using the configuration below:

```yaml
version: '3.8'

services:
  speedtest-collector:
    image: ghcr.io/alexjustesen/speedtest-tracker:latest
    container_name: speedtest-collector
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=UTC
      - DB_CONNECTION=sqlite
      - SPEEDTEST_SCHEDULE=0 * * * *
    ports:
      - "8765:80"
    volumes:
      - ./data:/config

  influxdb:
    image: influxdb:2.7-alpine
    container_name: monitor-influxdb
    restart: unless-stopped
    ports:
      - "8086:8086"
    environment:
      - DOCKER_INFLUXDB_INIT_MODE=setup
      - DOCKER_INFLUXDB_INIT_USERNAME=admin
      - DOCKER_INFLUXDB_INIT_PASSWORD=homelabpassword
      - DOCKER_INFLUXDB_INIT_ORG=homelab
      - DOCKER_INFLUXDB_INIT_BUCKET=network_metrics
    volumes:
      - ./influxdb/data:/var/lib/influxdb2
      - ./influxdb/config:/etc/influxdb2

  grafana:
    image: grafana/grafana-oss:latest
    container_name: monitor-grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=homelabpassword
    volumes:
      - ./grafana/data:/var/lib/grafana
    depends_on:
      - influxdb
```

---

## 3. Launch the Stack

Deploy the containers in detached mode:

```bash
docker compose up -d
```

Verify that all services are running smoothly:

```bash
docker compose ps
```

---

## 4. Verification & Dashboards

1. Access the built-in tracking interface at `http://<your-server-ip>:8765` to trigger your first manual test.
2. Navigate to Grafana at `http://<your-server-ip>:3000`, log in with credentials `admin / homelabpassword`.
3. Add InfluxDB as a data source using Flux queries to chart your daily ISP speeds and identify packet loss or latency spikes.

---

## Systemd Maintenance Script (Optional)

To ensure your stack automatically recovers after system reboots or updates, verify that your Docker daemon policy handles container restarts (`restart: unless-stopped` is already configured in the manifest).