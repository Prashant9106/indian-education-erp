# Master Product Requirements Document (Platform PRD)

**Document Status:** Stage 1 — Active Specification  
**Scope:** Platform-wide functional, non-functional, tenancy, governance, communication, and DPDP compliance requirements across all releases  
**Canonical Terminology:** Strictly governed by [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Target Pilot Baseline:** 2,000 enrolled students per `Institution` (SLAs defined in [`docs/00-product-vision.md`](./00-product-vision.md))

---

## 1. Purpose & Architectural Context

This Master PRD establishes the cross-cutting platform capabilities required before and during Release 1 (School ERP MVP) and shared across Release 2 (Advanced School ERP), Release 3 (College & University ERP), and Release 4 (Commercial & India Compliance Scale). Detailed School ERP workflows live in [`docs/02-school-prd.md`](./02-school-prd.md); Day-1 College compatibility constraints live in [`docs/03-college-prd.md`](./03-college-prd.md).

---

## 2. Tenancy, Deployment Parity & Multi-Campus Requirements

### 2.1 Unified SaaS & Standalone Parity (`TENANCY_MODE=saas|standalone`)
- **FR-PLAT-01 (Single Codebase Parity):** The platform MUST execute identical business logic, security policies, audit logging, and database migrations in both `TENANCY_MODE=saas` and `TENANCY_MODE=standalone`. Forking codebases for standalone clients is strictly prohibited.
- **FR-PLAT-02 (Database-per-Institution Isolation):** Every `Institution` MUST map 1:1 to a dedicated MySQL 8.4 LTS `TenantDB` managed via `stancl/tenancy` v3.x. All tenant models MUST use `TenantConnection`; central models MUST use `CentralConnection`. Tenant tables MUST NEVER include a `tenant_id` column or single-DB `BelongsToTenant` scoping.
- **FR-PLAT-03 (Storage, Cache & Queue Isolation):**
  - Redis cache keys MUST be prefix-isolated per tenant via `CacheTenancyBootstrapper`.
  - Queued jobs and `Bus::batch` jobs MUST automatically serialize and restore tenant context before touching `TenantDB` or S3.
  - S3-compatible object paths MUST resolve under `tenants/{tenant_id}/...` via `FilesystemTenancyBootstrapper` and serve private files strictly via short-lived signed URLs.
- **FR-PLAT-04 (Resumable Tenant-Wise Migration Runner):** Schema migrations for `TenantDB` MUST execute one institution at a time with checkpoint persistence, per-tenant failure isolation (one institution failure never halts healthy tenants), resume-from-failure capability, and explicit tested `down()` migrations. No MySQL DDL migration may rely on `DB::transaction()` rollback.
- **FR-PLAT-05 (Module Feature Flags & Branding):** Each `Institution` MUST support central/tenant feature flags (enabling/disabling optional Release 2/3 modules or features) and custom institutional branding (logo, seal, certificate headers, domain).

### 2.2 Multi-Campus Governance Within an Institution
- **FR-CAMP-01 (Campus Scoping):** An `Institution` under an `Organisation` may operate one or multiple `Campus` units (e.g., Primary Wing, Senior Wing, City Campus) inside the same `TenantDB`. Operational tables (`enrollments`, `staff_allocations`, `timetable_slots`, `attendance_records`, `fee_structures`, `fee_invoices`, `exam_schedules`) MUST carry `campus_id`.
- **FR-CAMP-02 (Cross-Campus vs. Campus-Restricted Access):** `Organisation Admin` and designated institutional executives may view consolidated cross-campus dashboards and transfer students between `Campus` units cleanly within the same `TenantDB`. Campus-scoped `School Admin`, `Principal`, `Accountant`, and Teacher roles MUST only see data for their assigned `Campus`(es).
- **FR-CAMP-03 (Unique Identifiers Across Campuses):** `AdmissionNumber` and `ScholarRegisterNumber` uniqueness is enforced at the `Institution` (`TenantDB`) level (with optional campus prefix formatting) so inter-campus transfers within the same `Institution` never collide.

---

## 3. Maker-Checker Governance Model

High-risk financial, academic, and administrative mutations MUST NOT take immediate unilateral effect when governance rules require dual control.

### 3.1 Functional Requirements
- **FR-MC-01 (Reusable Approval Engine):** The `IdentityAccess` module MUST provide a domain-agnostic `ApprovalRequest` engine recording:
  - `request_type` (action identifier), `target_module`, `target_entity_type`, `target_entity_id`
  - `campus_id`, `maker_user_id`, `checker_user_id` (nullable until decided)
  - Structured `before_payload` and `proposed_payload` snapshots + `maker_reason`
  - Status state machine: `Pending -> Approved | Rejected | Cancelled | Expired`
- **FR-MC-02 (Strict Non-Self-Approval):** The system MUST enforce `maker_user_id !== checker_user_id` at both Policy and Service layers. Even a `Principal` or `Organisation Admin` cannot approve their own Maker request.
- **FR-MC-03 (Mandatory Maker-Checker Triggers in Release 1):**
  1. Fee concession, scholarship, or waiver (`ConcessionRequest`).
  2. Fee receipt reversal, credit note, or refund (`ReversalEntry`).
  3. Cheque bounce settlement reversal when manual adjustment/waiver of bounce penalty is requested.
  4. Manual `ReconciliationException` write-off or balance adjustment.
  5. Post-lock `MarkEntry` modification, grace marks, or re-evaluation score change (`MarkCorrectionRequest`).
  6. Post-finalization `AttendanceRecord` override after the daily/configurable edit window closes.
  7. `Certificate` cancellation or re-issuance (e.g., duplicate/corrected Transfer Certificate).
  8. `AcademicSession` rollover execution & `PeriodLock` unlock/re-open actions.
- **FR-MC-04 (Transactional Execution & Immutable Audit):** Approving an `ApprovalRequest` MUST execute the target module's registered action inside `DB::transaction()`, transition the request to `Approved`, emit notifications to the Maker, and record a SHA-256 hash-chained `AuditLog` entry.

---

## 4. Tamper-Evident Audit Logging & Security Controls

- **FR-AUD-01 (Append-Only Hash-Chained Ledger):** All sensitive events (approvals/rejections, fee reversals, concessions, marks locks/edits, role/permission changes, certificate issuances, period lock toggles, tenant migrations, and `PiiRevealEvent` records) MUST write to an append-only `audit_logs` table containing `previous_hash` and `row_hash = SHA256(previous_hash + canonical_payload)`.
- **FR-AUD-02 (Database & Export Tamper Protection):** Application DB roles MUST NOT hold `UPDATE` or `DELETE` grants on `audit_logs` (or `ledger_entries`). Periodic automated append-only audit log snapshots MUST export to external immutable S3/R2 storage (Object Lock / append-only prefix).
- **FR-AUD-03 (Integrity Verification Tooling):** `Super Admin` / `Organisation Admin` / `School Admin` MUST be able to trigger an integrity chain verification check that detects any broken hash link and raises a critical alert.
- **FR-AUD-04 (Mandatory Masked UI & "View Full" Reveal):** Sensitive fields (`apaar_id`, `pan_number`, bank account details, salary amounts, optional `social_category`, `bpl_status`, `blood_group`, and restricted guardian contacts) MUST render masked by default. Revealing full text MUST require role authorization and synchronously write a `PiiRevealEvent` to `AuditLog` before returning the plaintext value.
- **FR-AUD-05 (Zero PII in Application Logs):** Custom log processors/scrubbers MUST redact phone numbers, guardian emails, addresses, auth tokens, `apaar_id`, `pan_number`, and bank numbers from Laravel logs, exception stack traces, and Redis failed-job payloads.

---

## 5. Consent-Aware Communication Engine & Cost Guard

### 5.1 Multi-Channel Fallback Architecture (`CommunicationCalendar`)
- **FR-MSG-01 (Strict Escalation Sequence):** All non-critical and transactional institutional messages MUST follow the ordered fallback cascade:
  1. **Web/App Push Notification** (Primary; zero variable messaging cost)
  2. **Official WhatsApp Business Cloud API** (Secondary; triggered only when Push fails/unregistered/unread within escalation window or for high-priority alerts configured by policy)
  3. **TRAI DLT-Compliant SMS** (Tertiary; triggered only on verified WhatsApp non-delivery/unavailability and for statutory/OTP/emergency notices)
- **FR-MSG-02 (Smart Routing Preconditions):** Before escalating or dispatching on any channel, the routing engine MUST verify:
  1. **Recipient Consent:** Valid `ConsentRecord` in `parental_consents` for that channel and category (e.g., academic circulars vs. fee reminders; emergency alerts governed by institutional safety basis).
  2. **Real Delivery Status:** Accurate webhook/delivery callback tracking (`Queued -> Sent -> Delivered -> Read | Failed`), preventing blind multi-channel simultaneous blasts.
  3. **Approved Template Status:** Verified Meta WhatsApp template approval or registered TRAI DLT Template ID + Entity/Header ID.
  4. **Provider Availability & Circuit Breaker:** Active gateway health check before attempting dispatch.

### 5.2 Cost Guard Split: Stage 12 MVP Credit Cap vs. Stage 16 Commercial Wallet
To accelerate Release 1 time-to-pilot while preventing runaway WhatsApp/SMS bills:
- **Stage 12 MVP Cost Guard (`MessageCreditCounter`):**
  - Each `Institution` receives a platform-allocated `MessageCreditCounter` balance managed manually by `Super Admin` (e.g., pilot/trial credits or prepaid offline allotment).
  - Every billable WhatsApp or DLT SMS dispatch atomically decrements credits inside a safe counter check.
  - **Hard Sending Cap:** When billable credits reach `0`, billable WhatsApp/SMS dispatches halt automatically and log `HaltedDueToZeroCredits`, while free **Web/App Push Notifications** and in-app portal notices continue uninterrupted.
- **Stage 16 Commercial Messaging Wallet (`MessageWallet` — Deferred to Release 4):**
  - Self-serve payment gateway credit top-ups by `Organisation Admin` / `School Admin`.
  - Automated GST tax invoicing, detailed per-channel rate cards, consumption ledger statements, and configurable low-balance auto-alerts.

---

## 6. Non-Functional Requirements (NFRs)

### 6.1 Performance & Capacity SLAs (2,000-Student Pilot Baseline)
All Release 1 modules MUST meet the Stage 0 SLAs locked in [`docs/00-product-vision.md`](./00-product-vision.md):
- **NFR-PERF-01:** Normal daily concurrency: **150 active concurrent sessions** at p95 latency $\le 300\text{ ms}$.
- **NFR-PERF-02:** Result-day peak concurrency: **800 concurrent active sessions (~50–80 sustained requests/sec via Redis caching and direct S3 signed report-card downloads)** at p95 read latency $\le 500\text{ ms}$.
- **NFR-PERF-03:** Attendance ingestion: **$\ge 120$ submissions/minute sustained** (burst **$200/\text{min}$**).
- **NFR-PERF-04:** Fee checkout & webhook concurrency: **$\ge 50$ concurrent checkouts + webhooks/minute** with zero duplicate ledger writes.
- **NFR-PERF-05:** 2,000-row Excel import: **$\le 15\text{ s}$** dry-run validation; **$\le 45\text{ s}$** validated commit.
- **NFR-PERF-06:** 2,000-PDF batch report card generation: **$\le 10\text{ minutes}$** on a **2-vCPU baseline VPS** (scaling linearly with additional queue workers), supporting Unicode/Hindi Devanagari fonts via chunked `Bus::batch` jobs.

### 6.2 Reliability, Portability & Observability
- **NFR-REL-01 (Backup & Recovery):** Automated encrypted daily database snapshots + continuous append-only audit backups; pre-launch **Backup & Disaster Recovery Drill** mandatory before pilot go-live (RPO $\le 24\text{ h}$ pilot baseline / configurable hourly binlog for production; RTO $\le 2\text{ hours}$).
- **NFR-REL-02 (Health Monitoring):** `/health` endpoint checks MySQL `CentralControlDB`, Redis connectivity, queue worker heartbeat, and storage reachability without exposing tenant secrets or PII.
- **NFR-I18N-01 (Localization):** Full English and Hindi (`en` / `hi`) UI localization, Unicode Devanagari support in PDFs/certificates, and `Asia/Kolkata` (`IST`) presentation formatting.
- **NFR-ENV-01 (Cross-OS Parity):** Local development supports Windows 11 (`php artisan queue:work`, WSL2/Docker Redis, MySQL 8.4 LTS); production deploys on Linux VPS (`Nginx`, PHP 8.3+ FPM, `Supervisor` + `Laravel Horizon`).

---

## 7. Privacy, Data Minimization & DPDP Act 2023 / Rules 2025 Governance

### 7.1 Zero Raw Aadhaar & Blind-Indexed Encryption
- **NFR-PRIV-01 (Zero Raw Aadhaar Rule):** The database, forms, imports, and APIs MUST NEVER accept, process, or store raw 12-digit Aadhaar numbers. Student and staff statutory identity relies strictly on **APAAR ID** (Automated Permanent Academic Account Registry), **UDISE PEN** (Permanent Education Number), and boolean/metadata verification flags (e.g., `apaar_verified_at`).
- **NFR-PRIV-02 (Field-Level Encryption + HMAC-SHA256 Blind Indexing):** Sensitive PII (`apaar_id`, `pan_number`, `bank_account_number`, salary components) MUST use Laravel `encrypted` casts. Where searching or uniqueness checks are required (e.g., duplicate APAAR ID detection), store a deterministic HMAC-SHA256 digest in `*_hash` (`apaar_id_hash`).

### 7.2 Optional, Purpose-Based & Access-Restricted Demographics
- **NFR-PRIV-03:** `social_category` (e.g., General/SC/ST/OBC/EWS), `bpl_status` (Below Poverty Line indicator), and `blood_group` MUST be strictly:
  1. **Optional** during enquiry, admission, and Excel import (never block enrollment if omitted).
  2. **Purpose-based** (collected solely when opted in for statutory scholarship/RTE/UDISE+ reporting or medical emergency readiness, with documented `ConsentRecord`).
  3. **Access-restricted** (hidden from general teachers/accountants; masked in UI; full access restricted per [`docs/05-role-permission-matrix.md`](./05-role-permission-matrix.md) with `PiiRevealEvent` audit logging).

### 7.3 DPDP Act 2023 & DPDP Rules 2025 Compliance Architecture
- **Legal Role Separation (Mandatory in Contracts, Privacy Notices & Architecture):**
  - **Educational Institution = Data Fiduciary:** Determines the purpose and means of processing student, guardian, and staff personal data; handles Data Principal notices, verifiable parental consent, grievance officer contact, and statutory breach/erasure approvals.
  - **ERP Platform Provider = Data Processor:** Processes personal data strictly on documented instructions of the Institution under a formal **Data Processing Agreement (DPA)**, enforcing technical safeguards (encryption, tenant DB isolation, zero PII logging, breach telemetry).
- **Statutory Timeline Alignment:**
  - **13 November 2025:** DPDP Rules 2025 notified.
  - **13 November 2026:** **Consent Manager** statutory framework commenced — architecturally distinct from ordinary institutional/parental consent records (`parental_consents` tracks Institution-to-Guardian direct verifiable consents from Release 1; optional interoperable Consent Manager API hooks integrate in Stage 15).
  - **13 May 2027:** Core Data Fiduciary obligations take full legal effect (Section 9 verifiable parental consent for children under 18, clear itemized privacy notices, security safeguards, 72-hour CERT-In/Board breach notification readiness, Data Principal rights of access/correction/erasure/grievance redressal, and retention-based deletion).
- **Release 1 vs. Stage 15 Governance Split:**
  - **Release 1 (Day 1):** Zero raw Aadhaar, encrypted PII + blind indexes, `parental_consents` ledger, optional/masked demographics, SHA-256 audit logs, and role-restricted PII access.
  - **Stage 15 (Release 4):** Full Data Principal Rights self-service portal (access/correction/erasure requests with legal retention checks for statutory SR/financial ledgers), automated retention purge jobs, formal Data Fiduciary breach response SOPs, and **mandatory legal review prior to commercial production scale**.

---

## 8. Master Platform Acceptance Criteria

1. **Tenancy Isolation:** Automated cross-tenant PestPHP suite confirms 0 cross-institution reads/writes across DB, Redis cache, queued jobs, and S3 paths in both `saas` and `standalone` modes.
2. **Audit Integrity:** Modifying or deleting any row in `audit_logs` or `ledger_entries` is blocked at DB privilege level and immediately detected by the SHA-256 chain verifier.
3. **Maker-Checker Enforcement:** Self-approval fails with authorization error; every sensitive financial/academic correction requires two distinct authorized identities.
4. **Privacy Guardrails:** Schema scan confirms zero `aadhaar` columns; grep/test inspection confirms masked UI output, `PiiRevealEvent` capture on "View Full", and zero PII in application logs.
5. **Communication Cost Guard:** Halting billable WhatsApp/SMS at `MessageCreditCounter == 0` succeeds deterministically while free Push/portal circulars continue delivering.
6. **SLA Compliance:** Load tests in Stage 17 meet all 6 targets in Section 6.1 without error rates exceeding 0.1%.
