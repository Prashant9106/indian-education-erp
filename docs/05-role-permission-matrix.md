# Role & Permission Matrix (RBAC, Maker-Checker & PII Reveal Controls)

**Document Status:** Stage 1 — Active Specification  
**Authorization Stack:** Laravel Sanctum + `spatie/laravel-permission` + Module Policies  
**Canonical Terminology:** Strictly governed by [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)

---

## 1. Strict Authentication & Database Boundary (Central vs. Tenant)

To preserve unambiguous Stage 2 authentication and security isolation across `CentralControlDB` and `TenantDB`:

### 1.1 Central Control DB Platform Roles (`CentralConnection` Only)
- **Authentication Scope:** Users with Central Platform roles authenticate exclusively against `CentralControlDB` (`central_users` / central guard) and operate on the Central Filament Admin Panel.
- **Canonical Role:**
  - **`Super Admin`:** Manages `Organisation` & `Institution` (Tenant) provisioning, domain bindings, SaaS subscription plans, module feature flags, Stage 12 `MessageCreditCounter` allocations (Stage 16 `MessageWallet` administration), Resumable Tenant-wise Migration Runner, and platform `/health` telemetry.
- **Hard Isolation Guardrail:** `Super Admin` MUST NEVER have silent ambient read access to tenant student/guardian PII inside `TenantDB`. Any emergency tenant technical support requires explicit tenant-authorized impersonation/support grant (audited inside both Central and Tenant `AuditLog` streams).

### 1.2 Tenant Institution DB Roles (`TenantConnection` Only)
- **Authentication Scope:** All institutional staff, parents, and students authenticate exclusively against their `Institution`'s isolated `TenantDB` (`users` / tenant guard) scoped by `Campus` (`campus_id`) where applicable.
- **Canonical Release 1 Tenant Roles (9 Roles):**
  1. **`Organisation Admin`** — Executive trust/society administrator inside the `Institution`'s `TenantDB`, spanning all `Campus` records of that `Institution` (cross-campus oversight, high-level approvals, institution-wide configuration). *(Future Stage 16 multi-institution trust rollups across separate Tenant DBs will aggregate via sanitized central read projections without merging operational Tenant DBs.)*
  2. **`School Admin`** — Operational administrator scoped to assigned `Campus`(es): admissions, Scholar Register (`ScholarRegisterNumber`), Excel imports, `AcademicSession` setup, certificates, and session rollover initiation.
  3. **`Principal`** — Head of `Institution`/`Campus`: final academic & financial Checker for sensitive approvals, TC approval, post-lock marks overrides, substitution oversight, and analytics.
  4. **`Vice Principal / Academic Coordinator`** — Timetable management, Substitute Teacher Allocator execution, marks verification, homework/syllabus oversight, and coordinator-level approvals.
  5. **`Accountant`** — Fee structures, invoice generation, counter fee collection, UPI/virtual-account reconciliation, `ReconciliationException` tracking, daily cash counter closing, Tally Prime export, and Maker for concessions/reversals.
  6. **`Class Teacher`** — Assigned `Section` attendance (online + offline PWA), section marks verification, homework review, section circulars, and Maker for post-finalization section attendance/marks corrections.
  7. **`Subject Teacher`** — Assigned `SubjectEnrollment` period attendance (online + offline PWA), `HomeworkAssignment` publishing/review, subject `MarkEntry`, and substitution acceptance.
  8. **`Parent / Guardian`** — Mobile PWA access scoped strictly to linked `Student` child/children (`Guardian` relationship): attendance, homework, report cards, circulars, single-checkout sibling fee payments, and DPDP `ConsentRecord` management.
  9. **`Student`** — Mobile PWA access scoped strictly to self: timetable, personal attendance summary, `HomeworkAssignment` view & `HomeworkSubmission` upload, exam schedules, and published report cards.

*(Deferred to Stage 14 / Release 3: College roles — `Dean / HOD`, `Controller of Examinations`, `Placement Officer`, `Faculty` — will register into `TenantDB` RBAC seamlessly without altering Release 1 roles.)*

---

## 2. Central Platform Permission Matrix (`CentralControlDB`)

**Legend:** `C` = Create · `R` = Read · `U` = Update · `D` = Delete/Deactivate · `A` = Approve/Execute · `—` = Denied

| Capability / Resource | `Super Admin` (`CentralConnection`) | All Tenant Roles (`TenantConnection`) |
| :--- | :---: | :---: |
| Tenant Registry (`Institution` Provisioning / Suspend / Domains) | `C, R, U, A` *(Soft-archive only; never blind drop)* | `—` |
| SaaS Plans & Module Feature Flags | `C, R, U, A` | `R` (View own active flags) |
| Stage 12 `MessageCreditCounter` Allocation | `C, R, U` | `R` (View remaining credit counter) |
| Resumable Tenant Migration Runner & Failed Tenant Retry | `R, A` | `—` |
| Platform Health & Anonymized Error Telemetry | `R` | `—` |
| Unmasked `TenantDB` Student / Guardian / Financial PII | `—` *(Forbidden without audited break-glass)* | Governed by Section 3 & 5 |

---

## 3. Tenant Institution Granular RBAC Matrix (`TenantDB` — Release 1)

**Legend:** `C` = Create · `R` = Read · `U` = Update · `X` = Export · `M` = Maker (Initiate Approval) · `K` = Checker (Approve/Reject) · `S` = Self/Linked Scope Only · `A` = Assigned Campus/Section/Subject Scope Only · `—` = Denied  
*(Note: `D` [Hard Delete] is intentionally omitted on immutable financial, attendance, marks, certificate, and audit records.)*

| Domain / Resource | `Organisation Admin` | `School Admin` | `Principal` | `Vice Principal / Coordinator` | `Accountant` | `Class Teacher` | `Subject Teacher` | `Parent / Guardian` | `Student` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Institutional & `Campus` Settings** | `C, R, U` | `R, U` (Campus) | `R` | `R` | `R` | `—` | `—` | `—` | `—` |
| **Users, Roles & Permissions** | `C, R, U, K` | `C, R, U, M` | `R, K` | `—` | `—` | `—` | `—` | `—` | `—` |
| **Tamper-Evident `AuditLog` & Hash Verification** | `R, X, Verify` | `R, Verify` (Campus) | `R` | `—` | `R` (Finance filter) | `—` | `—` | `—` | `—` |
| **`AcademicSession`, `Term`, `Class`, `Section`, `Subject`** | `C, R, U` | `C, R, U` | `R, K` (Lock) | `R, U` | `R` | `R` (Assigned) | `R` (Assigned) | `R` (Active summary) | `R` (Active summary) |
| **Academic & Financial `PeriodLock`** | `K` (Unlock) | `M` (Academic) | `K` (Lock/Unlock) | `M` (Academic) | `M` (Financial) | `—` | `—` | `—` | `—` |
| **Admissions (`Enquiry` -> `Admitted`), SR Register** | `R, X` | `C, R, U, X` | `R, K` | `R` | `R` (Fee link) | `R` (Section) | `—` | `C, R` (Own app) | `—` |
| **2,000-Row Dry-Run Excel Importer** | `C, R, A` | `C, R, A` | `R` | `—` | `—` | `—` | `—` | `—` | `—` |
| **`Student` Core Profile & `Enrollment`** | `R, X` | `C, R, U, X` | `R, X` | `R` | `R` (Billing view) | `R` (Section) | `R` (Minimal roster) | `R` (S — Linked child) | `R` (S — Self) |
| **Dynamic `Certificate` (TC / Bonafide / Character)** | `R, K` (Re-issue) | `C, R, M` | `R, K` (TC/Cancel) | `R` | `R` (Dues check) | `—` | `—` | `R` (S — Issued PDF) | `R` (S — Issued PDF) |
| **`AcademicSession` Rollover Wizard** | `R, K` | `C, R, M` | `R, K` | `R, M` | `R` (Arrear check) | `M` (Section rec.) | `—` | `—` | `—` |
| **`StaffMember` & `TeacherAllocation`** | `C, R, U, X` | `C, R, U` | `R, K` | `R, U` (Alloc.) | `R` (Payroll/Bank) | `R` (Self) | `R` (Self) | `—` | `—` |
| **`TimetableSlot` & `SubstitutionAssignment`** | `R` | `C, R, U` | `R` | `C, R, U, A` | `—` | `R` (Section/Self) | `R` (Self) | `R` (S — Child grid) | `R` (S — Self grid) |
| **Student `AttendanceRecord` (Online + Offline PWA)** | `R, X` | `R, U, X` | `R, K, X` | `R, U, X` | `—` | `C, R, M` (Section) | `C, R, M` (Period) | `R` (S — Child view) | `R` (S — Self view) |
| **Staff Attendance & Leave Approval** | `R, K` | `C, R, M` | `R, K` | `R, K` (Teachers) | `R` (Payroll sync) | `C, R` (S — Self leave) | `C, R` (S — Self leave) | `—` | `—` |
| **`FeeHead`, `FeeStructure` & `FeeInvoice`** | `R, U, K` | `R` | `R` | `—` | `C, R, U, X` | `—` | `—` | `R` (S — Child dues) | `R` (S — View summary) |
| **Fee Collection, Sibling Checkout & `FeeReceipt`** | `R, X` | `R` | `R` | `—` | `C, R, X` (Counter) | `—` | `—` | `C, R` (S — Online pay) | `—` |
| **`ConcessionRequest`, `ReversalEntry`, `CreditNote`** | `R, K` | `R` | `R, K` | `—` | `C, R, M` | `—` | `—` | `—` | `—` |
| **`ReconciliationException` & Tally Prime Export** | `R, K` (Write-off) | `—` | `R, K` | `—` | `C, R, U, X` | `—` | `—` | `—` | `—` |
| **`HomeworkAssignment` & `HomeworkSubmission`** | `R` | `R` | `R` | `R` | `—` | `C, R, U` (Section) | `C, R, U` (Subject) | `R` (S — Child view) | `C, R` (S — Submit) |
| **`ExamSchedule` & `GradingScale`** | `R, U` | `C, R, U` | `R, K` | `C, R, U` | `—` | `R` | `R` | `R` (S — Schedule) | `R` (S — Schedule) |
| **`MarkEntry` & `ReportCardBatch`** | `R, X` | `R, A` (Batch run) | `R, K, X` | `R, U, Verify` | `—` | `C, R, Verify` (Sec) | `C, R` (Subj) | `R` (S — Published) | `R` (S — Published) |
| **`MarkCorrectionRequest` (Post-Lock / Grace)** | `R, K` | `R` | `R, K` | `M` | `—` | `M` (Section) | `M` (Subject) | `—` | `—` |
| **Calendar, `Circular` & `MessageDispatchLog`** | `C, R, U` | `C, R, U` | `C, R, K` | `C, R` | `R` (Fee reminders) | `C, R` (Section) | `—` | `R` (S — Targeted) | `R` (S — Targeted) |
| **DPDP `ConsentRecord` (`parental_consents`)** | `R, X` | `R, U` (Verified offline) | `R` | `—` | `—` | `—` | `—` | `C, R, U` (S — Own child) | `—` |

---

## 4. Maker-Checker Approval Rules (`ApprovalRequest` Engine)

**Invariant:** `maker_user_id !== checker_user_id` is strictly enforced at both Policy and Service layers. No single user — including `Principal` or `Organisation Admin` — may approve their own submitted request.

| Workflow / Trigger | Authorized Maker Role(s) | Authorized Checker Role(s) | Transactional & Audit Effect |
| :--- | :--- | :--- | :--- |
| **Fee Concession / Scholarship / Waiver (`ConcessionRequest`)** | `Accountant`, `School Admin` | `Principal`, `Organisation Admin` | Appends Credit `LedgerEntry` inside `DB::transaction()` + SHA-256 `AuditLog`. |
| **Fee Receipt Reversal / Credit Note / Refund (`ReversalEntry`)** | `Accountant` | `Principal`, `Organisation Admin` | Original `FeeReceipt` untouched; posts compensating `ReversalEntry` + `AuditLog`. |
| **Cheque Bounce Penalty Waiver / Manual Reconciliation Write-Off** | `Accountant` | `Principal`, `Organisation Admin` | Resolves `ReconciliationException`, posts balancing `LedgerEntry` + `AuditLog`. |
| **Post-Lock Marks Edit / Grace Marks / Re-evaluation (`MarkCorrectionRequest`)** | `Subject Teacher`, `Class Teacher`, `Vice Principal / Academic Coordinator` | `Principal`, `Organisation Admin` | Records old/new marks in `AuditLog`, recalculates `GradingScale`, re-queues PDF. |
| **Post-Finalization Attendance Override** | `Class Teacher`, `Subject Teacher`, `Vice Principal / Academic Coordinator` | `School Admin`, `Principal` | Updates `AttendanceRecord` with override reason + `AuditLog`. |
| **TC Approval / Certificate Cancellation or Re-Issuance** | `School Admin` | `Principal`, `Organisation Admin` | Verifies zero dues (`FeesFinance`), locks previous cert no. if cancelled + `AuditLog`. |
| **`AcademicSession` Rollover Execution & `PeriodLock` Unlock** | `School Admin`, `Accountant` (Financial lock) | `Principal`, `Organisation Admin` | Unlocks period with time-boxed reason or triggers `Bus::batch` rollover + `AuditLog`. |
| **High-Privilege Role Grant (`Principal` / `Organisation Admin` / `Accountant`)** | `School Admin`, `Organisation Admin` | `Organisation Admin`, `Principal` (distinct actor) | Grants role + records SHA-256 `AuditLog` entry. |

---

## 5. Sensitive PII Reveal ("View Full") Access Matrix

All sensitive columns render **masked by default** in Filament tables, detail views, and API payloads (e.g., `XXXX-XXXX-9012`). Authorized roles see a **"View Full"** button; invoking it synchronously records a `PiiRevealEvent` inside the SHA-256 hash-chained `AuditLog` before returning the decrypted plaintext.

| Sensitive Field / Group | Default UI Display | Roles Permitted "View Full" (Logged via `PiiRevealEvent`) | Explicitly Blocked Roles |
| :--- | :--- | :--- | :--- |
| **`apaar_id` / `udise_pen`** | Masked (`XXXX-XXXX-1234`) | `School Admin`, `Principal`, `Organisation Admin` | `Subject Teacher`, `Accountant`, `Student`, external/offline PWA |
| **`social_category`, `bpl_status` *(Optional, Purpose-Based)*** | Hidden / Masked Badge (`Restricted`) | `School Admin`, `Principal`, `Organisation Admin` *(only when `ConsentRecord` exists & purpose requires RTE/scholarship verification)* | `Class Teacher`, `Subject Teacher`, `Accountant`, `Student` |
| **`blood_group` *(Optional, Purpose-Based)*** | Hidden on general lists; Masked | `School Admin`, `Principal`, `Class Teacher` *(assigned section emergency view only)*, `Parent / Guardian` (own child) | `Accountant`, unrelated teachers, bulk export without Admin authorization |
| **`Guardian` Phone & Residential Address** | Masked on teacher views; **0 bytes in offline PWA IndexedDB** | `Organisation Admin`, `School Admin`, `Principal`, `Accountant` (billing), `Class Teacher` (assigned section only, logged) | `Subject Teacher` (uses portal messaging; never offline PWA), unrelated `Student` / `Parent / Guardian` |
| **`StaffMember` `pan_number`, `bank_account_number`, Salary** | Masked (`XXXXX1234X`) | `Organisation Admin`, `Accountant`, `Principal`, `School Admin` (campus payroll scope), Self (`StaffMember` viewing own profile) | All other teachers, `Parent / Guardian`, `Student` |
| **Raw 12-Digit Aadhaar Number** | **DOES NOT EXIST IN SYSTEM** | **NONE — Strictly Prohibited Across Platform** | **ALL ROLES** |
