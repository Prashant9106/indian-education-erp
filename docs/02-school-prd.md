# School ERP Product Requirements Document (Release 1 MVP)

**Document Status:** Stage 1 — Active Specification  
**Scope:** End-to-End School ERP MVP covering Stages 6–12 (Release 1)  
**Canonical Terminology:** Strictly governed by [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Pilot SLA Targets:** [`docs/00-product-vision.md`](./00-product-vision.md) (2,000 students; Result Day 800 concurrent sessions ~50–80 req/s; 2,000 PDFs $\le 10\text{ min}$ on 2-vCPU baseline VPS)

---

## 1. Release 1 Functional Modules & Core Lifecycles

### 1.1 Configurable Academic Configuration (`Academics` — Stage 6)
- **FR-SCH-ACAD-01 (Configurable `AcademicSession` & `Term`):** Institutions MUST define custom `AcademicSession` start and end dates (supporting April–March, June–May, or institution-specific calendars) and subdivide each session into configurable `Term` records (Terms, Quarters, or Semesters). Hardcoding April start or March end is strictly forbidden.
- **FR-SCH-ACAD-02 (Multi-Board & Hierarchy Management):** Support affiliating `Board` profiles (CBSE, ICSE/ISC, State Boards, IB) per `Institution` or `AcademicUnit` (`Class`: Nursery–Class 12) and `Section` per `Campus`.
- **FR-SCH-ACAD-03 (Day-1 `SubjectEnrollment` Decoupling):** Assign core and elective `Subject` / `SubjectGroup` combinations via explicit `SubjectEnrollment` rows per `Enrollment` and `Term`, supporting Class 11–12 streams (PCM/PCB/Commerce/Arts) and additional/language electives while keeping Stage 14 NEP/CBCS compatibility intact.
- **FR-SCH-ACAD-04 (Promotion Rules & `PeriodLock`):** Configure minimum attendance thresholds, subject pass criteria, and separate Academic vs. Financial `PeriodLock` controls per `AcademicSession`/`Term`.

### 1.2 Admission-to-Result & Student Lifecycle (`AdmissionsStudents` — Stage 7)
- **FR-SCH-STU-01 (Admission Funnel & State Machine):** Enforce `spatie/laravel-model-states` transitions:
  `Enquiry -> Applied -> Verified -> Admitted -> Active -> Promoted | Transferred | Alumni` (plus terminal pre-admission `Rejected` / `Withdrawn` states).
- **FR-SCH-STU-02 (Unique Institutional Identifiers):** Upon transition to `Admitted`:
  - Generate unique `AdmissionNumber` inside `TenantDB`.
  - Issue/assign statutory `ScholarRegisterNumber` (immutable once locked; printable on SR reports & TCs).
  - Create active `Enrollment` for the target `AcademicSession`, `Campus`, `Class`, and `Section`, plus default `SubjectEnrollment` rows and initial `FeeInvoice` obligations atomically inside `DB::transaction()`.
- **FR-SCH-STU-03 (`Guardian` Multi-Child Linking):** Link one `Guardian` profile (father, mother, legal guardian) to multiple sibling `Student` profiles so parents manage all children under a single login and single sibling fee checkout.
- **FR-SCH-STU-04 (Secure Tenant-Isolated Document Vault):** Upload birth certificate, previous TC, marksheet, and photograph to `tenants/{tenant_id}/admissions/...` with MIME-type verification, file-size limits, and short-lived pre-signed download URLs.
- **FR-SCH-STU-05 (Secure Dry-Run 2,000-Row Excel Importer):**
  - Sanitize leading formula characters (`=`, `+`, `-`, `@`, `\t`, `\r`) against CSV/Excel formula injection.
  - Perform a full **Dry-Run Validation Pass** in $\le 15\text{ seconds}$ for 2,000 rows, returning exact row/column error reports (duplicate `AdmissionNumber`, invalid `apaar_id` checksum/format, missing `Campus`/`Class`, invalid date) without writing any database rows.
  - Commit validated batches in $\le 45\text{ seconds}$ end-to-end.
- **FR-SCH-STU-06 (Dynamic `Certificate` Engine):** Generate Transfer Certificate (TC), Bonafide Certificate, and Character Certificate from configurable bilingual/English HTML-to-PDF templates using safe placeholders (`{{student_name}}`, `{{dob_in_words}}`, `{{apaar_id}}`, `{{sr_number}}`, `{{admission_number}}`, `{{last_class}}`). TC issuance requires dues clearance verification via `FeesFinance` and records an `AuditLog` entry.

### 1.3 Staff & Teacher Lifecycle (`StaffFaculty` — Stage 7)
- **FR-SCH-STF-01:** Maintain `StaffMember` master records (`Campus` assignment, qualifications, joining date, designation, employment status, encrypted `pan_number` + `pan_number_hash`, encrypted `bank_account_number`).
- **FR-SCH-STF-02:** Manage `TeacherAllocation` assigning Class Teachers to `Section` records and Subject Teachers to `Section` + `Subject` combinations per `AcademicSession`.
- **FR-SCH-STF-03:** Offboarding / deactivation automatically blocks future `TimetableSlot` / `SubstitutionAssignment` allocation and revokes active portal/API sessions immediately.

### 1.4 Timetable & Configurable Substitute Teacher Allocator (`TimetableAttendance` — Stage 8)
- **FR-SCH-TT-01 (Clash-Free Timetable Builder):** Define `Campus`-specific bell schedules/shifts and weekly `TimetableSlot` grids with automated validation preventing double-booking of any `StaffMember`, `Section`, or shared room.
- **FR-SCH-TT-02 (Configurable Substitute Teacher Allocator):**
  - Institutions configure shift start times, morning leave-cutoff time (e.g., 7:30 AM default, fully configurable per shift/campus), maximum daily substitution load per teacher, and subject-affinity weighting.
  - When a `StaffMember` has approved/emergency leave for a date, the allocator surfaces affected `TimetableSlot` periods and ranks free teachers (checking zero period clash, daily load cap, subject/class familiarity).
  - `Vice Principal / Academic Coordinator` or `Principal` executes 1-click `SubstitutionAssignment`, triggering immediate Push/App (+ configured fallback) alerts to replacement teachers.

### 1.5 Daily/Period Attendance & Resilient Offline Attendance PWA (`TimetableAttendance` — Stage 8)
- **FR-SCH-ATT-01 (Daily & Period-Wise Attendance):** Support section-level daily roll call (by `Class Teacher`) and subject-level period attendance (by `Subject Teacher` against `SubjectEnrollment` roster), plus `StaffMember` attendance and leave applications.
- **FR-SCH-ATT-02 (Resilient Offline-First Attendance PWA):**
  - **Minimal Offline Payload:** IndexedDB caches ONLY `{student_id, roll_no, name}` per assigned `Section` / `Subject` roster. Guardian phone numbers, addresses, APAAR IDs, and demographics MUST NEVER be stored in IndexedDB or service-worker cache.
  - **Idempotent Sync (`client_sync_id`):** Every offline submission batch carries a client-generated UUID `client_sync_id` so network retries never create duplicate `AttendanceRecord` entries.
  - **Automatic Retry:** Exponential backoff queue automatically flushes pending batches when connectivity returns.
  - **Server-Wins Conflict Resolution:** If a `School Admin` / `Principal` / authorized web user has already finalized/locked attendance for that `(campus_id, section_id/subject_id, date, slot)` on the server, delayed offline edits are cleanly rejected with an explicit conflict status and surfaced in the teacher's **Failed Sync Drawer** for review.
  - **Session Expiry Guard (`401`/`419`):** If the teacher's authentication session expires while offline, the PWA intercepts `401`/`419` responses, prompts inline re-authentication, and **preserves all unsynced IndexedDB batches intact** for immediate retry post-login.
  - **Throughput:** Meets $\ge 120$ batch submissions/minute sustained ($200/\text{min}$ burst).
- **FR-SCH-ATT-03 (Post-Finalization Override & Absentee Alerts):** Modifying finalized attendance past the configurable edit window requires a Maker-Checker `ApprovalRequest`. Finalized/synced `Absent` records emit `AttendanceSubmitted`, triggering `Guardian` notifications via consent-aware fallback after the institution's configured grace period.

### 1.6 Double-Entry Fees, Reconciliation & Tally Export (`FeesFinance` — Stage 9)
- **FR-SCH-FIN-01 (Append-Only Double-Entry Ledger):**
  - Monetary columns strictly use `BIGINT` (`*_paisa`) or `DECIMAL(12,2)` — never `FLOAT` or `DOUBLE`.
  - Every `FeeInvoice`, `FeePayment`, `ConcessionRequest`, late fee, refund, and cheque bounce writes balanced Debit/Credit `LedgerEntry` rows inside `DB::transaction()`.
  - Posted `FeeReceipt` and `LedgerEntry` rows are **strictly immutable** (zero `UPDATE`/`DELETE`).
- **FR-SCH-FIN-02 (Indian Fee Workflows):**
  - Class-wise and `Campus`-wise `FeeStructure` with monthly, quarterly, term, or annual installments and optional transport/activity `FeeHead` items.
  - **Single-Checkout Multi-Child Sibling Payment:** A `Guardian` with multiple children in the `Institution` selects open `FeeInvoice` installments across all siblings in one shopping cart, pays once via UPI/Gateway/Virtual Account, and generates atomic child-linked `FeeReceipt` and `LedgerEntry` allocations.
  - **Student-Specific UPI QR / Virtual Accounts:** Sandbox-first virtual account / dynamic UPI QR generation mapped deterministically to `Student` / `FeeInvoice` so incoming bank transfers auto-reconcile.
- **FR-SCH-FIN-03 (Payment Reconciliation & Exception Resolution Engine):**
  - Verify gateway webhook HMAC signatures and enforce unique webhook/payment idempotency keys.
  - Track lifecycle states: `Initiated -> Pending -> Captured | Failed | TimedOut | Abandoned | Bounced`.
  - Run scheduled gateway status polling jobs for `Pending`/`TimedOut` payments.
  - Detect duplicate payments, over-payments, and orphaned gateway credits, logging every mismatch into the **Reconciliation Exception Report** (`ReconciliationException`) for tracked resolution.
- **FR-SCH-FIN-04 (Counter Closing, Tally Export & Financial Period Lock):**
  - Daily Cash / UPI / Cheque Counter Closing Report reconciled by `Accountant` and signed off per shift/day.
  - **1-Click Tally Prime XML / Excel Export:** Maps `FeeHead` and payment modes (Cash, Bank/UPI Ledger) to institution-configured Tally ledger names with balanced vouchers.
  - **Financial `PeriodLock`:** Prevents posting backdated invoices, receipts, or reversals into closed financial years/sessions without an explicit Maker-Checker unlocked adjustment entry.

### 1.7 Homework & Learning Management (`LearningManagement` — Stage 10)
- **FR-SCH-LMS-01:** Teachers publish `HomeworkAssignment` items and study materials targeting a `Section` or `SubjectEnrollment` cohort with due dates and optional attachments stored under `tenants/{tenant_id}/lms/...` (strict MIME allowlist & size cap; served via short-lived signed S3 URLs).
- **FR-SCH-LMS-02:** Students/Guardians submit `HomeworkSubmission` responses/files; teachers mark completion, score optional formative remarks, and export completion summaries.

### 1.8 Configurable Examinations & Batch Report Cards (`ExaminationsResults` — Stage 11)
- **FR-SCH-EXM-01 (Configurable Board `GradingScale` Engine):** Institutions configure grading formulas, co-scholastic scales, best-of-N rules, Term weightages (e.g., CBSE Term 1 + Term 2 weighting, ICSE internal/external splits, State Board percentages) via data-driven rules — zero hardcoded board grading formulas.
- **FR-SCH-EXM-02 (Marks Entry & Lock Workflow):** `Subject Teacher` enters `MarkEntry` rows (present/absent/medical exemptions supported) -> `Class Teacher` / `Vice Principal / Academic Coordinator` verifies -> Lock by `AcademicSession` / `ExamSchedule`.
- **FR-SCH-EXM-03 (Chunked `Bus::batch` 2,000-PDF Engine):**
  - Generates 2,000+ Unicode/Hindi-capable PDF report cards asynchronously in $\le 10\text{ minutes}$ on a 2-vCPU baseline VPS (scaling linearly with additional workers).
  - Provides live progress indicator, isolates failed chunks for retry, stores PDFs in tenant-isolated S3 paths, and serves Result-Day downloads directly via Redis-cached metadata + short-lived S3 signed URLs to sustain **800 concurrent sessions (~50–80 sustained req/s)**.

### 1.9 Consent-Aware Communication, Calendar & PWA Portals (`CommunicationCalendar` — Stage 12)
- **FR-SCH-COM-01:** School calendar (holidays, PTM slots, events, exam schedules) and bilingual English/Hindi `Circular` publishing with audience filtering (`Campus`, `Class`, `Section`, Staff).
- **FR-SCH-COM-02:** Consent-aware `Push -> WhatsApp -> DLT SMS` cascade respecting `parental_consents`, verified delivery callbacks, approved templates, and Stage 12 `MessageCreditCounter` hard cap (zero stops billable channels; Push/Portal stay active).
- **FR-SCH-COM-03:** Dedicated mobile-first Livewire v4 + Tailwind + Alpine.js PWA portals for **Parent / Guardian**, **Student**, and **Teacher Attendance**.

---

## 2. Mandatory Exception Workflows (Release 1 Acceptance Baseline)

Every workflow below MUST be implemented with full audit traceability and automated PestPHP test coverage in Release 1:

### Exception 1 — Mid-Session Admission (Pro-Rata Fee Calculation)
- **Trigger:** Student admitted after the `AcademicSession` start date (e.g., August 10 in an April–March session).
- **Workflow:**
  1. `School Admin` transitions `AdmissionApplication` to `Admitted` with `effective_joining_date`.
  2. `Academics` creates `Enrollment` and `SubjectEnrollment` rows from `effective_joining_date`.
  3. `FeesFinance` evaluates `FeeStructure` rules: one-time fees (Admission Fee) charge 100%; recurring monthly/quarterly/annual tuition or transport fees compute pro-rata obligations starting from the configured joining month/billing slab (past elapsed installments are excluded or waived automatically per rule without requiring manual credit notes).
  4. Initial `FeeInvoice` + `LedgerEntry` Debit rows commit atomically inside `DB::transaction()`.
- **Acceptance Criteria:** Student ledger reflects exact pro-rata installment balance; prior closed months show ₹0 demand; attendance tracking starts from `effective_joining_date` (no false past absences).

### Exception 2 — Mid-Session Transfer Certificate (TC) / Dropout (Dues Clearance & Refund)
- **Trigger:** `Guardian` submits withdrawal request or student drops out mid-session.
- **Workflow:**
  1. `School Admin` initiates TC / Withdrawal workflow (`ExitReason`: `Transfer`, `Dropout`, `Expelled`).
  2. `AdmissionsStudents` calls `FeesFinance::DuesClearanceQueryInterface`:
     - Unbilled future installments (after `effective_exit_date` / notice-period rule) are voided via a `ReversalEntry` / Credit adjustment on open unpaid demands.
     - If unpaid arrears remain $> 0$, TC issuance is blocked until payment is captured OR a Maker-Checker `ConcessionRequest` (bad-debt/dropout write-off) clears the balance.
     - If refundable security deposit or overpaid advance exists ($< 0$ net receivable), `Accountant` initiates a Maker-Checker `ReversalEntry` / Refund Payout (`Cheque`/`BankTransfer`), settling the student ledger to `0.00`.
  3. Once net ledger balance equals `0.00`, `Principal` approves TC generation via dynamic `Certificate` engine; `Enrollment` and `Student` transition to `Transferred`; `ScholarRegisterNumber` records exit date & TC number; `AuditLog` records issuance.
- **Acceptance Criteria:** Impossible to issue an active TC with uncleared unapproved fee dues; post-TC `Student` cannot be marked present or billed future installments.

### Exception 3 — Payment Gateway / UPI Timeout, Webhook Replay & Duplicate / Over-Payment
- **Trigger:** Parent completes or abandons UPI/gateway checkout; network drops before redirect, gateway retries webhook multiple times, or guardian accidentally pays twice (e.g., UPI + Virtual Account).
- **Workflow:**
  1. **Idempotency Guard:** Every checkout generates a unique `idempotency_key`; duplicate webhook payloads carrying an already-settled `gateway_payment_id` return HTTP `200 OK` no-op without creating a second `FeeReceipt` or `LedgerEntry`.
  2. **Timeout / Pending Polling:** Payments stuck in `Pending` / `TimedOut` for $> 5\text{ minutes}$ are queried by a scheduled Reconciliation Polling Job against the gateway's authoritative status API; if `Captured`, `FeeReceipt` + Credit `LedgerEntry` post cleanly; if `Failed`/`Expired`, `FeePayment` transitions to `Failed` and invoices remain open.
  3. **Duplicate / Over-Payment Handling:** If two distinct gateway transactions settle the same `FeeInvoice`, the first settles the invoice; the excess amount posts as **Unallocated Student Advance Credit** (`LedgerEntry` Credit) AND automatically logs a **`ReconciliationException`** (`DuplicateOrOverpayment`) alerting the `Accountant`. `Accountant` may apply the credit to future installments or initiate a Maker-Checker Refund.
- **Acceptance Criteria:** Replaying a captured webhook 10 times creates exactly 1 `FeeReceipt`; timed-out payments auto-reconcile within the polling interval; zero silent money loss.

### Exception 4 — Cheque Bounce
- **Trigger:** Bank returns a deposited fee cheque unpaid (`InsufficientFunds`, `SignatureMismatch`, etc.).
- **Workflow:**
  1. `Accountant` marks the `FeePayment` as `Bounced` with bank return date, reason, and reference.
  2. System submits/executes a Maker-Checker verified reversal (`ReversalEntry` if already provisionally receipted) posting a compensating Debit reversing the cleared credit, reopening the original `FeeInvoice`(s) as unpaid, and optionally posting a configurable Cheque Bounce Penalty `FeeInvoice` (`Debit`).
  3. `ChequeBounced` event alerts the `Guardian` via `CommunicationCalendar` and flags repeat-cheque restriction if configured.
- **Acceptance Criteria:** Original `FeeReceipt` remains in DB marked `ReversedByChequeBounce` (never deleted); student payable balance accurately restores principal + bounce penalty.

### Exception 5 — Maker-Checker Fee Receipt Reversal / Credit Note
- **Trigger:** Wrong `FeeHead` credited, wrong `Student` selected at cash counter, or partial concession/refund approved post-payment.
- **Workflow:**
  1. `Accountant` (Maker) creates an `ApprovalRequest` specifying target `FeeReceipt`, reversal reason, and full vs. partial `CreditNote` payload. (System rejects any attempt to `UPDATE`/`DELETE` the receipt).
  2. `Principal` or `Organisation Admin` (Checker, strictly `!== Maker`) reviews before/after impact and approves.
  3. Inside `DB::transaction()`, `FeesFinance` appends a `ReversalEntry` / `CreditNote` `LedgerEntry` referencing `reversed_receipt_id`, adjusts affected `FeeInvoice` status, and writes a SHA-256 `AuditLog` entry.
- **Acceptance Criteria:** Original receipt row untouched; net ledger trial balance stays mathematically balanced; non-self-approval enforced.

### Exception 6 — Post-Lock Marks Grace Marks & Re-Evaluation
- **Trigger:** Marks already `Locked` (and possibly report cards generated), followed by Principal-sanctioned grace marks or re-evaluation change.
- **Workflow:**
  1. `Class Teacher` / `Subject Teacher` / `Vice Principal / Academic Coordinator` (Maker) submits a `MarkCorrectionRequest` via `ApprovalRequest` specifying old score, proposed new score (or grace award), and supporting remark/evidence.
  2. `Principal` (Checker) approves the `ApprovalRequest`.
  3. Inside `DB::transaction()`, `ExaminationsResults` updates the effective mark version while preserving immutable prior score history in `AuditLog` (SHA-256 chained), re-runs `GradingScale` computation, invalidates cached Redis result summary, and queues a single-student PDF report card regeneration (incrementing version/watermark if already issued).
- **Acceptance Criteria:** Direct edits on locked `MarkEntry` fail HTTP `403`; post-approval report card reflects updated grade; full before/after score diff preserved in `AuditLog`.

### Exception 7 — Offline Attendance Sync Conflict (Server-Wins) & `401/419` Session-Expiry Recovery
- **Trigger:** Teacher marks attendance offline in PWA; before reconnection, `School Admin` finalizes/overrides that class's attendance on the web portal, OR the teacher's auth token/CSRF session expires while offline.
- **Workflow:**
  1. **Session Expiry (`401`/`419`):** When the sync worker receives `401` or `419`, it pauses the queue **without deleting any IndexedDB items**, displays a non-blocking "Session expired — Sign in to sync N pending rosters" banner, and resumes syncing the exact same `client_sync_id` batches immediately after re-login.
  2. **Server-Wins Conflict:** If the server detects an existing finalized/locked slot record newer or web-locked for that `(campus_id, target, date, slot)`, it rejects the late offline payload with `409 Conflict` (`ServerWinsRejected`) and returns authoritative server timestamps.
  3. Rejected items move into the teacher's **Failed Sync Drawer** showing local draft vs. server status, with options to discard or escalate a Maker-Checker override request.
- **Acceptance Criteria:** Zero lost offline batches across `401/419`; duplicate retries with identical `client_sync_id` return idempotent success; Server-Wins never silently overwrites web-finalized attendance.

### Exception 8 — Configurable Academic Session Rollover Wizard
- **Trigger:** End of any configured `AcademicSession` (March, May, or custom end date).
- **Workflow:**
  1. Guided multi-step wizard validates readiness: marks locked for final exams, promotion evaluations computed, and pending `ApprovalRequest` items flagged.
  2. **Step 1 (Promotion Categorization):** Preview `Promoted` (next `Class`), `Detained` (repeat same `Class`), `Graduated / Alumni` (highest `Class`, e.g. Class 12), and `Section` assignment rules.
  3. **Step 2 (Subject & Arrear Carry-Forward Policy):** Map default `SubjectEnrollment` rules for the new session and carry forward unpaid `FeeInvoice` arrears as opening balance invoices in the new `AcademicSession`.
  4. **Step 3 (Maker-Checker Execution & Lock):** `School Admin` submits rollover (`Maker`); `Principal` / `Organisation Admin` approves (`Checker`). Execution runs asynchronously via chunked `Bus::batch` inside per-student transactions, sets `PeriodLock` on the outgoing session (once final closing rules pass), and increments `Enrollment` cleanly without mutating historical session records.
- **Acceptance Criteria:** Historical attendance, invoices, and marks under the previous `AcademicSession` remain 100% queryable and immutable; alumni transition to `Alumni` state; unpaid arrears appear in the new session's receivable ledger.

---

## 3. Student Data Privacy & Field Classification Matrix

**Zero Raw Aadhaar Rule:** Forms, Excel imports, and APIs MUST NEVER collect or store 12-digit Aadhaar numbers.

| Field / Attribute Group | Classification | Required at Admission? | Storage & Encryption | Default UI State & Access Rule |
| :--- | :--- | :---: | :--- | :--- |
| Name, DOB, Gender, `AdmissionNumber`, `ScholarRegisterNumber`, `Enrollment` | **Core Mandatory** | Yes | Standard encrypted-at-rest DB | Visible to authorized Campus staff for assigned cohorts |
| `apaar_id` (APAAR ID), `udise_pen` | **Statutory ID (Encrypted)** | Optional at Enquiry; Recommended at Admission | Laravel `encrypted` cast + `apaar_id_hash` (HMAC-SHA256) | Masked (`XXXX-XXXX-1234`); full reveal requires authorized role + `PiiRevealEvent` |
| `Guardian` phone, email, residential address | **Sensitive Contact PII** | Primary phone Mandatory | Encrypted-at-rest; scrubbed from all logs & offline PWA | Masked on general teacher lists; never cached in offline IndexedDB; reveal logged where restricted |
| `social_category`, `bpl_status`, `blood_group` | **Optional, Purpose-Based & Access-Restricted** | **NO (Strictly Optional)** | `ConsentRecord` purpose-tagged; restricted DB projection | Hidden from Subject Teachers & Accountants; masked for general Admin views; full view restricted + `PiiRevealEvent` logged |
| `pan_number`, `bank_account_number`, salary (`StaffMember`) | **Financial PII (Encrypted)** | Only for payroll/tax staff | Laravel `encrypted` cast + `*_hash` blind index | Masked by default; accessible only to Accountant/Admin/Principal per RBAC + `PiiRevealEvent` |
| `parental_consents` (`ConsentRecord`) | **DPDP Governance Ledger** | Mandatory before optional/marketing dispatch | Append-only consent history | Viewable by School Admin, Principal, and Guardian (self-service toggle) |

---

## 4. Release 1 Acceptance Criteria Summary

1. **Configurable Calendar & Boards:** Successfully onboard and operate one CBSE April–March school and one State Board June–May school on the same codebase without code edits.
2. **Lifecycle & Import Integrity:** Dry-run import validates 2,000 rows in $\le 15\text{ s}$, blocks formula injection, and rejects invalid rows prior to commit.
3. **Attendance Resilience:** Offline PWA survives airplane mode + `401/419` re-login with 0 lost rosters and clean Server-Wins Failed Sync Drawer behavior.
4. **Zero-Mismatch Finance:** Ledger debits equal credits across 100% of admissions, pro-rata mid-session calculations, sibling multi-child checkouts, gateway webhook replays, cheque bounces, Maker-Checker reversals, and Tally Prime exports.
5. **Result-Day Scale:** `Bus::batch` generates 2,000 bilingual/Hindi report card PDFs in $\le 10\text{ minutes}$ on a 2-vCPU baseline VPS, and Redis + S3 signed URLs handle **800 concurrent sessions (~50–80 req/s)** within $\le 500\text{ ms}$ p95.
