# Runbook

## Environment variables

- `REQUIRE_SECURE_DOCUMENTS` must be set to `true` in production.
- `STAGING_URL` GitHub secret is required for the `load-test` CI job.
- `STAGING_URL` secret must be added to GitHub repo secrets before load tests will run. Until then, the job skips gracefully.

## Running Load Tests Manually

- Go to the GitHub **Actions** tab.
- Select the backend workflow that contains the `load-test` job.
- Click **Run workflow**.
- Enter the staging URL in the `staging_url` input.
- Click **Run**.

## GitHub Actions secrets setup for load testing

- Go to repo **Settings -> Secrets and variables -> Actions**.
- Add secret: `STAGING_URL = your staging server URL`.
- This enables automatic load testing on every PR to `main`.

## MongoDB

- Monitor pool exhaustion via MongoDB Atlas Metrics -> Connections chart. Current maxPoolSize: 50.

## BullMQ

Worker concurrency is configured via env vars. Payment worker is intentionally lower (3) to prevent financial op overload. Tune notification/webhook workers up under sustained load.

## Production Deployment

- PM2 cluster start: `pm2 start ecosystem.config.js --env production`
- PM2 reload (zero downtime): `pm2 reload kh-agriconnect`
- ECS: set task count > 1 in ECS service definition. Redis adapter already handles multi-instance WebSocket via `ENABLE_SOCKET_IO_REDIS=true`.
- Health check endpoint for ALB: `GET /health`
- Distributed cron lock is already in place via Redis, so only one instance runs cron per cluster.
