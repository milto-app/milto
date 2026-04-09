# Operations and Observability

## Deployment defaults

- reverse proxy or built-in TLS for production
- Postgres for metadata
- local FS or S3 for chunks/previews
- environment or config file driven setup

## Observability

### Logs
- structured JSON logs
- request ID and actor identifiers
- chunk/session IDs on storage operations

### Metrics
- upload session counts
- chunk upload bytes/sec
- missing chunk ratio
- revision commit latency
- event backlog depth
- preview job queue depth
- GC duration and deleted chunk count
- scrub errors

### Tracing
Optional OpenTelemetry integration at API, DB, and storage boundaries.

## Backup guidance

Back up:
- Postgres
- object/file storage for chunks and previews
- key material / wrapping key configuration

Restores must consider DB and storage snapshots as a consistent set.

## Repair tooling

Miltoctl should support:
- `miltoctl migrate`
- `miltoctl create-admin`
- `miltoctl storage scrub`
- `miltoctl storage gc --dry-run`
- `miltoctl storage gc --execute`
- `miltoctl repair manifests`
- `miltoctl jobs retry <id>`

## Security operations

- device revocation
- session revocation
- wrapping key rotation procedure
- share audit reporting
