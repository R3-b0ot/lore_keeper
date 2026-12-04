# Lore Keeper agent instructions

Read `docs/SOURCE_OF_TRUTH.md` before every task. It is the only source of truth for requirements, decisions and rules; it wins over every other file. Read the relevant product specification and accepted ADRs before changing their areas.

## Engineering rules

- Follow the approved Svelte 5 + TypeScript frontend and Rust/WASM domain architecture.
- Keep domain rules in Rust; keep browser APIs, OPFS and worker integration behind adapters.
- Feature modules never access SQLite or OPFS directly.
- Use typed, validated frontend/domain contracts.
- SQLite runs in a dedicated worker with single-writer coordination.
- Browser storage is not a backup; test persistence, quota and recovery behaviour.
- Do not add Flutter, Dart, Hive, Provider, Riverpod or Tauri to the new application.
- Run the formatting, lint, type-check, unit, frontend and browser integration checks required by `docs/SOURCE_OF_TRUTH.md`.
- Commit messages cite requirement IDs and applicable decision IDs.
- Check current third-party package documentation and browser compatibility before using an API.
