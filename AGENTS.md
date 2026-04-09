# AGENTS.md

## Project overview

Milto is a self-hosted document sync and management platform.

Core architectural decisions:
- Go server and Go desktop client
- central authoritative sync model
- Postgres for metadata in serious installs
- local filesystem and/or S3-compatible object storage for encrypted chunk objects
- content-addressed chunk storage with manifests and revisions
- FastCDC-style content-defined chunking via a Go library, wrapped behind an internal abstraction
- React web UI served by the Go binary in release builds
- Linux-first development, Windows as the first expansion target
- full revision history, sharing, previews, metadata, and tagging are first-class concerns

## Repo workflow rules

Before making changes:
1. Read this file.
2. Read `TASK_INDEX.md`.
3. Read the relevant milestone file under `plans/active/`.
4. Read all referenced durable docs under `docs/`.
5. State the files you plan to add or modify.
6. Keep changes tightly scoped to the assigned milestone or task.
7. Update docs when interfaces, schema meaning, or wire contracts change.

## Documentation boundaries

Use `docs/` for durable source-of-truth material:
- architecture
- schema
- protocols
- storage/encryption
- operations
- ADRs

Use `plans/active/` for execution material:
- milestone packets
- implementation checklists
- task breakdowns
- sequencing notes

Do not mix sprint chatter into `docs/`.

## Coding standards to preserve once code exists

- explicit package boundaries
- small, boring interfaces
- no hidden global state
- request-scoped work must use `context.Context`
- structured logging only
- wrap errors with context
- never log secrets, tokens, raw keys, or plaintext sensitive data
- prefer deterministic behavior over cleverness
- keep storage, sync, and encryption paths auditable

## Database and migration rules

When schema work begins:
- every schema change must ship with migrations
- schema docs must be updated when semantics change
- do not silently repurpose columns
- tombstones, revision retention, and chunk reachability must remain explicit

## API and protocol rules

When endpoint or sync contract work begins:
- update the API surface docs when contracts change
- update sync protocol docs when cursor/event semantics change
- preserve backward-compatibility notes when applicable
- document event payload changes clearly

## Storage and encryption guardrails

- do not replace the chunk + manifest model with whole-file blob shortcuts
- do not introduce plaintext-at-rest storage as a “temporary” path
- do not couple chunk identity to storage backend details
- keep logical identity, encryption, and physical storage layout separated in the design
- do not add client-side encryption as default behavior without updating sharing/preview/search implications in docs

## Codex task behavior

A Codex session should:
- read only the docs needed for its task
- avoid widening scope
- produce predictable, reviewable outputs
- explain assumptions where docs are incomplete
- leave the repo in a state where another agent can continue cleanly

