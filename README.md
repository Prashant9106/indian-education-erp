# Indian Education ERP

**Commercial-Grade, Audit-Ready, Tamper-Evident SaaS & Standalone ERP for Indian Schools and Colleges**

* **Active Milestone:** Stage 3 — UI/UX Design System, Testing Strategy & Deployment Baseline *(Docs-Only; Stages 0–2 approved; pending Stage 3 review before Stage 4 Foundation)*
* **Active Roadmap Baseline:** [`docs/14-development-roadmap-v1.2.md`](./docs/14-development-roadmap-v1.2.md) *(Progress: `3 / 19`; Historical v1.1 preserved read-only)*
* **Engineering Governance:** [`AGENTS.md`](./AGENTS.md)

---

## 1. Platform Overview

**Indian Education ERP** unifies institutional operations on a single modular-monolith codebase (`app/Modules/`) deployable seamlessly in two modes via `TENANCY_MODE=saas|standalone`:
- **Release 1 (School ERP MVP):** Configurable `AcademicSession` calendars, Board-flexible grading, Admissions & Scholar Register, 2,000-row Dry-Run Excel Importer, Timetable & Configurable Substitute Teacher Allocator, Resilient Offline Attendance PWA, Double-Entry Fee Ledger (`BIGINT` paisa) with Payment Reconciliation & Tally Prime Export, LMS, Chunked `Bus::batch` 2,000-PDF Report Cards, Dynamic Certificates, and Consent-Aware Multi-Channel Portals.
- **Release 2 (Advanced School ERP):** Library, Transport/GPS, Hostel, HR/Payroll, Inventory, Analytics, and Optional AI Co-Pilot.
- **Release 3 (College & University ERP):** NEP 2020 / CBCS multi-disciplinary programmes, credits, semesters, SGPA/CGPA, backlogs, internships, and placements — built on Day-1 `subject_enrollments` and `AcademicUnit` compatibility rules.
- **Release 4 (Commercial & India Compliance Scale):** UDISE+/APAAR/ABC/AISHE/DigiLocker readiness, DPDP Act 2023 / Rules 2025 compliance governance, SaaS commercialization, messaging wallet, load verification, and production pilot launch.

---

## 2. Locked Technology Stack

| Layer | Locked Selection |
| :--- | :--- |
| **Backend** | Laravel 13 · PHP 8.3+ · MySQL 8.4 LTS · Redis |
| **Back-Office UI** | FilamentPHP v5 · Livewire v4 · Tailwind CSS v4.1+ |
| **Parent / Student / Mobile PWA** | Custom Livewire v4 · Tailwind CSS v4.1+ · Alpine.js |
| **Multi-Tenancy** | `stancl/tenancy` v3.x (`CentralControlDB` + Database-per-Institution `TenantDB`, multi-campus via `campus_id`) |
| **Queues & Batching** | Redis + `Bus::batch` (`queue:work` on Windows local dev; `Laravel Horizon` + `Supervisor` on Linux VPS) |
| **PDF Rendering** | Headless Chromium / Browsershot with bundled `Noto Sans Devanagari` UTF-8 fonts |
| **Storage & Quality Gates** | S3-compatible object storage (`tenants/{tenant_id}/...`) · PestPHP · Larastan (Level 6+) · Laravel Pint |

---

## 3. Non-Negotiable Architecture & Compliance Pillars

- **Strict Tenancy Separation:** `CentralConnection` vs. `TenantConnection` with zero `tenant_id` columns inside `TenantDB`, identical code paths across `TENANCY_MODE=saas|standalone`, and Resumable Tenant-wise Migration Runner (`erp:tenants:migrate`) respecting MySQL 8.4 DDL implicit commits.
- **Financial Immutability:** Append-only double-entry `LedgerEntry` storing all currency strictly as **`BIGINT` (paisa)**, zero `UPDATE`/`DELETE` on posted receipts, Maker-Checker reversals, webhook idempotency, and Financial `PeriodLock`.
- **Privacy by Design:** Zero raw 12-digit Aadhaar storage (APAAR ID / UDISE PEN + HMAC-SHA256 blind indexes), optional/purpose-based/access-restricted demographics (`social_category`, `bpl_status`, `blood_group`), PII-scrubbed logs, and DPDP Act 2023 / Rules 2025 role separation (`Institution` = Data Fiduciary; `ERP Provider` = Data Processor).
- **Tamper-Evident Auditability:** SHA-256 hash-chained `AuditLog` covering Maker-Checker approvals, financial reversals, post-lock marks edits, and "View Full" PII reveals (`PiiRevealEvent`), backed by immutable S3/R2 snapshot exports.

---

## 4. Documentation Index

### Governance & Stage 0–1 Product Blueprint
| Document | Purpose | Stage |
| :--- | :--- | :---: |
| [`AGENTS.md`](./AGENTS.md) | Mandatory engineering rules, phase lock & 7-step execution protocol | Governance |
| [`docs/00-product-vision.md`](./docs/00-product-vision.md) | Product vision, personas, MVP boundaries, deployment parity & 2,000-student SLAs | Stage 0 |
| [`docs/00-glossary-and-conventions.md`](./docs/00-glossary-and-conventions.md) | Canonical domain terminology, DB/PSR-4/API naming rules | Stage 0 |
| [`docs/01-master-prd.md`](./docs/01-master-prd.md) | Platform functional/NFRs, Maker-Checker, audit, messaging fallback & DPDP governance | Stage 1 |
| [`docs/02-school-prd.md`](./docs/02-school-prd.md) | Complete School ERP MVP requirements, 8 mandatory exception workflows & field privacy | Stage 1 |
| [`docs/03-college-prd.md`](./docs/03-college-prd.md) | Day-1 College Schema Compatibility Rules (full College PRD deferred to Stage 14) | Stage 1 |
| [`docs/04-module-hierarchy.md`](./docs/04-module-hierarchy.md) | 15-module PSR-4 ownership boundaries, Service/Action contracts & Laravel Events | Stage 1 |
| [`docs/05-role-permission-matrix.md`](./docs/05-role-permission-matrix.md) | Central vs. Tenant RBAC matrix, Maker-Checker rules & "View Full" PII reveal controls | Stage 1 |

### Stage 2 System Architecture, Schema, Security & API Blueprint
| Document | Purpose | Stage |
| :--- | :--- | :---: |
| [`docs/06-system-architecture.md`](./docs/06-system-architecture.md) | System topology, PSR-4 modular monolith layout, sync vs. async contracts & batch scaling | Stage 2 |
| [`docs/07-database-erd.md`](./docs/07-database-erd.md) | Complete Central & Tenant MySQL 8.4 LTS schemas, Mermaid ERDs, indexes & `BIGINT` paisa locks | Stage 2 |
| [`docs/08-tenant-architecture.md`](./docs/08-tenant-architecture.md) | `stancl/tenancy` v3.x lifecycle, `saas`/`standalone` parity, 4-surface isolation & Resumable Migration Runner | Stage 2 |
| [`docs/09-security-architecture.md`](./docs/09-security-architecture.md) | Dual-guard auth, AES-256 + HMAC-SHA256 blind indexes, PII-scrubbed logs, hash-chain audit & DPDP controls | Stage 2 |
| [`docs/10-api-documentation.md`](./docs/10-api-documentation.md) | REST `/api/v1` contracts, `/api/health`, Offline Attendance Sync, PWA feeds & Payment/Messaging webhooks | Stage 2 |

### Stage 3 UI/UX, Quality Gates & Deployment Blueprint
| Document | Purpose | Stage |
| :--- | :--- | :---: |
| [`docs/11-ui-ux-guidelines.md`](./docs/11-ui-ux-guidelines.md) | FilamentPHP v5 multi-panel layout, Custom PWA flows, PII masking, Hindi/PDF design & screen inventory | Stage 3 |
| [`docs/12-testing-strategy.md`](./docs/12-testing-strategy.md) | PestPHP/Larastan/Pint gates, CI pipeline, 4-surface tenant isolation, red-team suite, load SLAs & `TenantDemoSeeder` | Stage 3 |
| [`docs/13-deployment-guide.md`](./docs/13-deployment-guide.md) | Windows 11 local setup, Linux KVM VPS architecture, DB privilege separation, Chromium PDFs & DR drills | Stage 3 |

### Architecture Decision Records (ADRs)
| ADR | Binding Architectural Decision | Status |
| :--- | :--- | :---: |
| [`docs/adr/001-modular-monolith-and-filament.md`](./docs/adr/001-modular-monolith-and-filament.md) | Pure PSR-4 `app/Modules/` monolith + thin FilamentPHP v5 & custom Livewire v4 PWA | Accepted |
| [`docs/adr/002-db-per-tenant-and-standalone-mode.md`](./docs/adr/002-db-per-tenant-and-standalone-mode.md) | Database-per-Institution (`stancl/tenancy` v3.x), `campus_id`, `saas`/`standalone` parity & Resumable Migrations | Accepted |
| [`docs/adr/003-double-entry-ledger-and-reconciliation.md`](./docs/adr/003-double-entry-ledger-and-reconciliation.md) | Immutable double-entry ledger (`BIGINT` paisa canonical currency), Maker-Checker reversals & Reconciliation engine | Accepted |
| [`docs/adr/004-dpdp-privacy-and-zero-aadhaar-storage.md`](./docs/adr/004-dpdp-privacy-and-zero-aadhaar-storage.md) | Zero raw Aadhaar, encrypted + HMAC-SHA256 blind indexes, optional demographics & DPDP 2023/2025 role separation | Accepted |

### Roadmaps
| Document | Purpose | Status |
| :--- | :--- | :---: |
| [`docs/14-development-roadmap-v1.2.md`](./docs/14-development-roadmap-v1.2.md) | Active locked 19-stage development roadmap (`3 / 19` complete) | Active Baseline |
| [`docs/14-development-roadmap-v1.1.md`](./docs/14-development-roadmap-v1.1.md) | Superseded historical roadmap baseline (read-only) | Archive |

---

## 5. Current Project Status

* **Phase Lock:** **Docs-Only (Stage 3 — Final Pre-Coding Blueprint Gate)**. Application code, Laravel installation, migrations, and deployment scripts remain strictly locked until Stage 4 approval.
* **Next Milestone:** Review and approve Stage 3 deliverables (`docs/11-*`, `docs/12-*`, `docs/13-*`), then proceed to **Stage 4 — Project Foundation & Development Environment**.
