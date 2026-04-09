# Repository Structure

## Monorepo layout

```text
milto/
  cmd/
    miltod/
    miltoctl/
    milto-sync/
  internal/
    api/
    auth/
    config/
    db/
    storage/
    chunking/
    manifests/
    documents/
    libraries/
    revisions/
    sharing/
    previews/
    tags/
    search/
    sync/
    devices/
    jobs/
    audit/
    permissions/
    telemetry/
    web/
    clientcore/
  migrations/
  webapp/
    src/
    public/
    package.json
  docs/
  build/
  scripts/
  testdata/
```

## Directory ownership

### `cmd/miltod`
Server process composition only.
- bootstrap config
- init logger/metrics
- wire Postgres, storage backend, services, HTTP server

### `cmd/miltoctl`
Operator/admin CLI.
- run migrations
- create bootstrap admin
- scrub storage
- repair manifests
- garbage collection dry-run
- key rotation helpers

### `cmd/milto-sync`
Desktop sync client.
- watch local filesystem
- maintain local state DB
- perform sync loops
- manage local chunk cache

### `internal/storage`
Defines logical storage layer.
- chunk store interface
- upload session store
- scrubber
- garbage collector
- local FS implementation
- S3 implementation

### `internal/chunking`
CDC abstraction layer.
- interface wrapping FastCDC library
- chunking config versioning
- streaming chunk manifest builder

### `internal/manifests`
- manifest schema
- manifest hashing/serialization
- manifest validation

### `internal/documents`
- document creation/update rules
- path binding rules
- metadata projections

### `internal/revisions`
- immutable revision creation
- retention application
- revision locking/pinning

### `internal/sync`
- cursor logic
- event emission
- conflict generation
- sync request handlers

### `internal/clientcore`
Reusable sync code shared by Linux and Windows entrypoints later.

## Coding rules

- `internal/` packages own business logic.
- `cmd/` should contain almost no business logic.
- DB access should be behind typed repository interfaces or query packages.
- Event payloads must be versioned.
- APIs and DB migrations must be backward-compatible within a release line.

## Files to create first

### Foundation
- `cmd/miltod/main.go`
- `cmd/miltoctl/main.go`
- `cmd/milto-sync/main.go`
- `internal/config/config.go`
- `internal/api/router.go`
- `internal/db/postgres.go`
- `internal/telemetry/logger.go`
- `internal/telemetry/metrics.go`
- `migrations/000001_init.up.sql`
- `migrations/000001_init.down.sql`

### Storage/revision slice
- `internal/chunking/chunker.go`
- `internal/chunking/fastcdc.go`
- `internal/manifests/manifest.go`
- `internal/storage/store.go`
- `internal/storage/localfs/store.go`
- `internal/storage/s3/store.go`
- `internal/storage/uploads.go`
- `internal/revisions/service.go`

### Sync slice
- `internal/sync/service.go`
- `internal/sync/events.go`
- `internal/sync/conflicts.go`
- `internal/devices/service.go`
- `internal/clientcore/sync_loop.go`
- `internal/clientcore/scanner.go`
- `internal/clientcore/watcher.go`
