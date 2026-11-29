# Testing Strategy, Quality Gates & Demo Seeder Specification

**Document Status:** Stage 3 — Active Specification  
**Governance Mandate:** `AGENTS.md` Section 4 (Rules 5 & 6)  
**Target SLAs:** [`docs/00-product-vision.md`](./00-product-vision.md) · **API Contracts:** [`docs/10-api-documentation.md`](./10-api-documentation.md)

---

## 1. Mandatory Automated Verification Gate (Stages 4+)

No Stage 4+ feature, bugfix, or migration PR may be marked complete until **all three local/CI gates** pass with zero suppressed security or tenancy warnings:

| Gate | Command | Required Standard |
| :--- | :--- | :--- |
| **1. Automated Tests** | `php artisan test` | 100% PestPHP Unit, Feature, API, Livewire/Filament, Architecture & Cross-Tenant Isolation tests passing (zero skipped assertions). |
| **2. Static Analysis** | `./vendor/bin/phpstan analyse` | **Larastan Level 6+** passing with **zero ignored baselines** on tenancy connections, financial types, or RBAC/audit paths. |
| **3. Code Formatting** | `./vendor/bin/pint --test` | 100% Laravel Pint PSR-12 / preset compliance. |

### 1.1 Pest Architecture Guardrails (`tests/Architecture/ModuleBoundaryTest.php`)
Automated Pest Architecture tests MUST assert on every CI run:
1. No class in `app/Modules/{ModuleA}/` imports `App\Modules\{ModuleB}\Models\*` (enforces [`ADR-001`](./adr/001-modular-monolith-and-filament.md)).
2. All `CentralControlDB` models extend `CentralModel` (`CentralConnection`); all `TenantDB` models extend `TenantModel` (`TenantConnection`).
3. No Tenant migration file adds a `tenant_id` column, uses `FLOAT`/`DOUBLE`/currency `DECIMAL`, or defines any column matching `*aadhaar*` / `*uidai*`.
4. Every Tenant migration in `database/migrations/tenant/` defines a non-empty `down()` method and never calls `DB::transaction()` around DDL.

### 1.2 GitHub Actions CI Pipeline Specification (`.github/workflows/ci.yml`)
- **Triggers:** `pull_request` and `push` to `main`.
- **Services:** `mysql:8.4` (`utf8mb4_unicode_ci`, central + dynamic tenant DB privileges configured for CI) and `redis:7-alpine`.
- **Runtime:** PHP `8.3` (extensions: `pdo_mysql`, `mbstring`, `intl`, `bcmath`, `gd`, `zip`, `redis`) + Node `20 LTS` + headless Chromium dependencies (`chromium` + `fonts-noto-core`/`Noto Sans Devanagari` for PDF batch smoke test).
- **Pipeline Jobs:**
  1. `lint-and-static`: `composer install` -> `./vendor/bin/pint --test` -> `./vendor/bin/phpstan analyse`.
  2. `test-suite`: Build Vite assets -> migrate Central DB -> execute `php artisan test --parallel` (including Central/Tenant provisioning, `erp:tenants:migrate`, Cross-Tenant Isolation, and Red-Team financial/privacy suites).

---

## 2. Mandatory Cross-Tenant Isolation Test Suite (`tests/Feature/Tenancy/`)

Every release gate runs explicit isolation assertions across **all four tenancy surfaces** in both `TENANCY_MODE=saas` and `TENANCY_MODE=standalone`:

| Surface | Test Scenario (`Tenant A` vs. `Tenant B`) | Expected Assertion |
| :--- | :--- | :--- |
| **1. Database (`TenantConnection`)** | Authenticate as `School Admin` on `Tenant A`; attempt direct route/API/action access using IDs/UUIDs from `Tenant B` (`students`, `fee_invoices`, `audit_logs`). | Zero cross-DB records returned (`404`/`403`); Tenant A model count unaffected; `TenantConnection` switches cleanly back after `tenancy()->end()`. |
| **2. Redis Cache & Sessions** | Write `Cache::put('results:term1', ...)` inside `Tenant A` context; read same key in `Tenant B` context; replay `Tenant A` session cookie on `Tenant B` domain. | `Cache::get()` returns `null` in `Tenant B` (`tenant_A:` vs `tenant_B:` prefix isolation); `SESSION_DOMAIN=null` rejects cross-domain session cookie (`401`). |
| **3. Queues & `Bus::batch`** | Dispatch `GenerateReportCardBatchJob` from `Tenant A` and `ImportStudentsChunkJob` from `Tenant B` into shared Redis queue; run worker sequentially. | Each job executes solely against its originating `TenantDB`; `tenancy()->end()` executes unconditionally in `JobProcessed` / `JobFailed`. |
| **4. S3 Object Storage** | Upload report card & admission doc for `Tenant A` (`tenants/{tenant_A}/...`); request download/signed URL while authenticated under `Tenant B`. | Rejected with HTTP `403` / `404`; S3 keys strictly prefixed `tenants/{tenant_id}/...`. |

---

## 3. Mandatory Red-Team, Financial & Migration Test Matrix

| Domain / Threat | Automated Pest Test Case | Pass Condition |
| :--- | :--- | :--- |
| **Double-Entry Ledger Balance** | Run full fee lifecycle: pro-rata mid-session admission, sibling multi-child checkout, concession, late fee, cheque bounce, and reversal. | `SUM(Debit amount_paisa) === SUM(Credit amount_paisa)` per `transaction_group_uuid` and across entire `ledger_entries` trial balance. |
| **Financial & Audit Immutability** | Attempt model `update()`/`delete()` AND raw SQL `UPDATE`/`DELETE` via Runtime DB user on `fee_receipts`, `ledger_entries`, `audit_logs`, `central_audit_logs`. | Eloquent blocks mutation; MySQL Runtime user rejects `UPDATE`/`DELETE` with SQL permission denied (`1142`). |
| **Webhook Replay & Over-Payment** | Replay captured HMAC-signed payment webhook `10` consecutive times; simulate two separate captured payments settling the same `FeeInvoice`. | Replay creates exactly `1` `FeeReceipt` and returns `200 OK`; double payment credits excess + creates `1` `reconciliation_exceptions` (`DuplicateOrOverpayment`) row. |
| **Maker-Checker Non-Self-Approval** | `Accountant` or `Principal` creates `ApprovalRequest` (`ReversalEntry` / `MarkCorrectionRequest`) and attempts to approve their own request. | Blocked with HTTP `403`; status remains `Pending`; requires distinct authorized Checker (`maker_user_id !== checker_user_id`). |
| **Zero Raw Aadhaar & Blind Index** | Submit 12-digit raw Aadhaar payload to admission API & Excel importer; test `apaar_id` storage & `apaar_id_hash` exact lookup. | API/Importer rejects Aadhaar payload (`422`); DB column contains AES-256 ciphertext (not plaintext); `apaar_id_hash` matches deterministic 64-hex HMAC-SHA256. |
| **PII Masking & Log Scrubbing** | Force unhandled exception and failed queued job carrying student/guardian DTO context; invoke unauthorized vs. authorized "View Full" PII reveal. | Unauthorized reveal returns `403`; authorized reveal appends `pii_reveal_events` + valid SHA-256 `audit_logs` chain; `storage/logs` and `failed_jobs` contain `0` phone numbers, emails, APAARs, PANs, or bank accounts. |
| **Excel Formula Injection** | Upload `.csv`/`.xlsx` containing `=CMD\|'/C calc'!A0`, `+SUM(1,2)`, `-1+1`, `@SUM(A1)`, `\t=1` inside student name/remarks. | Dry-run validator blocks/neutralizes cells prior to DB commit; exported error CSV safely escapes formula prefixes. |
| **Offline Attendance Resilience** | Replay identical `client_sync_id` twice; push offline batch after `School Admin` finalized same `(campus_id, section_id, date, slot)` on web; test `401`/`419` response. | Replay returns idempotent `200`; finalized slot conflict returns `409 SERVER_WINS_CONFLICT` (`ServerWinsRejected`); roster endpoint returns strictly `{student_id, roll_no, name}`. |
| **Resumable Migration Runner** | Run `php artisan erp:tenants:migrate` across 3 tenants with intentional failure injected on `tenant_02`; verify `tenant_01` & `tenant_03`, fix fault, run `--resume-batch`, and test `erp:tenants:rollback`. | `tenant_01` & `tenant_03` complete; `tenant_02` isolated as `failed` in `migration_checkpoints`; `--resume-batch` finishes `tenant_02`; `down()` restores cleanly without DDL transaction errors. |

---

## 4. Performance & Concurrency Load Test Plan (Stage 17 — Stage 0 SLAs)

Executed via automated `k6` scripts and Laravel Artisan queue benchmarks against a staging **2-vCPU / 8 GB RAM Linux KVM VPS** matching production topology:

| Load Scenario | Virtual Users / Rate | Pass Criteria (Stage 0 Locked SLAs) |
| :--- | :--- | :--- |
| **1. Normal Daily School Operations** | `150` concurrent active sessions (Filament + Teacher/Parent mix) over `15 min` | `p95 <= 300 ms`; error rate `< 0.1%`; zero MySQL connection exhaustion. |
| **2. Result-Day Peak Read Surge** | **`800` concurrent active sessions** generating **`~50–80 sustained req/s`** fetching Redis-cached mark summaries + pre-signed S3 PDF URLs | **`p95 <= 500 ms`**; PHP-FPM CPU `< 80%`; zero PHP binary PDF streaming load. |
| **3. Morning Roll Call & Offline Sync Burst** | `>= 120` attendance batches/min sustained + **`200 batches/min`** burst (`40` students/batch) | Zero duplicate `client_sync_id` errors; `p95 <= 400 ms`. |
| **4. Fee Due-Date Checkout + Webhook Storm** | `>= 50` concurrent checkout initiations + signed webhook callbacks/min | Checkout `p95 <= 800 ms`; webhook `p95 <= 300 ms`; `100%` ledger trial balance match. |
| **5. 2,000-Row Dry-Run Excel Import** | Upload realistic 2,000-row student/guardian workbook | Dry-run validation **`<= 15 s`**; committed `Bus::batch` import **`<= 45 s`**. |
| **6. 2,000-PDF Batch Report Card Run** | Trigger `ReportCardBatch` for `2,000` students with Unicode/Hindi Devanagari marksheets on **2-vCPU baseline VPS** | Complete batch (`Chromium/Browsershot` + `Noto Sans Devanagari` + S3 upload) **`<= 10 minutes`**. |

---

## 5. Realistic Indian `TenantDemoSeeder` Specification

Every feature module implemented from Stage 6 onward MUST extend `TenantDemoSeeder` so end-to-end flows are immediately testable locally and in Stage 16's auto-resetting sandbox:

### 5.1 Deterministic Institutional Baseline (Zero Real PII / Zero Aadhaar)
- **`Organisation` & `Institution`:** `Saraswati Vidya Mandir Educational Trust` -> `Saraswati Vidya Mandir Public School, Lucknow` (`CBSE` affiliation, `TENANCY_MODE` agnostic).
- **2 Campuses (`campuses`):**
  1. `MAIN` — Senior & Secondary Wing (Classes 6–12)
  2. `JUNIOR` — Primary Wing (Nursery–Class 5)
- **Configurable `AcademicSession` & `Terms`:** Current session `2026-27` (`2026-04-01` to `2027-03-31`) + configurable secondary test tenant option (`June–May` State Board template); `Term 1` & `Term 2`.
- **Academic Hierarchy & Day-1 `subject_enrollments`:** Nursery–Class 12 (`academic_units`), `Sections` `A` & `B` per class, plus **Class 11–12 Science (PCM/PCB) and Commerce** `SubjectGroup` electives persisted via `subject_enrollments`.
- **Realistic Indian Cohort:**
  - `60` students across classes (including **sibling pairs** sharing one `Guardian` record for Single-Checkout Multi-Child Payment testing, `1` mid-session admission student, `1` TC-transferred student, and synthetic 12-digit test `apaar_id` + `apaar_id_hash` — **zero real Aadhaar numbers**).
  - `12` `StaffMember` profiles (`Principal`, `Vice Principal / Academic Coordinator`, `Accountant`, `Class Teacher`, `Subject Teacher`) with sample `TeacherAllocation`, `TimetableSlot` grids, and `1` staff leave day ready to demo the Substitute Teacher Allocator.
- **Financial & Academic Samples:** Class-wise `FeeStructure`, generated `FeeInvoice` installments, sample captured UPI/Cash `FeeReceipt` + balanced `ledger_entries` (all in integer `*_paisa`), `1` pending `ApprovalRequest` (`ConcessionRequest`), sample `HomeworkAssignment`, `MarkEntry` set with `GradingScale`, and `parental_consents` records.
- **Non-Production Local/Demo Role Accounts (Password documented in seeder output only in `local`/`staging`):** Dedicated seeded logins for `Super Admin` (`central` DB) and all 9 `TenantDB` roles (`Organisation Admin`, `School Admin`, `Principal`, `Vice Principal / Academic Coordinator`, `Accountant`, `Class Teacher`, `Subject Teacher`, `Parent / Guardian` with 2 linked children, and `Student`).
