---
sidebar_position: 8
title: "Production Deployment"
---

# Production Deployment

This guide covers deploying Zip Station to a production server using a DigitalOcean droplet as an example. The same approach works on any Linux VPS.

## Server Setup

1. Provision a server (DigitalOcean droplet, AWS EC2, etc.) with any Linux distribution that has Docker installed (Ubuntu, CentOS, Debian, etc.)
2. Install Docker and Docker Compose
3. Configure your firewall to allow the necessary ports:
   - **80** — HTTP web traffic
   - **443** — HTTPS web traffic

:::warning
Docker publishes container ports directly and bypasses host firewalls such as `ufw`. MongoDB is always bound to `127.0.0.1`. When you put a reverse proxy in front of Zip Station, also set `BIND_ADDRESS=127.0.0.1` in `.env` so the API, SPA and MCP ports aren't exposed either. Your cloud provider's firewall (for example a DigitalOcean Cloud Firewall) is applied before Docker and is a good extra layer.
:::

## Database Options

- **Built-in MongoDB** — The default Docker Compose file includes MongoDB. This works for most deployments. It requires a password (`MONGO_PASSWORD` in `.env`) and only listens on `127.0.0.1`.
- **External MongoDB** — External MongoDB support is coming soon. For now, the included MongoDB container works well for most deployments.

## Deploy

```bash
git clone https://github.com/zip-station/zip-station.git
cd zip-station
cp .env.example .env
# Edit .env with your production values, including MONGO_PASSWORD and ENCRYPTION_KEY
# For a reverse proxy on the same server, also set BIND_ADDRESS=127.0.0.1
docker compose up -d
```

## DNS and SSL

Set up your domain and reverse proxy. See [DNS and Reverse Proxy](/docs/setup-guide/dns-and-reverse-proxy).

## Backups

If using the built-in MongoDB, schedule regular backups. This writes a compressed archive to the current folder on the host:

```bash
docker compose exec -T mongo sh -c 'mongodump --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin' > zipstation-$(date +%Y%m%d).archive.gz
```

To restore one:

```bash
docker compose exec -T mongo sh -c 'mongorestore --archive --gzip --drop -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin' < zipstation-YYYYMMDD.archive.gz
```
