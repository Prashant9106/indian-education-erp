# Security & Privacy Architecture

**Document Status:** Stage 2 — Active Specification  
**Authoritative Decisions:** [`ADR-002`](./adr/002-db-per-tenant-and-standalone-mode.md), [`ADR-004`](./adr/004-dpdp-privacy-and-zero-aadhaar-storage.md)  
**RBAC & Governance Reference:** [`docs/05-role-permission-matrix.md`](./05-role-permission-matrix.md)

---

## 1. Dual-Guard Authentication & Session Isolation

### 1.1 Strict Central vs. Tenant Auth Boundary
| Guard Name | Provider Model & DB | Target Roles | Routes & Middleware |
| :--- | :--- | :--- | :--- |
| **`central`** | `PlatformUser` (`CentralConnection` -> `CentralControlDB.platform_users`) | `Super Admin` | `/central/*` Filament panel; disabled in `TENANCY_MODE=standalone` web routes |
| **`tenant`** | `User` (`TenantConnection` -> `TenantDB.users`) | `Organisation Admin`, `School Admin`, `Principal`, `Vice Principal / Academic Coordinator`, `Accountant`, `Class Teacher`, `Subject Teacher`, `Parent / Guardian`, `Student` | Tenant Filament panels (`/admin/*`) + Custom PWA (`/portal/*`, `/attendance/*`) + Sanctum `/api/v1/*` |

### 1.2 Session Security, 2FA & Token Lifecycle
- **Cookie Isolation:** `SESSION_DRIVER=redis`, `SESSION_DOMAIN=null` (host-bound cookies), `HttpOnly`, `Secure`, `SameSite=Lax`. Cross-subdomain cookie sharing is strictly disabled.
- **Mandatory 2FA (TOTP):** Required for `Super Admin`, `Organisation Admin`, `School Admin`, `Principal`, and `Accountant`; optional/configurable policy for Teachers.
- **Sanctum API Tokens (Mobile PWA):** Short-lived scoped tokens (`24h`–`7d` configurable) issued with explicit abilities (e.g., `attendance:sync`, `portal:read`).
- **PWA `401` / `419` Session-Expiry Guard:** Client-side network interceptor pauses pending IndexedDB sync queues on `401`/`419`, prompts inline re-authentication without clearing IndexedDB, and resumes exact `client_sync_id` batches post-auth.
- **Break-Glass Support Access:** `Super Admin` has zero silent access to `TenantDB`. Technical support requires an explicit, time-boxed (`<= 60 min`) Tenant-Admin generated support token recorded in both `central_audit_logs` and `TenantDB.audit_logs`.

---

## 2. Field-Level Encryption, Blind Indexing & Zero Raw Aadhaar

### 2.1 Zero Raw Aadhaar Technical Enforcement
1. **Schema Prohibition:** Automated Pest/schema assertions reject any migration adding columns matching `*aadhaar*` or `*uidai*`.
2. **Input Validation Guard:** API request validators and Excel import sanitizers reject raw 12-digit numbers submitted into statutory ID fields (`apaar_id`, `udise_pen`) unless matching official APAAR/PEN format rules (preventing accidental Aadhaar entry).
3. **Offline PWA Exclusion:** `GET /api/v1/attendance/rosters` returns strictly `{student_id, roll_no, name}`. `apaar_id`, `udise_pen`, guardian phones, addresses, and demographics never enter IndexedDB.

### 2.2 AES-256-GCM Encryption + Separate-Key HMAC-SHA256 Blind Indexing
```mermaid
flowchart LR
    Plain["Input PII: apaar_id / pan_number / guardian_phone"] --> Norm["Canonical Normalize - trim, uppercase, strip spaces"]
    Plain --> Enc["Laravel encrypted Cast - AES-256-GCM via APP_KEY"]
    Norm --> HMAC["HMAC-SHA256 via dedicated BLIND_INDEX_KEY"]
    Enc --> ColVal["Store Ciphertext in apaar_id / pan_number / phone_encrypted"]
    HMAC --> ColHash["Store 64-hex Digest in *_hash for Exact/Unique Index Lookup"]
```

- **Key Separation:** Encryption (`APP_KEY`) and Blind Indexing (`BLIND_INDEX_KEY`) use independent 256-bit secrets. Compromising database dumps or blind indexes alone never exposes plaintext; compromising `BLIND_INDEX_KEY` alone cannot decrypt ciphertexts.
- **Key Rotation:** `APP_PREVIOUS_KEYS` handles seamless decryption during `APP_KEY` rotation; rotating `BLIND_INDEX_KEY` uses a background tenant re-indexing job writing new `*_hash` values before swapping lookup keys.

---

## 3. PII-Scrubbed Logging Pipeline

Application logs, exception traces, and Redis failed-job payloads MUST NEVER store sensitive PII (`AGENTS.md` Rule 4).

1. **Custom Monolog Tap (`PiiRedactingLogTap`):** Attached to all Laravel log channels (`stack`, `daily`, `stderr`).
2. **Redaction Targets:**
   - Explicit keys (`phone`, `mobile`, `email`, `address`, `apaar_id`, `udise_pen`, `pan_number`, `bank_account_number`, `salary`, `password`, `token`, `authorization`, `secret`).
   - Regex scrubbing across unstructured exception strings for Indian 10-digit mobile numbers (`+91` / `[6-9]\d{9}`), 12-digit Aadhaar-shaped strings, PAN format (`[A-Z]{5}[0-9]{4}[A-Z]`), and Bearer JWT/Sanctum tokens.
3. **Queue Payload Discipline:** Dispatched Jobs and Events carry integer/UUID entity IDs (`student_id`, `tenant_id`, `payment_transaction_id`), never raw Guardian phone numbers, emails, or decrypted PII.

---

## 4. Tamper-Evident Audit Logging & "View Full" PII Reveal

### 4.1 SHA-256 Hash-Chaining Specification
Every write to `audit_logs` (and `central_audit_logs`) executes inside a serialized lock/sequence inside `AuditLoggerService`:
1. Read `row_hash` of the latest record (or `GENESIS_HASH = str_repeat('0', 64)` for the first row).
2. Construct canonical JSON (`KSORT`, `JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE`) containing `campus_id`, `actor_user_id`, `event_type`, `target_type`, `target_id`, `metadata` (scrubbed), and UTC `created_at`.
3. Compute `row_hash = hash('sha256', previous_hash . '|' . canonical_json)`.
4. **Database Immutability:** Production MySQL runtime grant for the app DB user explicitly revokes `UPDATE` and `DELETE` on `audit_logs`, `central_audit_logs`, `ledger_entries`, and `fee_receipts`.
5. **Integrity Verifier & External Export:** Nightly scheduled command `erp:audit:verify-chain` recomputes hashes per tenant; a scheduled job exports immutable JSONL slices (`exported_at` tracked via separate pointer table/checkpoint, never mutating `audit_logs` rows) to an S3/R2 bucket protected with **Object Lock (WORM / Governance Mode)**.

### 4.2 "View Full" PII Reveal Protocol
- Sensitive UI fields render masked (`XXXX-XXXX-1234`, `XXXXX1234X`).
- Clicking **"View Full"** sends an authorized action checking role + campus scope + `ConsentRecord` (for `social_category`, `bpl_status`, `blood_group`).
- Before returning plaintext, `AuditLoggerService` writes an `audit_logs` record + linked `pii_reveal_events` row (`actor_user_id`, `target_type`, `target_id`, `field_name`, `reason`). If audit logging fails, plaintext reveal aborts with HTTP `500`.

---

## 5. Application Security Hardening

| Threat Vector | Mitigation Control |
| :--- | :--- |
| **Excel / CSV Formula Injection** | `ImportStudentsAction` strips/rejects leading `=`, `+`, `-`, `@`, `\t`, `\r` in cell values; exports neutralize formula prefixes (`'` escape or validation rejection). |
| **Malicious File Upload / Cross-Tenant S3 Access** | Private S3 bucket (`tenants/{tenant_id}/...`); server-side `finfo` MIME magic-byte verification (`.pdf`, `.jpg`, `.png`, `.docx` allowlist) + max size caps (e.g., `5 MB`); downloads strictly via `60–300s` pre-signed URLs with `Content-Disposition: attachment`. |
| **Webhook Forgery & Replay** | Payment and messaging webhooks verify HMAC-SHA256 signatures using `hash_equals()`, validate timestamp skew (`<= 5 min`), and enforce unique `gateway_payment_id` / `idempotency_key`. |
| **Brute Force & DoS** | Tiered Redis rate limiters: Auth/2FA (`5 req/min/IP+email`), Offline Sync (`200 req/min/tenant`), Portal APIs (`120 req/min/user`). |
| **Privilege Escalation & IDOR** | Every controller/Filament resource enforces Laravel `Policy` + `campus_id` scope + `public_uuid` on external portal routes; Maker-Checker enforces `maker_user_id !== checker_user_id`. |

---

## 6. DPDP Act 2023 & DPDP Rules 2025 Compliance Controls

- **Legal & Architectural Role Separation:**
  - **Educational Institution = Data Fiduciary:** Owns `TenantDB`, manages `parental_consents`, sets retention policies, and responds to Data Principal rights.
  - **ERP Platform Provider = Data Processor:** Operates under DPA, maintains `CentralControlDB`, enforces encryption, tenant isolation, and log scrubbing, and never sells/mines student data.
- **Timeline Readiness:**
  - **13 November 2025:** DPDP Rules 2025 notified.
  - **13 November 2026:** Statutory **Consent Manager** regime commenced (kept architecturally separate from Day-1 `parental_consents` institutional consent records; interoperable adapters activate in Stage 15).
  - **13 May 2027:** Core Data Fiduciary obligations enforceable (Section 9 verifiable parental consent for minors, itemized privacy notices, security safeguards, breach reporting, Data Principal access/correction/erasure).
- **Technical Hooks Built from Day 1:**
  - `parental_consents` tracks granular opt-in/revocation per `(guardian_id, student_id, purpose_code, channel)`.
  - Optional demographics (`social_category`, `bpl_status`, `blood_group`) require active purpose & consent check for non-emergency access.
  - Stage 15 erasure workflows will anonymize personal profile attributes while preserving legally mandated statutory `ScholarRegisterNumber` and immutable `ledger_entries` accounting totals under Indian tax/education retention exceptions.
