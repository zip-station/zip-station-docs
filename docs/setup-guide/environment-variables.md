---
sidebar_position: 6
title: "Environment Variables"
---

# Environment Variables

Full reference for all environment variables in your `.env` file.

## Required

| Variable | Default | Description |
|----------|---------|-------------|
| `FIREBASE_PROJECT_ID` | — | Your Firebase project ID |
| `FIREBASE_API_KEY` | — | Firebase web API key |
| `API_URL` | `http://localhost:5100` | URL the browser uses to reach the API |
| `ENCRYPTION_KEY` | — | AES-256 key for encrypting stored email passwords. **You must generate this.** |
| `MONGO_PASSWORD` | — | Password for the MongoDB user the API and worker log in with. **You must generate this.** |

## Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `FIREBASE_AUTH_DOMAIN` | `{projectId}.firebaseapp.com` | Firebase auth domain |
| `MONGO_USERNAME` | `zipstation` | MongoDB user the API and worker log in with |
| `API_PORT` | `5100` | Port the API container listens on |
| `SPA_PORT` | `3000` | Port the SPA container listens on |
| `MCP_PORT` | `5101` | Port the MCP server listens on |
| `MONGO_PORT` | `27017` | Host port for MongoDB. Always bound to `127.0.0.1`, so only the server itself can reach it |
| `BIND_ADDRESS` | `0.0.0.0` | Interface the API, SPA and MCP ports are published on. Set `127.0.0.1` when a reverse proxy on the same server fronts them |
| `ALLOWED_ORIGINS` | `https://yourdomain.com` | CORS allowed origins (comma-separated) |
| `FIREBASE_ADMIN_CLIENT_EMAIL` | — | Service account email for Firebase Admin SDK |
| `FIREBASE_ADMIN_PRIVATE_KEY` | — | Service account private key for Firebase Admin SDK |

## Notes

- **`ENCRYPTION_KEY`** — You must generate this yourself. Use: `openssl rand -base64 32`. If you don't have openssl, you can use any online Base64 key generator.

  :::warning
  If you don't set `ENCRYPTION_KEY`, the API will generate a temporary key on each restart, which means encrypted email passwords will become unreadable after a restart. Always set this permanently.
  :::

- **`MONGO_PASSWORD`** — Generate it with `openssl rand -hex 32`. Use letters and numbers only, because it goes into a connection string. On a brand-new install MongoDB creates the user automatically. If you're upgrading an install from before MongoDB authentication, see [Upgrading](/docs/setup-guide/upgrading#enabling-mongodb-authentication).

- **`BIND_ADDRESS`** — Docker publishes container ports directly, bypassing host firewalls such as `ufw`. If you run a reverse proxy on the same server, set `BIND_ADDRESS=127.0.0.1` so the API, SPA and MCP are only reachable through it.

- `API_URL` must be reachable from the user's browser, not just from the server. In production, this is typically `https://api.yourdomain.com`.
- `ALLOWED_ORIGINS` should match the URL where your SPA is hosted. For production, set it to your domain (e.g., `https://yourdomain.com`).
- For Firebase Admin SDK variables, see [Firebase Admin SDK](/docs/setup-guide/firebase-admin-sdk).
