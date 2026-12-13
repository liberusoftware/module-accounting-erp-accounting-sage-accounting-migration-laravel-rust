# Accounting Sage Accounting Migration — Laravel Rust

> This provider-neutral module owns Sage Accounting migration runs and opaque source records for chart and analysis types, contacts, products, sales and purchases, payments, bank, VAT/CIS evidence, currencies, budgets, attachments, and source IDs. Credentials are encrypted and never included in migration payloads. Imports are transactional and idempotent per run, entity type, and source ID; failed records remain operator-visible for recovery and reconciliation.

[Product reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament) · [Boilerplate reference](https://github.com/liberusoftware/project-boilerplate-laravel-filament) · [Liberu Software](https://liberusoftware.com)

## Overview

This repository is the planned Rust module for the **Accounting ERP** product. It is intended to provide a reusable Rust capability crate in the product workspace, with a clear public boundary that can be composed by the product host and reused without depending on host-specific implementation details.

## Planned capability scope

- This provider-neutral module owns Sage Accounting migration runs and opaque source records for chart and analysis types, contacts, products, sales and purchases, payments, bank, VAT/CIS evidence, currencies, budgets, attachments, and source IDs. Credentials are encrypted and never included in migration payloads. Imports are transactional and idempotent per run, entity type, and source ID; failed records remain operator-visible for recovery and reconciliation.

## Integration direction

- Keep domain rules, validation, and capability-specific persistence within this module.
- Expose explicit actions, queries, policies, and integration contracts for the host application.
- Keep tenant and actor context explicit across requests, jobs, and persistence operations.
- Add migrations, API routes, and web delivery only where this capability requires them.
- Keep optional API behavior aligned with Liberu's shared API contract and avoid coupling the module to a particular presentation layer.

## Repository status

This is a public module skeleton. It currently documents the intended capability boundary; implementation code, migrations, tests, and CI have not yet been added. The listed scope describes planned behavior, not shipped functionality.

## Related projects

- [Product application reference](https://github.com/liberusoftware/project-accounting-erp-laravel-filament)
- [Liberu Boilerplate README](https://github.com/liberusoftware/project-boilerplate-laravel-filament/blob/main/README.md)
- [Liberu documentation](https://github.com/liberusoftware/documentation)
