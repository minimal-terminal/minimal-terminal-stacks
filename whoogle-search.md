# Whoogle Search

Whoogle Search is a self-hosted, ad-free, privacy-respecting metasearch engine that acts as a proxy to Google, allowing you to get search results without being tracked. It provides a clean, minimalist interface and helps you maintain your digital anonymity while still leveraging Google's powerful search capabilities.

## Prerequisites

*   Docker Engine
*   Docker Compose

## Docker Compose Configuration

To deploy Whoogle Search, create a `docker-compose.yml` file with the following content. This setup includes persistent configuration and exposes the service on port `5000`.

```yaml
version: '3.8'

services:
  whoogle:
    image: ghcr.io/benbusby/whoogle-search:latest
    container_name: whoogle-search
    restart: unless-stopped
    ports:
      - "5000:5000" # Host_Port:Container_Port
    environment:
      # Optional: Configure the base URL if behind a reverse proxy
      # - "WHOOGLE_BASE_URL=https://search.yourdomain.com"
      # Optional: Set a password for admin settings
      # - "WHOOGLE_ADMIN_PASS=your_secure_password"
      # Optional: Configure default results per page
      # - "WHOOGLE_RESULTS_PER_PAGE=20"
      # Optional: Enable dark mode by default
      # - "WHOOGLE_DARK_MODE=True"
    volumes:
      - ./whoogle_config:/app/config # Persist configuration
    networks:
      - whoogle_network

networks:
  whoogle_network:
    driver: bridge
```

### Usage

1.  Save the content above as `docker-compose.yml` in a new directory (e.g., `whoogle-search`).
2.  Navigate to that directory in your terminal.
3.  Run `docker compose up -d` to start the container.
4.  Access Whoogle Search in your web browser at `http://your-server-ip:5000`.
5.  For production use, it's recommended to place Whoogle Search behind a reverse proxy (like Nginx Proxy Manager, Caddy, or Traefik) with SSL/TLS encryption.
