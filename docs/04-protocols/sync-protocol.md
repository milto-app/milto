# Sync Protocol

## Sync model

Milto Drive uses a central authoritative sync model. Clients sync through the server. The server is authoritative for sequencing, sharing, revisions, and visibility of changes.

## Device registration

### Flow
1. User logs in via browser or CLI bootstrap flow.
2. Client requests device registration token.
3. Server creates device record and returns device token.
4. Client stores token securely in OS keychain when possible.

## Local client state

Client local SQLite must store:
- files seen locally
- last-known path and file metadata
- manifest cache and chunk hashes
- pending local operations
- upload session resume state
- per-library sync cursor
- device token metadata

## Event sourcing model

Every mutation creates a sync event.

Event types:
- `document.created`
- `document.moved`
- `document.deleted`
- `revision.created`
- `document.tags_updated`
- `share.created`
- `share.revoked`
- `conflict.created`

## Core sync loop

### Outbound
1. Watcher/scanner detects local change.
2. Client normalizes into one of:
   - create
   - modify
   - delete
   - move/rename
3. For create/modify, client builds manifest.
4. Client opens upload session and sends manifest proposal.
5. Server returns missing chunk list.
6. Client uploads missing chunks.
7. Client commits mutation.
8. Server transaction updates metadata and appends sync event.

### Inbound
1. Client requests events since cursor.
2. Server returns ordered events.
3. Client materializes missing revisions and applies path/share/tag changes.
4. Client advances cursor after successful application.

## Conflict policy

- Same document changed independently before convergence => preserve both outcomes.
- Canonical winner becomes current revision according to server sequencing rules.
- Loser becomes conflict sibling or conflict copy.
- Server emits `conflict.created` event.
- UI exposes conflict for manual resolution.

## Rename detection

- Prefer stable local file IDs/inodes where available.
- Fall back to path + recent manifest/hash correlation.
- A rename should not trigger chunk reupload if content has not changed.

## Endpoint outline

- `POST /api/v1/devices/register`
- `POST /api/v1/sync/upload-sessions`
- `GET /api/v1/sync/upload-sessions/{id}/missing-chunks`
- `PUT /api/v1/sync/upload-sessions/{id}/chunks/{chunkHash}`
- `POST /api/v1/sync/upload-sessions/{id}/finalize`
- `POST /api/v1/sync/commit`
- `GET /api/v1/sync/events?libraryId=&since=`
- `POST /api/v1/sync/cursors/ack`

## Payload versioning

All event payloads must include a `payload_version`. Do not break old clients silently.

## Idempotency

- Chunk upload is idempotent by chunk hash.
- Finalize is idempotent by upload session ID.
- Commit should support idempotency keys so client retries do not create duplicate revisions.
