# ADR-004: DPDP Act 2023 / Rules 2025 Privacy Governance & Zero Raw Aadhaar Storage

* **Status:** Accepted (Locked)
* **Date:** 2026-11-29
* **Scope:** Statutory identifier handling, encrypted PII + blind indexing, optional demographics, audit hash-chaining, and DPDP compliance boundaries
* **Related Docs:** [`AGENTS.md`](../../AGENTS.md), [`docs/01-master-prd.md`](../01-master-prd.md), [`docs/05-role-permission-matrix.md`](../05-role-permission-matrix.md), [`docs/09-security-architecture.md`](../09-security-architecture.md)

---

## 1. Context

Under India's Aadhaar Act regulations and the **Digital Personal Data Protection (DPDP) Act 2023** & **DPDP Rules 2025** (notified **13 November 2025**; Consent Manager framework commencing **13 November 2026**; full Data Fiduciary obligations effective **13 May 2027**), collecting raw 12-digit Aadhaar numbers or unconsented sensitive children's data creates severe regulatory, breach, and liability exposure. Meanwhile, institutions still require unique student identity tracking (APAAR ID, UDISE PEN), staff payroll compliance (`pan_number`, `bank_account_number`), and legally defensible audit logs.

## 2. Decision

1. **Zero Raw 12-Digit Aadhaar Storage:**
   - The platform MUST NEVER collect, accept via Excel/API, log, or store raw 12-digit Aadhaar numbers anywhere in `CentralControlDB`, `TenantDB`, S3 documents (via automated metadata/form rules), or offline IndexedDB.
   - Statutory student tracking uses **APAAR ID** (`apaar_id`) and **UDISE PEN** (`udise_pen`) plus verification metadata (`apaar_verified_at`).
2. **AES-256 Field Encryption + Separate-Key HMAC-SHA256 Blind Indexing:**
   - Sensitive PII (`apaar_id`, `udise_pen`, `pan_number`, `bank_account_number`, salary, guardian phone/email/address) MUST use Laravel `encrypted` casts (`AES-256-GCM`).
   - Searchable or uniqueness-constrained encrypted fields MUST store a deterministic 64-character hex **HMAC-SHA256 blind index** (`*_hash`, e.g., `apaar_id_hash`, `pan_number_hash`, `phone_hash`) computed with a dedicated `BLIND_INDEX_KEY` separate from `APP_KEY`.
3. **Optional, Purpose-Based & Access-Restricted Demographics:**
   - `social_category`, `bpl_status`, and `blood_group` MUST be strictly optional at enquiry/admission/import, linked to explicit `ConsentRecord` purposes in `parental_consents`, hidden from unauthorized roles, masked by default, and revealable only with a logged `PiiRevealEvent`.
4. **Tamper-Evident Audit Logging & Zero PII in Logs:**
   - `audit_logs` uses SHA-256 hash-chaining (`previous_hash` + `row_hash`), blocks `UPDATE`/`DELETE` DB grants, and exports append-only snapshots to external S3/R2 storage.
   - Custom log scrubbers strip all phone numbers, emails, tokens, Aadhaar-shaped 12-digit numbers, APAAR IDs, PANs, and bank accounts from application logs and failed queue payloads.
5. **DPDP Legal Role Separation & Statutory Timeline:**
   - Contracts, privacy notices, and access boundaries enforce: **Educational Institution = Data Fiduciary**; **ERP Platform Provider = Data Processor** (under DPA).
   - `parental_consents` operates from Day 1 for verifiable Institution-to-Guardian consent, kept architecturally distinct from statutory interoperable **Consent Manager** integrations planned for Stage 15 ahead of the **13 May 2027** enforcement deadline.

## 3. Consequences

* **Positive:** Eliminates Aadhaar Vault compliance liability; enables exact duplicate/uniqueness checks on `apaar_id` and `pan_number` without plaintext DB exposure; provides cryptographic tamper detection for sensitive actions and PII reveals; cleanly prepares the codebase for DPDP 2027 audits.
* **Trade-offs / Mitigations:** Exact-match lookups via HMAC blind indexes cannot support `LIKE %partial%` SQL searches; mitigated by searching non-restricted indexed attributes (`admission_number`, `scholar_register_number`, normalized name) or normalized full-value blind index lookups (`phone_hash`, `apaar_id_hash`).

## 4. Compliance Verification

- Automated schema check confirms zero columns matching `*aadhaar*` across all central and tenant tables.
- Stage 5+ PestPHP security tests assert: (a) encrypted DB ciphertext for `apaar_id` and `pan_number`, (b) deterministic `*_hash` lookup match, (c) `PiiRevealEvent` creation on "View Full", and (d) zero PII patterns in test log output after exception and queue-failure simulations.
