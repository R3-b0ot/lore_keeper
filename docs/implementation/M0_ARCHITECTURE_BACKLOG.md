# M0 Implementation Backlog — Architecture Proof

Status: Ready for implementation planning  
Authority: docs/SOURCE_OF_TRUTH.md  
Branch: redesign/rust-web-foundation

## Goal

Prove the approved Svelte + Rust/WASM + SQLite/OPFS + PWA architecture with a minimal end-to-end world creation flow. Do not build the full product UI in M0.

## Work packages

### M0.1 Repository and toolchain
- Establish a clean web/Rust workspace alongside archived/reference legacy code only if necessary.
- Pin Node, package manager, Rust toolchain and WASM target.
- Add formatting, linting, type-check and test scripts.
- Add CI for Rust native tests, WASM build, TypeScript and frontend tests.
- Document reproducible local setup.

Acceptance:
- Fresh clone can install dependencies and run all checks.
- CI runs without Flutter/Dart.

### M0.2 Rust domain proof
- Create lore-domain and lore-wasm crates.
- Implement typed IDs, World, EntityType, Entity and Relationship primitives.
- Add create-world, create-entity, create-relationship and get-related-entities operations.
- Define typed error responses and stable serialization.
- Test native and WASM builds.

Acceptance:
- Domain tests cover valid/invalid IDs, world scoping, entity type validation and relationship endpoints.
- No browser or Svelte dependency in domain crates.

### M0.3 Browser persistence proof
- Evaluate SQLite WASM/OPFS implementation and select a maintained browser-compatible driver.
- Run database work in a dedicated worker.
- Implement schema bootstrap and a minimal migration table.
- Add single-writer ownership and cross-tab coordination.
- Implement persistent-storage request and quota inspection.
- Add failure handling for unavailable OPFS, quota exhaustion and interrupted writes.

Acceptance:
- Create world/entity/relationship, reload page and recover records.
- Open second tab and confirm conflict-safe behaviour.
- Last committed transaction survives simulated interrupted write.
- Unsupported browser path gives a clear message and does not pretend persistence is available.

### M0.4 Svelte application shell
- Build responsive app shell and route skeleton.
- Add world picker, empty state and minimal world dashboard.
- Connect frontend to typed WASM operations.
- Add command palette scaffold and accessible navigation primitives.
- Implement loading, empty, error and storage-warning states.

Acceptance:
- Keyboard navigation works.
- Layout works at desktop, tablet and mobile breakpoints.
- No permanent multi-column editor layout.

### M0.5 PWA and offline
- Add manifest, icons and service worker.
- Cache application shell and versioned static assets.
- Define update strategy that does not interrupt active writes.
- Add offline status and storage status indicators.

Acceptance:
- After initial successful load, app shell starts offline.
- Existing local world can be opened and edited offline.
- Update activation preserves database state.

### M0.6 Proof flow and report
Complete the vertical slice:
1. Create a world.
2. Create two entities.
3. Link them with a relationship.
4. Write a short document with references to both.
5. Reload offline.
6. Confirm all records and links remain.
7. Export and restore a test archive.

Deliver:
- Architecture implementation report.
- Browser compatibility matrix.
- Storage recovery test report.
- Bundle-size baseline.
- Open risks and proposed M1 scope.

## Explicit non-goals

- No Hive importer.
- No full Atlas or Chronicle UI.
- No map editor.
- No AI integration.
- No cloud sync, accounts or collaboration.
- No Tauri or native desktop wrapper.
