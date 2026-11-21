---
sidebar_position: 9
title: "Upgrading"
---

# Upgrading

Zip Station uses Docker images, so upgrading is straightforward.

## Steps

### 1. Back Up Your Database

Always back up MongoDB before upgrading:

```bash
docker compose exec -T mongo sh -c 'mongodump --archive --gzip -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" --authenticationDatabase admin' > zipstation-$(date +%Y%m%d).archive.gz
```

If your install is from before MongoDB authentication was added, its database has no user yet. Back it up without credentials instead:

```bash
docker compose exec -T mongo mongodump --archive --gzip > zipstation-$(date +%Y%m%d).archive.gz
```

### 2. Update the Compose File and Pull the Latest Images

```bash
git pull
docker compose pull
```

If you downloaded `docker-compose.yml` directly instead of cloning, download the latest one from the [zip-station repo](https://github.com/zip-station/zip-station), along with the `scripts` folder.

### 3. Restart the Services

```bash
docker compose up -d
```

Docker will automatically replace containers with the updated images.

### 4. Check the Logs

```bash
docker compose logs -f --tail=50
```

Verify that all services started without errors.

## Enabling MongoDB Authentication

Installs created before MongoDB authentication was added run a database without a password. The current `docker-compose.yml` requires one and will refuse to start until `MONGO_PASSWORD` is set. To upgrade:

1. Back up your database (see above, using the command for installs without credentials).
2. Add a password to `.env`:

   ```env
   MONGO_USERNAME=zipstation
   MONGO_PASSWORD=   # generate with: openssl rand -hex 32
   ```

3. Run the one-time script from your `zip-station` folder:

   ```bash
   ./scripts/enable-mongo-auth.sh
   ```

   It restarts MongoDB with authentication turned on, creates the user in your existing database, and restarts the API and worker with the new connection settings. Your data is untouched, and running it again is safe.

4. Check the logs: `docker compose logs -f --tail=50 api worker`

MongoDB is also now published on `127.0.0.1` only. If you connected to it remotely before (for example with MongoDB Compass), use an SSH tunnel instead: `ssh -L 27017:127.0.0.1:27017 your-server`.

## Pinning Versions

By default, Docker Compose pulls the `latest` tag. To pin all services to a specific release, set `ZIPSTATION_VERSION` in your `.env`:

```env
ZIPSTATION_VERSION=1.2.0
```

This prevents unexpected changes when pulling new images.

## Rollback

If something goes wrong, restore your MongoDB backup and revert to the previous image version:

```bash
docker compose down
# Update image tags to the previous version
docker compose up -d
```
