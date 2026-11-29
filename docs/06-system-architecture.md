# System Architecture Blueprint

**Document Status:** Stage 2 — Active Specification  
**Authoritative Decisions:** [`ADR-001`](./adr/001-modular-monolith-and-filament.md), [`ADR-002`](./adr/002-db-per-tenant-and-standalone-mode.md)  
**Canonical Terminology:** [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Module Boundaries:** [`docs/04-module-hierarchy.md`](./04-module-hierarchy.md)

---

## 1. High-Level System Topology

Indian Education ERP is a **single deployable Laravel 13 Modular Monolith** served behind Nginx + PHP-FPM, backed by MySQL 8.4 LTS (`CentralControlDB` + isolated `TenantDB` databases), Redis (caching, sessions, and `Bus::batch` queues), and S3-compatible object storage.

```mermaid
flowchart TB
    subgraph Clients["Client Surfaces"]
        StaffBrowser["Back-Office Staff Browser"]
        ParentPWA["Parent / Student / Teacher Offline PWA"]
        ExtHooks["Payment Gateway & WhatsApp / SMS Webhooks"]
    end

    subgraph Edge["Edge & Web Server"]
        Nginx["Nginx Reverse Proxy & SSL Termination"]
        PHPFPM["PHP 8.3+ FPM - Laravel 13 Runtime"]
    end

    subgraph Entry["Thin Presentation & API Adapters"]
        Filament["FilamentPHP v5 Multi-Panel Admin"]
        LivewirePWA["Custom Livewire v4 + Alpine.js PWA"]
        SanctumAPI["Sanctum REST API /api/v1"]
    end

    subgraph TenancyLayer["Tenancy & Security Kernel"]
        TenancyMW["stancl/tenancy v3.x Resolver - saas or standalone"]
        GuardMW["Dual Auth Guards + Spatie RBAC + PII Scrubber"]
    end

    subgraph Core["Pure PSR-4 Modular Monolith - app/Modules/"]
        ModPlatform["PlatformAdministration & IdentityAccess"]
        ModSchool["AdmissionsStudents, StaffFaculty, Academics"]
        ModOps["TimetableAttendance, FeesFinance, LMS, Exams, Comms"]
        ModFuture["R2/R3 Flagged Modules - Library, Transport, HR, College, AI"]
    end

    subgraph DataInfra["Data, Queue & External Services"]
        CentralDB[("MySQL 8.4 CentralControlDB")]
        TenantDB[("MySQL 8.4 Per-Institution TenantDB")]
        Redis[("Redis - Tenant Cache + Bus::batch Queues")]
        Workers["Workers - queue:work on Windows / Horizon on Linux VPS"]
        S3[("S3-Compatible Storage - tenants/tenant_id/...")]
        ExtAPIs["UPI/Payment Gateways + Web Push + WhatsApp + DLT SMS"]
    end

    StaffBrowser --> Nginx
    ParentPWA --> Nginx
    ExtHooks --> Nginx
    Nginx --> PHPFPM
    PHPFPM --> Entry
    Entry --> TenancyMW --> GuardMW --> Core
    ModPlatform --> CentralDB
    ModPlatform --> TenantDB
    ModSchool --> TenantDB
    ModOps --> TenantDB
    ModFuture --> TenantDB
    Core --> Redis
    Redis --> Workers
    Workers --> TenantDB
    Workers --> S3
    Core --> S3
    Workers --> ExtAPIs
    ExtAPIs --> ExtHooks
```

### Runtime Environment Parity
| Component | Windows Local Development | Linux VPS Production |
| :--- | :--- | :--- |
| **Web & PHP** | PHP 8.3+ CLI/FPM or Herd/Laragon | Nginx + PHP 8.3+ FPM |
| **Database** | MySQL 8.4 LTS (`InnoDB`, `utf8mb4_unicode_ci`) | MySQL 8.4 LTS (`InnoDB`, `utf8mb4_unicode_ci`) |
| **Redis & Queues** | WSL2/Docker Redis + `php artisan queue:work` | Native Redis + Supervisor + **Laravel Horizon** |
| **Storage** | MinIO / S3-compatible bucket (or local `s3` test disk) | S3 / Cloudflare R2 (`tenants/{tenant_id}/...`) |
| **Tenancy Mode** | `TENANCY_MODE=saas` or `standalone` | Identical codebase via `TENANCY_MODE=saas` or `standalone` |

---

## 2. Pure PSR-4 Modular Monolith Structure

All 15 domains (defined in [`docs/04-module-hierarchy.md`](./04-module-hierarchy.md)) live under `app/Modules/{ModuleName}/` and register cleanly via `bootstrap/providers.php` with zero third-party module loader dependencies.

### Standard Internal Layout
```text
app/
├── Filament/                        # Thin Back-Office UI Adapters (NO business logic)
│   ├── Central/                     # Super Admin Panel (CentralConnection)
│   └── Tenant/                      # School Admin, Principal, Accountant, Teacher Panels
├── Livewire/                        # Thin Custom PWA Components (Parent, Student, Offline Attendance)
├── Http/
│   ├── Controllers/Api/V1/          # Thin REST API Controllers delegating to Module Actions
│   └── Middleware/                  # Tenancy resolution, PII log scrubbing, Idempotency
├── Modules/
│   ├── IdentityAccess/
│   ├── AdmissionsStudents/
│   ├── Academics/
│   ├── TimetableAttendance/
│   ├── FeesFinance/
│   │   ├── Actions/                 # e.g. CaptureFeePaymentAction.php, PostReversalEntryAction.php
│   │   ├── Contracts/               # Public cross-module PHP Interfaces
│   │   ├── DTOs/                    # Readonly value objects (MoneyValue, InvoiceDemandData)
│   │   ├── Enums/                   # PaymentStatus, LedgerEntryType
│   │   ├── Events/                  # FeePaymentCaptured, ChequeBounced
│   │   ├── Listeners/               # Decoupled handlers
│   │   ├── Models/                  # Strictly TenantModel (TenantConnection)
│   │   ├── Policies/                # Spatie permission + campus checks
│   │   ├── Providers/               # FeesFinanceServiceProvider.php (binds Contracts)
│   │   └── Services/                # DoubleEntryLedgerService, ReconciliationService, TallyExportService
│   └── ... (remaining modules)
└── Support/
    ├── Tenancy/                     # CentralConnection / TenantConnection traits, Standalone resolver
    ├── Logging/                     # PII Redaction Log Tap & Processor
    └── Money/                       # Shared integer paisa formatting/arithmetic helper
```

### Thin Presentation Layer Rules
1. **Filament Resources & Livewire Components** validate input form schemas, authorize via `Policy`, construct a typed `DTO`, and invoke a single `Action` or `Service` method.
2. **Zero Direct Eloquent Queries in UI:** Filament `Pages` and Livewire `Actions` MUST NEVER open `DB::transaction()`, write `LedgerEntry` rows directly, or compute grading formulas inline.
3. **Hard Module Isolation:** Module A MUST NEVER import `App\Modules\ModuleB\Models\*`. Cross-module interactions use **Contracts + DTOs** (for synchronous calls) or **Events** (for asynchronous side effects).

---

## 3. Cross-Module Communication Patterns

### 3.1 Synchronous Service / Action Interfaces (`DB::transaction()`) vs. Asynchronous Events

```mermaid
sequenceDiagram
    autonumber
    actor Admin as School Admin
    participant UI as Filament Resource
    participant Adm as AdmissionsStudents Action
    participant Acad as Academics Contract
    participant Fin as FeesFinance Contract
    participant Audit as IdentityAccess Audit
    participant Bus as Laravel Event Bus + Redis Queue
    participant Comms as CommunicationCalendar Listener

    Admin->>UI: Confirm Admission (Student + Joining Date)
    UI->>Adm: AdmitStudentAction(AdmitStudentData)
    activate Adm
    Adm->>Adm: DB::transaction() start
    Adm->>Acad: AcademicPlacementValidatorInterface::assignEnrollment()
    Acad-->>Adm: EnrollmentDTO + SubjectEnrollment list
    Adm->>Fin: FeeObligationServiceInterface::createInitialInvoices()
    Fin-->>Adm: Pro-rata FeeInvoice + balanced LedgerEntry Debits
    Adm->>Audit: AuditLoggerInterface::record(StudentAdmitted)
    Audit-->>Adm: SHA-256 AuditLog row_hash
    Adm->>Adm: DB::transaction() commit
    Adm-->>Bus: Dispatch StudentAdmitted(studentUuid, campusId)
    deactivate Adm
    UI-->>Admin: AdmissionNumber & SR Number displayed

    Bus--)Comms: Queued Listener (Tenant context restored)
    Comms->>Comms: Verify ConsentRecord + MessageCreditCounter
    Comms-->>Admin: Welcome Push / WhatsApp queued
```

### 3.2 Pattern Selection Matrix
| Scenario | Mechanism | Transaction Boundary | Reason |
| :--- | :--- | :--- | :--- |
| **Admitting Student & Generating Fee Demand** | Sync Interface (`FeeObligationServiceInterface`) | Single `DB::transaction()` | Student cannot become `Active` without pro-rata fee ledger obligations. |
| **Transfer Certificate (TC) Dues Check** | Sync Interface (`DuesClearanceQueryInterface`) | Synchronous read / guard | TC issuance MUST block immediately if unpaid arrears $> 0\text{ paisa}$. |
| **Maker-Checker Approval Execution** | Sync Interface (`ApprovalWorkflowInterface`) | Single `DB::transaction()` | Approving `ReversalEntry` or `MarkCorrectionRequest` must atomically update target state + SHA-256 `AuditLog`. |
| **Offline Attendance Roster Validation** | Sync Interface (`RosterQueryInterface`) | Read query (`student_id`, `roll_no`, `name`) | Rejects un-enrolled or post-TC students synchronously during `client_sync_id` ingestion. |
| **Absentee Alerts, Receipt Notifications, Circulars** | Laravel Event -> Queued Listener | Asynchronous post-commit (`afterCommit`) | External WhatsApp/SMS latency must never slow down or roll back classroom/counter transactions. |
| **"View Full" PII Reveal Archival** | Sync `AuditLog` write + Async S3 export Event | Sync DB write + Async export | Reveal is strictly blocked if `AuditLog` fails; S3 backup runs asynchronously. |

---

## 4. High-Throughput & Batch Processing Architecture (Stage 0 SLAs)

### 4.1 2,000-Row Dry-Run Excel Importer ($\le 15\text{ s}$ Validation / $\le 45\text{ s}$ Commit)
1. **Upload & Formula Sanitization:** Uploaded `.xlsx`/`.csv` streams into temporary tenant-isolated S3 storage (`tenants/{tenant_id}/imports/`). Every cell starting with `=`, `+`, `-`, `@`, `\t`, or `\r` is rejected or escaped before parsing.
2. **Dry-Run Validation ($\le 15\text{ s}$):** Chunked streaming reader (`500` rows/chunk) validates schema rules, `apaar_id_hash` uniqueness, `Campus`/`Class`/`Section` existence, and zero-Aadhaar regex checks in memory, persisting exact row/column error reports in Redis (`tenant_{tenant_id}:import:{uuid}`) without writing to MySQL tables.
3. **Committed Batch Import ($\le 45\text{ s}$):** Only after zero errors (or explicit valid-row selection), a `Bus::batch` dispatches `ImportStudentsChunkJob` chunks (`200` rows/job), writing `students`, `guardians`, `enrollments`, and initial `fee_invoices` in chunk transactions.

### 4.2 2,000-PDF Batch Report Card Engine ($\le 10\text{ min}$ on 2-vCPU Baseline VPS)
1. **Data Pre-Aggregation:** `GenerateReportCardBatchAction` verifies `ExamSchedule` locks and pre-computes `GradingScale` grades/totals into `report_cards.summary_payload_json` before spawning PDF workers.
2. **Chunked `Bus::batch` Execution:** Splits 2,000 students into `40` queued jobs of `50` PDFs each (`GenerateReportCardChunkJob`).
   - On a **2-vCPU baseline VPS**, Horizon runs `2–4` concurrent workers (`~3.5–5 PDFs/sec` combined = `6.5–9.5 minutes` for 2,000 Unicode/Devanagari PDFs), scaling linearly as CPU/workers increase.
   - Each job streams generated PDFs directly to S3 under `tenants/{tenant_id}/report-cards/{session_id}/{term_id}/{student_uuid}.pdf`, updates `report_card_batches.processed_students` atomically, and isolates any single failed chunk for automatic retry without aborting the remaining `1,950` PDFs.

### 4.3 Result-Day Read Scaling (800 Concurrent Sessions / ~50–80 req/s)
1. **Redis Summary Cache:** On `ReportCardBatchCompleted`, `ExaminationsResults` warms Redis keys (`tenant_{tenant_id}:results:{term_id}:{enrollment_id}`) with JSON mark/grade summaries (TTL `24h`, invalidated automatically if a Maker-Checker `MarkCorrectionRequest` updates a student's marks).
2. **Direct S3 Pre-Signed Downloads:** When a `Parent / Guardian` or `Student` clicks **Download Report Card**, Laravel authorizes ownership via `ReportCardPolicy`, generates a short-lived (`60s`) S3 pre-signed URL, and redirects the browser directly to S3/R2 — keeping PHP-FPM workers completely free of PDF binary streaming overhead and maintaining $\le 500\text{ ms}$ p95 latency at **800 concurrent active sessions**.
