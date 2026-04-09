# API Surface

## Principles

- REST/JSON first
- server-sent events or websocket optional later for push updates
- all write endpoints authenticated
- browser and device auth separated cleanly

## Route groups

### Auth
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`

### Users and devices
- `GET /api/v1/users/me`
- `GET /api/v1/devices`
- `POST /api/v1/devices/register`
- `POST /api/v1/devices/{id}/revoke`

### Libraries
- `GET /api/v1/libraries`
- `POST /api/v1/libraries`
- `POST /api/v1/libraries/{id}/members`
- `DELETE /api/v1/libraries/{id}/members/{userId}`

### Documents
- `GET /api/v1/libraries/{id}/documents`
- `GET /api/v1/documents/{id}`
- `GET /api/v1/documents/{id}/revisions`
- `POST /api/v1/documents/{id}/move`
- `POST /api/v1/documents/{id}/delete`

### Upload/sync
- `POST /api/v1/sync/upload-sessions`
- `GET /api/v1/sync/upload-sessions/{id}`
- `GET /api/v1/sync/upload-sessions/{id}/missing-chunks`
- `PUT /api/v1/sync/upload-sessions/{id}/chunks/{chunkHash}`
- `POST /api/v1/sync/upload-sessions/{id}/finalize`
- `POST /api/v1/sync/commit`
- `GET /api/v1/sync/events`
- `POST /api/v1/sync/cursors/ack`

### Tags and metadata
- `GET /api/v1/tags`
- `POST /api/v1/tags`
- `POST /api/v1/documents/{id}/tags`

### Shares
- `GET /api/v1/shares`
- `POST /api/v1/shares`
- `POST /api/v1/shares/{id}/revoke`
- `GET /public/share/{token}`

### Preview assets
- `GET /api/v1/revisions/{id}/previews`

### Admin
- `GET /api/v1/admin/jobs`
- `POST /api/v1/admin/jobs/{id}/retry`
- `GET /api/v1/admin/storage/integrity`
- `POST /api/v1/admin/storage/gc/dry-run`

## Error model

```json
{
  "error": {
    "code": "chunk_missing",
    "message": "One or more referenced chunks are not available",
    "details": {}
  }
}
```

## Versioning

- API version in URL path
- event payload version inside sync payloads
- additive changes preferred
