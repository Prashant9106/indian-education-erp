# College & University ERP — Day-1 Schema Compatibility Rules (Stage 1 Scope)

**Document Status:** Stage 1 — Schema Compatibility Rules Locked  
**Full College & University PRD:** **DEFERRED TO STAGE 14 (Release 3)**  
**Canonical Terminology:** Strictly governed by [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)

---

## 1. Scope Notice

Per `docs/14-development-roadmap-v1.2.md`, **Release 1 (Stages 6–12)** builds and ships the **School ERP MVP** exclusively. Complete Higher Education / College & University workflows (Faculties, Departments, Programmes, Semester Registration, NEP 2020 / CBCS Credit Audits, Internal/External/Practical Exam Weighting, SGPA/CGPA Calculation, Backlog/Supplementary Handling, Official Transcripts, Internships, Placements, and AISHE deep integration) are **explicitly deferred to Stage 14 (Release 3)**.

However, to guarantee **zero breaking schema rewrites** when Stage 14 activates on the exact same unified codebase, the following **Day-1 Schema & Domain Compatibility Rules** are **LOCKED** during Stage 1 and MUST be enforced in Stage 2 (`docs/07-database-erd.md`) and Releases 0–1.

---

## 2. Locked Day-1 Compatibility Rules

### Rule C1 — Mandatory `subject_enrollments` Decoupling
- **Problem Prevented:** Traditional School ERPs hardcode a rigid 1:many `Class -> Subjects` assumption where every student in `Class X` takes the exact same subjects. That breaks Class 11–12 optional streams in K–12 schools and completely prevents NEP 2020 / CBCS multi-disciplinary electives in Colleges.
- **Day-1 Rule:** Student-to-subject participation MUST ALWAYS be persisted via an explicit `subject_enrollments` table linking:
  - `enrollment_id` (the student's session placement)
  - `subject_id` (the course/subject)
  - `academic_session_id` and `term_id` (nullable or term-scoped for semester electives)
  - `enrollment_type` (`Core`, `Elective`, `Additional`, `Audit` — extensible for NEP Major/Minor/SEC/VAC in Stage 14)
  - `credit_value` (nullable `DECIMAL(4,2)` in Release 1; required for credit-bearing programmes in Stage 14)
- **Downstream Impact:** Period Attendance (`TimetableAttendance`), Homework (`LearningManagement`), and Marks Entry (`ExaminationsResults`) MUST query student eligibility through `subject_enrollments` rather than assuming all students in a `Section` share identical subjects.

### Rule C2 — Generic `AcademicSession` & Multi-Structure `Term` Abstraction
- **Problem Prevented:** Hardcoding "April–March" academic years or fixed "Term 1 / Term 2" columns breaks June–May schools and Semester/Trimester Colleges.
- **Day-1 Rule:**
  - `academic_sessions` MUST use explicit `start_date` and `end_date` with configurable `session_type` and independent `PeriodLock` flags (`is_academically_locked`, `is_financially_locked`).
  - `terms` MUST belong dynamically to `academic_sessions` (`term_type`: `Term`, `Quarter`, `Semester`, `Trimester`, `Annual`) with arbitrary ordering (`sequence_no`) and independent lock dates.

### Rule C3 — Abstract `AcademicUnit` & `Section` / `Batch` Hierarchy + Multi-Campus Support
- **Problem Prevented:** Naming core structural columns inflexibly or baking K–12-only assumptions into `Enrollment` blocks College `Programme`, `Year/Semester`, and `Batch` hierarchies.
- **Day-1 Rule:**
  - `academic_units` (or `classes` modeled with `unit_type` / `academic_level` metadata and optional `department_id` foreign key nullable in Release 1) represents `Class` in School ERP and `Programme` / `Degree Level` in College ERP.
  - `sections` represents `Section` (e.g., `10-A`) in School ERP and `Batch` / `Tutorial Group` in College ERP.
  - All structural and operational tables MUST support `campus_id` inside `TenantDB` so multi-campus Universities/Colleges and multi-wing Schools share identical scoping.

### Rule C4 — Board-Agnostic `GradingScale` & Credit/SGPA Extension Hooks
- **Problem Prevented:** Hardcoding CBSE 8-point grades or percentage averages prevents ICSE/State Boards in Release 1 and 10-point UGC/NEP SGPA/CGPA in Stage 14.
- **Day-1 Rule:**
  - `grading_scales` MUST store configurable threshold bands (`min_percentage`, `max_percentage`, `grade_label`, `grade_point`, `is_passing_grade`, `remarks`) and formula mode (`Percentage`, `GradePointAverage`, `CGPA`) rather than code-level `if/else` grading.
  - `exam_schedules` and `mark_entries` MUST support configurable assessment components (`Theory`, `Practical`, `Internal`, `External`, `Project`) and an `attempt_number` / `is_backlog_attempt` hook (defaulting to `1` / `false` in Release 1, activated for College backlog/ATKT exams in Stage 14).

### Rule C5 — Unified `StaffMember` & Role Extensibility
- **Problem Prevented:** Creating separate `teachers` and `college_faculty` tables duplicates authentication, payroll, leave, and attendance logic.
- **Day-1 Rule:**
  - `StaffFaculty` owns one unified `staff_members` table with configurable `designation`, `staff_category` (`Teaching`, `NonTeaching`, `Visiting`), and nullable `department_id` / `faculty_id` hooks.
  - `IdentityAccess` RBAC uses flexible role definitions (`spatie/laravel-permission`) so adding `Dean / HOD`, `Controller of Examinations`, and `Faculty` roles in Stage 14 requires zero schema changes.

### Rule C6 — Unified Double-Entry Fee Ledger & APAAR/ABC Identity Hooks
- **Day-1 Rule:**
  - `FeesFinance` ledger entries (`LedgerEntry`) use generic `FeeHead` and `FeeInvoice` contracts that accommodate school tuition/transport fees today and semester registration/exam/hostel/caution-deposit fees in Stage 14.
  - `Student` identity already tracks encrypted `apaar_id` + `apaar_id_hash` from Day 1, aligning directly with Higher Education **ABC (Academic Bank of Credits)** ID integration in Stage 15 without schema refactoring.

---

## 3. Capabilities Explicitly Deferred to Stage 14 (Release 3)

The following workflows MUST NOT be implemented during Release 0–2, and their detailed PRDs will be authored inside this document during Stage 14:
1. University Faculty, Academic Department, and Choice-Based Credit System (CBCS) / NEP 2020 Programme Curricula management.
2. Student Semester Registration & Course Add/Drop window workflows.
3. Credit Audit Rules (minimum/maximum credits per semester, prerequisite checks, Major/Minor/Multidisciplinary basket validation).
4. Split Internal Continuous Assessment + External End-Semester + Practical Moderation workflows.
5. SGPA, CGPA, Cumulative Credit Earned computation, Grace Ordinance rules, and Backlog / Supplementary (ATKT) examination cycles.
6. Official University Consolidated Mark Sheets, Provisional Degree Certificates, and Migration Certificates.
7. College Internship Tracking, Campus Placement Drives, Alumni Placement Portal, and AISHE DCF-II data pack exports.
8. Higher Education specific roles (`Dean / HOD`, `Controller of Examinations`, `Placement Officer`, `Faculty`).
