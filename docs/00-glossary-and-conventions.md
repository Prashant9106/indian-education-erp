# Canonical Glossary & Engineering Conventions

**Document Status:** Stage 0 — Active Specification  
**Scope:** Platform-wide domain terminology, database naming, PSR-4 module layout, and API/UI conventions  
**Governance:** All PRDs, schemas, models, API payloads, Filament labels, and UI copy MUST strictly conform to this glossary. Never invent synonyms for canonical domain terms (per `AGENTS.md` Section 5).

---

## 1. Canonical Domain Glossary

### 1.1 Multi-Tenancy & Institutional Structure

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`Organisation`** | Top-level legal educational society, trust, foundation, or corporate group owning one or more `Institution` entities. | Central metadata lives in `CentralControlDB`; institutional reference stored in `TenantDB` settings for display, certificates, and multi-campus oversight. | Company, Group, Client, Account |
| **`Institution`** | An individual school, college, or university operating as an independent legal/academic entity. Maps 1:1 to a `Tenant` database in `stancl/tenancy` v3.x. | Belongs to an `Organisation`; owns one or more `Campus` records inside its dedicated `TenantDB`. | Tenant (in UI copy), Branch (when referring to the whole school), Center |
| **`Campus`** | A physical branch, building wing, or geographic location operating under a single `Institution`. | Scoped inside the Institution's `TenantDB` via `campus_id`. Multiple campuses share one `TenantDB`. | Sub-tenant, School-Branch, Location-ID |
| **`CentralControlDB`** | The single central MySQL 8.4 LTS database storing tenant registry, domains, subscriptions, feature flags, and `Super Admin` credentials. | Accessed strictly via Eloquent `CentralConnection`. | MasterDB, GlobalDB, SaaSDB |
| **`TenantDB`** | An Institution's physically isolated MySQL 8.4 LTS operational database (used identically in both `TENANCY_MODE=saas` and `TENANCY_MODE=standalone`). | Accessed strictly via Eloquent `TenantConnection`. Never contains `tenant_id` columns. | ClientDB, SchoolDB |

### 1.2 Academic Structure & Curriculum

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`AcademicSession`** | Configurable institutional academic year or cycle with custom start/end dates (e.g., April 1–March 31, June 1–May 31, or July–June). | Scoped per `Institution`; supports concurrent active/upcoming/archived states and `PeriodLock`. | AcademicYear, FinancialYear (for academics), AprilSession (hardcoded) |
| **`Term`** | Configurable time subdivision within an `AcademicSession` (e.g., Term 1, Term 2, Quarter, or Semester/Trimester for College compatibility). | Belongs to `AcademicSession`; anchors fee installments, attendance summaries, and `ExamSchedule`. | Period (ambiguous with timetable), Cycle |
| **`AcademicUnit`** | Abstract canonical hierarchy node representing a cohort level across both K–12 and Higher Education. | Realized as `Class` in School ERP (Nursery–Class 12) and `Programme` / `Year` in College ERP (Stage 14). | Grade (ambiguous with exam grade), Standard, Level |
| **`Class`** | School-level realization of `AcademicUnit` (e.g., Nursery, LKG, UKG, Class 1 through Class 12). | Belongs to `Institution` / `Campus`; contains one or more `Section` records. | Standard, Grade, Cohort |
| **`Section`** | Operational student grouping/division within a `Class` (e.g., Class 10-A, Class 10-B). Maps to `Batch` in College ERP. | Belongs to `Class` and `Campus` within an `AcademicSession`. | Division, Room, Group |
| **`Board`** | Affiliating academic examination or regulatory body (e.g., CBSE, ICSE/ISC, State Board, IB, University). | Configured per `Institution` or `AcademicUnit` to drive grading and certificate rules. | Curriculum (alone), Affiliation |
| **`Subject`** | Distinct academic discipline or course taught at the institution (e.g., Mathematics, Physics, Hindi, Computer Science). | Defined in `Academics` module; linked to `AcademicUnit` and `GradingScale`. | Course (in School UI), Paper |
| **`SubjectGroup`** | Stream or structured pool of subjects (e.g., Class 11–12 Science PCM/PCB, Commerce, or NEP 2020 Major/Minor pool). | Groups `Subject` records for streamlined assignment and fee/exam rules. | Stream (alone), Track |
| **`SubjectEnrollment`** | Explicit link binding a `Student`'s `Enrollment` to an individual `Subject` within an `AcademicSession` / `Term`. | Day-1 decoupled table (`subject_enrollments`) enabling School Class 11–12 electives now and College NEP/CBCS credits in Stage 14. | SubjectMapping, CourseReg |
| **`PeriodLock`** | Explicit governance lock closing an `AcademicSession` or `Term` against direct attendance, marks, or financial ledger mutations. | Split into Academic Lock and Financial Period Lock; overrides require Maker-Checker `ApprovalRequest` or `ReversalEntry`. | Freeze, ArchiveLock |

### 1.3 People, Admissions & Student Lifecycle

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`AdmissionEnquiry`** | Prospective student lead prior to formal application submission. | First state (`Enquiry`) in the Admission-to-Result lifecycle. | Lead, Prospect |
| **`AdmissionApplication`** | Formal admission request containing applicant details, uploaded verification docs, and fee/test status. | Transitions `Applied -> Verified -> Admitted` (or `Rejected` / `Withdrawn`). | RegForm, CandidateForm |
| **`Student`** | Master learner record within the `Institution` (`TenantDB`). Never stores raw 12-digit Aadhaar numbers. | Stores encrypted `apaar_id` + `apaar_id_hash` blind index, optional `udise_pen`, and access-restricted optional demographics (`social_category`, `bpl_status`, `blood_group`). | Pupil, Learner, Ward |
| **`Guardian`** | Parent or legal guardian linked to one or more `Student` records with relationship type, contact preferences, and primary-payer flag. | Canonical model/table name is `Guardian` (`guardians`). UI role label is `Parent / Guardian`. | Parent (in DB/model names), Kin, Relative |
| **`AdmissionNumber`** | Unique institutional admission identifier assigned once upon `Admitted` state transition. | Unique within `Institution` (`TenantDB`); persists across promotions. | RegNo, RollNo, StudentCode |
| **`ScholarRegisterNumber`** | Permanent statutory Scholar Register (SR) number required by Indian state boards and CBSE/ICSE Transfer Certificates. | Immutable once issued; printed on TC and statutory registers. | SRNo (in DB columns), LedgerNo |
| **`Enrollment`** | Academic placement linking a `Student` to a specific `AcademicSession`, `Campus`, `Class` (`AcademicUnit`), `Section`, and roll number. | One active `Enrollment` per `Student` per `AcademicSession`; preserves historical class placement cleanly across rollover. | Registration, Admission, Placement |
| **`StaffMember`** | Master profile for any teaching or non-teaching employee of the `Institution`. | Covers Principals, Coordinators, Teachers, Accountants, Clerks, and support staff. | Employee (in Release 1 Academic UI), Faculty (reserved for College Stage 14) |
| **`TeacherAllocation`** | Assignment of a `StaffMember` as Class Teacher of a `Section` or Subject Teacher for a `Section` + `Subject` in an `AcademicSession`. | Drives attendance authorization, marks entry permissions, and substitution eligibility. | TeacherMapping, Assignment (ambiguous with homework) |
| **`ConsentRecord`** | Verifiable record in `parental_consents` capturing guardian/data-principal consent per processing purpose (notifications, optional demographics, media). | Required for DPDP Act 2023 / Rules 2025 compliance and consent-aware messaging fallback. | OptInFlag, Permission |
| **`Certificate`** | Official template-rendered institutional document (Transfer Certificate / TC, Bonafide Certificate, Character Certificate). | Generated via placeholder engine (`{{student_name}}`, `{{apaar_id}}`, `{{sr_number}}`), sequentially numbered and audit-logged. | Document (ambiguous), Letter |

### 1.4 Timetable, Attendance & Learning Management

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`TimetableSlot`** | Scheduled period binding a `Section`, `Subject`, `StaffMember`, weekday, shift/period index, and optional room. | Validated against teacher and room clashes per `Campus`. | ScheduleItem, ClassPeriod |
| **`SubstitutionAssignment`** | Temporary replacement `StaffMember` assigned to cover a `TimetableSlot` when the scheduled teacher is absent or on leave. | Created by the **Configurable Substitute Teacher Allocator** per institution shift/cutoff rules. | ProxyTeacher, CoverAssignment |
| **`AttendanceRecord`** | Recorded daily or period-wise presence status (`Present`, `Absent`, `Late`, `HalfDay`, `Excused`) for a `Student` or `StaffMember`. | Offline PWA batches carry a client-generated UUID `client_sync_id` and enforce Server-Wins conflict resolution. | RollCall, PresenceEntry |
| **`HomeworkAssignment`** | Learning task, worksheet, or study material published to a `Section` or `SubjectEnrollment` with optional S3 signed attachments. | Belongs to `LearningManagement` module; tracks due dates and submission status. | Task, Classwork (unless tagged as type) |
| **`HomeworkSubmission`** | Student artifact/response submitted against a `HomeworkAssignment` with teacher review status and remarks. | Tenant-isolated S3 object path (`tenants/{tenant_id}/...`). | Upload, TurnIn |

### 1.5 Fees & Double-Entry Finance

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`FeeHead`** | Configurable revenue or deposit category (e.g., Tuition Fee, Admission Fee, Annual Charge, Lab Fee, Caution Deposit). | Maps to ledger account codes for Tally Prime XML/Excel export. | FeeType, ChargeItem |
| **`FeeStructure`** | Rule set defining `FeeHead` amounts, frequency, due dates, and pro-rata behavior per `AcademicSession`, `Campus`, and `Class`. | Drives automated `FeeInvoice` generation on admission, enrollment, or scheduled billing runs. | FeePlan, Tariff |
| **`FeeInvoice`** | Formal installment or ad-hoc fee demand raised against a `Student`'s `Enrollment`, creating a Debit obligation in the ledger. | Supports sibling discount hooks, pro-rata mid-session calculations, and late-fee rules. | Challan (use in Indian print copy if alias noted, not schema), Bill |
| **`FeePayment`** | Payment transaction record (UPI, Card, NetBanking, Virtual Account, Cash, Cheque/DD) with gateway reference and idempotency key. | Tracks gateway states (`Initiated`, `Pending`, `Captured`, `Failed`, `TimedOut`, `Bounced`). Multiple `FeeInvoice` rows (including sibling multi-child checkouts) may settle under one `FeePayment`. | Transaction (generic), Collection |
| **`FeeReceipt`** | Immutable posted acknowledgment generated when a `FeePayment` is settled/realized. Never updated or deleted. | Corrections require a Maker-Checker approved `ReversalEntry` or `CreditNote`. | Voucher (alone), Slip |
| **`LedgerEntry`** | Append-only double-entry accounting row (`debit_paisa` / `credit_paisa` or `DECIMAL(12,2)`) recorded inside `DB::transaction()`. | Every obligation, payment, concession, late fee, refund, and cheque bounce writes balanced `LedgerEntry` rows. | AccountRow, TransactionLog |
| **`ConcessionRequest`** | Request to apply a fee discount, scholarship, or waiver to a `FeeInvoice` or `Enrollment`. | Requires Maker-Checker `ApprovalRequest` before posting Credit entries to `LedgerEntry`. | DiscountOverride, Rebate |
| **`ReversalEntry`** | Maker-Checker approved compensating `LedgerEntry` (or `CreditNote`) reversing a posted `FeeReceipt`, duplicate payment, or bounced cheque. | Preserves full immutable history (`reversed_receipt_id` reference). | DeleteReceipt, EditPayment |
| **`ReconciliationException`** | Logged discrepancy between payment gateway/bank settlement status and internal `FeePayment` / `LedgerEntry` state. | Surfaced in Reconciliation Exception Reports until resolved by `Accountant` + Checker approval if financial adjustment is needed. | MismatchLog, OrphanPayment |

### 1.6 Examinations & Results

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`ExamSchedule`** | Configured assessment event (e.g., Unit Test 1, Half-Yearly, Annual Exam) linked to `AcademicSession`, `Term`, `Class`, and `Subject`. | Defines max marks, pass marks, exam dates, and submission lock deadlines. | TestPlan, ExamCycle |
| **`GradingScale`** | Board-agnostic, formula-driven rule set mapping raw/percentage scores to letter grades, grade points, and pass/fail status. | Configured per `Board` / `AcademicUnit`; zero hardcoded grading logic in code. | GradeTable, BoardFormula |
| **`MarkEntry`** | Subject assessment score entered for a `Student` against an `ExamSchedule` and `SubjectEnrollment`. | Transitions `Draft -> Verified -> Locked`; post-lock edits require `MarkCorrectionRequest`. | ScoreRow, ResultEntry |
| **`MarkCorrectionRequest`** | Maker-Checker approved workflow for post-lock marks edits, grace marks, or re-evaluation updates. | Records prior marks, new marks, justification, Checker identity, and SHA-256 `AuditLog`. | MarksOverride |
| **`ReportCardBatch`** | Asynchronous `Bus::batch` job generating tenant-isolated PDF report cards or transcripts (2,000-student scale). | Tracks chunk progress, retries failed chunks, and stores PDFs under `tenants/{tenant_id}/...`. | PdfQueue, BulkPrint |

### 1.7 Governance, Audit & Communication

| Canonical Term | Definition | Relationships & Scope | Forbidden Synonyms |
| :--- | :--- | :--- | :--- |
| **`ApprovalRequest`** | Reusable Maker-Checker workflow record capturing action type, target entity, before/after state, Maker user, Checker user, and decision. | Enforces non-self-approval (`maker_user_id !== checker_user_id`). | PendingAction, WorkflowTicket |
| **`AuditLog`** | Append-only, tamper-evident log entry protected by SHA-256 hash chaining (`previous_hash` + `row_hash`). | Covers approvals, financial reversals, post-lock marks edits, role changes, and `PiiRevealEvent` actions; supports external append-only S3/R2 export. | ActivityLog (for tamper-evident entries), History |
| **`PiiRevealEvent`** | Mandatory `AuditLog` event triggered when an authorized user invokes "View Full" on a masked sensitive PII field. | Captures actor, timestamp, target record, field name, and stated reason where configured. | UnmaskLog |
| **`Circular`** | Official notice, holiday announcement, PTM invitation, or event update distributed via consent-aware channels. | Supports bilingual English/Hindi content and targeted `Campus`/`Class`/`Section` audiences. | Broadcast, Memo |
| **`MessageDispatchLog`** | Channel-level dispatch record tracking `Push -> WhatsApp Business API -> TRAI DLT SMS` routing and delivery receipts. | Verifies recipient consent, template approval, and credit availability before dispatch. | SmsLog, NotificationHistory |
| **`MessageCreditCounter`** | Stage 12 MVP per-institution credit balance and hard sending cap halting billable WhatsApp/SMS dispatch at zero. | Managed by `Super Admin` in Stage 12; upgraded to full commercial `MessageWallet` in Stage 16. | Wallet (in Stage 12 MVP), Quota |

---

## 2. Engineering & Naming Conventions

### 2.1 Database & Migration Conventions (MySQL 8.4 LTS)
- **Table Names:** `snake_case`, plural nouns (e.g., `academic_sessions`, `subject_enrollments`, `ledger_entries`, `parental_consents`).
- **Pivot / Join Tables:** Alphabetical singular_singular or explicit domain name (e.g., `guardian_student`, `subject_enrollments`).
- **Primary Keys:** Unsigned `BIGINT AUTO_INCREMENT` (`id`) internally; expose UUIDs or ULIDs (`public_id` / `uuid`) on external API routes where sequential ID enumeration must be prevented.
- **Foreign Keys:** `<singular_referenced_table>_id` (e.g., `campus_id`, `academic_session_id`, `student_id`, `enrollment_id`).
- **Tenancy Column Rules:**
  - `CentralControlDB` tables may reference `tenant_id` (`VARCHAR(64)`).
  - `TenantDB` tables **MUST NEVER** contain a `tenant_id` column. Multi-campus tables MUST contain `campus_id` referencing `campuses.id`.
- **Monetary Columns:** Never use `FLOAT` or `DOUBLE`. Store atomic ledger and invoice amounts as `BIGINT` in paisa (`*_paisa`, e.g., `amount_paisa`, `debit_paisa`, `credit_paisa`) or `DECIMAL(12,2)` where percentage/tax precision requires decimal representation (final column specification locked per table in Stage 2 `docs/07-database-erd.md` and ADR-003).
- **Encrypted & Blind-Indexed PII Columns:**
  - Encrypted value stored in base column (`apaar_id`, `pan_number`, `bank_account_number`) using Laravel `encrypted` cast (`TEXT`).
  - Deterministic searchable/unique lookup digest stored in `*_hash` (`CHAR(64)` lowercase hex HMAC-SHA256 using tenant/app key), e.g., `apaar_id_hash`, `pan_number_hash`.
- **Migrations & DDL Rules:**
  - Tenant migrations reside in `database/migrations/tenant/`; central migrations reside in `database/migrations/central/` (or `database/migrations/`).
  - Never wrap MySQL DDL inside `DB::transaction()`. Every tenant migration MUST implement a tested `down()` method compatible with the Resumable Tenant-wise Migration Runner.

### 2.2 PHP & PSR-4 Module Conventions (`app/Modules/`)
- **Module Directory Structure:**
  ```text
  app/Modules/{ModuleName}/
  ├── Actions/          # Single-responsibility business actions (VerbNounAction.php)
  ├── DTOs/             # Typed readonly data transfer objects (NounData.php)
  ├── Enums/            # PHP 8.3+ backed enums (LifecycleState.php)
  ├── Events/           # Domain events (PastTenseEvent.php)
  ├── Listeners/        # Decoupled event handlers
  ├── Models/           # Eloquent models extending CentralModel or TenantModel
  ├── Policies/         # Authorization policies checked by Filament & API
  ├── Providers/        # {ModuleName}ServiceProvider.php
  └── Services/         # Domain orchestration & cross-module contracts ({Domain}Service.php)
  ```
- **Canonical Module Namespace Names (`{ModuleName}`):**
  `PlatformAdministration`, `IdentityAccess`, `AdmissionsStudents`, `StaffFaculty`, `Academics`, `TimetableAttendance`, `FeesFinance`, `LearningManagement`, `ExaminationsResults`, `CommunicationCalendar`, `Library`, `TransportHostel`, `HrPayrollInventory`, `CollegeUniversity`, `AnalyticsComplianceAi`.
- **Connection Discipline:**
  - Models mapped to `CentralControlDB` MUST use `CentralConnection`.
  - Models mapped to `TenantDB` MUST use `TenantConnection`.
- **UI Thinness:** Filament Resources (`app/Filament/`) and Livewire PWA Components (`app/Livewire/` or `resources/`) contain zero domain/ledger business logic and strictly invoke module `Actions` or `Services`.

### 2.3 Events, Jobs, Queues & Cache Conventions
- **Domain Events:** Past-tense PascalCase (`StudentAdmitted`, `FeeReceiptPosted`, `OfflineAttendanceRejected`, `MarksLocked`, `PiiRevealed`).
- **Queued Batch Jobs:** Named with `*Job` suffix (`GenerateReportCardBatchJob`, `ImportStudentsChunkJob`, `DispatchCircularBatchJob`).
- **Cache Key Prefixing:** Automatic tenant isolation via `stancl/tenancy` `CacheTenancyBootstrapper` (`tenant_{tenant_id}:...`); never write raw global cache keys for institutional data.
- **Storage Paths:** Tenant files stored exclusively under `tenants/{tenant_id}/{module}/{entity_id}/...` on S3-compatible storage and served via short-lived pre-signed URLs.

### 2.4 API, Logging & UI Conventions
- **REST API Payloads:** `snake_case` JSON attributes matching canonical domain names (`admission_number`, `scholar_register_number`, `client_sync_id`, `amount_paisa`, `campus_id`).
- **Timestamps & Dates:** Store in UTC in database (`TIMESTAMP`/`DATETIME`); format to `Asia/Kolkata` (`IST`) at UI/PDF presentation layer; use ISO-8601 strings in API payloads.
- **Zero PII in Logs:** Application logs (`storage/logs`), exception contexts, and Redis failed-job payloads MUST scrub/omit phone numbers, addresses, emails, tokens, `apaar_id`, `pan_number`, and bank account numbers.
- **UI Copy & Masking:** Display masked sensitive fields by default (`XXXX-XXXX-1234`); render explicit "View Full" controls only for authorized roles, triggering a `PiiRevealEvent` in `AuditLog`.
