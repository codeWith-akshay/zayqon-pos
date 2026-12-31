# CafeOS — Deployment Architecture

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Phase 1 Single-VPS Topology

- **Host OS:** Ubuntu 24.04 LTS (hardened: SSH key-only, `ufw` allowing only `22`, `80`, `443`, `fail2ban`).
- **Initial Sizing:**
  - 1–5 restaurants: 2–4 vCPU, 4–8 GB RAM, 80 GB NVMe SSD.
  - 5–20 restaurants: 4–8 vCPU, 16 GB RAM, 160 GB NVMe SSD.
- **Availability Caveat:** One VPS is a single point of failure and does **not** guarantee high availability. Planned maintenance occurs during off-peak restaurant hours (e.g., 03:00–04:00 IST).

```mermaid
flowchart LR
    Internet((HTTPS / WSS)) --> UFW["UFW Firewall (80/443)"]
    UFW --> Nginx["nginx (TLS + Reverse Proxy)"]
    subgraph DockerNet["cafeos_internal (Docker Bridge)"]
        Nginx -->|"/"| Web["web (Next.js :3000)"]
        Nginx -->|"/api/v1/"| API["api (FastAPI :8000)"]
        Nginx -->|"/ws/"| WS["ws (WebSocket :8001)"]
        API --> PG[("postgres 16 :5432")]
        API --> Redis[("redis 7 :6379")]
        WS --> Redis
        Worker["worker (Outbox/Jobs)"] --> PG
        Worker --> Redis
        API --> Vol["uploads_volume"]
    end
    Cron["Daily Backup Job"] -->|"pg_dump + age encrypt"| OffHost["Off-Host Object Storage"]
```

---

## 2. Docker Compose Service Allocations (Phase 1 Baseline)

| Service | CPU Limit | Memory Limit | Restart Policy | Persistent Volume |
|---|---|---|---|---|
| `nginx` | 0.5 | 256 MB | `unless-stopped` | `certbot_conf`, `certbot_www` |
| `web` | 1.0 | 768 MB | `unless-stopped` | None |
| `api` | 1.5 | 1.0 GB | `unless-stopped` | `uploads_volume` |
| `ws` | 0.5 | 512 MB | `unless-stopped` | None |
| `worker` | 0.5 | 512 MB | `unless-stopped` | None |
| `postgres` | 1.5 | 2.0 GB | `unless-stopped` | `postgres_data` |
| `redis` | 0.5 | 512 MB | `unless-stopped` | `redis_data` |

---

## 3. Nginx Routing & Key Directives

- `/` → `http://web:3000` (static assets `_next/static/` cached `immutable, max-age=31536000`).
- `/api/v1/` → `http://api:8000` (`proxy_read_timeout 60s`, `client_max_body_size 12m`).
- `/api/v1/webhooks/` → `http://api:8000` (`proxy_request_buffering off` to preserve raw body untouched).
- `/ws/` → `http://ws:8001` (`proxy_http_version 1.1`, `Upgrade`, `Connection "upgrade"`, `proxy_read_timeout 3600s`).
- TLS managed via Let's Encrypt / Certbot auto-renewal timer + `nginx -s reload`.

---

## 4. Environment Configuration Categories

Secrets are injected via server-side `.env` (permissions `600`, root-owned, never in git):
- Database: `DATABASE_URL_APP` (`cafeos_app`), `DATABASE_URL_MIGRATOR` (`cafeos_migrator`).
- Redis: `REDIS_URL` (with `requirepass` enabled).
- Crypto/Auth: `JWT_SIGNING_KEY`, `ENCRYPTION_MASTER_KEY` (AES-256-GCM 32-byte base64).
- Platform Razorpay: `PLATFORM_RAZORPAY_KEY_ID`, `PLATFORM_RAZORPAY_KEY_SECRET`, `PLATFORM_RAZORPAY_WEBHOOK_SECRET`.
- Storage & Mail: `STORAGE_BACKEND`, `SMTP_*` / SMS / WhatsApp keys (TBD).

---

## 5. Backups, Recovery & Observability

- **Backups:**
  - Automated daily logical dump (`pg_dump -Fc`) + uploads archive, encrypted with `age`, pushed to off-host S3-compatible bucket (30-day retention).
  - Target **RPO:** 24h initially (15m with WAL archiving in Stage 2). Target **RTO:** < 60 min on fresh VPS.
  - **Quarterly restore drill** onto a staging instance to verify backup integrity.
- **Zero-Downtime-ish Deployment Flow:**
  1. Build immutable Docker images tagged with git SHA in CI.
  2. Pull images on VPS.
  3. Run backward-compatible Alembic migrations (`cafeos_migrator` role).
  4. Rolling restart `worker`, `api`, `ws`, `web` → verify health endpoints.
  5. Keep previous image tag ready for instant rollback.
- **Observability:** Structured JSON logs (with `request_id`, `tenant_id`, `branch_id`) shipped to rotated Docker logs (or lightweight Loki/Grafana stack in Stage 2), uptime monitor on `/api/v1/health/ready`, disk/RAM/CPU alerts (>80%), and outbox dead-letter alerts.

---

## 6. Scaling Path (Stage 1 → Stage 3)

- **Stage 1 (1–5 tenants):** Single VPS, all containers co-located.
- **Stage 2 (5–20 tenants):** Upgrade VPS RAM/CPU, add PgBouncer transaction pooling, enable Redis menu caching & WAL archiving.
- **Stage 3 (20–100 tenants):** Move PostgreSQL to managed primary + read replica (for `reports`), move `uploads_volume` to S3-compatible storage, run 2+ `api` and `ws` containers behind a load balancer.
