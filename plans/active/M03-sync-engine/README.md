# Milestone 03 — Sync Engine and Event Log

## Goal

Deliver reliable two-way sync through server sequencing, local state DB, scanner/watcher integration, event log, cursors, and conflict tracking.

## Deliverables

- device registration
- local client state DB
- watcher + periodic scanner
- sync event append/read APIs
- cursor ack
- conflict creation and exposure

## Tasks

### 1. Device service
Files:
- `internal/devices/service.go`
- `internal/api/devices.go`
- `migrations/000003_devices_sync.up.sql`

### 2. Sync events
Files:
- `internal/sync/events.go`
- `internal/sync/service.go`
- `internal/api/sync_events.go`

Work:
- append events transactionally on document/revision/path mutations
- list events since cursor
- ack cursors

### 3. Client local state
Files:
- `internal/clientcore/db.go`
- `internal/clientcore/models.go`
- `internal/clientcore/scanner.go`
- `internal/clientcore/watcher.go`
- `internal/clientcore/sync_loop.go`

Work:
- local SQLite schema
- track file observations and manifests
- periodic reconciliation scan

### 4. Conflict logic
Files:
- `internal/sync/conflicts.go`
- `internal/api/conflicts.go`

Work:
- preserve both revisions on concurrent divergent edits
- mark conflict rows
- emit conflict event

## Acceptance criteria

- two clients can sync changes through server
- move/rename does not trigger reupload when content unchanged
- conflict rows created for divergent edits
- cursors advance reliably after client apply
