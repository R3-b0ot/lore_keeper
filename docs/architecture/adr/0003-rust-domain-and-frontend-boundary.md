# ADR-0003: Rust domain engine and frontend boundary

- Status: Accepted
- Date: 2026-12-05
- Governing decisions: D-01, P-01, P-03, R-24, R-27, R-28

## Context

Worldbuilding contains interconnected data and deterministic rules. Domain behaviour must be testable independently of the browser UI and persistence implementation.

## Decision

Create a Rust workspace with domain crates. Compile the browser-facing facade to WebAssembly. The domain engine must not depend on Svelte, DOM APIs or OPFS.

Initial crate responsibilities:
- lore-domain: IDs, shared types, invariants and domain errors.
- lore-worlds: world lifecycle and settings.
- lore-entities: entity types, schema definitions and entity operations.
- lore-relationships: relationship records, traversal and backlinks.
- lore-documents: document metadata and typed document references.
- lore-chronology: calendars, eras, date ranges and event ordering.
- lore-validation: structural and deterministic chronology checks.
- lore-search: query model, ranking and index coordination.
- lore-format: archive manifest and import/export contracts.
- lore-wasm: typed browser-facing API facade.

Persistence is behind repository/port interfaces. Browser adapters implement those ports; native tests can use in-memory or temporary storage adapters.

## Frontend contract

Use generated or schema-validated request/response types. Avoid hand-maintained duplicate domain definitions. Every operation returns typed success or domain error results.

The UI may own transient state, focus, open drawers, filters and editor selection. It may not reimplement canonical domain validation.

## Testing

- Native Rust unit tests for domain rules.
- Property tests for IDs, relationships and archive validation where useful.
- WASM integration tests for browser-facing operations.
- Browser tests for worker/storage adapters.
