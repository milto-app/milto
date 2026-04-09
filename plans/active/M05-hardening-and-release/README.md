# Milestone 05 — Hardening, Repair, and Release

## Goal

Make the system operationally trustworthy: retention policies, GC, scrubbing, auditability, metrics, backup guidance, Windows packaging for the client, and release docs.

## Deliverables

- retention enforcement
- mark-and-sweep chunk GC
- integrity scrubber
- audit logs for critical actions
- metrics and health endpoints
- release packaging

## Tasks

### 1. Retention and GC
Files:
- `internal/revisions/retention.go`
- `internal/storage/gc.go`
- `internal/api/admin_storage.go`

### 2. Scrubbing and repair
Files:
- `internal/storage/scrub.go`
- `cmd/miltoctl/storage.go`

### 3. Audit and telemetry
Files:
- `internal/audit/service.go`
- `internal/api/admin_audit.go`
- `internal/telemetry/*`

### 4. Packaging
Files:
- `build/*`
- `scripts/release/*`

### 5. Documentation
Files:
- `docs/operator-guide.md`
- `docs/backup-restore.md`
- `docs/security-model.md`

## Acceptance criteria

- GC dry-run and execute modes work safely
- scrubber identifies corrupted or missing chunks
- audit log captures auth, device, sharing, and admin events
- Linux release artifacts generated; Windows client build produced
