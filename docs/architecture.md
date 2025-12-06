# WooCommerce Multi-Store SaaS: Architecture & Implementation Plan

## Overview
This document translates the provided product requirements into a concrete, build-ready plan. It outlines the proposed stack, services, data model, integration flows, and delivery milestones for a unified multi-tenant WooCommerce management platform.

## Tech Stack
- **Frontend**: Next.js (React), TypeScript, Tailwind CSS, React Query, Zustand for lightweight client state, and component tests via Playwright/Testing Library.
- **Backend**: NestJS (TypeScript) with REST APIs, class-validator for input validation, BullMQ + Redis for jobs/queues, and PostgreSQL (multi-tenant). OpenAPI/Swagger for API docs.
- **Auth**: JWT access + refresh tokens, optional OAuth (Google) for SSO, bcrypt for passwords, session revocation via token versioning.
- **Storage**: PostgreSQL primary DB; Redis for caching, rate limits, and job queues; object storage (S3-compatible) for file exports.
- **Infra**: Docker Compose for local dev, Terraform-ready layout for cloud deployment, GitHub Actions CI (lint, test, type-check), and Vercel/Render/Cloud Run friendly.

## Service Topology
- **API Gateway (NestJS)**: Auth, RBAC, REST endpoints, OpenAPI docs.
- **Sync Worker**: BullMQ-driven processors for initial and incremental sync, webhook event ingestion, retry/ backoff, and dead-letter handling.
- **Webhook Receiver**: Public endpoint (NestJS module) verifying signatures, enqueuing jobs, and emitting audit log entries.
- **Reporting/Analytics Module**: Materialized views for rollups (sales, refunds, cancellations), refreshed via cron/queue.

## Multi-Tenancy Model
- **Tenant isolation**: `tenant_id` on all domain tables; Postgres Row-Level Security (RLS) enforcing tenant scopes on queries.
- **Store scoping**: `store_id` per WooCommerce connection with per-store permissions mapped via a join table.
- **RBAC roles**: Owner, Admin, Manager, Viewer/Analyst with per-store overrides; enforced via guards and policy decorators in NestJS.

## Data Model (Core Tables)
- `tenants` (id, name, billing_plan, default_currency, created_at)
- `users` (id, tenant_id, email, password_hash, role, invited_by, last_login_at)
- `stores` (id, tenant_id, name, url, currency_code, timezone, woo_version, status)
- `store_credentials` (id, store_id, consumer_key_enc, consumer_secret_enc, scope, connected_at)
- `webhooks` (id, store_id, topic, target_url, woo_webhook_id, status, last_error)
- `orders`, `order_items`, `products`, `product_variations`, `customers`, `refunds`, `coupons`, `categories`, `stock_movements`
- `sync_runs` (id, store_id, type: initial/incremental, status, started_at, finished_at, stats_json)
- `audit_logs` (id, tenant_id, user_id, action, entity_type, entity_id, metadata, created_at)
- `notifications` (id, tenant_id, type, severity, message, read_at)
- `report_presets` (id, tenant_id, name, filters_json, shared_role_min)

## Sync & Webhook Flow
1. **Store connect wizard** validates credentials via `GET /wp-json/wc/v3/system_status`, fetches currency/timezone/meta, and stores encrypted keys.
2. **Webhook auto-setup**: create Woo webhooks for order/product/customer/refund events; fallback to manual setup instructions if permissions fail.
3. **Initial sync job**: paginated pull for orders/products/customers/inventory, persists to local mirror, and tracks progress in `sync_runs` with item counts.
4. **Incremental sync**: scheduled jobs pulling updates since `last_synced_at`, resolving missed webhooks, and reconciling pending write-backs.
5. **Real-time updates**: webhook receiver verifies signature, enqueues event, updates mirror, and emits audit + notification entries.
6. **Reliability**: per-store rate limiting, exponential backoff, DLQ for repeated failures, and health alerts when webhook or sync errors occur.

## API Surface (Highlights)
- **Auth & Tenants**: signup/login/refresh, email verification, team invites, role assignments, per-store permission mapping.
- **Stores**: connect store, list stores, webhook health, sync status, reconnect/update credentials.
- **Orders**: list with advanced filters (status, date ranges, store, payment/shipping, product SKU, totals), detail view, status updates, refunds, re-sync, export CSV/XLSX.
- **Inventory**: list with filters (stock status, low stock, store, SKU), adjust stock with `stock_movements`, bulk updates, exports.
- **Products**: list/create/update/publish, bulk price/stock/category updates, duplicate, filters (category, type, status, price range, sale schedule).
- **Customers**: list with segments, profile view, notes/tags, exports.
- **Reports**: sales, returns/refunds, cancellations with presets and exports; multi-store aggregation with per-currency display and optional FX conversion.
- **Notifications**: webhook failures, low stock, refund spikes, and user-defined rules (phase 2).

## Security & Compliance
- Encrypted credentials (KMS/Envelope encryption), secret rotation support.
- Webhook signature verification + replay protection.
- RLS + per-request tenant resolution; activity logs for all write actions.
- GDPR helpers: delete/anonymize customer data, data export, and audit retention policies.

## Local Development
- **Docker Compose** services: api (NestJS), worker, postgres, redis, mailcatcher, and optional minio for exports.
- `make dev` to start stack; `make test`, `make lint`, `make typecheck` wired to CI.
- Seed script to create demo tenant, user, and sample store metadata.

## Delivery Milestones
1. **MVP Foundations (Week 1-2)**
   - Repo scaffolding (Next.js app + NestJS API + worker) with shared TypeScript types.
   - Auth module, tenant/store models, encrypted credential storage, store connect API, webhook receiver stub.
   - Initial sync job skeleton with BullMQ queues and progress tracking.
2. **Operational Features (Week 3-4)**
   - Orders/products/customers endpoints with filters; UI tables with virtualized lists and export.
   - Inventory adjustments + stock movements; low-stock alerts.
   - Reporting views (sales/returns/cancellations) with saved presets.
3. **Reliability & Polish (Week 5)**
   - Retry/DLQ, webhook health monitoring, audit log UI, notifications, and deployment automation.

## Testing Strategy
- Unit tests for service logic (sync engines, permission guards, validators).
- Integration tests with Postgres/Redis test containers.
- Contract tests for WooCommerce API responses using mocked fixtures.
- Playwright tests for critical UI flows (login, connect store, view orders, adjust stock, exports).

## Open Questions / Next Steps
- Choose base currency + FX provider for multi-currency aggregation.
- Confirm webhook signature verification scheme for WooCommerce (HMAC secret handling).
- Decide on allowed write-back operations for MVP vs v1 (e.g., partial refunds, product creation).
- Define export formats (CSV/XLSX/PDF) and hosting strategy (stream vs signed URLs).
