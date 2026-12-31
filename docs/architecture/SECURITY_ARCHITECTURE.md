# CafeOS — Security Architecture

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Threat Model Summary (Top Risks)

| Threat | Impact | Primary Controls |
|---|---|---|
| **Cross-Tenant Data Leak (IDOR / SQL omission)** | Critical | Server-side context derivation, composite `(tenant_id, id)` FKs, mandatory repository scoping, PostgreSQL `FORCE ROW LEVEL SECURITY`, automated cross-tenant test suite. |
| **Payment Tampering / Spoofed Success** | Critical | Backend-only price/tax math, server-side Razorpay signature HMAC + Fetch API capture check, raw-body webhook verification, idempotency locks. |
| **Tenant / Platform Payment Key Exposure** | Critical | AES-256-GCM encryption at rest, write-only API, secrets redacted in audit logs, strict separation of tenant vs. platform Razorpay modules. |
| **QR Ordering Abuse / Spam Orders** | High | Cryptographically random opaque QR tokens (SHA-256 hashed), optional table PIN, strict IP + session rate limits, short-lived guest sessions scoped to 1 `table_id`. |
| **Privilege Escalation (RBAC)** | High | Default-deny guards, branch intersection checks, no-self-escalation rule on role assignments, immediate session revocation on offboarding. |
| **Malicious File Upload** | High | Allowlisted MIME + magic-byte inspection, image re-encoding (strips EXIF/scripts), UUID keys outside webroot, size limits, `Content-Disposition: attachment` for PDFs. |
| **Session Hijacking / Token Reuse** | High | Argon2id hashing, 15m JWT access tokens, rotating HttpOnly/Secure/SameSite=Lax refresh cookies with reuse family revocation. |
| **Webhook Replay / Forgery** | High | Constant-time HMAC-SHA256 verification on raw request body + `UNIQUE (source, provider_event_id)` deduplication. |

---

## 2. Authentication & Session Design

- **Password Hashing:** `argon2-cffi` (Argon2id, OWASP-recommended memory/iteration parameters).
- **Access Tokens:** Short-lived JWT (15 min) signed with `HS256`/`EdDSA` (strong 256-bit+ secret or asymmetric keypair). Claims: `sub`, `tid` (nullable for platform), `sid`, `scope` (`staff` | `platform`), `iat`, `exp`.
- **Refresh Tokens:** 32-byte CSPRNG opaque token, stored only as SHA-256 hash in `user_sessions`, delivered via `HttpOnly; Secure; SameSite=Lax` cookie. Rotating on every refresh; presenting an already-rotated token revokes the entire `family_id`.
- **Guest QR Sessions:** Separate opaque token scoped strictly to `(tenant_id, branch_id, table_id, qr_token_id)`. Default TTL: 4 hours (configurable). Cannot call any non-`/qr/*` endpoint.
- **Brute-Force Protection:** Redis sliding-window limiter on `/auth/login` (e.g., 5 attempts / min per IP + email) and temporary account cooldown.

---

## 3. PostgreSQL Row-Level Security (RLS)

- App connects as non-superuser role `cafeos_app` with `NOBYPASSRLS`.
- Alembic migrations run as separate owner role `cafeos_migrator`.
- Every DB transaction in `api` sets:
  `SET LOCAL app.current_tenant_id = '<uuid>';`
  `SET LOCAL app.current_bypass_rls = 'false';`
- Platform admin & background worker endpoints that legitimately cross tenants explicitly invoke a dedicated audited context manager that enables `app.current_bypass_rls = 'true'` for that single transaction only.

---

## 4. Rate Limiting (Edge + Application)

| Endpoint Class | Limit (Phase 1 Defaults) | Enforcement Layer |
|---|---|---|
| `/api/v1/auth/login` & `/password/*` | 10 req/min/IP + 5 req/min/account | Nginx + Redis |
| `/api/v1/auth/guest/session` | 20 req/min/IP | Nginx + Redis |
| `/api/v1/qr/orders` | 5 req/min/guest_session | Redis |
| `/api/v1/public/*/reservations` | 5 req/min/IP | Nginx + Redis |
| `/api/v1/webhooks/*` | 120 req/min/source IP | Nginx |
| General authenticated `/api/v1/*` | 300 req/min/user | Redis |

---

## 5. Secrets & Data Protection

- All secrets injected via environment variables / Docker secrets (`.env` excluded from git via `.gitignore`).
- **Encryption at Rest:** Tenant Razorpay keys encrypted with AES-256-GCM; backup archives encrypted with `age` / `gpg` before off-host upload.
- **Encryption in Transit:** TLS 1.2/1.3 only via Let's Encrypt / Certbot on Nginx; HSTS enabled.
- **Audit Redaction:** Utility recursively masks keys matching `*secret*`, `*password*`, `*token*`, `*pin*`, `*authorization*`, `*key_id*` (partial mask) before writing `audit_logs` or structured logs.
- **HTTP Security Headers (Nginx):** `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict `Content-Security-Policy`.
- **SQL Injection Prevention:** 100% parameterized SQLAlchemy ORM / Core queries; zero f-string SQL interpolation.
- **CSV Export Formula Injection:** Prefix cells starting with `=`, `+`, `-`, `@`, `\t`, `\r` with `'` on report exports.
