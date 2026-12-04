# ADR-0004: Hybrid editor and document format

- Status: Accepted
- Date: 2026-12-05
- Governing decisions: P-01, P-03, R-03, R-05, R-07, R-29

## Context

Lore Keeper must support both narrative writing and structured reference records. Documents and entities have different lifecycles and must not be collapsed into one universal record type.

## Decision

Use Tiptap/ProseMirror for rich text. Persist a versioned ProseMirror JSON document model, not rendered HTML alone. Implement typed inline nodes/marks for entity references and document links. Store stable target IDs and entity/document type; render current names from canonical records.

The editor supports:
- freeform documents and manuscript hierarchy
- structured entity profiles with custom fields and rich-text sections
- inline linking and autocomplete
- backlinks and hover/context previews
- autosave, revision history, diff and undo/redo
- Markdown, DOCX and PDF export as separately tested output paths

## Conversion

A document may be promoted into an entity profile through an explicit preview-and-confirm workflow. Conversion must preserve the source document and report which fields will be populated. No silent extraction or destructive replacement.

## Consequences

Tiptap provides a mature editor foundation, but custom nodes, schema migrations and large-document performance require dedicated tests. Editor schema versions must be independent from the SQLite schema version.
