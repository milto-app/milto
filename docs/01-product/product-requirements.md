# Product Requirements Document

## Vision

Build a fast, self-hosted document management and sync product for self-hosters, families, and small teams. The product should feel modern, focused, and reliable, not like a generalized suite. The intent is to become an Immich-like alternative to Google Drive for people who care about performance, ownership, and straightforward deployment.

## Product pillars

- Fast upload, browse, and download experience
- Reliable bi-directional desktop sync
- Strong document organization and metadata
- Full revision history with admin-configurable retention
- First-class sharing and public links
- Useful previews from the first usable release
- Strong security posture, including encryption at rest
- Single-binary server deployment and single-binary desktop client

## Target users

### Primary
- Self-hosters
- Families
- Small teams

### Not primary
- Enterprise migrations from Google Workspace or Microsoft 365
- Regulated deployments needing advanced DLP/compliance suites
- Real-time collaborative editing suites

## Core features

### Required
- User accounts and login
- Devices and device registration
- Personal and shared libraries
- Folder-like organization with stable document IDs behind the scenes
- Tags
- Rich document metadata
- Revision history
- Conflict handling
- Public and internal sharing
- Preview generation for common types
- Sync client for Linux first, Windows next
- Admin settings for retention and sharing controls

### Explicit anti-goals
- Chat, calendar, or workspace suite features
- Office-document coauthoring in the browser
- Plugin marketplace in core product
- Script execution inside the product runtime

## Release-quality definition

A release-worthy product must include:
- durable storage semantics
- repair and integrity verification tooling
- usable web UI
- resumable uploads
- server-side event log and sync cursors
- auditability for auth, device, and share actions
- operational documentation for backups and restores

## Non-functional requirements

- Single-node deployable with local FS storage
- Durable with S3-compatible storage in production-style deployments
- Postgres required for server metadata
- Strong integrity checks on chunks and revisions
- No data loss on partial upload failures
- No GC of reachable chunks
- Horizontal scaling optional later; not artificially blocked by design

## UX expectations

- Browse and search should feel responsive
- Sync state should be visible and understandable
- Conflicts must be obvious, not hidden
- Public links should be easy to create and revoke
- Preview should work for common types without needing third-party services
