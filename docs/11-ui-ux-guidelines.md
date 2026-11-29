# UI/UX Guidelines & Design System

**Document Status:** Stage 3 — Active Specification  
**Authoritative Decisions:** [`ADR-001`](./adr/001-modular-monolith-and-filament.md), [`ADR-003`](./adr/003-double-entry-ledger-and-reconciliation.md), [`ADR-004`](./adr/004-dpdp-privacy-and-zero-aadhaar-storage.md)  
**Canonical Terminology & Roles:** [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md), [`docs/05-role-permission-matrix.md`](./05-role-permission-matrix.md)

---

## 1. Dual-Surface UI Architecture

Indian Education ERP splits user interfaces into two complementary surfaces built on **Tailwind CSS v4.1+** and **Livewire v4**, with zero business logic inside views or panel components:

```mermaid
flowchart TB
    subgraph BackOffice["Surface A: FilamentPHP v5 Multi-Panel Back-Office"]
        CentralPanel["/central - Super Admin Panel (CentralConnection)"]
        AdminPanel["/admin - Organisation Admin, School Admin, Principal, Vice Principal / Academic Coordinator"]
        FinancePanel["/finance - Accountant, Principal, Organisation Admin"]
        StaffPanel["/staff - Class Teacher, Subject Teacher"]
    end

    subgraph MobilePWA["Surface B: Custom Livewire v4 + Alpine.js Mobile PWA"]
        PortalPWA["/portal - Parent / Guardian & Student Portals"]
        OfflineAttPWA["/attendance - Resilient Offline-First Teacher Attendance PWA"]
    end

    subgraph DomainLayer["app/Modules/{ModuleName}/Actions & Services"]
        Actions["Validated DTOs -> Module Actions / Services -> Policies"]
    end

    BackOffice --> Actions
    MobilePWA --> Actions
```

### 1.1 FilamentPHP v5 Multi-Panel Layout
1. **Central Panel (`/central`):** Bound strictly to `CentralConnection` (`PlatformUser`). Manages `Organisation`, `Institution` tenant registry, `domains`, `subscriptions`, `module_flags`, Stage 12 `tenant_message_credits`, and `migration_checkpoints` status. Disabled completely in web routes when `TENANCY_MODE=standalone`.
2. **Tenant Admin Panel (`/admin`):** Bound to `TenantConnection` (`User`). Serves `Organisation Admin`, `School Admin`, `Principal`, and `Vice Principal / Academic Coordinator`.
3. **Tenant Finance Panel (`/finance`):** Serves `Accountant`, `Principal` (Checker views), and `Organisation Admin` (audit/overview).
4. **Tenant Staff Panel (`/staff`):** Serves `Class Teacher` and `Subject Teacher` for desktop timetable views, marks entry, homework grading, leave applications, and substitution responses.
5. **Thin-Resource Invariant:** Filament `Resources`, `Pages`, `Actions`, and `Widgets` MUST NEVER run raw queries across foreign modules, write `LedgerEntry` records directly, or embed grading calculations; every mutation builds a readonly DTO and invokes a Module `Action` or `Service`.

### 1.2 Navigation, Global Search & Multi-Campus Switcher
- **Navigation Groups (Aligned to Module Hierarchy):**
  `Overview` · `Governance & Approvals` · `Academics` · `Admissions & Students` · `Staff & Allocations` · `Timetable & Attendance` · `Fees & Finance` · `Learning Management` · `Examinations & Results` · `Communication & Calendar` · `Audit & DPDP Consents`
- **Campus Switcher (`campus_id`):** Rendered in the topbar for users mapped to $>1$ `Campus` in `campus_user` (e.g., `Organisation Admin`). Automatically persists active `campus_id` in session/Livewire state (`All Campuses` summary option available for `Organisation Admin` read analytics; transactional creation always requires an explicit `campus_id`). Single-campus users see a non-editable campus badge.
- **Global Search:** Searches across `AdmissionNumber`, `ScholarRegisterNumber`, `Student` name, `FeeInvoice` number, `FeeReceipt` number, and exact-match encrypted identifiers (`apaar_id`, `guardian phone`) exclusively via `*_hash` HMAC-SHA256 blind indexes.

### 1.3 Custom Mobile-First PWA (`Livewire v4 + Tailwind v4.1+ + Alpine.js`)
- **Routes:** `/portal/*` (`Parent / Guardian`, `Student`) and `/attendance/*` (`Class Teacher`, `Subject Teacher`).
- **PWA Manifest & Service Worker Rules:**
  - `manifest.webmanifest` enables "Add to Home Screen" installation on Android/iOS browsers with institutional branding icon (`tenants/{tenant_id}/branding/`).
  - **Static-Shell-Only Service Worker:** Precaches ONLY compiled CSS, JS bundles, SVG icons, and offline shell templates.
  - **Strict No-PII Cache Rule:** The Service Worker MUST NEVER cache authenticated API JSON payloads (`/api/v1/portal/*`, `/api/v1/fees/*`), student marks, fee receipts, or guardian contacts in `CacheStorage`.
  - **Zero-PII IndexedDB Store:** The Offline Attendance PWA stores ONLY `{student_id, roll_no, name}` per assigned `Section` / `Subject` roster (`GET /api/v1/attendance/rosters`).

---

## 2. Critical UX Flows & Component Standards

### 2.1 Resilient Offline Attendance PWA UX (`/attendance`)
```mermaid
stateDiagram-v2
    [*] --> OnlineReady: Load minimal roster (student_id, roll_no, name)
    OnlineReady --> OfflineMarking: Network drops / Classroom dead-zone
    OfflineMarking --> QueuedLocal: Tap Submit -> Save batch with UUID client_sync_id in IndexedDB
    QueuedLocal --> Syncing: Connectivity restored (Exponential backoff)
    Syncing --> SyncedSuccess: HTTP 200/201 -> Clear batch from IndexedDB
    Syncing --> SessionExpiredModal: HTTP 401/419 -> Pause queue, KEEP IndexedDB intact
    SessionExpiredModal --> Syncing: Inline Re-Auth succeeds -> Retry exact client_sync_id
    Syncing --> FailedSyncDrawer: HTTP 409 SERVER_WINS_CONFLICT -> Move to Failed Sync Drawer
    FailedSyncDrawer --> [*]: Discard draft OR Escalate Maker-Checker override request
```
- **Roll Call Ergonomics:** Students default to `Present`; large touch-friendly `44x44px` status pills (`P` / `A` / `L`) allow marking a 40-student section in $< 20\text{ seconds}$ with one-handed mobile thumbs.
- **Top Status Strip:** Live badge showing `Online` (green), `Offline — Saved Locally` (amber), and `Pending Batches: N`.
- **Failed Sync Drawer:** Accessible from the status strip whenever `conflict_status = ServerWinsRejected` occurs. Displays:
  - Slot label (`Class 10-A · 29-11-2026`), local draft timestamp, and authoritative `server_finalized_at` + `server_finalized_by`.
  - Two explicit actions: **Accept Server Record & Clear** or **Request Maker-Checker Override** (opens pre-filled `ApprovalRequest` modal).
- **`401 / 419` Session-Expiry Guard Modal:** Intercepts auth/CSRF expiry seamlessly in Alpine.js without navigating away or clearing IndexedDB, prompts password/OTP re-auth inline, and auto-resumes pending `client_sync_id` uploads immediately upon login.

### 2.2 Sensitive PII Masking & "View Full" Reveal UX
- **Default Masked Rendering:** All back-office tables, student drawers, staff payroll tabs, and portal profiles render sensitive fields masked:
  - `apaar_id` / `udise_pen`: `XXXX-XXXX-1234`
  - `pan_number`: `XXXXX1234X`
  - `bank_account_number`: `XXXXXXXX9876`
  - `social_category`, `bpl_status`, `blood_group`: Hidden from unauthorized columns; shown to eligible admin/emergency views behind an explicit `Restricted` pill.
- **Authorized "View Full" Control:** Roles listed in [`docs/05-role-permission-matrix.md`](./05-role-permission-matrix.md) see an eye icon (`View Full`). Clicking invokes a Livewire/API action that synchronously writes a `PiiRevealEvent` to `audit_logs` + `pii_reveal_events`, reveals plaintext inside the UI component for `30 seconds`, and automatically re-masks on timer expiry or navigation.
- **Zero Raw Aadhaar Input Guard:** Every student/staff/guardian form omits Aadhaar inputs completely and rejects 12-digit numeric patterns accidentally entered into APAAR/PEN fields with inline helper text: *"Raw 12-digit Aadhaar numbers are not collected. Enter 12-digit APAAR ID or UDISE PEN."*

### 2.3 Maker-Checker Approval Inbox UX (`/admin/approvals`, `/finance/approvals`)
- **Unified Queue:** Lists pending `ApprovalRequest` items filtered by active `campus_id` and target module (`ConcessionRequest`, `ReversalEntry`, `MarkCorrectionRequest`, Attendance Override, TC Re-issue, `PeriodLock` unlock, Session Rollover).
- **Diff & Financial Impact Card:** Displays structured side-by-side `Current Value` vs. `Proposed Value` (with currency rendered from `BIGINT` paisa as `₹X,XX,XXX.XX`), `maker_user_id` identity, and `maker_reason`.
- **Non-Self-Approval Guard:** When `current_user_id === maker_user_id`, Approve/Reject buttons are disabled with banner: *"Maker-Checker rule: You initiated this request. Another authorized Checker must review it."*
- **Mandatory Decision Remarks:** Rejecting requires non-empty `checker_remarks`; approving requires confirmation click + optional remarks and runs atomically inside `DB::transaction()`.

### 2.4 Sibling Multi-Child Checkout & 2,000-Row Dry-Run Excel Importer UX
- **Single-Checkout Sibling Cart (`/portal/fees`):**
  - Displays sibling cards grouped under the logged-in `Guardian` (`Aarav Sharma — Class 8-A`, `Ananya Sharma — Class 5-B`).
  - Checkboxes select one or multiple open `FeeInvoice` installments across children; client generates a fresh UUID `Idempotency-Key` per checkout click; displays itemized summary + single UPI QR / gateway checkout button; upon capture, renders downloadable child-specific `FeeReceipt` PDFs.
- **Dry-Run Excel Importer Wizard (`/admin/students/import`):**
  - **Step 1 (Template & Upload):** Downloadable `.xlsx` template explicitly excluding Aadhaar columns and marking `social_category`/`bpl_status`/`blood_group` as `(Optional)`.
  - **Step 2 (Dry-Run Validation Preview, $\le 15\text{ s}$):** Displays counts (`Total Rows`, `Valid Ready`, `Errors Blocked`), flags formula-injection attempts (`=`, `+`, `-`, `@`), and lists row-level errors (`Row 142 · Column apaar_id · Duplicate APAAR ID`) with downloadable error sheet. Commit button stays **disabled** until error count is `0` (or user opts into valid-only subset if configured).
  - **Step 3 (Batch Commit Progress, $\le 45\text{ s}$):** Livewire polling bar tracking `Bus::batch` import completion.

---

## 3. Localization, Devanagari PDF Rendering, Currency & Visual Tokens

### 3.1 Bilingual English / Hindi (`en` / `hi`) & Devanagari PDF Engine
- **UI Localization:** All navigation labels, status badges, portal screens, and `Circular` / `school_calendar_events` inputs support `en` and `hi` language toggle via Laravel translation files and bilingual DB fields (`title`, `title_hi`).
- **Date & Number Standards:** Stored as UTC in MySQL 8.4; displayed in `Asia/Kolkata` (`IST`) as `DD-MM-YYYY` (`29-11-2026`) and `hh:mm A`.
- **Indian Rupee (`BIGINT` Paisa) Formatting:** Every UI amount formats integer `*_paisa` using the Indian lakh/crore grouping system (`₹1,25,000.00`, helper `MoneyValue::formatInr(int $paisa)`). Never format from floats.
- **Unicode/Hindi PDF Rendering Stack (Aligned with `<= 10 min` 2,000-PDF SLA):**
  - **Engine:** **Headless Chromium via Spatie Browsershot** rendering dedicated print-optimized Blade HTML/CSS templates (`A4` `@page` rules, `print-color-adjust: exact`).
  - **Bundled Local Fonts:** Bundle **`Noto Sans Devanagari`** (Regular/Medium/Bold) and **`Noto Sans`** / **`Inter`** locally inside `resources/fonts/` and reference via local `file://` / base64/inline `@font-face` rules.
  - **Zero External Network Dependency:** PDF Horizon workers MUST NEVER fetch Google Fonts over HTTPS during batch generation, ensuring deterministic rendering of complex Hindi matras/conjuncts on both Windows local dev and Linux KVM VPS within the **$\le 10\text{ minutes}$** 2,000-PDF SLA.

### 3.2 Visual Theme & Accessibility Tokens
- **Themes:** Light mode default + optional Dark mode toggle in Filament v5 & Portal PWA (Tailwind CSS v4.1+ `@theme` CSS custom properties).
- **Semantic Status Palette (WCAG AA `>= 4.5:1` Contrast):**
  - Primary Institutional Brand (`Indigo / Deep Slate`, customizable logo/accent per `Institution` branding config)
  - `Success / Present / Paid`: Emerald (`#047857`)
  - `Warning / Pending / Offline Queued`: Amber (`#B45309`)
  - `Danger / Absent / Cheque Bounce / Server-Wins Conflict`: Rose (`#BE123C`)
  - `Masked / Restricted PII Pill`: Neutral Slate (`#475569`)
- **Responsive Breakpoints:** Mobile PWA designed `360px` first (`44x44px` minimum tap targets); Filament back-office responsive from `768px` tablet through `1440px` desktop widescreen.

---

## 4. Complete Release 1 Screen Inventory

| Surface & Route | Screen Name | Primary Role(s) | Module Owner | Key UX Components |
| :--- | :--- | :--- | :--- | :--- |
| `/central` | Tenant Registry & Provisioning | `Super Admin` | `PlatformAdministration` | Tenant wizard, Domain SSL status, `module_flags` toggles |
| `/central/credits` | Stage 12 Message Credit Manager | `Super Admin` | `CommunicationCalendar` | `tenant_message_credits` counter allocation & halt status |
| `/central/migrations` | Migration Checkpoints Monitor | `Super Admin` | `PlatformAdministration` | `migration_checkpoints` batch progress, isolated failures |
| `/admin` | Executive & Campus Dashboard | `Organisation Admin`, `School Admin`, `Principal` | `AnalyticsComplianceAi` | Campus switcher, attendance/collection KPIs, pending approvals |
| `/admin/approvals` | Maker-Checker Approval Inbox | `Principal`, `Organisation Admin`, `School Admin` | `IdentityAccess` | Side-by-side diff viewer, self-approval lock, remarks |
| `/admin/audit-logs` | Tamper-Evident Audit & PII Reveals | `Organisation Admin`, `School Admin`, `Principal` | `IdentityAccess` | Hash-chain integrity verify button, `pii_reveal_events` log |
| `/admin/academics/*` | Sessions, Terms, Boards, Classes, Sections, Subjects | `School Admin`, `Vice Principal / Academic Coordinator` | `Academics` | Session calendar builder, `SubjectEnrollment` matrix, `PeriodLock` |
| `/admin/admissions/*` | Enquiries, Applications, Student Vault & Dry-Run Importer | `School Admin`, `Principal` | `AdmissionsStudents` | Lifecycle stepper, masked APAAR/PEN + "View Full", 3-step Excel wizard |
| `/admin/certificates` | Dynamic Certificate Engine (TC / Bonafide / Character) | `School Admin`, `Principal` | `AdmissionsStudents` | Dues-clearance gate banner, bilingual template preview, PDF download |
| `/admin/rollover` | Configurable Session Rollover Wizard | `School Admin`, `Principal`, `Organisation Admin` | `AdmissionsStudents` | Promotion/detention/alumni review, arrear carry-forward, `Bus::batch` |
| `/admin/staff/*` | Staff Profiles & Teacher Allocations | `School Admin`, `Vice Principal / Academic Coordinator` | `StaffFaculty` | Masked PAN/bank + "View Full", `TeacherAllocation` grid |
| `/admin/timetable/*` | Clash-Free Timetable & Substitute Teacher Allocator | `Vice Principal / Academic Coordinator`, `School Admin` | `TimetableAttendance` | Shift/cutoff config, ranked free teachers, 1-click substitution |
| `/finance` | Accountant Finance Dashboard & Counter Closing | `Accountant`, `Principal` | `FeesFinance` | Daily Cash/UPI/Cheque closing form, `ReconciliationException` table |
| `/finance/structures` | Fee Structures, Invoices & Concessions | `Accountant`, `Organisation Admin` | `FeesFinance` | `*_paisa` INR input wrapper, pro-rata toggles, `ConcessionRequest` |
| `/finance/receipts` | Counter Collection, Ledger & Tally Prime Export | `Accountant`, `Principal` | `FeesFinance` | Immutable receipt viewer, Maker-Checker `ReversalEntry`, 1-click Tally XML |
| `/staff/academics` | Marks Entry, Homework & Leave Requests | `Class Teacher`, `Subject Teacher` | `ExaminationsResults`, `LearningManagement` | `MarkEntry` grid, `MarkCorrectionRequest`, S3 signed attachment upload |
| `/admin/exams/*` | Grading Scales, Exam Schedules & Batch PDF Console | `Vice Principal / Academic Coordinator`, `Principal`, `School Admin` | `ExaminationsResults` | Formula-driven `GradingScale` builder, 2,000-PDF `Bus::batch` progress bar |
| `/admin/communications` | Calendar, Bilingual Circulars & Dispatch Logs | `School Admin`, `Principal`, `Class Teacher` | `CommunicationCalendar` | EN/HI editor, credit cap meter, fallback log (`Push -> WA -> SMS`) |
| `/attendance` *(PWA)* | Offline-First Teacher Attendance App | `Class Teacher`, `Subject Teacher` | `TimetableAttendance` | Minimal IndexedDB roster, Failed Sync Drawer, `401/419` Re-Auth modal |
| `/portal` *(PWA)* | Parent / Guardian & Student Mobile Portal | `Parent / Guardian`, `Student` | `CommunicationCalendar`, `FeesFinance`, `ExaminationsResults` | Sibling switcher, multi-child fee cart, Redis/S3 report card download, DPDP consent toggles |
