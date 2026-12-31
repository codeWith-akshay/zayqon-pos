# CafeOS — Third-Party License Inventory & Compliance Policy

> **Version:** 1.0 | **Status:** Draft — Awaiting Human Approval

---

## 1. Clean-Room & Reference Policy (Satisfecho POS)

- **Reference:** Satisfecho POS (`https://github.com/satisfecho/pos`) is licensed under **AGPL-3.0**.
- **Usage Scope:** Publicly documented functional descriptions and restaurant workflow concepts **ONLY**.
- **Strict Prohibitions:**
  - Do NOT clone, fork, vendor, or link Satisfecho source code.
  - Do NOT copy, translate, or paraphrase its source code, database schema files, UI templates, icons, images, or proprietary design assets.
  - CafeOS is authored independently from scratch using permissive commercial-safe dependencies.
- **Human Review Flag:** Confirm legal sign-off on clean-room boundary (`Q-12` in `MASTER_ARCHITECTURE.md`).

---

## 2. License Policy Categories

| Category | Licenses | Commercial SaaS Policy |
|---|---|---|
| **Approved (Green)** | MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, PostgreSQL License, Python PSF | Approved for direct use; retain copyright/license notices in distribution notices. |
| **Conditional Review (Amber)** | MPL-2.0, LGPL-2.1/3.0, EPL-2.0, Unspecified/Custom | **Flag for human legal review** before adding. |
| **Prohibited (Red)** | GPL-2.0, GPL-3.0, AGPL-3.0, SSPL, Non-Commercial (CC-BY-NC) | **Strictly prohibited** in CafeOS application code and bundled assets. |

---

## 3. Planned Core Stack & Expected Dependencies

*(Versions to be pinned and verified automatically during implementation via `pip-licenses` and `license-checker`.)*

| Component | Package / Technology | Expected License | Status | Notes |
|---|---|---|---|---|
| Backend Runtime | Python 3.12+ | PSF License | Approved | Core runtime |
| Backend API | FastAPI | MIT | Approved | REST & OpenAPI |
| ASGI Server | Uvicorn / Gunicorn | BSD-3-Clause / MIT | Approved | Production serving |
| ORM | SQLAlchemy 2.x | MIT | Approved | Database layer |
| Migrations | Alembic | MIT | Approved | Schema migrations |
| Validation | Pydantic v2 | MIT | Approved | Request/response DTOs |
| PostgreSQL Driver | `asyncpg` or `psycopg` (v3) | Apache-2.0 / LGPL-3.0 | **Review `psycopg`** | `asyncpg` is Apache-2.0; `psycopg` is LGPL-3.0 — **Needs Human Confirmation** if choosing `psycopg`. |
| Password Hashing | `argon2-cffi` | MIT | Approved | OWASP recommended |
| Crypto | `cryptography` | Apache-2.0 OR BSD-3-Clause | Approved | AES-256-GCM |
| JWT | `pyjwt` or `python-jose` | MIT | Approved | Prefer `pyjwt` |
| Redis Client | `redis-py` | MIT | Approved | Cache & Pub/Sub |
| Razorpay SDK | `razorpay` (official Python SDK) | MIT | Approved | Verify license file when installing |
| Image Processing | `Pillow` | HPND (permissive) | Approved | Verify MIME & strip EXIF |
| Frontend Framework | Next.js / React / TypeScript | MIT / MIT / Apache-2.0 | Approved | Single App Router app |
| Icons (planned) | `lucide-react` | ISC | Approved | Permissive icon set |
| Server State (planned) | `@tanstack/react-query` | MIT | Approved | REST cache + sync |
| Form Validation (planned) | `zod` | MIT | Approved | Client validation |
| QR Generation (planned) | `qrcode` / `qrcode.react` | MIT / ISC | Approved | Dynamic QR rendering |
| Database | PostgreSQL 16 | PostgreSQL License | Approved | Standalone DB service |
| Cache/Broker | Redis 7.x | **RSALv2 / SSPLv1 (7.4+) vs BSD-3 (7.2)** | **Needs Human Confirmation** | Redis ≥ 7.4 changed license from BSD-3 to RSALv2/SSPLv1! Pin **Redis 7.2 (BSD-3-Clause)** or evaluate **Valkey (BSD-3-Clause)**. |
| Reverse Proxy | Nginx | BSD-2-Clause | Approved | Edge proxy |
| Testing | `pytest`, `playwright`, `vitest` | MIT / Apache-2.0 / MIT | Approved | Dev-only dependencies |

---

## 4. Notable Licensing Flags for Human Review

1. **FLAG-LIC-01 (Redis 7.4+ License Change):** Redis 7.2 is BSD-3-Clause; Redis 7.4+ switched to dual RSALv2/SSPLv1. For maximum commercial safety, pin **Redis 7.2.x (BSD-3-Clause)** or approve switching to **Valkey (BSD-3-Clause, drop-in compatible)**.
2. **FLAG-LIC-02 (PostgreSQL Driver):** Prefer `asyncpg` (Apache-2.0) over `psycopg` (LGPL-3.0) to keep the backend 100% permissive if using async SQLAlchemy.
3. **FLAG-LIC-03 (Fonts, Images & UI Kits):** Any bundled fonts (e.g., Inter / Google Fonts — OFL-1.1) and stock menu placeholders must be individually documented with source URLs and license proof.
