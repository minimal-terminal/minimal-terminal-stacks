# Stack Battle: Traefik vs. Nginx Proxy Manager

Choosing the edge router for your self-hosted infrastructure depends entirely on your operational philosophy: **Infrastructure-as-Code via Docker Labels (Traefik)** vs. **Visual Control via Web Dashboard (Nginx Proxy Manager)**.

---

## Comparative Matrix

| Criteria | Traefik v3 | Nginx Proxy Manager (NPM) | Winner |
| :--- | :--- | :--- | :--- |
| **Configuration** | Docker Labels / YAML files | Graphical Web UI | **NPM** (for beginners) / **Traefik** (for automation) |
| **Resource Footprint** | ~30 MB RAM (Go binary) | ~120 MB RAM (Node.js + Nginx) | **Traefik** |
| **Dynamic Reconfiguration** | Instant (Zero-downtime watch API) | Requires Nginx config test & reload | **Traefik** |
| **SSL / TLS Automation** | Native ACME / Let's Encrypt / Wildcard | Built-in UI ACME manager | **Tie** |
| **Access Control** | Middleware (ForwardAuth, BasicAuth) | Built-in Access Lists per host | **Tie** |
| **Stream (TCP/UDP) Routing** | Native support via dynamic ports | Supported via UI stream maps | **Traefik** |

---

## Option A: Traefik v3 Production Blueprint

Traefik discovers your services automatically through Docker socket inspection. Every new container you spin up requests its own SSL certificate and route via labels.

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v3.0
    container_name: traefik
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    networks:
      - proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
      - ./acme.json:/etc/traefik/acme.json
    labels:
      - "traefik.enable=true"
      # Dashboard routing
      - "traefik.http.routers.traefik.rule=host(`traefik.homelab.local`)"
      - "traefik.http.routers.traefik.service=api@internal"

networks:
  proxy:
    external: true
```

### Sample Traefik Static Configuration (`traefik.yml`)
```yaml
api:
  dashboard: true

entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
  websecure:
    address: ":443"

certificatesResolvers:
  letsencrypt:
    acme:
      email: admin@homelab.local
      storage: /etc/traefik/acme.json
      tlsChallenge: {}

providers:
  docker:
    endpoint: "unix:///var/run/docker.sock"
    exposedByDefault: false
```

---

## Option B: Nginx Proxy Manager Production Blueprint

NPM provides a bulletproof MariaDB-backed database configuration wrapped in an intuitive administration UI.

```yaml
version: '3.8'

services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81' # Admin Web UI
      - '443:443'
    environment:
      DB_MYSQL_HOST: "db"
      DB_MYSQL_PORT: "3306"
      DB_MYSQL_USER: "npm"
      DB_MYSQL_PASSWORD: "secure_password_here"
      DB_MYSQL_NAME: "npm"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    depends_on:
      - db
    networks:
      - proxy

  db:
    image: 'mariadb:10.11'
    container_name: npm-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: 'root_password_here'
      MYSQL_DATABASE: 'npm'
      MYSQL_USER: 'npm'
      MYSQL_PASSWORD: 'secure_password_here'
    volumes:
      - ./mysql:/var/lib/mysql
    networks:
      - proxy

networks:
  proxy:
    external: true
```

---

## Verdict & Recommendation

1. **Choose Traefik if:** You embrace Infrastructure-as-Code, manage your stacks purely via Docker Compose files, require minimal RAM overhead, and want zero manual intervention when launching new containers.
2. **Choose Nginx Proxy Manager if:** You manage services across mixed environments (Docker, VMs, LXCs, bare metal), prefer visual dashboards over configuration files, and want easy-to-use access control lists for family members.