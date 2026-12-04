# Lore Keeper Product Specification

Status: Approved direction, Dec 5, 2026  
Authority: `docs/SOURCE_OF_TRUTH.md`  
Product: Dedicated worldbuilding application

## Product statement

Lore Keeper is a local-first worldbuilding studio for creating, organising, exploring and maintaining fictional universes. It combines structured reference records with freeform writing, relationships, chronology and optional creative assistance.

It is not a general notes application with a set of worldbuilding templates.

## Product principles

1. Create first; structure can be added progressively.
2. Every world is an independent workspace.
3. Entities, documents and events are distinct, connected concepts.
4. References point to stable IDs and types, never copied names.
5. AI is optional, scoped and review-only.
6. The user's local data is primary; export and recovery are essential.
7. The redesigned interface preserves capabilities, not old layouts.

## Primary navigation

- **Worlds:** world switcher, overview, recent work and world settings.
- **Atlas:** characters, places, species, factions, objects, cultures, systems and custom entity types.
- **Writing:** lore documents, manuscripts, chapters, scenes, research and notes.
- **Connections:** relationship explorer, backlinks, family trees and graph filters.
- **Chronicle:** eras, calendars, events, lanes and chronology checks.
- **Settings:** appearance, storage, backups, schemas and AI providers.

Collections and tags are cross-cutting organisational tools, not alternate ownership hierarchies.

## Core domain concepts

- **World:** top-level isolated fictional universe.
- **Entity:** typed record such as character, location, species, faction or custom type.
- **Document:** freeform structured text with links to entities and other documents.
- **Event:** chronological occurrence with date semantics and multiple participants.
- **Relationship:** first-class connection between records with a type, direction and optional properties.
- **Collection:** user-defined grouping across record types.
- **Asset:** image, map, document or imported resource with usage tracking.
- **Canon assertion:** established or proposed fact with provenance and status.

## Hybrid writing

The editor supports two complementary experiences:

### Freeform documents
Rich text, headings, lists, tables, images, attachments, slash commands, inline entity references, backlinks, history, autosave and distraction-free mode.

### Structured entity profiles
Custom fields and sections, rich-text descriptions, galleries, tags, relationships, linked documents, event participation and provenance.

A user can promote a document into an entity profile through a reviewable conversion flow. The original content must be retained. No automatic destructive extraction.

## Interaction requirements

- Ctrl+K command palette for content and actions.
- @mention and [[ entity linking, with autocomplete and previews.
- Slash commands inside the editor.
- Quick-create from any major workspace.
- Context drawer for linked records without losing editor position.
- Backlinks and recently visited records.
- Undo/redo for meaningful edits.
- Drag-and-drop for collections, sections and timeline events.
- Responsive drawers on narrow screens; no permanently compressed multi-column editor.
- Keyboard access is first-class but never mandatory.

## Visual direction

Dark-first, fully designed light theme; indigo accent; restrained surfaces; editorial typography; clear density hierarchy; tactile but subtle transitions. Use design tokens rather than hardcoded feature colours. Dense information belongs in browsing/exploration; writing mode should minimise distraction.

## Local-first promise

No account, server, cloud sync or collaboration is required. The app must work offline after its first successful load. Browser storage can be cleared or evicted; the UI must explain this honestly, request persistent storage where available, monitor quota, and make portable export/restore easy to find.

## Canon and validation

Canon states: Draft, Proposed, Canon, Deprecated and Alternate. Deterministic validation covers broken references, missing required fields, invalid date ranges and chronological conflicts. Narrative contradiction detection may use AI, but results must show evidence and require user review. No automated canon mutation.

## AI

Provider-independent and optional. Initial local provider target: LM Studio-compatible OpenAI API. Remote providers are opt-in. Every request exposes the context scope: current document, selected entity, collection or user-selected world records. AI output is a suggestion; it never silently overwrites content.

## Initial release exclusions

No accounts, cloud sync, collaboration, hosted wiki, public API, RPG rules engine, achievements, voice memos or Hive importer. Maps remain a later milestone and are built from scratch under existing R-15 to R-17.

## Acceptance journey

A user can create a world, add two entities, link them, write a document that references both, create an event with participants, reload offline and recover all data, then export and restore the complete world.
