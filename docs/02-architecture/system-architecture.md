# System Architecture

## Top-level components

```text
[React Web App]
      |
      v
[Go HTTP API / Milto Server]
  |        |         |         |           |
  |        |         |         |           +--> Background jobs
  |        |         |         +--> Preview/extractor workers
  |        |         +--> Sync/event coordinator
  |        +--> Postgres metadata DB
  +--> Storage backend adapter (local FS or S3-compatible)

[Desktop Sync Client]
  - watcher
  - scanner
  - chunker
  - manifest builder
  - upload/download engine
  - local SQLite state
```

## Core design rules

1. Server is authoritative for metadata and sync sequencing.
2. Documents have stable IDs independent of paths.
3. Revisions are immutable.
4. Chunks are immutable and content-addressed.
5. Physical storage is abstracted from logical chunk identity.
6. Every state mutation becomes an event in a monotonic event log.
7. Encryption and storage durability are part of the base architecture, not bolt-ons.

## Server subsystems

### API gateway layer
Responsibilities:
- HTTP routing
- auth/session middleware
- CSRF protection for browser endpoints
- request validation
- API versioning

### Auth and identity
Responsibilities:
- local user auth
- password hashing with Argon2id
- device tokens
- session issuance and revocation
- permission checks

### Document/catalog domain
Responsibilities:
- libraries
- path bindings
- document metadata
- revisions
- tags
- shares

### Storage domain
Responsibilities:
- chunk existence checks
- upload sessions
- finalize and reference linking
- integrity verification
- chunk scrubbing
- garbage collection

### Sync domain
Responsibilities:
- device registration
- cursor tracking
- mutation sequencing
- event feed
- conflict bookkeeping

### Jobs domain
Responsibilities:
- preview generation
- metadata extraction
- retention cleanup
- chunk GC
- integrity scrubbing
- reindex and repair

## Request/data flows

### Upload and commit
1. Client scans file and builds manifest.
2. Client opens upload session.
3. Server responds with missing chunk set.
4. Client uploads only missing chunks.
5. Server verifies each chunk hash before durable commit.
6. Client commits revision/path mutation.
7. Server writes transaction to Postgres.
8. Server appends sync event.
9. Jobs are enqueued for preview and metadata extraction.

### Download and materialize
1. Client requests current revision and manifest.
2. Client checks local chunk cache.
3. Client downloads only missing chunks.
4. Client reconstructs target file.
5. Client verifies whole-file digest.
6. Client performs atomic replace on local path.

### Rename/move
1. Client submits path mutation referencing stable document ID.
2. Server updates path binding.
3. Server emits move event.
4. Other clients apply path change without treating it as delete+create.

## Frontend architecture

- React SPA bundled into static assets and embedded into the server binary for release builds.
- Feature areas:
  - library browser
  - document detail and revisions
  - tag management
  - share management
  - admin settings
  - device management
  - conflicts and job status

## Deployment modes

### Small single-node
- miltod
- Postgres
- local filesystem chunk storage

### Durable self-hosted
- miltod
- Postgres
- S3-compatible object storage
- reverse proxy / TLS terminator

## Scaling assumptions

The initial implementation can run single-process, but the boundaries should allow splitting background jobs and HTTP/API roles later without changing the data model.
