# Claude Mobile Approver - Server Setup Guide

Server-side setup for the Claude Mobile Approver push-notification system.

## Prerequisites

- A Linux server with Docker installed
- Ports 2586 and 2587 open
- **iOS users**: HTTPS is required (a domain with SSL, or Cloudflare Tunnel)

## 1. Deploy the ntfy server

### Create directories

```bash
mkdir -p /opt/ntfy/cache /opt/ntfy/config
```

### Create the configuration file

```bash
cat > /opt/ntfy/config/server.yml << 'EOF'
# ntfy server configuration
base-url: https://YOUR_DOMAIN.com
behind-proxy: false

# Authentication
auth-file: /etc/ntfy/user.db
auth-default-access: deny-all
enable-signup: false

# Rate limits
visitor-request-limit-burst: 100
visitor-request-limit-replenish: 1s
visitor-message-daily-limit: 0

# Cache
cache-file: /var/cache/ntfy/cache.db
cache-duration: 12h

# Enable iOS/Android push notifications
upstream-base-url: "https://YOUR_DOMAIN.com"
EOF
```

> **⚠️ iOS push requires HTTPS**
> Web Push on iOS 16.4+ only works over HTTPS. You have two options:
> - **Option A (recommended)**: your own domain with a Let's Encrypt SSL certificate
> - **Option B (quick)**: Cloudflare Tunnel (free, but the URL changes on restart)

### Generate Web Push keys (required for iOS)

iOS devices need Web Push configured to receive instant notifications:

```bash
# Generate a Web Push key pair
docker exec ntfy ntfy webpush keys
```

Example output:
```
web-push-public-key: BKy5v-xxx...
web-push-private-key: QF1wNZxxx...
```

Add the generated keys to `/opt/ntfy/config/server.yml`:

```bash
cat >> /opt/ntfy/config/server.yml << 'EOF'

# Web Push (required for iOS)
web-push-public-key: YOUR_PUBLIC_KEY
web-push-private-key: YOUR_PRIVATE_KEY
web-push-file: /var/cache/ntfy/webpush.db
web-push-email-address: your-email@example.com
EOF
```

**⚠️ Important**: restart ntfy after adding the Web Push settings:
```bash
cd /opt/ntfy && docker compose restart
```

### Create docker-compose.yml

```bash
cat > /opt/ntfy/docker-compose.yml << 'EOF'
services:
  ntfy:
    image: binwiederhier/ntfy
    command: serve
    ports:
      - "2586:80"
    volumes:
      - ./config:/etc/ntfy
      - ./cache:/var/cache/ntfy
    restart: unless-stopped
EOF
```

### Start ntfy

```bash
cd /opt/ntfy && docker compose up -d
```

### Create the admin user

```bash
docker exec -it ntfy ntfy user add --role=admin claude
# Enter a password when prompted
```

## 2. Deploy the approval server

### Create directories

```bash
mkdir -p /opt/claude-approver/approvals
```

### Upload app.py

Download `app.py` from this repository and upload it to `/opt/claude-approver/`.

### Create a start script

```bash
cat > /opt/claude-approver/start.sh << 'EOF'
#!/bin/bash
cd /opt/claude-approver
export PORT=2587
export APPROVAL_DIR=/opt/claude-approver/approvals
nohup python3 app.py > /var/log/claude-approver.log 2>&1 &
EOF

chmod +x /opt/claude-approver/start.sh
```

### Start the approval server

```bash
/opt/claude-approver/start.sh
```

## 3. Add users

Create a separate user and topic for each team member:

```bash
# Create the user
docker exec -it ntfy ntfy user add --role=user <username>
# Enter a password when prompted

# Grant access to the user's own topic
docker exec ntfy ntfy access <username> claude-approve-<username> rw
```

Example:
```bash
# Create user alice
docker exec -it ntfy ntfy user add --role=user alice
# Enter a password, for example: Alice@2026

# Grant the topic
docker exec ntfy ntfy access alice claude-approve-alice rw
```

### Verify users

```bash
# List users
docker exec ntfy ntfy user list

# List access rules
docker exec ntfy ntfy access list
```

## 4. Server addresses

| Service | Address |
|-----|------|
| ntfy server | `http://YOUR_SERVER_IP:2586` |
| Approval server | `http://YOUR_SERVER_IP:2587` |

## 5. Troubleshooting

### ntfy logs
```bash
docker logs -f ntfy
```

### Approval server logs
```bash
tail -f /var/log/claude-approver.log
```

### Restart services
```bash
# Restart ntfy
cd /opt/ntfy && docker compose restart

# Restart the approval server
pkill -f "python3 app.py"
/opt/claude-approver/start.sh
```

### Health checks
```bash
curl http://localhost:2586/health
curl http://localhost:2587/health
```
