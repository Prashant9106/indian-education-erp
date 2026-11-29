# Complete 15-Module Hierarchy & Boundary Contract

**Document Status:** Stage 1 — Active Specification  
**Architecture Style:** Modular Monolith (`app/Modules/{ModuleName}/`) with Pure PSR-4 Namespaces  
**Canonical Terminology:** Strictly governed by [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Authoritative Guardrails:** `AGENTS.md` Rule 2 & `docs/14-development-roadmap-v1.2.md` Section 2

---

## 1. Architectural Rules for All Modules

1. **Pure PSR-4 `app/Modules/` Layout:** Every domain module resides under `app/Modules/{ModuleName}/` with its own `{ModuleName}ServiceProvider`. No third-party module-loader package (such as `nwidart/laravel-modules`) is permitted.
2. **Thin UI / Controller Layer:** Filament v5 Resources (`app/Filament/`) and Livewire v4 PWA Components (`resources/` / `app/Livewire/`) contain zero business or accounting logic; they strictly call Module `Actions` or `Services`.
3. **Hard Table Ownership Boundary:** Each module exclusively owns its database tables and Eloquent models. **No module may ever directly execute SQL queries, Eloquent updates, or deletes against another module's tables.**
4. **Two Authorized Cross-Module Communication Mechanisms:**
   - **Synchronous Service / Action Interfaces (Inside `DB::transaction()`):** Used strictly when immediate atomic consistency or synchronous read validation is required across modules.
   - **Asynchronous Laravel Events & Listeners:** Used strictly for independent side effects, notifications, audit-export triggers, cache invalidation, and analytics.

---

## 2. Master 15-Module Hierarchy

| # | Module Display Name | PSR-4 Directory (`app/Modules/...`) | Database Scope | Target Release & Stage | Core Domain Ownership |
| :-: | :--- | :--- | :---: | :---: | :--- |
| **1** | **Platform Administration** | `PlatformAdministration` | `CentralControlDB` + Tenant Config | **R0** (Stage 5) & **R4** (Stage 16) | `Organisation`, `Institution` (Tenant Registry), `Campus`, Domain Mapping, Subscriptions, Feature Flags, Branding, Resumable Tenant Migration Runner |
| **2** | **Identity & Access Management** | `IdentityAccess` | `CentralControlDB` (Super Admin) + `TenantDB` | **R0** (Stage 5) | Users, 2FA, Sanctum Tokens, Spatie Roles & Permissions, Reusable Maker-Checker `ApprovalRequest` Engine, SHA-256 `AuditLog`, `PiiRevealEvent` |
| **3** | **Admission & Student Management** | `AdmissionsStudents` | `TenantDB` | **R1** (Stage 7) | `AdmissionEnquiry`, `AdmissionApplication`, `Student` (encrypted APAAR/PEN), `Guardian`, `AdmissionNumber`, `ScholarRegisterNumber`, `Enrollment`, State Machine, Dry-Run Excel Importer, Dynamic `Certificate` Engine, Session Rollover |
| **4** | **Staff & Faculty Management** | `StaffFaculty` | `TenantDB` | **R1** (Stage 7) | `StaffMember` profiles, employment metadata, encrypted PAN/bank details, qualifications, `TeacherAllocation` |
| **5** | **Academic Management** | `Academics` | `TenantDB` | **R1** (Stage 6) | Configurable `AcademicSession`, `Term`, `Board`, `AcademicUnit` (`Class`), `Section`, `Subject`, `SubjectGroup`, Day-1 `SubjectEnrollment`, Promotion Rules, Academic `PeriodLock` |
| **6** | **Timetable & Attendance** | `TimetableAttendance` | `TenantDB` | **R1** (Stage 8) | `TimetableSlot` with clash checks, Configurable Substitute Teacher Allocator (`SubstitutionAssignment`), Daily/Period & Staff `AttendanceRecord`, Resilient Offline PWA Sync (`client_sync_id`, Server-Wins), Staff Leave |
| **7** | **Fees & Finance** | `FeesFinance` | `TenantDB` | **R1** (Stage 9) | `FeeHead`, `FeeStructure`, `FeeInvoice`, `FeePayment`, immutable `FeeReceipt`, append-only double-entry `LedgerEntry`, Sibling Multi-Child Checkout, UPI QR/Virtual Accounts, Reconciliation & `ReconciliationException`, Maker-Checker `ConcessionRequest` & `ReversalEntry`, Cash Counter Closing, Tally Export, Financial `PeriodLock` |
| **8** | **Learning Management** | `LearningManagement` | `TenantDB` | **R1** (Stage 10) | `HomeworkAssignment`, Study Materials, tenant-isolated signed S3 attachments, `HomeworkSubmission`, Teacher Review, Completion Reports |
| **9** | **Examination & Results** | `ExaminationsResults` | `TenantDB` | **R1** (Stage 11) | Configurable `GradingScale`, `ExamSchedule`, `MarkEntry`, Verification & Lock, Maker-Checker `MarkCorrectionRequest` (grace/re-evaluation), `Bus::batch` `ReportCardBatch` PDF Engine |
| **10** | **Communication & Calendar** | `CommunicationCalendar` | `TenantDB` (+ Central credit sync) | **R1** (Stage 12) & **R4** (Stage 16) | School Calendar (Holidays, Events, PTM), `Circular`, Consent-Aware Routing (`Push -> WhatsApp -> DLT SMS`), `MessageDispatchLog`, Stage 12 `MessageCreditCounter` (Stage 16 `MessageWallet`), Parent/Teacher/Student PWA portal feeds |
| **11** | **Library Management** | `Library` | `TenantDB` | **R2** (Stage 13) | Book Catalog, Copies Inventory, Barcode/QR Issue & Return, Overdue Fine Assessment hooks |
| **12** | **Transport & Hostel** | `TransportHostel` | `TenantDB` | **R2** (Stage 13) | Vehicles, Routes, Stops, Drivers, GPS Hooks, Hostel Buildings/Rooms, Student Bed Allocation |
| **13** | **HR, Payroll & Inventory** | `HrPayrollInventory` | `TenantDB` | **R2** (Stage 13) | Leave Policies, Salary Structures, Monthly Payroll & Payslips, Institutional Assets, Stock, Vendors |
| **14** | **College & University Management** | `CollegeUniversity` | `TenantDB` | **R3** (Stage 14) | Faculties, Departments, Degree Programmes, Credit Audits, NEP 2020 / CBCS Electives, Semester Registration, SGPA/CGPA, Backlogs, Internships, Placements |
| **15** | **Analytics, Compliance & AI Add-ons** | `AnalyticsComplianceAi` | `TenantDB` (+ Read Projections) | **R2–R4** (Stages 13, 15) | UDISE+/AISHE Readiness Dashboard, APAAR/ABC/DigiLocker Connectors, DPDP `ConsentRecord` & Data Principal Rights Governance, Optional AI Co-Pilot (Laravel 13 AI SDK) |

---

## 3. Cross-Module Boundary & Communication Matrix

### 3.1 Synchronous Service / Action Interfaces (`DB::transaction()` Required)
These contracts exist strictly where atomic data integrity or synchronous gatekeeping cannot be eventually consistent:

| Caller Module | Target Module | Interface / Contract Purpose | Transactional / Gate Rule |
| :--- | :--- | :--- | :--- |
| `AdmissionsStudents` | `Academics` | `AcademicPlacementValidatorInterface`: verify valid active `AcademicSession`, `Class`, `Section`, and default `SubjectEnrollment` creation on admission/rollover. | Runs inside `AdmitStudentAction` / `RolloverSessionAction` `DB::transaction()`. |
| `AdmissionsStudents` | `FeesFinance` | `FeeObligationServiceInterface`: generate initial `FeeInvoice` & `LedgerEntry` Debit rows on admission (including mid-session pro-rata fee) or rollover arrears. | Atomic within same `DB::transaction()` so no student becomes `Active` without fee obligation when required. |
| `AdmissionsStudents` | `FeesFinance` | `DuesClearanceQueryInterface`: verify zero unpaid dues or trigger approved refund/credit-note prior to issuing Transfer Certificate (`TC`). | Blocks TC generation unless balance is `0` or Maker-Checker approved settlement exists. |
| `TimetableAttendance` | `StaffFaculty` | `StaffAvailabilityQueryInterface`: fetch active teachers, qualifications, and current timetable load for Substitute Teacher Allocator. | Synchronous read-only DTO query; never reads `staff_members` table directly. |
| `TimetableAttendance` | `Academics` | `RosterQueryInterface`: retrieve enrolled `Student` roster (`student_id`, `roll_no`, `name` only) per `Section` or `SubjectEnrollment` for attendance sheets & PWA sync validation. | Enforces minimal offline payload rule (`AGENTS.md` Rule 7). |
| `ExaminationsResults` | `Academics` | `ExamEligibilityQueryInterface`: fetch `SubjectEnrollment`, `GradingScale`, and lock status before saving marks or generating `ReportCardBatch`. | Ensures exam marks strictly match enrolled subjects & active `Term`. |
| `FeesFinance` | `IdentityAccess` | `ApprovalWorkflowInterface`: submit `ConcessionRequest` / `ReversalEntry` to `ApprovalRequest` engine; receive callback Execution Action on Checker approval. | Non-self-approval enforced; executes reversal inside `DB::transaction()`. |
| `ExaminationsResults` / `TimetableAttendance` / `AdmissionsStudents` | `IdentityAccess` | `ApprovalWorkflowInterface` & `AuditLoggerInterface`: submit post-lock marks edit, post-finalization attendance override, TC cancellation, or `PiiRevealEvent`. | Synchronous `AuditLog` hash-chain write guarantees zero unlogged sensitive operations. |
| `CommunicationCalendar` | `AnalyticsComplianceAi` / `IdentityAccess` | `ConsentVerificationInterface`: confirm valid active `ConsentRecord` per guardian/channel before dispatching WhatsApp or DLT SMS. | Prevents unauthorized message dispatch; respects `MessageCreditCounter` cap. |

### 3.2 Asynchronous Laravel Events & Listeners (Decoupled Side Effects)
All notifications, secondary counters, search index updates, and analytics MUST use queued Laravel Events & Listeners:

| Emitting Module | Domain Event | Subscribing Modules & Asynchronous Side Effects |
| :--- | :--- | :--- |
| `AdmissionsStudents` | `StudentAdmitted` | `CommunicationCalendar` (welcome push/WhatsApp onboarding); `AnalyticsComplianceAi` (enrollment counters & UDISE readiness check). |
| `AdmissionsStudents` | `StudentTransferredOut` | `CommunicationCalendar` (revoke active parent portal notification subscription for former enrollment if no sibling remains); `TimetableAttendance` (close future attendance expectations); `LearningManagement` (archive active submissions). |
| `FeesFinance` | `FeePaymentCaptured` | `CommunicationCalendar` (send receipt confirmation & signed PDF link via consent-aware fallback); `AnalyticsComplianceAi` (daily collection metrics). |
| `FeesFinance` | `ChequeBounced` / `ReversalEntryPosted` | `CommunicationCalendar` (notify `Guardian` and `Accountant`); `IdentityAccess` (ensure secondary external backup audit sync). |
| `TimetableAttendance` | `AttendanceSubmitted` | `CommunicationCalendar` (dispatch absentee alert to `Guardian` via `Push -> WhatsApp -> DLT SMS` after configurable morning grace window). |
| `TimetableAttendance` | `SubstitutionAssigned` | `CommunicationCalendar` (notify replacement `StaffMember` immediately via Push/App alert + fallback). |
| `LearningManagement` | `HomeworkPublished` | `CommunicationCalendar` (notify `Section` / `SubjectEnrollment` parents & students via free Web/App Push). |
| `ExaminationsResults` | `ReportCardBatchCompleted` | `CommunicationCalendar` (notify `School Admin` + publish result-day portal push alert to Guardians/Students). |
| `IdentityAccess` | `PiiRevealed` | `IdentityAccess` (external append-only audit log archival); `PlatformAdministration` (high-frequency anomaly threshold alert). |
| `PlatformAdministration` | `TenantProvisioned` / `FeatureFlagUpdated` | `IdentityAccess` (seed default roles & permissions); `CommunicationCalendar` (initialize Stage 12 `MessageCreditCounter`). |

---

## 4. Enforcement & Verification Rules

1. **No Cross-Module `use App\Modules\OtherModule\Models\*`:** Static analysis (Larastan custom/architecture rules or Pest architecture tests added in Stage 4+) MUST reject direct imports of another module's Eloquent Models inside `Actions`, `Services`, or `Listeners` — modules exchange typed **DTOs** and **Service Interfaces** only.
2. **Release 2–4 Isolation:** Modules 11–14 remain disabled via feature flags during Release 1 MVP; their tables are NOT migrated into `TenantDB` until their respective Stage (13 or 14) is activated, EXCEPT the Day-1 compatibility hooks locked in [`docs/03-college-prd.md`](./03-college-prd.md).
