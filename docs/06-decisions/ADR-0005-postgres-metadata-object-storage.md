# ADR-0005: Use Postgres for metadata and object storage for payloads

## Status
Accepted

## Context
Milto needs durable metadata coordination plus scalable payload storage.

Using PostgreSQL for all file payloads would overburden the database and blur responsibilities.

## Decision
Use:
- **Postgres** for metadata, revisions, manifests, chunk catalog, cursors, jobs, sharing state, and audit data
- **local filesystem** or **S3-compatible object storage** for encrypted chunk payloads and preview artifacts

## Consequences
- operational separation between metadata and payload storage
- cleaner scale path
- easier durability and object storage integration
- no dependence on Postgres as the primary binary payload store

