# Firefly III Self-Hosted Personal Finance Manager Stack

Deploy Firefly III alongside its required MariaDB database using Docker Compose for complete financial privacy.

## Prerequisites
- Docker & Docker Compose v2.x
- A dedicated Docker network (optional, but recommended)

## Docker Compose Manifest

```yaml
version: '3.8'

services:
  firefly_iii_core:
    image: fireflyiii/core:latest
    container_name: firefly_iii_core
    restart: unless-stopped
    ports:
      - "8080:8080"
    env_file: .env
    environment:
      - DB_CONNECTION=mysql
      - DB_HOST=firefly_db
      - DB_PORT=3306
      - DB_DATABASE=firefly
      - DB_USERNAME=firefly
      - TZ=UTC
    depends_on:
      - firefly_db
    networks:
      - firefly_net

  firefly_db:
    image: mariadb:10.11
    container_name: firefly_db
    restart: unless-stopped
    environment:
      - MYSQL_ROOT_PASSWORD=super_secret_root_password
      - MYSQL_DATABASE=firefly
      - MYSQL_USER=firefly
      - MYSQL_PASSWORD=super_secret_db_password
    volumes:
      - firefly_db_data:/var/lib/mysql
    networks:
      - firefly_net

volumes:
  firefly_db_data:

networks:
  firefly_net:
    driver: bridge
```

## Environment Configuration (.env)

Create a `.env` file in the same directory with your application keys:

```env
APP_KEY=Your32CharacterRandomStringHere
SITE_OWNER=admin@yourdomain.local
```

## Deployment Instructions

1. Initialize the directory and save the compose file.
2. Create the `.env` file and generate a secure 32-character `APP_KEY`.
3. Run `docker compose up -d` to spin up the container stack.
4. Access your instance at `http://<server-ip>:8080` and complete the web installer.