# ADR-003: Double-Entry Ledger (`BIGINT` Paisa) & Payment Reconciliation Engine

* **Status:** Accepted (Locked)
* **Date:** 2026-11-29
* **Scope:** Canonical monetary storage type, append-only accounting ledger, Maker-Checker reversals, webhook idempotency, and Financial `PeriodLock`
* **Related Docs:** [`AGENTS.md`](../../AGENTS.md), [`docs/02-school-prd.md`](../02-school-prd.md), [`docs/07-database-erd.md`](../07-database-erd.md), [`docs/10-api-documentation.md`](../10-api-documentation.md)

---

## 1. Context

Indian K–12 school finance handles high-stakes audit workflows: mid-session pro-rata fees, sibling multi-child checkouts, gateway/UPI timeouts, webhook replays, duplicate payments, cheque bounces, cash counter closings, Tally Prime exports, and post-receipt reversals. Traditional school ERPs that store currency in `FLOAT`/`DOUBLE` suffer rounding drift, while systems that allow `UPDATE`/`DELETE` on `fee_receipts` fail statutory audits and hide embezzlement or reconciliation mismatches.

Additionally, mixing `BIGINT` paisa and `DECIMAL(12,2)` across related fee tables introduces conversion bugs during trial balance aggregation and sibling checkout splits.

## 2. Decision

1. **Single Canonical Currency Type — `BIGINT` (Stored in Paisa):**
   - **ALL** monetary columns across the entire database schema (`subscriptions`, `fee_structure_items`, `fee_invoices`, `fee_invoice_items`, `payment_transactions`, `fee_receipts`, `fee_receipt_allocations`, `ledger_entries`, `reconciliation_exceptions`, `cash_counter_closings`, and future Stage 13/14/16 payroll/wallet tables) MUST use **`BIGINT`** representing integer paisa (`1 INR = 100 paisa`; `*_paisa` suffix).
   - Mixing `BIGINT` and `DECIMAL` for currency columns is **strictly forbidden**; `FLOAT` and `DOUBLE` are **strictly forbidden**.
   - Formatted Rupees (`₹ 1,250.00`) are computed strictly at presentation, PDF receipt, API display DTO (when explicitly formatted), and Tally Prime export layers using exact integer division (`bcdiv` / integer math).
2. **Append-Only Double-Entry Ledger (`ledger_entries` + `fee_receipts`):**
   - Every financial event (invoice demand, payment capture, concession, late fee, refund, cheque bounce, reversal) writes balanced `Debit` and `Credit` rows sharing a `transaction_group_uuid` inside `DB::transaction()`.
   - Posted `fee_receipts` and `ledger_entries` rows are **strictly immutable** (`UPDATE` and `DELETE` revoked at DB privilege and Model policy levels).
   - All post-posting corrections, refunds, and cheque bounces MUST post compensating `ReversalEntry` / `CreditNote` rows linked to `reversed_receipt_id` after **Maker-Checker `ApprovalRequest`** sign-off (`maker_user_id !== checker_user_id`).
3. **Payment Reconciliation & Exception Resolution Engine:**
   - Checkout requests enforce unique `idempotency_key`; payment gateway webhooks verify HMAC signatures and enforce `gateway_payment_id` uniqueness.
   - Scheduled polling reconciles `Pending` / `TimedOut` transactions against gateway status APIs.
   - Duplicate payments, overpayments, orphan virtual-account transfers, and webhook mismatches generate tracked `reconciliation_exceptions` records without losing funds or silently altering invoices.
4. **Financial Period Locking (`financial_period_locks`):**
   - Closed academic/financial periods reject backdated demands, receipts, or reversals unless explicitly unlocked via Maker-Checker approval.

## 3. Consequences

* **Positive:** Exact integer trial-balance equality (`SUM(Debit) == SUM(Credit)` per `transaction_group_uuid`); zero floating-point rounding drift; 100% traceable Tally Prime vouchers; deterministic idempotency under UPI retries and webhook storms.
* **Trade-offs / Mitigations:** Developers must multiply/divide by `100` when converting UI input (`INR`) to DB (`*_paisa`); encapsulated cleanly in a single shared `MoneyValue` DTO / helper across `FeesFinance` so raw multiplication never scatters through UI components.

## 4. Compliance Verification

- Schema lint/tests verify zero `FLOAT`, `DOUBLE`, or currency `DECIMAL` columns across `FeesFinance` migrations.
- Automated PestPHP tests verify ledger balance invariants across all 5 financial exception scenarios (mid-session pro-rata, TC clearance/refund, webhook replay/overpayment, cheque bounce, Maker-Checker reversal).
