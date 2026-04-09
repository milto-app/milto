# Database Schema

## DB choice

Server metadata uses Postgres. Do not store primary chunk payloads in Postgres. Use Postgres for metadata, transactions, manifests, references, cursors, jobs, shares, and audit logs. Store chunk bytes in local filesystem or S3-compatible object storage.

## Migration strategy

- SQL migrations committed under `migrations/`
- no destructive migrations without explicit operator procedure
- nullable additions and backfills preferred
- event payload version bumps must be reflected in schema docs

## Core tables

### users
- `id uuid pk`
- `email citext unique not null`
- `display_name text not null`
- `password_hash text not null`
- `is_admin boolean not null default false`
- `status text not null` (`active`, `disabled`)
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### sessions
- `id uuid pk`
- `user_id uuid fk users`
- `token_hash bytea not null`
- `expires_at timestamptz not null`
- `created_at timestamptz not null`
- `last_seen_at timestamptz`
- `revoked_at timestamptz`

### devices
- `id uuid pk`
- `user_id uuid fk users`
- `name text not null`
- `platform text not null`
- `client_version text not null`
- `token_hash bytea not null`
- `last_seen_at timestamptz`
- `created_at timestamptz not null`
- `revoked_at timestamptz`

### libraries
- `id uuid pk`
- `owner_user_id uuid fk users`
- `name text not null`
- `kind text not null` (`personal`, `shared`)
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### library_members
- `library_id uuid fk libraries`
- `user_id uuid fk users`
- `role text not null` (`owner`, `editor`, `reader`)
- `created_at timestamptz not null`
- pk `(library_id, user_id)`

### documents
- `id uuid pk`
- `library_id uuid fk libraries`
- `owner_user_id uuid fk users`
- `current_revision_id uuid null`
- `current_path text not null`
- `file_name text not null`
- `mime_type text`
- `is_deleted boolean not null default false`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### document_path_bindings
- `id uuid pk`
- `document_id uuid fk documents`
- `library_id uuid fk libraries`
- `path text not null`
- `is_current boolean not null`
- `created_at timestamptz not null`
- unique current path constraint on `(library_id, path, is_current)`

### revisions
- `id uuid pk`
- `document_id uuid fk documents`
- `manifest_id uuid fk manifests`
- `revision_number bigint not null`
- `full_file_hash bytea not null`
- `size_bytes bigint not null`
- `mime_type text`
- `created_by_user_id uuid fk users`
- `created_by_device_id uuid fk devices`
- `created_at timestamptz not null`
- `retention_lock boolean not null default false`

### manifests
- `id uuid pk`
- `manifest_hash bytea unique not null`
- `chunking_profile text not null`
- `chunk_count integer not null`
- `size_bytes bigint not null`
- `full_file_hash bytea not null`
- `serialized_manifest jsonb not null`
- `created_at timestamptz not null`

### chunks
- `id uuid pk`
- `chunk_hash bytea unique not null`
- `plaintext_size integer not null`
- `ciphertext_size integer`
- `storage_backend text not null`
- `storage_key text not null`
- `encryption_mode text not null`
- `wrapped_data_key bytea`
- `nonce bytea`
- `auth_tag bytea`
- `created_at timestamptz not null`
- `verified_at timestamptz`

### manifest_chunks
- `manifest_id uuid fk manifests`
- `ordinal integer not null`
- `chunk_id uuid fk chunks`
- `offset_bytes bigint not null`
- `length_bytes integer not null`
- pk `(manifest_id, ordinal)`

### tags
- `id uuid pk`
- `library_id uuid fk libraries`
- `name text not null`
- `kind text not null` (`user`, `system`)
- `created_at timestamptz not null`
- unique `(library_id, name, kind)`

### document_tags
- `document_id uuid fk documents`
- `tag_id uuid fk tags`
- `created_at timestamptz not null`
- pk `(document_id, tag_id)`

### preview_assets
- `id uuid pk`
- `revision_id uuid fk revisions`
- `kind text not null` (`thumbnail`, `pdf-page-preview`, `text-extract`)
- `storage_backend text not null`
- `storage_key text not null`
- `status text not null`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### share_links
- `id uuid pk`
- `document_id uuid fk documents null`
- `library_id uuid fk libraries null`
- `revision_id uuid fk revisions null`
- `token_hash bytea unique not null`
- `permission text not null` (`view`, `download`)
- `password_hash text null`
- `expires_at timestamptz null`
- `created_by_user_id uuid fk users`
- `created_at timestamptz not null`
- `revoked_at timestamptz`

### upload_sessions
- `id uuid pk`
- `device_id uuid fk devices`
- `library_id uuid fk libraries`
- `document_id uuid null`
- `proposed_manifest jsonb not null`
- `status text not null` (`open`, `finalized`, `aborted`, `expired`)
- `expires_at timestamptz not null`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### upload_session_chunks
- `upload_session_id uuid fk upload_sessions`
- `chunk_hash bytea not null`
- `status text not null` (`missing`, `uploaded`, `verified`)
- `created_at timestamptz not null`
- `updated_at timestamptz not null`
- pk `(upload_session_id, chunk_hash)`

### sync_cursors
- `device_id uuid fk devices`
- `library_id uuid fk libraries`
- `last_event_seq bigint not null`
- `updated_at timestamptz not null`
- pk `(device_id, library_id)`

### sync_events
- `seq bigserial pk`
- `library_id uuid fk libraries`
- `event_type text not null`
- `aggregate_type text not null`
- `aggregate_id uuid not null`
- `payload_version integer not null`
- `payload jsonb not null`
- `created_by_user_id uuid fk users`
- `created_by_device_id uuid fk devices`
- `created_at timestamptz not null`

### conflicts
- `id uuid pk`
- `document_id uuid fk documents`
- `winning_revision_id uuid fk revisions`
- `losing_revision_id uuid fk revisions`
- `status text not null` (`open`, `resolved`)
- `created_at timestamptz not null`
- `resolved_at timestamptz`

### jobs
- `id uuid pk`
- `kind text not null`
- `payload jsonb not null`
- `status text not null`
- `attempt_count integer not null default 0`
- `run_after timestamptz not null`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

### audit_events
- `id uuid pk`
- `actor_user_id uuid fk users null`
- `actor_device_id uuid fk devices null`
- `event_type text not null`
- `target_type text not null`
- `target_id uuid null`
- `payload jsonb not null`
- `created_at timestamptz not null`

## Important indexes

- `documents(library_id, current_path)`
- `revisions(document_id, revision_number desc)`
- `chunks(chunk_hash)` unique
- `manifest_chunks(manifest_id, ordinal)`
- `sync_events(library_id, seq)`
- `share_links(token_hash)` unique
- `jobs(status, run_after)`

## Integrity rules

- `documents.current_revision_id` must reference a revision for the same document.
- `revisions.manifest_id` must reference a manifest whose `full_file_hash` matches the revision hash.
- `manifest_chunks` must be contiguous by `ordinal`.
- chunk rows are immutable after successful verification except for metadata such as `verified_at`.
