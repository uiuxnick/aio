# Deployment Guide

This guide describes how to deploy the full-stack WooCommerce multi-store SaaS (Next.js frontend + NestJS API + worker) to staging and production.

## Environments
- **Staging**: used for QA and UAT; mirrors production services with lower resource limits.
- **Production**: serves customer traffic with autoscaling, backups, and monitoring enabled.

## Prerequisites
- Container registry access (e.g., GHCR or ECR).
- Postgres and Redis instances provisioned per environment.
- Object storage bucket (S3-compatible) for exports and artifacts.
- Cloud KMS for encryption keys (used to encrypt WooCommerce credentials).
- Domain + DNS control for web/app/API + webhook endpoints.

## Build & Publish
1. Build Docker images for the three services:
   - `web` (Next.js) using `next build && next export` or server-rendered with `next start`.
   - `api` (NestJS) with production config baked via environment variables.
   - `worker` (BullMQ processors) sharing the API codebase where appropriate.
2. Tag images with git SHA and push to the registry.

## Database & Migrations
- Run migrations on Postgres before deploying new app versions (e.g., `npm run migration:run` in the API package).
- Enable daily automated backups and point-in-time recovery.
- Apply Row-Level Security policies to enforce `tenant_id` isolation.

## Configuration (12-Factor)
Provide all secrets via environment variables or a secrets manager:
- `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `ENCRYPTION_KEY_ID`, `WOO_WEBHOOK_SECRET`, `SESSION_MAX_AGE`.
- Third-party: SMTP credentials for transactional email, OAuth client IDs/secrets (Google), observability (Datadog/New Relic).
- Feature flags for phased rollouts.

## Deploy Steps (per environment)
1. **Infra**: provision or update Postgres/Redis, storage bucket, and networking (load balancer + TLS certs).
2. **Secrets**: load environment variables into your platform (Render/Cloud Run/Fly.io/Kubernetes/Heroku).
3. **Migrations**: run DB migrations against the target database.
4. **Services**: deploy `api`, `worker`, and `web` images; ensure:
   - `api` exposes public HTTPS for the SPA and webhook receiver.
   - `web` is served via CDN/edge; configure `NEXT_PUBLIC_API_BASE_URL` to point to the API.
   - `worker` has network access to Postgres/Redis and uses the same code version.
5. **Webhooks**: confirm WooCommerce webhooks point to the deployed API URL; rotate secrets if needed.
6. **Health checks**: verify `/health` endpoints, queue liveness, and background sync processing.
7. **Smoke tests**: run login, store connect, sync kick-off, and order listing flows in staging before promoting to production.

## CI/CD Example (GitHub Actions)
- Jobs: `lint`, `test`, `typecheck`, `build` for web/api/worker.
- On `main` merge: build & push images, run migrations, deploy to staging, run smoke tests, then promote to production on approval.
- Attach artifacts: OpenAPI spec, frontend build size report.

## Observability & Operations
- Logging: structured JSON logs shipped to your log aggregator.
- Metrics: request latency, error rates, queue depth, job failures, webhook success rate, sync durations.
- Alerts: webhook failure spike, sync DLQ growth, DB connection errors, auth failures.
- Backups: daily DB backups + retention policy; test restore quarterly.
- Incident response: playbooks for webhook outages and WooCommerce API throttling (enable backoff + queue pausing).

## Rollbacks
- Keep the previous image tags available; rollback by redeploying the last good SHA.
- For schema changes, prefer backward-compatible migrations; if breaking, gate rollout with feature flags and plan down-migrations.
