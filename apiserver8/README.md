# SkyHighEV API Server — Render deploy

## Render setup (Web Service)
* **Environment**: Node
* **Build command**: `npm install && npm run build`
* **Start command**: `npm start`
* **Health check path**: `/api/healthz`

## Required environment variables
* `DATABASE_URL`         — Postgres connection string
* `WORKER_API_KEY`       — shared secret used by the bot/worker
* `ADMIN_KEY`            — admin auth key for the dashboard
* `TOTP_SECRET`          — TOTP seed for admin 2FA
* `NODE_ENV=production`

## Optional
* `CORS_ORIGIN`  — set to your dashboard URL (e.g. `https://skyhighev-dashboard.onrender.com`)
