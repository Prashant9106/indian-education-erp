# ADR-002: Database-per-Institution Tenancy, Standalone Mode & Resumable Migrations

* **Status:** Accepted (Locked)
* **Date:** 2026-11-29
* **Scope:** Multi-tenancy isolation, `TENANCY_MODE=saas|standalone` parity, multi-campus scoping, and MySQL 8.4 DDL migration safety
* **Related Docs:** [`AGENTS.md`](../../AGENTS.md), [`docs/07-database-erd.md`](../07-database-erd.md), [`docs/08-tenant-architecture.md`](../08-tenant-architecture.md)

---

## 1. Context

Educational institutions store sensitive children's academic records, statutory identifiers (`apaar_id`, `udise_pen`), and financial ledgers. A single shared-table `tenant_id` architecture risks catastrophic cross-tenant leakage from one forgotten global scope or raw SQL query, complicates institutional backup/restore drills, and conflicts with single-school standalone deployments. Conversely, maintaining two separate codebases for SaaS and Standalone installations creates unsustainable maintenance drift.

Furthermore, MySQL 8.4 LTS DDL statements (`CREATE TABLE`, `ALTER TABLE`, `DROP INDEX`) cause **implicit commits** and cannot be rolled back inside `DB::transaction()`. Naive `tenants:migrate` loops that halt all remaining tenants or assume SQL transaction rollback leave multi-tenant fleets in fractured states.

## 2. Decision

1. **Database-per-Institution via `stancl/tenancy` v3.x:**
   - Maintain one `CentralControlDB` (`CentralConnection`) holding tenant registry, domains, subscriptions, module flags, central platform users (`Super Admin`), Stage 12 credit allocations, and migration checkpoints.
   - Provision one physically isolated MySQL 8.4 `TenantDB` (`TenantConnection`) per `Institution`.
   - Tenant tables **MUST NEVER** contain `tenant_id` columns or single-database `BelongsToTenant` traits. Multi-campus institutions scope branches inside their shared `TenantDB` using `campus_id`.
2. **Unified `TENANCY_MODE=saas|standalone` Execution:**
   - Both SaaS and Standalone deployments run the exact same tenant-aware codebase.
   - In `standalone`, domain-identification middleware resolves a single configured default tenant context bound to the dedicated `TenantDB` — zero codebase forks permitted.
3. **4-Surface Tenant Isolation:**
   - Isolate **Database** (`DatabaseTenancyBootstrapper`), **Redis Cache** (`CacheTenancyBootstrapper` prefixing `tenant_{tenant_id}:`), **Queues/Batches** (`QueueTenancyBootstrapper`), and **S3 Object Storage** (`tenants/{tenant_id}/...` via `FilesystemTenancyBootstrapper`).
4. **MySQL 8.4 Safe Resumable Tenant-Wise Migration Runner:**
   - Tenant migrations execute one `Institution` at a time via `erp:tenants:migrate`, persisting per-tenant/per-migration state in `CentralControlDB.migration_checkpoints`.
   - **Never wrap DDL inside `DB::transaction()` assuming rollback.**
   - Failed tenants isolate immediately, log sanitized diagnostics, and allow healthy tenants to proceed; subsequent runs support `--resume-batch` and every tenant migration MUST implement a tested `down()` method.

## 3. Consequences

* **Positive:** Near-zero blast radius for cross-tenant SQL bugs; simple per-institution backup/restore and DPDP erasure; identical CI and runtime behavior across SaaS and Standalone clients; deterministic recovery from mid-fleet schema upgrade errors.
* **Trade-offs / Mitigations:** Schema upgrades iterate across N tenant databases rather than one table; mitigated by checkpointed, resumable, batch-tracked migration execution and small additive MySQL 8.4 migrations.

## 4. Compliance Verification

- Mandatory Stage 5+ PestPHP Cross-Tenant Isolation Suite MUST verify zero data leakage across DB, Redis cache, queued `Bus::batch` jobs, and S3 storage paths in both `saas` and `standalone` modes.
- Every file in `database/migrations/tenant/` MUST define an explicit `down()` method verified by automated up/down/up migration tests.
