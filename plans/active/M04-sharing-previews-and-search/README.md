# Milestone 04 — Sharing, Previews, and Search

## Goal

Add the product-facing features that make the system usable beyond raw sync: sharing, public links, previews, metadata extraction, tags, and filtered search.

## Deliverables

- shared libraries and member roles
- share links with expiry/password support
- preview generation jobs
- tags and metadata filters
- document detail UI with revisions and shares

## Tasks

### 1. Sharing
Files:
- `internal/sharing/service.go`
- `internal/sharing/public_handler.go`
- `internal/api/shares.go`
- `migrations/000004_sharing.up.sql`

### 2. Preview pipeline
Files:
- `internal/previews/service.go`
- `internal/previews/jobs.go`
- `internal/api/previews.go`
- `migrations/000005_previews.up.sql`

### 3. Search and tags
Files:
- `internal/tags/service.go`
- `internal/search/service.go`
- `internal/api/tags.go`
- `internal/api/search.go`

### 4. Web UI feature pages
Files:
- `webapp/src/features/libraries/*`
- `webapp/src/features/documents/*`
- `webapp/src/features/shares/*`
- `webapp/src/features/admin/*`

## Acceptance criteria

- users can share a library with another user
- users can create and revoke public links
- image and PDF previews render in UI
- tag filters and basic search work
