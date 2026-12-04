# ADR-0001: Web runtime and platform

- Status: Accepted
- Date: 2026-12-05
- Decision owners: Product owner
- Governing decisions: D-01, D-02, R-23, R-24

## Context

The product is web-first and local-first. A desktop shell would add installation and platform coupling without serving the approved primary delivery model.

## Decision

Build a browser-native application using Svelte 5 and TypeScript. Package it as an installable Progressive Web App. Compile the Rust domain engine to WebAssembly. Do not introduce Tauri for the initial release.

The application must be responsive across desktop, tablet and mobile. Offline use is supported after the application shell and required assets have been cached.

## Boundaries

- Svelte owns rendering, navigation, accessibility and transient UI state.
- Rust/WASM owns domain rules and deterministic domain operations.
- Browser adapters own OPFS, workers, downloads, clipboard, service worker and browser capability detection.
- UI modules never access SQLite or OPFS directly.

## Consequences

Positive:
- One primary web delivery target.
- Shared domain logic independent of UI presentation.
- Installable and offline-capable experience without a separate desktop runtime.

Trade-offs:
- Browser storage quotas and lifecycle must be handled explicitly.
- Browser compatibility must be tested.
- Some OS-level integrations are unavailable or inconsistent.

## Rejected alternatives

- Flutter: rejected by approved D-01.
- Tauri: unnecessary for the initial web-first product.
- Server-backed application: conflicts with local-first D-03.
