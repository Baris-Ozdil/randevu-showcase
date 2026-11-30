# Randevu – Multi-Tenant Appointment SaaS

Appointment and back-office platform for service businesses (salons, clinics, studios). Each firm runs its own isolated space with branches, staff and services; customers book online without creating an account.

> The source code is private. This repository describes the product and its engineering.

## What it does

**Booking**
- Public booking page: pick branch, service, staff and slot with only a name and phone number
- Slot calculation from working hours, leaves and service durations
- Double booking blocked at the database level by a PostgreSQL exclusion constraint (`EXCLUDE USING gist`)
- Rescheduling, service packages and a waitlist that offers freed-up slots automatically
- iCalendar (.ics) subscription feeds for staff and customers

**Back office**
- POS bills, cashbox and finance ledger
- Staff commission rules with period closing, tips, Excel / PDF export
- Stock, suppliers and recurring expenses
- Revenue, profit and staff reports with dashboards
- Branch locations on a map, multi-country phone numbers (E.164)

**Notifications**
- Meta WhatsApp Cloud API with per-firm Embedded Signup and template management
- Notification queue processed with `FOR UPDATE SKIP LOCKED` and retries; HMAC-verified webhooks

**Privacy, security and audit**
- Tenant isolation through EF Core global query filters and tenant middleware
- KVKK (GDPR) customer erasure: anonymisation after a configurable grace period
- Audit history per firm, sensitive fields masked, configurable retention
- Rate limiting, trusted-proxy client IP, security headers, DataProtection-encrypted tokens
- Three roles: super admin, firm admin, branch manager

## High availability

Three-node active-active deployment on Ubuntu + Docker:

- PostgreSQL with Patroni and an etcd quorum: synchronous replication, automatic failover, `pg_rewind`
- pgBackRest backups
- Cloudflare Tunnel replicas with a watchdog that takes an isolated or unhealthy node out of traffic
- Background jobs kept single-run across nodes with PostgreSQL advisory locks
- Liveness / readiness health checks
- Observability with OpenTelemetry + Grafana (Prometheus, Loki, Tempo)

## Architecture

```
Vue 3 SPA (public / panel / admin)
        │  served from the same origin
ASP.NET Core Web API  ── background workers (waitlist, notifications,
        │                expenses, KVKK erasure, audit retention)
Persistence (EF Core, repositories, domain services)
        │
PostgreSQL            MinIO (logo storage, optional)
```

Published through Cloudflare Tunnel.

Layered monolith: `Domain` → `Persistence` → `Host`. Business rules (slots, booking guard, commissions, bill math, waitlist) live in small, unit-tested domain services.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | .NET 10, ASP.NET Core Web API, EF Core 10, Npgsql, JWT, Serilog, Swagger |
| Frontend | Vue 3, TypeScript, Vite, Pinia, Vue Router, Tailwind CSS, shadcn-vue, ECharts, Leaflet |
| Data | PostgreSQL (exclusion constraints, advisory locks), MinIO / S3 |
| Infrastructure | Ubuntu, Docker, Patroni, etcd, pgBackRest, Cloudflare Tunnel, OpenTelemetry, Grafana (Prometheus, Loki, Tempo) |
| Documents | ClosedXML (Excel), PDFsharp-MigraDoc (PDF) |
| Integrations | Meta WhatsApp Cloud API, iCalendar |
| Tests | xUnit — 144 tests over domain logic (slots, commissions, waitlist, billing, stock, ICS, KVKK) |

## Screenshots

_Coming soon._
