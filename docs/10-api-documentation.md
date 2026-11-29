# REST API Documentation & Endpoint Contracts (`/api/v1`)

**Document Status:** Stage 2 — Active Specification  
**Authentication:** Laravel Sanctum (Bearer Token for Mobile PWA / SPA Cookie + CSRF for Web)  
**Canonical Terminology & Field Names:** [`docs/00-glossary-and-conventions.md`](./00-glossary-and-conventions.md) (`snake_case`, integer `*_paisa` currency)

---

## 1. Global API Conventions

### 1.1 Base URL, Headers & Versioning
- **Base Path:** `/api/v1` (except unversioned infrastructure probe `GET /api/health`)
- **Required Request Headers:**
  - `Accept: application/json`
  - `Content-Type: application/json`
  - `Authorization: Bearer {sanctum_token}` (or stateful Sanctum SPA cookie + `X-XSRF-TOKEN`)
  - `Idempotency-Key: {uuid-v4}` (mandatory on payment checkout initiation & offline attendance sync payloads)

### 1.2 Standard Response Envelope
```json
{
  "success": true,
  "message": "Request processed successfully.",
  "data": {},
  "meta": {
    "timestamp": "2026-11-29T16:15:00Z",
    "campus_id": 1
  },
  "errors": null
}
```

### 1.3 Standard Status & Domain Error Codes
| HTTP Status | Domain Code | Meaning & Client Handling |
| :---: | :--- | :--- |
| `200` / `201` | `OK` / `CREATED` | Successful read, idempotent replay acknowledgment, or creation. |
| `401` | `UNAUTHENTICATED` | Token/session expired. **Offline Attendance PWA MUST preserve IndexedDB queue** and prompt inline re-login. |
| `403` | `FORBIDDEN` / `ZERO_CREDITS` / `CONSENT_DENIED` | Insufficient RBAC permission, `campus_id` mismatch, or self-approval attempt. |
| `409` | `SERVER_WINS_CONFLICT` / `DUPLICATE_CONFLICT` | Web/Admin already finalized attendance slot; returns authoritative server state for Failed Sync Drawer. |
| `419` | `CSRF_EXPIRED` | SPA CSRF expired. **Offline Attendance PWA MUST preserve IndexedDB queue** and refresh session/CSRF before retry. |
| `422` | `VALIDATION_ERROR` / `PERIOD_LOCKED` | Field validation failed or target `AcademicSession`/Financial period is locked. |
| `429` | `RATE_LIMITED` | Exceeded endpoint rate limit; inspect `Retry-After` header. |

### 1.4 Rate Limit Tiers
- **Auth & 2FA:** `5 requests / minute` per IP + identifier
- **Offline Attendance Sync:** `200 requests / minute` per tenant (covers $\ge 120/\text{min}$ sustained + burst SLA)
- **Portal & Result-Day Reads:** `120 requests / minute` per authenticated user
- **Payment Checkout:** `30 requests / minute` per guardian/user

---

## 2. Infrastructure & Authentication Endpoints

### 2.1 Health Check (`GET /api/health`)
Public readiness probe returning zero secrets and zero PII:
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "tenancy_mode": "saas",
    "checks": {
      "central_db": "ok",
      "redis": "ok",
      "queue_heartbeat": "ok",
      "storage": "ok"
    }
  }
}
```

### 2.2 Tenant Authentication
- **`POST /api/v1/auth/login`** — Authenticates against active `TenantDB.users` (`email` or normalized `phone` via `phone_hash` + `password` + `device_name`). Returns Sanctum Bearer token (or `two_factor_required: true` challenge state).
- **`POST /api/v1/auth/two-factor-challenge`** — Verifies TOTP code (`code` or `recovery_code`) for 2FA-enabled staff accounts.
- **`GET /api/v1/auth/me`** — Returns authenticated user profile, assigned `roles`, `campus_ids`, and UI capability flags.
- **`POST /api/v1/auth/logout`** — Revokes current Sanctum token / invalidates session.

---

## 3. Offline Attendance Sync API (`TimetableAttendance`)

### 3.1 Fetch Minimal Offline Roster (`GET /api/v1/attendance/rosters`)
- **Query Params:** `campus_id`, `date` (`YYYY-MM-DD`), `scope` (`Daily` | `Period`).
- **Privacy Guard (`AGENTS.md` Rule 7):** Returns **ONLY** `student_id`, `roll_no`, and `name` per assigned `Section` / `SubjectEnrollment` slot. Never returns guardian phones, addresses, `apaar_id`, or optional demographics.
```json
{
  "success": true,
  "data": [
    {
      "section_id": 12,
      "subject_id": null,
      "timetable_slot_id": null,
      "attendance_scope": "Daily",
      "label": "Class 10-A",
      "students": [
        { "student_id": 1041, "roll_no": "01", "name": "Aarav Sharma" },
        { "student_id": 1042, "roll_no": "02", "name": "Ananya Verma" }
      ]
    }
  ]
}
```

### 3.2 Upload Attendance Batch (`POST /api/v1/attendance/sync-batch`)
- **Request Payload:**
```json
{
  "client_sync_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "campus_id": 1,
  "academic_session_id": 3,
  "section_id": 12,
  "subject_id": null,
  "timetable_slot_id": null,
  "attendance_date": "2026-11-29",
  "attendance_scope": "Daily",
  "marked_at_client": "2026-11-29T02:48:12Z",
  "records": [
    { "student_id": 1041, "status": "Present", "remarks": null },
    { "student_id": 1042, "status": "Absent", "remarks": "Medical leave note" }
  ]
}
```
- **Responses:**
  - **`201 Created` (or `200 OK` on `client_sync_id` duplicate replay):** Returns `attendance_batch_id`, `conflict_status: "Accepted"`, and `idempotent_replay: true|false`.
  - **`409 Conflict` (`SERVER_WINS_CONFLICT`):** Triggered when Web/Admin already finalized that `(campus_id, section_id, subject_id, attendance_date, attendance_scope, timetable_slot_id)` slot. Logs `ServerWinsRejected` batch record and returns details for the teacher's **Failed Sync Drawer**:
```json
{
  "success": false,
  "message": "Attendance for Class 10-A on 2026-11-29 was already finalized by School Admin.",
  "data": {
    "client_sync_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "conflict_status": "ServerWinsRejected",
    "server_finalized_at": "2026-11-29T03:05:00Z",
    "server_finalized_by": "School Admin",
    "can_request_override": true
  },
  "errors": { "code": "SERVER_WINS_CONFLICT" }
}
```
  - **`401` / `419`:** PWA keeps batch in IndexedDB, prompts re-login, and retries identical `client_sync_id`.

---

## 4. Parent / Student PWA Read & Consent Endpoints

All portal endpoints authorize ownership via `Guardian` (`guardian_student`) or `Student` self-scope and return masked sensitive IDs (`XXXX-XXXX-1234`) by default.

| Endpoint | Method | Purpose & SLA Notes |
| :--- | :---: | :--- |
| `/api/v1/portal/children` | `GET` | Lists linked `Student` profiles (`public_uuid`, `admission_number`, active `Enrollment`, masked `apaar_id`). |
| `/api/v1/portal/students/{student_uuid}/attendance` | `GET` | Monthly & session-to-date attendance summary + recent absences. |
| `/api/v1/portal/students/{student_uuid}/homework` | `GET` | Active `HomeworkAssignment` list with short-lived pre-signed S3 attachment URLs. |
| `/api/v1/portal/homework/{assignment_id}/submit` | `POST` | Submits `HomeworkSubmission` text + validated attachment upload (MIME & size checked, stored in `tenants/{tenant_id}/lms/`). |
| `/api/v1/portal/students/{student_uuid}/results/{term_id}` | `GET` | **Result-Day High-Scale Read:** Serves Redis-cached JSON marks/grade summary ($\le 500\text{ ms}$ p95 at 800 concurrent sessions). |
| `/api/v1/portal/students/{student_uuid}/results/{term_id}/download` | `GET` | Issues `60s` S3 pre-signed download URL (HTTP `302` or JSON `{download_url}`) directly to `tenants/{tenant_id}/report-cards/...`. |
| `/api/v1/portal/circulars` | `GET` | Targeted bilingual `Circular` & `school_calendar_events` feed. |
| `/api/v1/portal/consents` | `PATCH` | Guardian self-service DPDP `parental_consents` toggle (`purpose_code`, `channel`, `is_granted`); writes append-only consent audit trail. |

---

## 5. Fees Checkout & Payment Webhook API (`FeesFinance`)

### 5.1 Open Invoices & Sibling Multi-Child Checkout
- **`GET /api/v1/fees/invoices`** — Returns open/partially paid `FeeInvoice` records across all linked sibling `Student` profiles for the authenticated `Guardian`. All amounts strictly in integer `*_paisa`.
- **`POST /api/v1/fees/checkout`** (requires `Idempotency-Key` header):
```json
{
  "campus_id": 1,
  "payment_mode": "UPI",
  "allocations": [
    { "student_uuid": "a1b2c3d4-...", "fee_invoice_id": 501, "pay_paisa": 450000 },
    { "student_uuid": "e5f6g7h8-...", "fee_invoice_id": 518, "pay_paisa": 380000 }
  ]
}
```
  - Server validates invoice ownership, calculates total (`830000` paisa = ₹8,300.00), creates `payment_transactions` (`status: "Initiated"`), and returns gateway order token / dynamic UPI QR payload. Duplicate calls with the same `Idempotency-Key` return the existing `payment_transaction` without creating duplicate orders.

### 5.2 Payment Gateway Webhook (`POST /api/v1/webhooks/payments/{gateway}`)
- **Security:** Verifies provider HMAC-SHA256 header (`X-Razorpay-Signature` / gateway signature) via `hash_equals()` against tenant/institution gateway secret. Invalid signatures return `401`.
- **Idempotency & Reconciliation Flow:**
  1. Look up `payment_transactions` by `gateway_payment_id` or `gateway_order_id`.
  2. If already `Captured`, immediately return `200 OK` (`status: "already_processed"`) with zero duplicate `FeeReceipt` or `LedgerEntry`.
  3. Inside `DB::transaction()`, lock `payment_transactions` row (`FOR UPDATE`), verify `amount_paisa`:
     - Exact match -> mark `Captured`, issue per-child `FeeReceipt` + `fee_receipt_allocations` + balanced `ledger_entries`, emit `FeePaymentCaptured`.
     - Mismatch / already settled invoice / unknown virtual account credit -> log `reconciliation_exceptions` (`DuplicateOrOverpayment` / `WebhookMismatch` / `OrphanVirtualCredit`) + post unallocated credit safely without losing funds, returning `200 OK` so gateway stops retrying.

---

## 6. Messaging Delivery Status Webhooks (`CommunicationCalendar`)

### `POST /api/v1/webhooks/messaging/{channel}` (`whatsapp` | `dlt_sms`)
- **Security:** Verifies provider webhook signature / challenge token.
- **Behavior:**
  - Matches `provider_message_id` in `message_dispatch_logs`.
  - Updates `delivery_status` (`Sent -> Delivered | Read | Failed`) and `delivered_at` / `failure_reason`.
  - On verified `Failed` (or escalated non-delivery timeout), dispatches fallback evaluation job which checks:
    1. Active `parental_consents` opt-in for the next channel (`WhatsApp` -> `TRAI DLT SMS`)
    2. Approved `notification_templates` status (`dlt_template_id`)
    3. `message_credit_counters.remaining_credits > 0` (halts cleanly as `HaltedDueToZeroCredits` if `0`)
