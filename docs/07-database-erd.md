# Database Architecture & Entity-Relationship Design (MySQL 8.4 LTS)

**Document Status:** Stage 2 — Active Specification  
**Authoritative Decisions:** [`ADR-002`](./adr/002-db-per-tenant-and-standalone-mode.md), [`ADR-003`](./adr/003-double-entry-ledger-and-reconciliation.md), [`ADR-004`](./adr/004-dpdp-privacy-and-zero-aadhaar-storage.md)  
**Canonical Terminology:** [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md)  
**Database Engine Lock:** MySQL 8.4 LTS · `InnoDB` · `utf8mb4` / `utf8mb4_unicode_ci` · UTC timestamps

---

## 1. Non-Negotiable Schema & Precision Locks

1. **Single Canonical Currency Type — `BIGINT` (Stored in Paisa):**
   - **ALL** monetary columns across Central and Tenant schemas MUST use **`BIGINT`** storing integer paisa (`1 INR = 100 paisa`; `*_paisa` naming).
   - Never use `FLOAT`, `DOUBLE`, or `DECIMAL` for monetary values. (`DECIMAL` is used strictly for non-monetary ratios, credits, and exam marks such as `pro_rata_factor DECIMAL(5,4)`, `credit_value DECIMAL(4,2)`, and `marks_obtained DECIMAL(6,2)`.)
2. **Strict Connection & Tenancy Separation:**
   - `CentralControlDB` tables belong to `CentralConnection`.
   - `TenantDB` tables belong to `TenantConnection`, **NEVER** contain a `tenant_id` column, and scope branches via `campus_id`.
3. **Zero Raw Aadhaar & Blind-Indexed Encryption:**
   - **Zero** `*aadhaar*` columns anywhere in the schema.
   - Searchable/unique encrypted PII (`apaar_id`, `udise_pen`, `pan_number`, `guardian phone`) stores AES-256-GCM ciphertext in `TEXT` and a 64-char hex **HMAC-SHA256 blind index** in `*_hash` (`CHAR(64)`).
   - `social_category`, `bpl_status`, and `blood_group` on `students` are strictly nullable, optional, purpose-based, and access-restricted.
4. **Immutability & MySQL 8.4 DDL Safety:**
   - `audit_logs`, `central_audit_logs`, `ledger_entries`, and `fee_receipts` omit `updated_at` and have `UPDATE`/`DELETE` DB privileges revoked.
   - Migrations never assume `DB::transaction()` DDL rollback; every tenant migration defines an explicit `down()` method.

---

## 2. Central Control Database (`CentralControlDB` — `CentralConnection`)

### 2.1 Mermaid ERD (Central Control DB)

```mermaid
erDiagram
    organisations ||--o{ tenants : owns
    tenants ||--o{ domains : routes
    tenants ||--o{ subscriptions : subscribes
    tenants ||--o{ module_flags : configures
    tenants ||--|| tenant_message_credits : tracks
    tenants ||--o{ migration_checkpoints : checkpoints
    platform_users ||--o{ central_audit_logs : logs

    organisations {
        bigint id PK
        char public_uuid UK
        varchar name
        varchar registration_number
        varchar status
    }
    tenants {
        varchar id PK
        bigint organisation_id FK
        varchar name
        varchar slug UK
        varchar status
        json data
    }
    domains {
        bigint id PK
        varchar tenant_id FK
        varchar domain UK
        boolean is_primary
        boolean is_custom_domain
        varchar ssl_status
    }
    platform_users {
        bigint id PK
        varchar name
        varchar email UK
        varchar password
        text two_factor_secret
        boolean is_active
    }
    subscriptions {
        bigint id PK
        varchar tenant_id FK
        varchar plan_code
        varchar billing_cycle
        int student_cap
        bigint price_paisa
        varchar status
    }
    module_flags {
        bigint id PK
        varchar tenant_id FK
        varchar module_key
        boolean is_enabled
        json config
    }
    tenant_message_credits {
        bigint id PK
        varchar tenant_id UK
        int remaining_credits
        int total_allocated
        timestamp halted_at
    }
    migration_checkpoints {
        bigint id PK
        char batch_uuid
        varchar tenant_id FK
        varchar migration_name
        varchar direction
        varchar status
    }
    central_audit_logs {
        bigint id PK
        bigint platform_user_id FK
        varchar event_type
        varchar target_tenant_id
        char previous_hash
        char row_hash UK
    }
```

### 2.2 Central Control DB Table Specifications

| Table | Purpose & Key Columns | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`organisations`** | Legal trusts/societies (`id`, `public_uuid`, `name`, `registration_number`, `primary_email`, `status`, timestamps) | `UNIQUE(public_uuid)` |
| **`tenants`** | `stancl/tenancy` Institution registry (`id` VARCHAR(64) PK, `organisation_id` FK, `name`, `slug`, `status` [`Active\|Trial\|Suspended\|Archived`], `tenancy_db_name`, `data` JSON, timestamps) | `UNIQUE(slug)`, `INDEX(organisation_id, status)` |
| **`domains`** | Subdomains & verified custom domains (`id`, `tenant_id` FK, `domain`, `is_primary`, `is_custom_domain`, `verification_token`, `ssl_status`, timestamps) | `UNIQUE(domain)`, `INDEX(tenant_id, is_primary)` |
| **`platform_users`** | Central `Super Admin` credentials (`id`, `name`, `email`, `password`, `two_factor_secret`, `two_factor_recovery_codes`, `two_factor_confirmed_at`, `is_active`, timestamps) + central Spatie RBAC tables (`central_roles`, `central_permissions`, `central_model_has_roles`) | `UNIQUE(email)` |
| **`subscriptions`** | SaaS billing plans (`id`, `tenant_id` FK, `plan_code`, `billing_cycle` [`Monthly\|Yearly`], `student_cap`, `price_paisa` **`BIGINT`**, `starts_at`, `ends_at`, `status`, timestamps) | `INDEX(tenant_id, status, ends_at)` |
| **`module_flags`** | Per-institution module activation (`id`, `tenant_id` FK, `module_key`, `is_enabled`, `config` JSON, timestamps) | `UNIQUE(tenant_id, module_key)` |
| **`tenant_message_credits`** | Stage 12 central credit balance (`id`, `tenant_id` FK, `remaining_credits` INT, `total_allocated` INT, `halted_at`, `updated_by_platform_user_id` FK, timestamps) | `UNIQUE(tenant_id)` |
| **`migration_checkpoints`** | Resumable Tenant Migration Runner state (`id`, `batch_uuid` CHAR(36), `tenant_id` FK, `migration_name`, `direction` [`up\|down`], `status` [`pending\|running\|completed\|failed`], `error_message` TEXT, `attempted_at`, `completed_at`, timestamps) | `UNIQUE(batch_uuid, tenant_id, migration_name)`, `INDEX(batch_uuid, status)` |
| **`central_audit_logs`** | Append-only SHA-256 hash-chained platform actions (`id`, `platform_user_id` FK, `event_type`, `target_tenant_id`, `metadata` JSON, `ip_address`, `previous_hash` CHAR(64), `row_hash` CHAR(64), `created_at` — no `updated_at`) | `UNIQUE(row_hash)`, `INDEX(target_tenant_id, created_at)` |

---

## 3. Tenant Institution Database (`TenantDB` — `TenantConnection`)

**Invariant:** Zero `tenant_id` columns appear in any table below. Multi-campus institutions partition data inside `TenantDB` via `campus_id`.

### 3.1 Mermaid ERD — Governance, Academics, Admissions & Staff

```mermaid
erDiagram
    campuses ||--o{ users : scopes
    campuses ||--o{ academic_units : hosts
    campuses ||--o{ enrollments : tracks
    users ||--o{ approval_requests : makes
    users ||--o{ audit_logs : triggers
    audit_logs ||--o{ pii_reveal_events : details

    academic_sessions ||--o{ terms : divides
    academic_sessions ||--o{ sections : runs
    academic_sessions ||--o{ enrollments : binds
    boards ||--o{ academic_units : affiliates
    academic_units ||--o{ sections : partitions
    subjects ||--o{ subject_enrollments : maps
    enrollments ||--o{ subject_enrollments : elects

    students ||--o{ enrollments : placed_in
    guardians ||--o{ guardian_student : links
    students ||--o{ guardian_student : linked_to
    guardians ||--o{ parental_consents : grants
    students ||--o{ certificates : receives
    staff_members ||--o{ teacher_allocations : assigned_to
    sections ||--o{ teacher_allocations : receives

    campuses {
        bigint id PK
        varchar code UK
        varchar name
        boolean is_default
    }
    users {
        bigint id PK
        bigint campus_id FK
        varchar user_type
        varchar name
        varchar email UK
        boolean is_active
    }
    approval_requests {
        bigint id PK
        bigint campus_id FK
        varchar request_type
        bigint maker_user_id FK
        bigint checker_user_id FK
        varchar status
    }
    audit_logs {
        bigint id PK
        bigint campus_id FK
        bigint actor_user_id FK
        varchar event_type
        char previous_hash
        char row_hash UK
    }
    academic_sessions {
        bigint id PK
        varchar code UK
        date start_date
        date end_date
        boolean is_academically_locked
        boolean is_financially_locked
    }
    terms {
        bigint id PK
        bigint academic_session_id FK
        varchar term_type
        int sequence_no
        boolean is_locked
    }
    academic_units {
        bigint id PK
        bigint campus_id FK
        bigint board_id FK
        bigint department_id
        varchar unit_type
        varchar code
    }
    sections {
        bigint id PK
        bigint campus_id FK
        bigint academic_session_id FK
        bigint academic_unit_id FK
        varchar section_type
        varchar name
    }
    students {
        bigint id PK
        char public_uuid UK
        bigint campus_id FK
        varchar admission_number UK
        varchar scholar_register_number UK
        text apaar_id
        char apaar_id_hash UK
        varchar social_category
        boolean bpl_status
        varchar blood_group
        varchar lifecycle_state
    }
    enrollments {
        bigint id PK
        bigint student_id FK
        bigint campus_id FK
        bigint academic_session_id FK
        bigint academic_unit_id FK
        bigint section_id FK
        varchar status
    }
    subject_enrollments {
        bigint id PK
        bigint enrollment_id FK
        bigint subject_id FK
        bigint academic_session_id FK
        bigint term_id FK
        varchar enrollment_type
        decimal credit_value
    }
```

### 3.2 Mermaid ERD — Attendance, Double-Entry Ledger, LMS, Exams & Comms

```mermaid
erDiagram
    sections ||--o{ timetable_slots : schedules
    timetable_slots ||--o{ substitution_assignments : covers
    timetable_slots ||--o{ attendance_batches : logs
    attendance_batches ||--o{ attendance_records : contains

    fee_structures ||--o{ fee_structure_items : defines
    fee_heads ||--o{ fee_structure_items : categorizes
    enrollments ||--o{ fee_invoices : billed
    fee_invoices ||--o{ fee_invoice_items : itemizes
    payment_transactions ||--o{ fee_receipts : settles
    fee_receipts ||--o{ fee_receipt_allocations : allocates
    fee_invoices ||--o{ fee_receipt_allocations : paid_by
    payment_transactions ||--o{ reconciliation_exceptions : flags
    students ||--o{ ledger_entries : posts

    sections ||--o{ homework_assignments : assigns
    homework_assignments ||--o{ homework_submissions : collects
    grading_scales ||--o{ exam_schedules : evaluates
    exam_schedules ||--o{ mark_entries : records
    subject_enrollments ||--o{ mark_entries : scored_in
    mark_entries ||--o{ mark_correction_requests : corrects
    report_card_batches ||--o{ report_cards : generates

    parental_consents ||--o{ message_dispatch_logs : authorizes

    attendance_batches {
        bigint id PK
        bigint campus_id FK
        bigint section_id FK
        date attendance_date
        char client_sync_id UK
        boolean is_finalized
        varchar conflict_status
    }
    fee_invoices {
        bigint id PK
        bigint campus_id FK
        bigint enrollment_id FK
        varchar invoice_number UK
        bigint total_paisa
        bigint paid_paisa
        varchar status
    }
    payment_transactions {
        bigint id PK
        char public_uuid UK
        bigint campus_id FK
        varchar idempotency_key UK
        varchar gateway_payment_id UK
        bigint total_amount_paisa
        varchar status
    }
    fee_receipts {
        bigint id PK
        varchar receipt_number UK
        bigint payment_transaction_id FK
        bigint student_id FK
        bigint amount_paisa
        varchar receipt_status
    }
    ledger_entries {
        bigint id PK
        bigint campus_id FK
        char transaction_group_uuid
        bigint student_id FK
        varchar entry_type
        bigint amount_paisa
        bigint reversed_receipt_id FK
    }
    mark_entries {
        bigint id PK
        bigint exam_schedule_id FK
        bigint subject_enrollment_id FK
        tinyint attempt_number
        boolean is_backlog_attempt
        decimal marks_obtained
        varchar status
    }
```

---

## 4. Complete Tenant Institution DB Table Specifications (`TenantConnection`)

### 4.1 Campus, Identity, Maker-Checker, Audit & DPDP Consent (`PlatformAdministration` & `IdentityAccess`)

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`campuses`** | `id`, `code`, `name`, `address`, `phone`, `shift_config` JSON, `is_default`, `is_active`, timestamps | `UNIQUE(code)` |
| **`users`** | `id`, `campus_id` nullable FK (null for cross-campus `Organisation Admin` or multi-campus `Guardian`), `user_type` [`Staff\|Guardian\|Student`], `name`, `email` nullable, `phone_encrypted` TEXT nullable, `phone_hash` CHAR(64) nullable, `password`, `two_factor_secret` TEXT nullable, `two_factor_confirmed_at`, `is_active`, `last_login_at`, timestamps | `UNIQUE(email)`, `INDEX(phone_hash)`, `INDEX(campus_id, user_type)` |
| **`campus_user`** | `id`, `user_id` FK, `campus_id` FK, `is_primary`, timestamps | `UNIQUE(user_id, campus_id)` |
| **`personal_access_tokens` & Spatie RBAC** | Standard Sanctum `personal_access_tokens` + Spatie `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions` | Standard Spatie + Sanctum composite indexes |
| **`approval_requests`** | `id`, `campus_id` nullable FK, `request_type` VARCHAR(64), `target_module` VARCHAR(64), `target_entity_type` VARCHAR(128), `target_entity_id` BIGINT, `maker_user_id` FK, `checker_user_id` nullable FK, `before_payload` JSON, `proposed_payload` JSON, `maker_reason` TEXT, `checker_remarks` TEXT nullable, `status` [`Pending\|Approved\|Rejected\|Cancelled\|Expired`], `expires_at` nullable, `decided_at` nullable, timestamps | `INDEX(status, campus_id, request_type)`, `INDEX(target_entity_type, target_entity_id)` |
| **`audit_logs`** | `id`, `campus_id` nullable FK, `actor_user_id` nullable FK, `actor_role` VARCHAR(64) nullable, `event_type` VARCHAR(64), `target_type` VARCHAR(128) nullable, `target_id` BIGINT nullable, `metadata` JSON (scrubbed of PII), `ip_address` VARCHAR(45), `user_agent` VARCHAR(255), `previous_hash` CHAR(64), `row_hash` CHAR(64), `exported_at` nullable, `created_at` (no `updated_at`) | `UNIQUE(row_hash)`, `INDEX(event_type, created_at)`, `INDEX(actor_user_id, created_at)` |
| **`pii_reveal_events`** | `id`, `audit_log_id` FK, `actor_user_id` FK, `target_type` VARCHAR(128), `target_id` BIGINT, `field_name` VARCHAR(64), `reason` VARCHAR(255) nullable, `created_at` | `INDEX(actor_user_id, created_at)`, `INDEX(target_type, target_id)` |
| **`parental_consents`** | `id`, `guardian_id` FK, `student_id` nullable FK, `purpose_code` VARCHAR(64), `channel` [`Push\|WhatsApp\|SMS\|Demographics\|Media`], `is_granted` BOOLEAN, `granted_at` nullable, `revoked_at` nullable, `verification_method` VARCHAR(32), `consent_version` VARCHAR(16), `ip_address` VARCHAR(45) nullable, timestamps | `INDEX(guardian_id, student_id, purpose_code, channel)` |

### 4.2 Academics & Day-1 College Compatibility (`Academics`)

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`academic_sessions`** | `id`, `code`, `name`, `session_type` [`Annual\|Semester\|Custom`], `start_date` DATE, `end_date` DATE, `is_current` BOOLEAN, `is_academically_locked` BOOLEAN, `is_financially_locked` BOOLEAN, `locked_at` nullable, timestamps | `UNIQUE(code)`, `INDEX(is_current, start_date)` |
| **`terms`** | `id`, `academic_session_id` FK, `name`, `term_type` [`Term\|Quarter\|Semester\|Trimester\|Annual`], `sequence_no` TINYINT, `start_date` DATE, `end_date` DATE, `is_locked` BOOLEAN, timestamps | `UNIQUE(academic_session_id, sequence_no)` |
| **`boards`** | `id`, `code`, `name`, `affiliation_number` nullable, `config` JSON, timestamps | `UNIQUE(code)` |
| **`academic_units`** | `id`, `campus_id` FK, `board_id` nullable FK, `department_id` nullable BIGINT *(Stage 14 College FK hook)*, `unit_type` [`Class\|Programme\|Year`], `code`, `name`, `sequence_order` INT, `is_terminal_unit` BOOLEAN, `is_active` BOOLEAN, timestamps | `UNIQUE(campus_id, code)`, `INDEX(campus_id, sequence_order)` |
| **`sections`** | `id`, `campus_id` FK, `academic_session_id` FK, `academic_unit_id` FK, `section_type` [`Section\|Batch`], `name`, `capacity` SMALLINT, `class_teacher_staff_id` nullable FK, timestamps | `UNIQUE(academic_session_id, academic_unit_id, name)` |
| **`subjects`** | `id`, `code`, `name`, `subject_type` [`Core\|Elective\|CoScholastic\|Practical`], `default_credits` DECIMAL(4,2) nullable *(College C4/C1 hook)*, `is_active`, timestamps | `UNIQUE(code)` |
| **`subject_groups`** | `id`, `academic_unit_id` FK, `name`, `stream_code` nullable, timestamps | `INDEX(academic_unit_id)` |
| **`subject_group_items`** | `id`, `subject_group_id` FK, `subject_id` FK, `is_mandatory` BOOLEAN, timestamps | `UNIQUE(subject_group_id, subject_id)` |
| **`enrollments`** | `id`, `student_id` FK, `campus_id` FK, `academic_session_id` FK, `academic_unit_id` FK, `section_id` FK, `roll_number` VARCHAR(16) nullable, `status` [`Active\|Promoted\|Detained\|Transferred\|Alumni`], `effective_from` DATE, `effective_to` DATE nullable, timestamps | `UNIQUE(student_id, academic_session_id)`, `INDEX(campus_id, academic_session_id, section_id, status)` |
| **`subject_enrollments`** | `id`, `enrollment_id` FK, `subject_id` FK, `academic_session_id` FK, `term_id` nullable FK, `enrollment_type` [`Core\|Elective\|Additional\|Audit`], `credit_value` DECIMAL(4,2) nullable, `is_active` BOOLEAN, timestamps | `UNIQUE(enrollment_id, subject_id, academic_session_id, term_id)`, `INDEX(subject_id, academic_session_id)` |
| **`promotion_rules`** | `id`, `academic_session_id` FK, `academic_unit_id` nullable FK, `min_attendance_pct` DECIMAL(5,2), `rules_json` JSON, timestamps | `INDEX(academic_session_id, academic_unit_id)` |
| **`period_locks`** | `id`, `academic_session_id` FK, `term_id` nullable FK, `lock_scope` [`Academic\|Financial`], `is_locked` BOOLEAN, `locked_by_user_id` FK, `locked_at`, `unlock_approval_request_id` nullable FK, timestamps | `INDEX(academic_session_id, lock_scope, is_locked)` |

### 4.3 Admissions, Students, Guardians, Staff & Certificates (`AdmissionsStudents` & `StaffFaculty`)

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`admission_enquiries`** | `id`, `campus_id` FK, `academic_session_id` FK, `target_academic_unit_id` FK, `applicant_name`, `guardian_name`, `phone_encrypted` TEXT, `phone_hash` CHAR(64), `source`, `status` [`New\|Contacted\|Converted\|Closed`], timestamps | `INDEX(campus_id, academic_session_id, status)`, `INDEX(phone_hash)` |
| **`admission_applications`** | `id`, `enquiry_id` nullable FK, `campus_id` FK, `academic_session_id` FK, `target_academic_unit_id` FK, `application_number`, `applicant_data` JSON, `status` [`Applied\|Verified\|Admitted\|Rejected\|Withdrawn`], `verified_by_user_id` nullable FK, `admitted_student_id` nullable FK, `effective_joining_date` DATE nullable, timestamps | `UNIQUE(application_number)`, `INDEX(campus_id, academic_session_id, status)` |
| **`students`** | `id`, `public_uuid` CHAR(36), `campus_id` FK, `user_id` nullable FK, `admission_number`, `scholar_register_number` nullable, `first_name`, `last_name`, `dob` DATE, `gender` [`Male\|Female\|Other`], **`apaar_id`** TEXT encrypted nullable, **`apaar_id_hash`** CHAR(64) nullable, `apaar_verified_at` nullable, **`udise_pen`** TEXT encrypted nullable, **`udise_pen_hash`** CHAR(64) nullable, **`social_category`** VARCHAR(32) nullable *(optional, purpose-based, restricted)*, **`bpl_status`** BOOLEAN nullable *(optional, purpose-based, restricted)*, **`blood_group`** VARCHAR(8) nullable *(optional, purpose-based, restricted)*, `lifecycle_state` [`Enquiry\|Applied\|Verified\|Admitted\|Active\|Promoted\|Transferred\|Alumni`], `exit_date` DATE nullable, `exit_reason` VARCHAR(32) nullable, timestamps — **ZERO Aadhaar columns** | `UNIQUE(public_uuid)`, `UNIQUE(admission_number)`, `UNIQUE(scholar_register_number)`, `UNIQUE(apaar_id_hash)`, `UNIQUE(udise_pen_hash)`, `INDEX(campus_id, lifecycle_state)` |
| **`guardians`** | `id`, `public_uuid` CHAR(36), `user_id` nullable FK, `full_name`, `phone_encrypted` TEXT, **`phone_hash`** CHAR(64), `email_encrypted` TEXT nullable, `address_encrypted` TEXT nullable, `occupation` nullable, timestamps | `UNIQUE(public_uuid)`, `INDEX(phone_hash)` |
| **`guardian_student`** | `id`, `guardian_id` FK, `student_id` FK, `relationship_type` [`Father\|Mother\|LegalGuardian`], `is_primary_contact` BOOLEAN, `is_primary_payer` BOOLEAN, `can_view_results` BOOLEAN, timestamps | `UNIQUE(guardian_id, student_id)`, `INDEX(student_id)` |
| **`student_documents`** | `id`, `student_id` nullable FK, `admission_application_id` nullable FK, `document_type`, `s3_path`, `original_filename`, `mime_type`, `size_bytes` BIGINT UNSIGNED, `verified_by_user_id` nullable FK, timestamps | `INDEX(student_id)`, `INDEX(admission_application_id)` |
| **`certificate_templates`** | `id`, `campus_id` nullable FK, `cert_type` [`TransferCertificate\|Bonafide\|Character`], `name`, `html_template` LONGTEXT, `placeholders_schema` JSON, `is_active` BOOLEAN, timestamps | `INDEX(cert_type, is_active)` |
| **`certificates`** | `id`, `campus_id` FK, `student_id` FK, `certificate_template_id` FK, `certificate_number`, `cert_type`, `issued_at`, `issued_by_user_id` FK, `approval_request_id` nullable FK, `s3_path`, `status` [`Issued\|Cancelled\|Reissued`], `cancelled_reason` TEXT nullable, timestamps | `UNIQUE(certificate_number)`, `INDEX(student_id, cert_type, status)` |
| **`staff_members`** | `id`, `public_uuid` CHAR(36), `user_id` nullable FK, `primary_campus_id` FK, `employee_code`, `full_name`, `staff_category` [`Teaching\|NonTeaching\|Visiting`], `designation`, `department_id` nullable BIGINT *(Stage 14 hook)*, `qualification`, `joining_date` DATE, **`pan_number`** TEXT encrypted nullable, **`pan_number_hash`** CHAR(64) nullable, **`bank_account_number`** TEXT encrypted nullable, `ifsc_code` VARCHAR(16) nullable, `base_salary_paisa_encrypted` TEXT nullable, `is_active` BOOLEAN, timestamps | `UNIQUE(public_uuid)`, `UNIQUE(employee_code)`, `UNIQUE(pan_number_hash)`, `INDEX(primary_campus_id, staff_category, is_active)` |
| **`teacher_allocations`** | `id`, `campus_id` FK, `academic_session_id` FK, `staff_member_id` FK, `academic_unit_id` FK, `section_id` FK, `subject_id` nullable FK, `allocation_role` [`ClassTeacher\|SubjectTeacher`], timestamps | `UNIQUE(academic_session_id, section_id, subject_id, allocation_role, staff_member_id)` |

### 4.4 Timetable & Resilient Offline Attendance (`TimetableAttendance`)

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`shift_schedules`** | `id`, `campus_id` FK, `name`, `shift_start_time` TIME, `leave_cutoff_time` TIME, `max_substitutions_per_day` TINYINT, `substitution_rules` JSON, timestamps | `INDEX(campus_id)` |
| **`timetable_slots`** | `id`, `campus_id` FK, `academic_session_id` FK, `section_id` FK, `subject_id` FK, `staff_member_id` FK, `day_of_week` TINYINT, `period_no` TINYINT, `start_time` TIME, `end_time` TIME, `room_code` VARCHAR(32) nullable, timestamps | `UNIQUE(academic_session_id, section_id, day_of_week, period_no)`, `UNIQUE(academic_session_id, staff_member_id, day_of_week, period_no)` |
| **`staff_leaves`** | `id`, `campus_id` FK, `staff_member_id` FK, `leave_date_from` DATE, `leave_date_to` DATE, `leave_type`, `reason`, `status` [`Pending\|Approved\|Rejected`], `approved_by_user_id` nullable FK, timestamps | `INDEX(staff_member_id, leave_date_from, leave_date_to, status)` |
| **`substitution_assignments`** | `id`, `campus_id` FK, `timetable_slot_id` FK, `substitution_date` DATE, `absent_staff_id` FK, `substitute_staff_id` FK, `assigned_by_user_id` FK, `status` [`Assigned\|Accepted\|Completed\|Cancelled`], timestamps | `UNIQUE(timetable_slot_id, substitution_date)`, `INDEX(substitute_staff_id, substitution_date)` |
| **`attendance_batches`** | `id`, `campus_id` FK, `academic_session_id` FK, `section_id` FK, `subject_id` nullable FK, `timetable_slot_id` nullable FK, `attendance_date` DATE, `attendance_scope` [`Daily\|Period`], **`client_sync_id`** CHAR(36) nullable, `source` [`Web\|OfflinePWA`], `marked_by_user_id` FK, `is_finalized` BOOLEAN, `finalized_by_user_id` nullable FK, `finalized_at` nullable, `conflict_status` [`Accepted\|ServerWinsRejected`], `rejection_reason` VARCHAR(255) nullable, timestamps | `UNIQUE(client_sync_id)`, `INDEX(campus_id, section_id, attendance_date, attendance_scope, is_finalized)` |
| **`attendance_records`** | `id`, `attendance_batch_id` FK, `student_id` FK, `enrollment_id` FK, `status` [`Present\|Absent\|Late\|HalfDay\|Excused`], `remarks` nullable, timestamps | `UNIQUE(attendance_batch_id, student_id)`, `INDEX(enrollment_id)` |
| **`staff_attendance_records`** | `id`, `campus_id` FK, `staff_member_id` FK, `attendance_date` DATE, `status` [`Present\|Absent\|HalfDay\|OnLeave`], `check_in_at` nullable, `check_out_at` nullable, `marked_by_user_id` FK, timestamps | `UNIQUE(staff_member_id, attendance_date)` |

### 4.5 Double-Entry Financial Ledger & Reconciliation (`FeesFinance`)

> **Strict Currency Lock:** Every monetary column in this section is **`BIGINT`** (integer paisa, `*_paisa`). Zero `FLOAT`, `DOUBLE`, or `DECIMAL` money columns.

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`fee_heads`** | `id`, `code`, `name`, `head_type` [`Revenue\|Deposit\|Penalty`], `tally_ledger_name`, `is_pro_rata_eligible` BOOLEAN, `is_active` BOOLEAN, timestamps | `UNIQUE(code)` |
| **`fee_structures`** | `id`, `campus_id` FK, `academic_session_id` FK, `academic_unit_id` FK, `name`, `frequency` [`OneTime\|Monthly\|Quarterly\|Term\|Annual`], `late_fee_rule` JSON, timestamps | `INDEX(campus_id, academic_session_id, academic_unit_id)` |
| **`fee_structure_items`** | `id`, `fee_structure_id` FK, `fee_head_id` FK, **`amount_paisa` BIGINT**, `installment_no` TINYINT, `due_date` DATE, timestamps | `INDEX(fee_structure_id, installment_no)` |
| **`fee_invoices`** | `id`, `campus_id` FK, `academic_session_id` FK, `enrollment_id` FK, `student_id` FK, `invoice_number`, `installment_label`, `due_date` DATE, **`subtotal_paisa` BIGINT**, **`discount_paisa` BIGINT**, **`late_fee_paisa` BIGINT**, **`total_paisa` BIGINT**, **`paid_paisa` BIGINT**, `status` [`Open\|PartiallyPaid\|Paid\|Cancelled`], `is_arrear_carry_forward` BOOLEAN, timestamps | `UNIQUE(invoice_number)`, `INDEX(student_id, status, due_date)`, `INDEX(campus_id, academic_session_id)` |
| **`fee_invoice_items`** | `id`, `fee_invoice_id` FK, `fee_head_id` FK, `description`, **`amount_paisa` BIGINT**, `pro_rata_factor` DECIMAL(5,4) *(ratio, non-monetary)*, timestamps | `INDEX(fee_invoice_id)` |
| **`payment_transactions`** | `id`, `public_uuid` CHAR(36), `campus_id` FK, `guardian_id` nullable FK, `payer_user_id` nullable FK, **`idempotency_key`** VARCHAR(128), `gateway_name`, `gateway_order_id` nullable, **`gateway_payment_id`** nullable, `virtual_account_ref` nullable, `payment_mode` [`UPI\|Card\|NetBanking\|VirtualAccount\|Cash\|Cheque\|DD`], `cheque_number` nullable, `cheque_date` DATE nullable, `bank_name` nullable, **`total_amount_paisa` BIGINT**, `status` [`Initiated\|Pending\|Captured\|Failed\|TimedOut\|Abandoned\|Bounced`], `gateway_payload` JSON, `captured_at` nullable, `bounced_at` nullable, `bounce_reason` nullable, timestamps | `UNIQUE(public_uuid)`, `UNIQUE(idempotency_key)`, `UNIQUE(gateway_payment_id)`, `INDEX(status, created_at)`, `INDEX(virtual_account_ref)` |
| **`fee_receipts`** | `id`, `receipt_number`, `campus_id` FK, `payment_transaction_id` FK, `student_id` FK, `guardian_id` nullable FK, **`amount_paisa` BIGINT**, `receipt_status` [`Posted\|Reversed\|ReversedByChequeBounce`], `issued_by_user_id` nullable FK, `issued_at` TIMESTAMP, `s3_pdf_path` nullable, `created_at` *(NO `updated_at`; immutable)* | `UNIQUE(receipt_number)`, `INDEX(payment_transaction_id)`, `INDEX(student_id, issued_at)` |
| **`fee_receipt_allocations`** | `id`, `fee_receipt_id` FK, `fee_invoice_id` FK, **`allocated_paisa` BIGINT**, `created_at` *(supports single-checkout sibling payment splits)* | `UNIQUE(fee_receipt_id, fee_invoice_id)` |
| **`ledger_entries`** | `id`, `campus_id` FK, `academic_session_id` FK, `transaction_group_uuid` CHAR(36), `entry_date` DATE, `student_id` nullable FK, `account_code` VARCHAR(32), `entry_type` [`Debit\|Credit`], **`amount_paisa` BIGINT**, `source_type` VARCHAR(64), `source_id` BIGINT, `reversed_receipt_id` nullable FK, `approval_request_id` nullable FK, `narration` VARCHAR(255), `created_by_user_id` nullable FK, `created_at` *(NO `updated_at`; append-only)* | `INDEX(transaction_group_uuid)`, `INDEX(student_id, entry_date)`, `INDEX(campus_id, academic_session_id, account_code)` |
| **`reconciliation_exceptions`** | `id`, `campus_id` FK, `payment_transaction_id` nullable FK, `exception_type` [`WebhookMismatch\|TimeoutPending\|DuplicateOrOverpayment\|OrphanVirtualCredit\|ChequeBounce`], **`expected_paisa` BIGINT**, **`received_paisa` BIGINT**, `status` [`Open\|Investigating\|Resolved\|WrittenOff`], `resolution_notes` TEXT nullable, `resolved_by_user_id` nullable FK, `approval_request_id` nullable FK, timestamps | `INDEX(campus_id, status, exception_type)` |
| **`cash_counter_closings`** | `id`, `campus_id` FK, `closing_date` DATE, `shift_label`, **`cash_total_paisa` BIGINT**, **`upi_total_paisa` BIGINT**, **`cheque_total_paisa` BIGINT**, **`physical_cash_counted_paisa` BIGINT**, **`variance_paisa` BIGINT**, `closed_by_user_id` FK, `verified_by_user_id` nullable FK, timestamps | `UNIQUE(campus_id, closing_date, shift_label)` |
| **`financial_period_locks`** | `id`, `academic_session_id` FK, `lock_start_date` DATE, `lock_end_date` DATE, `is_locked` BOOLEAN, `locked_by_user_id` FK, `approval_request_id` nullable FK, timestamps | `INDEX(academic_session_id, is_locked)` |

### 4.6 Learning Management, Examinations & Communication (`LearningManagement`, `ExaminationsResults`, `CommunicationCalendar`)

| Table | Key Columns (Types & Purpose) | Critical Indexes & Constraints |
| :--- | :--- | :--- |
| **`homework_assignments`** | `id`, `campus_id` FK, `academic_session_id` FK, `section_id` FK, `subject_id` FK, `staff_member_id` FK, `title`, `instructions` TEXT, `due_at` TIMESTAMP, `attachment_s3_path` nullable, timestamps | `INDEX(campus_id, section_id, due_at)` |
| **`homework_submissions`** | `id`, `homework_assignment_id` FK, `student_id` FK, `submission_text` TEXT nullable, `attachment_s3_path` nullable, `submitted_at` TIMESTAMP, `status` [`Submitted\|Reviewed\|Resubmit`], `teacher_remarks` TEXT nullable, `reviewed_by_user_id` nullable FK, timestamps | `UNIQUE(homework_assignment_id, student_id)` |
| **`grading_scales`** | `id`, `board_id` nullable FK, `name`, `formula_mode` [`Percentage\|GradePointAverage\|CGPA`], `bands_json` JSON, `is_default` BOOLEAN, timestamps | `INDEX(board_id, is_default)` |
| **`exam_schedules`** | `id`, `campus_id` FK, `academic_session_id` FK, `term_id` FK, `academic_unit_id` FK, `subject_id` FK, `grading_scale_id` FK, `exam_name`, `component_type` [`Theory\|Practical\|Internal\|External\|Project\|Combined`], `max_marks` DECIMAL(6,2), `pass_marks` DECIMAL(6,2), `weightage_pct` DECIMAL(5,2), `exam_date` DATE, `lock_deadline_at` TIMESTAMP, `is_locked` BOOLEAN, timestamps | `INDEX(campus_id, academic_session_id, term_id, academic_unit_id)` |
| **`mark_entries`** | `id`, `exam_schedule_id` FK, `subject_enrollment_id` FK, `student_id` FK, `attempt_number` TINYINT DEFAULT 1 *(College backlog hook)*, `is_backlog_attempt` BOOLEAN DEFAULT FALSE, `marks_obtained` DECIMAL(6,2) nullable, `is_absent` BOOLEAN, `computed_grade` VARCHAR(8) nullable, `grade_point` DECIMAL(4,2) nullable, `status` [`Draft\|Verified\|Locked`], `entered_by_user_id` FK, `verified_by_user_id` nullable FK, `locked_at` nullable, timestamps | `UNIQUE(exam_schedule_id, student_id, attempt_number)`, `INDEX(subject_enrollment_id)` |
| **`mark_correction_requests`** | `id`, `mark_entry_id` FK, `approval_request_id` FK, `old_marks` DECIMAL(6,2) nullable, `new_marks` DECIMAL(6,2), `correction_type` [`PostLockEdit\|GraceMarks\|ReEvaluation`], `justification` TEXT, timestamps | `INDEX(mark_entry_id)`, `UNIQUE(approval_request_id)` |
| **`report_card_batches`** | `id`, `campus_id` FK, `academic_session_id` FK, `term_id` FK, `academic_unit_id` FK, `bus_batch_id` VARCHAR(64), `total_students` INT, `processed_students` INT, `failed_students` INT, `status` [`Queued\|Processing\|Completed\|PartiallyFailed\|Failed`], `initiated_by_user_id` FK, timestamps | `INDEX(bus_batch_id)`, `INDEX(campus_id, term_id, status)` |
| **`report_cards`** | `id`, `report_card_batch_id` FK, `student_id` FK, `enrollment_id` FK, `term_id` FK, `version` INT DEFAULT 1, `s3_pdf_path`, `summary_payload_json` JSON, `published_at` nullable, timestamps | `UNIQUE(enrollment_id, term_id, version)`, `INDEX(student_id, term_id)` |
| **`school_calendar_events`** | `id`, `campus_id` nullable FK, `academic_session_id` FK, `title`, `title_hi` nullable, `event_type` [`Holiday\|Exam\|PTM\|Event`], `starts_at`, `ends_at`, `audience_scope` JSON, timestamps | `INDEX(academic_session_id, starts_at)` |
| **`circulars`** | `id`, `campus_id` nullable FK, `title`, `title_hi` nullable, `body` TEXT, `body_hi` TEXT nullable, `target_audience` JSON, `attachment_s3_path` nullable, `published_by_user_id` FK, `published_at` nullable, timestamps | `INDEX(campus_id, published_at)` |
| **`notification_templates`** | `id`, `template_key`, `channel` [`Push\|WhatsApp\|SMS`], `provider_template_id` nullable, `dlt_template_id` nullable, `dlt_entity_id` nullable, `content_en` TEXT, `content_hi` TEXT nullable, `is_approved` BOOLEAN, timestamps | `UNIQUE(template_key, channel)` |
| **`message_dispatch_logs`** | `id`, `campus_id` FK, `recipient_user_id` nullable FK, `guardian_id` nullable FK, `consent_record_id` nullable FK, `channel` [`Push\|WhatsApp\|SMS`], `template_key`, `provider_message_id` nullable, `credit_cost` INT DEFAULT 0, `delivery_status` [`Queued\|Sent\|Delivered\|Read\|Failed\|HaltedDueToZeroCredits\|SkippedNoConsent`], `failure_reason` VARCHAR(255) nullable, `dispatched_at` nullable, `delivered_at` nullable, timestamps | `INDEX(provider_message_id)`, `INDEX(delivery_status, created_at)` |
| **`message_credit_counters`** | `id`, `remaining_credits` INT, `total_credited` INT, `total_consumed` INT, `last_synced_at` nullable, timestamps *(Stage 12 MVP tenant cost guard synced with `CentralControlDB.tenant_message_credits`)* | Single-row institutional counter |

---

## 5. Traceability Verification

### 5.1 School PRD 8 Mandatory Exception Workflows -> Schema Support
| Exception Workflow (`docs/02-school-prd.md`) | Supporting Tables & Columns |
| :--- | :--- |
| **1. Mid-Session Admission (Pro-Rata Fees)** | `admission_applications.effective_joining_date`, `enrollments.effective_from`, `fee_heads.is_pro_rata_eligible`, `fee_invoice_items.pro_rata_factor` + `amount_paisa`, `ledger_entries` |
| **2. Mid-Session TC / Dropout (Dues & Refund)** | `students.exit_date` & `exit_reason`, `certificates`, `approval_requests`, `ledger_entries.reversed_receipt_id`, `fee_invoices.status` |
| **3. UPI/Gateway Timeout, Replay & Over-Payment** | `payment_transactions.idempotency_key` (UK), `gateway_payment_id` (UK), `status` (`TimedOut`), `reconciliation_exceptions` (`TimeoutPending`, `DuplicateOrOverpayment`), `ledger_entries` |
| **4. Cheque Bounce** | `payment_transactions.cheque_number`/`bounced_at`/`bounce_reason`, `fee_receipts.receipt_status` (`ReversedByChequeBounce`), `reconciliation_exceptions` (`ChequeBounce`), `ledger_entries` |
| **5. Maker-Checker Fee Receipt Reversal / Credit Note** | `approval_requests`, `fee_receipts.receipt_status` (`Reversed`), `ledger_entries.reversed_receipt_id` & `approval_request_id`, `audit_logs` |
| **6. Post-Lock Marks Grace & Re-Evaluation** | `exam_schedules.is_locked`, `mark_entries.status` (`Locked`), `mark_correction_requests` -> `approval_requests`, `report_cards.version`, `audit_logs` |
| **7. Offline Attendance Sync Conflict & `401/419` Guard** | `attendance_batches.client_sync_id` (UK), `is_finalized`, `conflict_status` (`ServerWinsRejected`), `rejection_reason` |
| **8. Configurable Academic Session Rollover Wizard** | `academic_sessions` (arbitrary `start_date`/`end_date`), `enrollments` (per-session placement), `fee_invoices.is_arrear_carry_forward`, `period_locks`, `approval_requests` |

### 5.2 College Compatibility Rules (`docs/03-college-prd.md`) -> Schema Support
| Rule | Supporting Day-1 Schema Construct |
| :--- | :--- |
| **C1: `subject_enrollments` Decoupling** | `subject_enrollments` linking `enrollment_id`, `subject_id`, `academic_session_id`, `term_id`, `enrollment_type`, `credit_value` |
| **C2: Generic `AcademicSession` & `Term`** | `academic_sessions` (`session_type`, `start_date`, `end_date`) + `terms` (`term_type` incl. `Semester`/`Trimester`, `sequence_no`) |
| **C3: `AcademicUnit`, `Section`/`Batch` & `Campus`** | `academic_units` (`unit_type`, nullable `department_id`), `sections` (`section_type`), ubiquitous `campus_id` |
| **C4: `GradingScale` & Credit/SGPA/Backlog Hooks** | `grading_scales` (`formula_mode`, `bands_json`), `exam_schedules.component_type`, `mark_entries.attempt_number` & `is_backlog_attempt` & `grade_point` |
| **C5: Unified `StaffMember` & Flexible RBAC** | `staff_members` (`staff_category`, nullable `department_id`), Spatie `roles` |
| **C6: Unified Double-Entry Ledger & APAAR/ABC** | Generic `fee_heads`/`fee_invoices`/`ledger_entries` + `students.apaar_id` & `apaar_id_hash` |
