# Indian Education ERP

**Commercial-Grade, Audit-Ready, Tamper-Evident SaaS & Standalone ERP for Indian Schools and Colleges**

* **Active Milestone:** Stage 0 + Stage 1 — Master Product Blueprint *(Docs-Only; pending final human approval before Stage 2 Architecture & ERD)*
* **Active Roadmap Baseline:** [`docs/14-development-roadmap-v1.2.md`](./docs/14-development-roadmap-v1.2.md) *(Historical v1.1 preserved read-only)*
* **Engineering Governance:** [`AGENTS.md`](./AGENTS.md)

---

## 1. Platform Overview

**Indian Education ERP** unifies institutional operations on a single modular-monolith codebase (`app/Modules/`) deployable seamlessly in two modes via `TENANCY_MODE=saas|standalone`:
- **Release 1 (School ERP MVP):** Configurable `AcademicSession` calendars, Board-flexible grading, Admissions & Scholar Register, 2,000-row Dry-Run Excel Importer, Timetable & Configurable Substitute Teacher Allocator, Resilient Offline Attendance PWA, Double-Entry Fee Ledger with Payment Reconciliation & Tally Prime Export, LMS, Chunked `Bus::batch` 2,000-PDF Report Cards, Dynamic Certificates, and Consent-Aware Multi-Channel Portals.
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
| **Storage & Quality Gates** | S3-compatible object storage (`tenants/{tenant_id}/...`) · PestPHP · Larastan (Level 6+) · Laravel Pint |

---

## 3. Non-Negotiable Architecture & Compliance Pillars

- **Strict Tenancy Separation:** `CentralConnection` vs. `TenantConnection` with zero `tenant_id` columns inside `TenantDB`.
- **Financial Immutability:** Append-only double-entry `LedgerEntry` (`BIGINT` paisa / `DECIMAL(12,2)`), zero `UPDATE`/`DELETE` on posted receipts, Maker-Checker reversals, and Financial `PeriodLock`.
- **Privacy by Design:** Zero raw 12-digit Aadhaar storage (APAAR ID + HMAC-SHA256 blind indexes), optional/purpose-based/access-restricted demographics (`social_category`, `bpl_status`, `blood_group`), zero PII in logs, and DPDP Act 2023 / Rules 2025 role separation (`Institution` = Data Fiduciary; `ERP Provider` = Data Processor).
- **Tamper-Evident Auditability:** SHA-256 hash-chained `AuditLog` covering Maker-Checker approvals, financial reversals, post-lock marks edits, and "View Full" PII reveals (`PiiRevealEvent`).

---

## 4. Documentation Index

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
| [`docs/14-development-roadmap-v1.2.md`](./docs/14-development-roadmap-v1.2.md) | Active locked 19-stage development roadmap (Stages 0–18) | Baseline |
| [`docs/14-development-roadmap-v1.1.md`](./docs/14-development-roadmap-v1.1.md) | Superseded historical roadmap baseline (read-only) | Archive |

---

## 5. Current Project Status

* **Phase Lock:** **Docs-Only (Stage 0 + Stage 1)**. Application code, Laravel installation, migrations, and deployment scripts remain strictly locked until Stage 4 approval.
* **Next Milestone:** Review and approve Stage 0 + Stage 1 deliverables, then proceed to **Stage 2 — System Architecture, Database ERD, Ledger & Security Design (`docs/06-*` through `docs/10-*` + `docs/adr/*`)**.
