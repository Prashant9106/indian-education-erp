# Multi-Tenant & Standalone Architecture

**Document Status:** Stage 2 — Active Specification  
**Authoritative Decision:** [`ADR-002`](./adr/002-db-per-tenant-and-standalone-mode.md)  
**Canonical Terminology:** [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Governance Guardrails:** `AGENTS.md` Rules 1 & 6

---

## 1. Database-per-Institution Model (`stancl/tenancy` v3.x)

Indian Education ERP enforces **physical database isolation** per `Institution`:
- **`CentralControlDB` (`CentralConnection`):** Single global registry database storing `organisations`, `tenants`, `domains`, `platform_users` (`Super Admin`), `subscriptions`, `module_flags`, `tenant_message_credits`, `migration_checkpoints`, and `central_audit_logs`.
- **`TenantDB` (`TenantConnection`):** Dedicated MySQL 8.4 LTS operational database per `Institution`. Multi-campus schools (e.g., Primary Wing + Senior Wing) operate inside the same `TenantDB` scoped by `campus_id`.
- **Zero `tenant_id` Columns in `TenantDB`:** Tenant tables NEVER carry a `tenant_id` column and NEVER use single-database `BelongsToTenant` global scopes.

### Explicit Model Connection Inheritance
- Every central model extends `CentralModel` implementing `UsesCentralConnection` (`protected $connection = 'central';`).
- Every tenant model extends `TenantModel` implementing `UsesTenantConnection` (`protected $connection = 'tenant';`).
- Running any tenant model query without initialized tenancy fails loudly instead of silently falling back to `CentralControlDB`.

---

## 2. Unified `TENANCY_MODE=saas|standalone` Mechanics

Both SaaS and Standalone installations execute the **exact same codebase, routes, module services, and tenant migrations**. Mode switching happens strictly via `.env` configuration:

```mermaid
flowchart TD
    Req["Incoming HTTP Request / Queue Job / CLI Command"] --> Mode{"Check config('tenancy.mode')"}
    Mode -- "saas" --> DomainMW["InitializeTenancyByDomainOrSubdomain"]
    DomainMW --> LookupCentral["Query CentralControlDB.domains -> tenant_id"]
    LookupCentral --> ActiveCheck{"Tenant Active?"}
    ActiveCheck -- "No / Suspended" --> Suspended["HTTP 403 / 404 Tenant Suspended Page"]
    ActiveCheck -- "Yes" --> Bootstrap["Run 4-Surface Tenancy Bootstrappers"]

    Mode -- "standalone" --> StandaloneMW["StandaloneTenancyResolver"]
    StandaloneMW --> FixedTenant["Bind Configured Single tenant_id + Dedicated DB"]
    FixedTenant --> Bootstrap

    Bootstrap --> DB["1. Switch TenantConnection DB"]
    Bootstrap --> Cache["2. Prefix Redis Cache tenant_id"]
    Bootstrap --> Storage["3. Scope S3 Root tenants/tenant_id/"]
    Bootstrap --> Queue["4. Attach tenant_id to Dispatched Jobs"]
```

### Behavior Differences Controlled by Configuration Only
| Capability | `TENANCY_MODE=saas` | `TENANCY_MODE=standalone` |
| :--- | :--- | :--- |
| **Tenant Identification** | Dynamic subdomain (`dps-noida.erp.in`) or verified custom domain (`erp.dpsnoida.edu.in`) via `CentralControlDB.domains` | Fixed default institutional `tenant_id` (`STANDALONE_TENANT_ID`) mapped to the institution's dedicated `TenantDB` |
| **Central Filament Panel (`/central`)** | Enabled for `Super Admin` SaaS fleet operations | Disabled at route registration (or restricted to local maintenance CLI); single institution never manages other tenants |
| **Database Connections** | `CentralControlDB` + N `TenantDB` schemas | Single dedicated institutional `TenantDB` (+ lightweight local metadata table/DB for checkpoints & flags) |
| **Application Code & Modules** | 100% identical PSR-4 modules (`app/Modules/*`) | 100% identical PSR-4 modules (`app/Modules/*`) — zero forks |

---

## 3. Four-Surface Tenant Isolation Specification

### Surface 1 — Database (`DatabaseTenancyBootstrapper`)
- `tenancy()->initialize($tenant)` dynamically reconfigures the `tenant` MySQL 8.4 connection pool (`DB::purge('tenant')` + reconnect to `tenant_{id}` database or configured DB credentials).
- `tenancy()->end()` tears down the tenant connection before returning the worker/Octane/request lifecycle cleanly.

### Surface 2 — Redis Cache & Sessions (`CacheTenancyBootstrapper`)
- **Prefix Isolation:** All `Cache::*` calls inside tenant context automatically resolve to prefix `tenant_{tenant_id}:...`.
- **Sessions:** `SESSION_DRIVER=redis` with `SESSION_DOMAIN=null` (host-only cookies). Because cookies bind strictly to the active institution host (`schoolA.erp.in` vs `schoolB.erp.in`), browser session cookies never leak across tenants on sibling subdomains.
- **Trusted Proxies:** `TrustProxies` trusts Nginx reverse proxy headers (`X-Forwarded-Host`, `X-Forwarded-Proto`) so custom domains with SSL termination resolve cleanly.

### Surface 3 — Background Queues & `Bus::batch` (`QueueTenancyBootstrapper`)
- Every queued Job, Notification, Listener, and `Bus::batch` dispatched inside tenant context automatically embeds `tenant_id` in the Redis job payload (using zero PII in payload metadata — numeric/UUID identifiers only).
- On pickup by `queue:work` (Windows local dev) or **Laravel Horizon** (Linux VPS production), the worker intercepts `JobProcessing`, initializes tenancy for that `tenant_id`, runs the job against the correct `TenantDB` and S3 prefix, and unconditionally calls `tenancy()->end()` in `JobProcessed` / `JobFailed` so a worker process never bleeds tenant state into the next job.

### Surface 4 — Object Storage (`FilesystemTenancyBootstrapper`)
- All tenant files (admission documents, certificates, LMS homework attachments, batch report card PDFs, audit log exports) store strictly under `tenants/{tenant_id}/{module}/{subpath}` inside S3/R2.
- Public bucket ACLs are forbidden (`Block Public Access` enabled); files load strictly through authorized controllers issuing short-lived (`60–300s`) pre-signed S3 URLs.

---

## 4. Resumable Tenant-Wise Migration Runner (MySQL 8.4 LTS Safe)

### 4.1 Critical MySQL 8.4 DDL Implicit Commit Rule
> **NON-NEGOTIABLE RULE (`AGENTS.md` Rule 6):** In MySQL 8.4 LTS, all DDL statements (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `CREATE INDEX`, `DROP INDEX`) trigger an **implicit commit**. Wrapping schema migrations inside `DB::transaction()` **DOES NOT** provide rollback on failure and breaks Laravel's transaction state tracking.

Accordingly:
1. Tenant migrations MUST NEVER rely on `$withinTransaction = true` or `DB::transaction()` rollback.
2. Every tenant migration file in `database/migrations/tenant/` MUST be small, additive where possible, and implement a verified, explicit `down()` method.
3. Rollbacks and failure recovery MUST rely on **per-tenant checkpointing, isolation, resume flags, and explicit `down()` execution**, never SQL transactions.

### 4.2 Runner Architecture (`php artisan erp:tenants:migrate`)

```mermaid
flowchart LR
    Start["Run erp:tenants:migrate"] --> CreateBatch["Create batch_uuid in migration_checkpoints"]
    CreateBatch --> NextTenant["Pick Next Active Tenant Pending in Batch"]
    NextTenant --> InitT["Initialize TenantDB Connection"]
    InitT --> RunOne["Execute Pending Tenant Migrations One-by-One"]
    RunOne --> Success{"Succeeded?"}
    Success -- "Yes" --> MarkDone["Update migration_checkpoints = completed"]
    MarkDone --> EndT["tenancy()->end()"]
    Success -- "No" --> CatchErr["Catch Exception - Isolate Failure"]
    CatchErr --> MarkFail["Update migration_checkpoints = failed + sanitized error"]
    MarkFail --> AlertOps["Emit Alert + Log Failed Tenant Without Halting Fleet"]
    AlertOps --> EndT
    EndT --> More{"More Tenants?"}
    More -- "Yes" --> NextTenant
    More -- "No" --> Summary["Output Summary + --resume-batch=batch_uuid Command"]
```

### 4.3 Command Modes & Operational Guarantees
- **Standard Fleet Run:** `php artisan erp:tenants:migrate` iterates active tenants sequentially (or controlled tenant batches), recording every `(batch_uuid, tenant_id, migration_name)` in `CentralControlDB.migration_checkpoints`.
- **Per-Tenant Failure Isolation:** If `tenant_042` fails on `2026_05_01_add_index_foo` (e.g., lock wait timeout or unexpected data constraint), `migration_checkpoints` marks `tenant_042` as `failed`, ends tenancy cleanly, and **continues migrating `tenant_043..N`** with zero fleet outage.
- **Resumable Execution:** Once the root cause on `tenant_042` is fixed, running `php artisan erp:tenants:migrate --resume-batch={batch_uuid}` skips all `completed` `(tenant_id, migration_name)` pairs and retries strictly `failed` / `pending` records.
- **Explicit Rollback:** `php artisan erp:tenants:rollback --tenant={tenant_id} --step=1` executes the migration's tested `down()` method safely per tenant and logs the rollback in `central_audit_logs`.
- **Pre-Upgrade Safety:** Additive migrations (adding nullable columns before backfilling and making them non-null in a later release) ensure zero-downtime compatibility while rolling across multi-tenant fleets.

---

## 5. Custom Domain & Subdomain Lifecycle

1. **Default Subdomain:** Every provisioned `Institution` receives `{slug}.{APP_BASE_DOMAIN}` in `CentralControlDB.domains` (`is_primary = true`).
2. **Custom Domain Onboarding:** `Super Admin` registers `erp.schoolname.edu.in` (`is_custom_domain = true`), verifies CNAME/TXT DNS ownership, triggers Nginx/Certbot automated SSL provisioning (`ssl_status = active`), and flips primary domain redirect safely.
3. **Standalone Domain:** In `TENANCY_MODE=standalone`, the web server routes the single institution's domain directly to the Laravel entry point where `StandaloneTenancyResolver` binds the institutional DB without requiring central domain table lookups on every request.
