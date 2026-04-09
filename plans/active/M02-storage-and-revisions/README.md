# Milestone 02 — Storage, Chunking, and Revisions

## Goal

Implement the durable storage model: CDC manifest building, chunk existence checks, upload sessions, chunk persistence, manifest persistence, revision creation, and integrity verification.

## Deliverables

- FastCDC-backed chunking adapter
- local filesystem storage backend
- S3 backend interface stub or initial implementation
- upload session API
- manifest + revision commit flow
- encrypted-at-rest chunk writes

## Tasks

### 1. Chunking adapter
Files:
- `internal/chunking/fastcdc.go`
- `internal/chunking/profile.go`
- `internal/chunking/manifest_builder.go`
- `internal/chunking/chunker_test.go`

Work:
- wrap `github.com/PlakarKorp/go-cdc-chunkers`
- implement default FastCDC profile
- stream chunk hashing and manifest draft building

### 2. Storage backend
Files:
- `internal/storage/store.go`
- `internal/storage/localfs/store.go`
- `internal/storage/localfs/store_test.go`
- `internal/storage/crypto.go`

Work:
- chunk exists by hash
- put encrypted chunk
- get/decrypt chunk stream
- verify stored chunk hash

### 3. Upload sessions
Files:
- `internal/storage/uploads.go`
- `internal/api/sync_uploads.go`

Work:
- create upload session
- compare proposed manifest to known chunks
- track missing/uploaded/verified status
- finalize session

### 4. Revision service
Files:
- `internal/revisions/service.go`
- `internal/documents/service.go`
- `internal/api/documents.go`

Work:
- create document + first revision
- append new revision
- set current revision
- create initial path binding

### 5. DB migrations
Files:
- `migrations/000002_storage.up.sql`
- `migrations/000002_storage.down.sql`

Work:
- manifests, chunks, manifest_chunks, revisions, upload_sessions tables

## Acceptance criteria

- client or test harness can build a manifest from a local file
- server reports missing chunks accurately
- uploading chunks and finalizing creates an immutable revision
- chunk data is encrypted at rest
- full-file digest verifies after reconstruction
