# Product Vision, Scope & Capacity SLAs

**Document Status:** Stage 0 — Active Specification  
**Active Roadmap Baseline:** `docs/14-development-roadmap-v1.2.md`  
**Target Pilot Scale:** 2,000 enrolled students per `Institution`

---

## 1. Product Vision & Problem Statement

**Indian Education ERP** is a commercial-grade, audit-ready, tamper-evident, and privacy-governed institutional operating system purpose-built for Indian educational institutions — beginning with K–12 schools (**Release 1 MVP**) and expanding seamlessly to colleges and universities (**Release 3**) from one unified codebase.

### Challenges Solved for Indian Institutions
1. **Financial Leakage & Audit Fragility:** Replaces mutable receipt tables and spreadsheet reconciliations with an append-only double-entry ledger, Maker-Checker reversal controls, UPI/gateway reconciliation exception handling, and 1-click Tally Prime export.
2. **Connectivity Gaps During Morning Roll Call:** Solves classroom Wi-Fi/cellular dropouts via an offline-first Attendance PWA using minimal IndexedDB caching, idempotent `client_sync_id` retries, and deterministic Server-Wins conflict handling.
3. **Rigid Board & Session Assumptions:** Replaces hardcoded April–March calendars and fixed CBSE grading with configurable `AcademicSession` dates, board-agnostic `GradingScale` formulas, and configurable substitute teacher allocation rules.
4. **Compliance & Privacy Exposure:** Eliminates raw 12-digit Aadhaar storage from Day 1, enforces encrypted + blind-indexed APAAR ID / UDISE PEN tracking, segregates optional sensitive demographics, and embeds DPDP Act 2023 / DPDP Rules 2025 governance readiness.
5. **Dual Market Fit (SaaS + Dedicated On-Premise/VPS):** Serves multi-school SaaS subscribers and single-institution standalone deployments from the exact same tenant-aware architecture via `TENANCY_MODE=saas|standalone`.

---

## 2. Target Institutions & Market Segments

### Release 1 Target (K–12 School ERP MVP)
- **Single-Campus Private & Trust Schools:** 300 to 3,000+ students affiliated with **CBSE**, **ICSE/ISC**, or **State Boards**.
- **Multi-Campus School Groups (`Organisation` with multiple `Campus` wings):** Primary, Secondary, and Senior Secondary wings operating within one institutional `TenantDB` scoped by `campus_id`.
- **Standalone / Dedicated Installations:** Large legacy institutions requiring dedicated single-institution database and server isolation (`TENANCY_MODE=standalone`).

### Future Release Target (Release 3 — Stage 14)
- **Higher Education Colleges & Autonomous Institutes:** NEP 2020 / CBCS multi-disciplinary degree programmes, semester/credit tracking, SGPA/CGPA computation, backlog handling, and AISHE/ABC readiness — enabled by Day-1 `subject_enrollments`, `AcademicUnit`, and `Term` schema compatibility.

---

## 3. User Personas

| Role (Canonical) | Environment | Primary Responsibilities & Pain Points Solved |
| :--- | :--- | :--- |
| **`Super Admin`** | Central Control Panel (`CentralControlDB`) | Provisions tenants, manages SaaS plans/feature flags, allocates Stage 12 message credit caps, runs resumable tenant migrations, monitors health without touching unmasked student PII. |
| **`Organisation Admin`** | Tenant Back-Office (`TenantDB`) | Oversees multi-campus institutions under a trust/society, monitors consolidated finance/academics, acts as final Checker for high-value escalations. |
| **`School Admin`** | Tenant Back-Office (`TenantDB`) | Manages admissions, Scholar Register (`ScholarRegisterNumber`), dry-run bulk imports, `AcademicSession` setup, certificates, and session rollover. |
| **`Principal`** | Tenant Back-Office (`TenantDB`) | Approves critical Maker-Checker requests (fee concessions/reversals, post-lock marks edits, TC issuance), oversees teacher substitutions and attendance/result analytics. |
| **`Vice Principal / Academic Coordinator`** | Tenant Back-Office (`TenantDB`) | Configures timetables, runs the Substitute Teacher Allocator on leave mornings, verifies marks, monitors syllabus/homework progress. |
| **`Accountant`** | Tenant Back-Office (`TenantDB`) | Manages `FeeStructure`, counter receipts, UPI/virtual-account reconciliation, `ReconciliationException` resolution, daily cash counter closing, and Tally Prime exports. |
| **`Class Teacher`** | Back-Office + Offline PWA | Marks daily attendance (online/offline), reviews student homework, verifies `MarkEntry` sheets, initiates post-lock corrections, manages section circulars. |
| **`Subject Teacher`** | Back-Office + Offline PWA | Marks period-wise attendance, publishes `HomeworkAssignment`, enters subject marks, accepts substitution duties. |
| **`Parent / Guardian`** | Mobile-First Custom PWA | Views child/multi-child attendance, homework, report cards, circulars; completes single-checkout sibling fee payments; manages DPDP `ConsentRecord` preferences. |
| **`Student`** | Mobile-First Custom PWA | Views timetable, attendance summary, homework, study materials, exam schedule, and published report cards. |

---

## 4. MVP vs. Future Release Boundaries

| Capability Area | Release 0 (Stages 0–5) | Release 1 MVP (Stages 6–12) | Release 2 (Stage 13) | Release 3 (Stage 14) | Release 4 (Stages 15–18) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Docs, Architecture, Design System, CI & Resumable Migrations** | Core | — | — | — | — |
| **Multi-Tenancy (`saas`/`standalone`), RBAC, Maker-Checker, SHA-256 Audit** | Core | — | — | — | — |
| **Configurable Sessions, Boards, Classes, Sections, `SubjectEnrollment`** | — | Core | — | Extended | — |
| **Admissions, SR Register, Dry-Run Importer, Dynamic Certificates, Rollover** | — | Core | — | Extended | — |
| **Timetable, Substitute Allocator, Offline-First Attendance PWA** | — | Core | — | Extended | — |
| **Double-Entry Fee Ledger, Sibling Checkout, UPI Recon, Tally Export** | — | Core | — | Extended | — |
| **Homework & Tenant-Isolated LMS** | — | Core | — | Extended | — |
| **Configurable Grading Engine & `Bus::batch` Report Cards** | — | Core | — | Extended | — |
| **Consent-Aware Messaging (`Push->WA->SMS`) + Stage 12 Credit Cap + PWA** | — | Core | — | — | Upgraded (Wallet) |
| **Library, Transport/GPS, Hostel, HR/Payroll, Inventory, Optional AI Co-Pilot** | — | — | Core | — | — |
| **College/University ERP (NEP/CBCS, Credits, SGPA/CGPA, Backlogs)** | Schema Ready | Schema Ready | — | Core | — |
| **UDISE+/APAAR/ABC/AISHE/DigiLocker, DPDP 2027 Governance, SaaS Billing, Load & Pilot** | — | Privacy Ready | — | — | Core |

---

## 5. Deployment Overview (`TENANCY_MODE=saas|standalone`)

Both deployment models execute **100% identical application code** controlled via `.env`:

1. **`TENANCY_MODE=saas` (Multi-Tenant Cloud SaaS):**
   - `CentralControlDB` routes incoming subdomains/custom domains via `stancl/tenancy` v3.x to each institution's isolated MySQL 8.4 `TenantDB`.
   - `CentralControlDB` handles tenant provisioning, subscriptions, feature flags, and Stage 12/16 messaging credits.
   - Multi-campus schools under one `Institution` share that institution's `TenantDB` with strict `campus_id` scoping.
   - Redis caches, `Bus::batch` queue payloads, and S3 object paths (`tenants/{tenant_id}/...`) remain strictly tenant-isolated.

2. **`TENANCY_MODE=standalone` (Dedicated Single-Institution Installation):**
   - Runs on an institution's dedicated Linux VPS or local data center using the exact same tenant-aware middleware, `TenantConnection`, and `TenantDB` schema without maintaining any separate code branch or fork.
   - Central features (multi-tenant marketplace billing) are cleanly disabled via configuration while retaining full audit logs, Maker-Checker, S3/local storage isolation, and resumable migration tooling.

---

## 6. Capacity & Performance SLAs (2,000-Student Pilot Baseline)

A 2,000-student institution does not generate 2,000 simultaneous requests every second, but it produces sharp morning, billing-due-date, and result-day spikes. All Stage 17 concurrency and load verification tests MUST pass against these locked SLAs on a baseline Linux VPS (2 vCPU / 4–8 GB RAM baseline for a single-tenant or pilot node, scaling horizontally via Horizon queue workers):

| Workload Metric | Locked Target SLA | Architectural Mechanism & Verification Standard |
| :--- | :--- | :--- |
| **Normal Daily Concurrent Users** | **150 active concurrent sessions** (teachers, admins, accountants, and active portal users) | p95 UI/API response time $\le 300\text{ ms}$; zero PHP-FPM or MySQL connection pool exhaustion. |
| **Result-Day Peak Concurrent Users** | **800 concurrent active sessions** (~**50–80 sustained requests/sec**) | p95 read response $\le 500\text{ ms}$ via Redis-cached published result payloads and direct pre-signed S3 report card PDF downloads (zero PHP streaming bottleneck). |
| **Peak Attendance Submissions / Min** | **$\ge 120$ class/period batch submissions/minute sustained** (burst up to **$200/\text{min}$**) | Covers ~60–70 sections marking morning roll call simultaneously + offline PWA reconnection bursts; idempotent `client_sync_id` checks under indexed MySQL lookup. |
| **Concurrent Fee Checkouts & Webhooks** | **$\ge 50$ concurrent checkout initiations + gateway webhook callbacks/minute** | Checkout initiation p95 $\le 800\text{ ms}$; webhook verification & idempotent ledger posting p95 $\le 300\text{ ms}$; zero duplicate `FeeReceipt` or ledger lock failures. |
| **2,000-Row Excel Import Time** | **$\le 15\text{ seconds}$** for dry-run validation; **$\le 45\text{ seconds}$** end-to-end validated commit | Formula-injection sanitization + streamed/chunked reads (`Bus::batch` or chunked DB insert) with row-level error reporting prior to commit. |
| **2,000-PDF Batch Report Card Generation** | **$\le 10\text{ minutes}$** on a **2-vCPU baseline VPS** (scaling linearly with additional queue workers) | Chunked `Bus::batch` queue execution supporting Unicode/Hindi Devanagari font rendering, live progress percentage, automatic chunk retry, and S3 upload under `tenants/{tenant_id}/...`. |

### Additional Operational Targets
- **Offline Attendance Sync Recovery:** 100% preservation of unsynced IndexedDB batches across network loss and `401/419` session expiry; zero duplicate `AttendanceRecord` creation on repeated retry.
- **Database Migration Resilience:** Tenant-wise migration runner completes schema upgrades with per-tenant failure isolation and zero cross-tenant cascade failures.
- **Zero PII Leakage in Telemetry:** Application error logs, Horizon job payloads, and HTTP access logs contain 0 occurrences of raw Aadhaar, APAAR, PAN, bank accounts, guardian phones, or addresses.
