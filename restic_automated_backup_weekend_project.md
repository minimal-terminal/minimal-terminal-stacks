# Weekend Project: Encrypted Offsite Backups with Restic

Protect your critical homelab data with client-side encrypted, deduplicated, and secure offsite backups. This weekend blueprint walks you through setting up `restic` with an S3-compatible remote storage backend.

## 1. Prerequisites & Installation

Install `restic` on your Debian/Ubuntu-based server or NAS:

```bash
sudo apt update
sudo apt install -y restic
```

Verify your installation:

```bash
restic version
```

## 2. Environment Configuration

Create a dedicated credentials file to securely manage your backup repository keys and S3 endpoint details. Store this file securely with strict permissions at `/etc/restic/environment`.

```env
RESTIC_REPOSITORY="s3:https://<your-account-id>.r2.cloudflarestorage.com/homelab-backups"
RESTIC_PASSWORD="your-super-secure-encryption-password-here"
AWS_ACCESS_KEY_ID="your-s3-access-key"
AWS_SECRET_ACCESS_KEY="your-s3-secret-key"
```

Secure the environment file:

```bash
sudo mkdir -p /etc/restic
sudo chmod 700 /etc/restic
sudo nano /etc/restic/environment
sudo chmod 600 /etc/restic/environment
```

## 3. Initializing the Repository

Initialize your remote encrypted repository using the environment variables:

```bash
set -a
source /etc/restic/environment
set +a

restic init
```

## 4. Creating the Backup Script

Create an executable backup script at `/usr/local/bin/homelab-backup.sh` that targets your critical volumes (e.g., Docker volumes, configuration files, and databases).

```bash
#!/usr/bin/env bash
set -euo pipefail

# Load secure environment variables
set -a
source /etc/restic/environment
set +a

LOG_TAG="homelab-backup"
logger -t "$LOG_TAG" "Starting scheduled restic backup..."

# Perform the backup of critical directories
restic backup \
  --tag "automated"
  --exclude="/var/lib/docker/volumes/*/data/cache"
  /opt/docker \
  /etc/netplan \
  /home/admin/configs

# Prune old snapshots based on a retention policy (keep 7 daily, 4 weekly, 12 monthly)
logger -t "$LOG_TAG" "Pruning old snapshots..."
restic forget \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 12 \
  --prune

logger -t "$LOG_TAG" "Restic backup completed successfully."
```

Make the script executable:

```bash
sudo chmod +x /usr/local/bin/homelab-backup.sh
```

## 5. Automating with Systemd Timer

To ensure reliable execution without relying solely on cron, set up a native systemd service and timer.

### Create the Service File: `/etc/systemd/system/homelab-backup.service`

```ini
[Unit]
Description=Automated Restic Offsite Backup
After=network-online.target

[Service]
Type=oneshot
EnvironmentFile=/etc/restic/environment
ExecStart=/usr/local/bin/homelab-backup.sh

[Install]
WantedBy=multi-user.target
```

### Create the Timer File: `/etc/systemd/system/homelab-backup.timer`

```ini
[Unit]
Description=Run Restic Backup Daily
Requires=homelab-backup.service

[Timer]
OnCalendar=daily
Persistent=true
RandomizedDelaySec=1800

[Install]
WantedBy=timers.target
```

### Enable and Start the Timer

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now homelab-backup.timer
```

Verify that the timer is active:

```bash
sudo systemctl list-timers --all | grep homelab-backup
```

## 6. Disaster Recovery & Restoration

Test your backup integrity regularly. List available snapshots:

```bash
set -a && source /etc/restic/environment && set +a
restic snapshots
```

To restore a specific snapshot to a recovery directory:

```bash
restic restore latest --target /mnt/recovery
```