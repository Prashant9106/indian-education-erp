# Deployment, Local Setup & Disaster Recovery Guide

**Document Status:** Stage 3 — Active Specification  
**Authoritative Decisions:** [`ADR-002`](./adr/002-db-per-tenant-and-standalone-mode.md), [`ADR-004`](./adr/004-dpdp-privacy-and-zero-aadhaar-storage.md)  
**Tenancy & Migration Spec:** [`docs/08-tenant-architecture.md`](./08-tenant-architecture.md) · **SLAs:** [`docs/00-product-vision.md`](./00-product-vision.md)

---

## 1. Windows 11 Local Development Setup

### 1.1 Required Pinned Software & Extensions
| Component | Required Version & Configuration |
| :--- | :--- |
| **PHP** | **PHP 8.3+** with extensions: `pdo_mysql`, `mbstring`, `intl`, `bcmath`, `gd` (or `imagick`), `zip`, `redis`, `openssl`, `fileinfo` |
| **Composer & Node.js** | Composer 2.7+ · Node.js **20 LTS** (for Vite/Tailwind CSS v4.1+ & Headless Chromium / Browsershot PDF rendering) |
| **Database** | **MySQL 8.4 LTS** (`InnoDB`, `default-character-set=utf8mb4`, `collation-server=utf8mb4_unicode_ci`) |
| **Redis** | **Redis 7.x** running via **WSL2** or **Docker** (`maxmemory-policy noeviction` for queue reliability) |
| **Queue Worker** | `php artisan queue:work --queue=high,default,pdfs --tries=3` *(Horizon requires Linux `pcntl`; Windows uses standard Laravel worker)* |
| **PDF Engine (Local)** | Local **Google Chrome / Chromium** binary + bundled **`Noto Sans Devanagari`** / `Noto Sans` fonts under `resources/fonts/` |
| **VCS** | Git + GitHub CLI/SSH |

### 1.2 Local Subdomain Routing (`TENANCY_MODE=saas` vs. `standalone`)
1. Configure local hosts (`C:\Windows\System32\drivers\etc\hosts`) or Laragon/Herd wildcard `.test`:
   - `127.0.0.1 central.erp.test` (`Super Admin` `/central` panel)
   - `127.0.0.1 svm.erp.test` (`Tenant A` subdomain)
   - `127.0.0.1 greenvalley.erp.test` (`Tenant B` subdomain for cross-tenant testing)
2. Test `standalone` parity locally simply by setting `TENANCY_MODE=standalone` and `STANDALONE_TENANT_ID=svm-lucknow` in `.env` without changing any PHP code.

### 1.3 Canonical `.env.example` Blueprint
```ini
APP_NAME="Indian Education ERP"
APP_ENV=production
APP_KEY=base64:GENERATE_32_BYTE_KEY
BLIND_INDEX_KEY=base64:SEPARATE_32_BYTE_HMAC_KEY
APP_TIMEZONE=UTC
APP_URL=https://erp.example.in

# Tenancy Parity Switch (saas | standalone)
TENANCY_MODE=saas
STANDALONE_TENANT_ID=
CENTRAL_DOMAIN=central.erp.example.in

# Session & Cookie Isolation (NEVER set wildcard .domain across tenants)
SESSION_DRIVER=redis
SESSION_DOMAIN=null
SESSION_SECURE_COOKIE=true

# Central Control DB - Separated Runtime vs Provisioner DB Users
DB_CONNECTION=central
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=erp_central
DB_USERNAME=erp_app_runtime
DB_PASSWORD=STRONG_RUNTIME_PASSWORD

# Provisioning / Migration DB User (Tenant DB create & erp:tenants:migrate ONLY)
DB_PROVISIONER_USERNAME=erp_provisioner
DB_PROVISIONER_PASSWORD=STRONG_PROVISIONER_PASSWORD

# Redis & Queues
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
QUEUE_CONNECTION=redis
CACHE_STORE=redis

# S3-Compatible Private Object Storage (tenants/{tenant_id}/...)
FILESYSTEM_DISK=s3
AWS_BUCKET=erp-tenant-storage
AWS_DEFAULT_REGION=ap-south-1

# Immutable WORM Audit Backup Bucket (S3 / Cloudflare R2 Object Lock)
AUDIT_BACKUP_DISK=audit_worm
AUDIT_BACKUP_BUCKET=erp-audit-worm-archive

# Devanagari Headless Chromium / Browsershot Binary Path
BROWSERSHOT_CHROME_PATH=/usr/bin/chromium
```

---

## 2. Linux KVM VPS Production Architecture (Ubuntu 24.04 LTS)

### 2.1 Baseline Sizing & Scaling Path
* **2,000-Student Pilot Baseline (Single-Node KVM VPS):** **2 vCPU · 8 GB RAM · 80–100 GB NVMe SSD** (supports 150 normal concurrent users, **800 Result-Day concurrent sessions at ~50–80 req/s** via Redis + S3 signed PDF downloads, and **2,000 Unicode/Hindi PDFs in $\le 10\text{ minutes}$**).
* **Multi-Tenant SaaS Scale-Out:** Move MySQL 8.4 LTS & Redis to dedicated managed/private nodes and attach horizontal worker VPS nodes running **Laravel Horizon** (`pdfs` supervisor pool) — 2,000-PDF throughput scales linearly with worker count.

### 2.2 Production Topology
```mermaid
flowchart LR
    Internet["HTTPS Traffic"] --> UFW["UFW Firewall - Ports 80, 443, SSH Key-Only"]
    UFW --> Nginx["Nginx SSL Termination + Wildcard / Custom Domain Certs"]
    Nginx --> PHPFPM["PHP 8.3+ FPM Pool"]
    PHPFPM --> MySQL[("MySQL 8.4 LTS - CentralControlDB + TenantDBs")]
    PHPFPM --> Redis[("Native Redis - Cache, Sessions, Queues")]
    Supervisor["Supervisor + Laravel Horizon"] --> Queues["Queues: high, default, pdfs"]
    Queues --> Chromium["Headless Chromium + Bundled Noto Sans Devanagari"]
    Queues --> MySQL
    Queues --> S3[("S3 / R2 Private Bucket + WORM Audit Bucket")]
```

### 2.3 Web, PHP-FPM & Chromium PDF Dependencies
1. **Nginx + SSL:**
   - Configure `server_name *.erp.example.in;` with Let's Encrypt wildcard DNS-01 certificate + automated Certbot/ACME server blocks for verified custom school domains (`erp.schoolname.edu.in`).
   - Pass `X-Forwarded-Host`, `X-Forwarded-Proto`, and `X-Real-IP` to PHP-FPM (`TrustProxies` enabled in Laravel).
   - Enable `gzip`/`brotli` compression and `client_max_body_size 15M;` (covers LMS attachments and 2,000-row `.xlsx` imports).
2. **PHP 8.3+ FPM:** Tune `opcache.enable=1`, `opcache.validate_timestamps=0` on immutable release directories, `memory_limit=512M` for CLI Horizon workers (256M for FPM).
3. **Headless Chromium & Devanagari PDF Stack (Matches Local Windows Dev):**
   - Install system packages on Ubuntu 24.04 LTS:
     `chromium-browser` (or `google-chrome-stable`), `fonts-noto-core`, `fonts-noto-extra`, `libnss3`, `libatk1.0-0`, `libatk-bridge2.0-0`, `libcups2`, `libdrm2`, `libxkbcommon0`, `libxcomposite1`, `libxdamage1`, `libxfixes3`, `libxrandr2`, `libgbm1`, `libasound2t64`.
   - Deploy bundled `.woff2`/`.ttf` **`Noto Sans Devanagari`** and **`Noto Sans`** fonts inside `resources/fonts/` so Browsershot renders Hindi/English report cards, fee receipts, and Transfer Certificates locally with zero external network dependencies.

### 2.4 MySQL 8.4 LTS Privilege Separation (Security Requirement)
To enforce database-level immutability on financial/audit tables **without breaking tenant DB creation or migrations**, configure two strictly separated MySQL accounts:

| MySQL Account | Purpose & Scope | Exact Granted / Revoked Privileges |
| :--- | :--- | :--- |
| **`erp_app_runtime`** *(Web PHP-FPM + Horizon runtime)* | Executes all normal application reads/writes on `CentralControlDB` and `TenantDB` schemas. | `SELECT`, `INSERT`, `UPDATE`, `DELETE` on standard tables. **EXPLICITLY REVOKE `UPDATE` and `DELETE`** on `central_audit_logs`, `audit_logs`, `ledger_entries`, and `fee_receipts`. **ZERO** `CREATE DATABASE`, `DROP`, `ALTER`, or `GRANT` privileges. |
| **`erp_provisioner`** *(CLI / Maintenance only)* | Used exclusively by `stancl/tenancy` tenant DB provisioning, `php artisan erp:tenants:migrate`, `php artisan erp:tenants:rollback`, and backup restores. | `CREATE`, `ALTER`, `DROP`, `INDEX`, `REFERENCES`, `SELECT`, `INSERT`, `UPDATE`, `DELETE` on `erp_central` and `tenant_*` databases (never exposed to public web worker pool). |

> **Provisioning Rule:** When `Super Admin` provisions a new `Institution` in `/central`, the provisioning job explicitly switches the tenancy database manager to the `erp_provisioner` connection to create `tenant_{id}`, run initial migrations, and apply the `REVOKE UPDATE, DELETE` grant on immutable tables before marking the tenant `Active`.

### 2.5 Supervisor, Laravel Horizon & Scheduler
- **Horizon Queue Segregation:**
  - `supervisor-high`: `high` queue (`3` workers — payment webhooks, 2FA/OTP, `PiiRevealEvent` exports).
  - `supervisor-default`: `default` queue (`2` workers — circulars, dry-run Excel commits, rollover chunks).
  - `supervisor-pdfs`: `pdfs` queue (`2` workers on 2-vCPU baseline, `memory=512MB`, `timeout=120s` — chunked `ReportCardBatch` Chromium jobs delivering 2,000 PDFs in `<= 10 min`).
- **System Cron:** `* * * * * www-data php /var/www/erp/current/artisan schedule:run >> /dev/null 2>&1` running:
  - Gateway `Pending`/`TimedOut` payment reconciliation poll (every `5 min`)
  - `erp:audit:verify-chain` SHA-256 chain verification (nightly)
  - S3/R2 WORM audit snapshot export (hourly/nightly)

---

## 3. Zero-Downtime Deployment, Migration & Disaster Recovery Runbook

### 3.1 Safe Release Deployment Sequence
1. Pull tagged release into timestamped directory (`/var/www/erp/releases/{tag}`) and run `composer install --no-dev --optimize-autoloader` + `npm ci && npm run build` (or deploy prebuilt CI artifact).
2. Run central migrations first: `php artisan migrate --database=central --force`.
3. Execute **Resumable Tenant-Wise Migration Runner**:
   `php artisan erp:tenants:migrate`
   - **MySQL 8.4 DDL Implicit Commit Rule:** MySQL DDL statements (`CREATE TABLE`, `ALTER TABLE`, `DROP INDEX`) commit implicitly and cannot roll back inside `DB::transaction()`. Never wrap tenant migrations in SQL transactions assuming rollback.
   - Runner executes one `Institution` at a time via `erp_provisioner`, logs `(batch_uuid, tenant_id, migration_name)` in `migration_checkpoints`, isolates any single failed tenant without halting healthy tenants, and resumes cleanly via `php artisan erp:tenants:migrate --resume-batch={uuid}` or rolls back an individual tenant via `php artisan erp:tenants:rollback --tenant={id} --step=1` using its tested `down()` method.
4. Atomically flip `/var/www/erp/current` symlink, run `php artisan config:cache && php artisan route:cache && php artisan view:cache && php artisan filament:optimize`, reload PHP-FPM (`systemctl reload php8.3-fpm`), and terminate Horizon (`php artisan horizon:terminate`) so workers boot cleanly on new code.

### 3.2 Backups, RPO / RTO & Live Restoration Drills
- **Automated Encrypted Backups:**
  - `CentralControlDB` + every `TenantDB` dumped nightly via `mysqldump --single-transaction` (encrypted via age/GPG, uploaded off-site to S3/R2). Production multi-school deployments add hourly MySQL binary-log shipping.
  - `audit_logs` and `central_audit_logs` continuously replicate append-only slices to the Object-Locked WORM bucket.
- **Recovery Objectives:**
  - **Pilot RPO:** $\le 24\text{ hours}$ (nightly encrypted dump) / **Production Binlog RPO:** $\le 15\text{ minutes}$.
  - **RTO:** $\le 2\text{ hours}$ on fresh Ubuntu 24.04 KVM node.
- **Mandatory Pre-Launch & Quarterly Backup Restoration Drill Checklist:**
  1. Provision clean staging KVM VM / isolated MySQL 8.4 instance.
  2. Decrypt latest off-site backup archive and restore `CentralControlDB` + pilot `TenantDB` using `erp_provisioner`.
  3. Re-apply `REVOKE UPDATE, DELETE` runtime privilege script for `erp_app_runtime`.
  4. Verify `/api/health`, run `php artisan erp:audit:verify-chain` (0 hash-chain breaks), verify sample `ledger_entries` trial balance (`SUM(Debit) == SUM(Credit)`), and verify S3 pre-signed download of sample report card PDF.

---

## 4. Standalone Institution Packaging (`TENANCY_MODE=standalone`)

To deploy for a single school on its own dedicated VPS or campus server with **zero code forks**:
1. Provision Ubuntu 24.04 VPS with identical stack (Nginx, PHP 8.3+ FPM, MySQL 8.4 LTS, Redis, Supervisor + Horizon, Chromium + `Noto Sans Devanagari`).
2. Set `TENANCY_MODE=standalone` and `STANDALONE_TENANT_ID={institution_slug}` in `.env`.
3. Provision the dedicated `TenantDB` + single local control record via `php artisan erp:standalone:install`, apply `erp_app_runtime` vs. `erp_provisioner` privilege split, and run `php artisan erp:tenants:migrate --tenant={institution_slug}` on every release update.
