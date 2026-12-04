# ADR-0002: Local persistence and portable worlds

- Status: Accepted
- Date: 2026-12-05
- Governing decisions: D-03, D-04, R-18, R-25, R-26, R-32, R-33

## Context

The browser/device is the primary data location. The product must remain useful offline and must not imply that browser storage is indestructible.

## Decision

Use SQLite compiled for the browser and stored in the Origin Private File System (OPFS). Access the database from a dedicated worker. Use a single active writer and coordinate tabs so concurrent sessions cannot silently overwrite each other.

Store large binary assets in OPFS with database metadata and usage references. Request persistent storage where supported, monitor quota, surface storage errors and provide clear backup reminders.

Define a versioned .lorekeeper archive containing:
- manifest and format version
- SQLite database snapshot
- referenced assets
- checksums and metadata

Export/import must validate archive version, file paths, checksums and referential integrity before replacing or restoring data.

## Recovery rules

- Never treat browser storage as a backup.
- Never delete an asset while records still reference it.
- Interrupted writes must preserve the last committed transaction.
- Restore should be non-destructive until validation completes.
- Unsupported storage capabilities must produce an actionable explanation.

## Rejected alternatives

- Hive: no longer part of the approved stack.
- localStorage: unsuitable for structured records and large assets.
- IndexedDB-only application data: not selected as the primary relational model.
- Cloud sync: explicitly out of scope.
