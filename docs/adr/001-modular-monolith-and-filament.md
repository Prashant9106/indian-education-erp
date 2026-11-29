# ADR-001: Pure PSR-4 Modular Monolith & Filament v5 + Livewire v4 Split

* **Status:** Accepted (Locked)
* **Date:** 2026-11-29
* **Scope:** Application architecture, module boundary enforcement, and UI rendering stack
* **Related Docs:** [`AGENTS.md`](../../AGENTS.md), [`docs/04-module-hierarchy.md`](../04-module-hierarchy.md), [`docs/06-system-architecture.md`](../06-system-architecture.md)

---

## 1. Context

Indian Education ERP spans 15 distinct business domains across School ERP (Release 1–2), College ERP (Release 3), and Governance/Compliance (Release 4), all served from a single deployable codebase (`TENANCY_MODE=saas|standalone`). We need strong domain boundaries so Admissions, Fees, Academics, Attendance, and Exams evolve safely without coupling into a "big ball of mud", while avoiding the operational latency, distributed transaction complexity, and VPS cost of early microservices.

Simultaneously, the platform requires rich back-office CRUD/reporting panels for institutional staff (`Super Admin`, `Organisation Admin`, `School Admin`, `Principal`, `Vice Principal / Academic Coordinator`, `Accountant`, Teachers) and a lightweight offline-capable mobile web UX for `Parent / Guardian`, `Student`, and classroom Attendance marking.

## 2. Decision

1. **Pure PSR-4 Modular Monolith under `app/Modules/{ModuleName}/`:**
   - Organize all 15 domains under `app/Modules/{ModuleName}/` with dedicated `{ModuleName}ServiceProvider`, `Models/`, `Actions/`, `Services/`, `Contracts/`, `DTOs/`, `Enums/`, `Events/`, `Listeners/`, and `Policies/`.
   - **Explicitly reject** `nwidart/laravel-modules` and microservices to prevent package upgrade friction across Laravel 13 and distributed transaction overhead.
2. **Hard Table Ownership & Cross-Module Contract Rules:**
   - No module may directly query, join, update, or delete another module's database tables.
   - Cross-module transactional workflows MUST invoke registered **Service / Action Interfaces** inside `DB::transaction()`.
   - Asynchronous side effects (notifications, counters, analytics, audit exports) MUST emit **Laravel Events** consumed by decoupled **Listeners**.
3. **UI Decoupling (FilamentPHP v5 Back-Office + Custom Livewire v4 PWA):**
   - Back-office panels use open-source **FilamentPHP v5 + Livewire v4 + Tailwind CSS v4.1+** under `app/Filament/`. Paid UI suites (e.g., Flux Pro) are rejected.
   - `Parent / Guardian`, `Student`, and Resilient Offline Attendance interfaces use lightweight **Custom Livewire v4 + Tailwind CSS v4.1+ + Alpine.js PWA**.
   - Filament Resources and Livewire Components remain strictly thin presentation adapters delegating all business logic to Module `Actions` and `Services`.

## 3. Consequences

* **Positive:** Single-deployment simplicity on a 2-vCPU Linux VPS or Windows dev machine; strict ACID `DB::transaction()` guarantees between Admissions, Academics, and Double-Entry Finance; clean upgrade path for Stage 13–14 modules via feature flags.
* **Trade-offs / Mitigations:** Requires discipline to avoid importing foreign module Models; mitigated via explicit Service/DTO interfaces and automated Stage 4+ Pest Architecture / Larastan boundary tests.

## 4. Compliance Verification

- Stage 4+ Pest Architecture test MUST fail the build if any class in `app/Modules/A` imports an Eloquent model from `app/Modules/B`.
- Stage 4+ Larastan Level 6+ and Laravel Pint MUST pass across `app/Modules/`, `app/Filament/`, and `app/Livewire/`.
