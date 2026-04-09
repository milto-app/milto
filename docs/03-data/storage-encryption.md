# Storage Backend and Encryption Design

## Storage model

Milto Drive uses:
- immutable content-addressed chunks
- immutable manifests that describe ordered chunk layout
- immutable revisions that reference manifests
- mutable documents and path bindings that point to current revisions

Users do not see chunks. Chunks are an internal durability and dedupe mechanism.

## Why chunks instead of whole-file blobs

Chunks provide:
- resumable uploads
- dedupe across revisions and files
- efficient reuse when files change slightly
- better integrity verification
- easier corruption isolation and repair

Whole-file blob storage is simpler, but it loses too much value for this product's goals. The modern design is not chunks *versus* blob backends; it is chunks stored **on top of** a blob/object backend. The chunk is the logical unit, while local FS or S3 is the physical storage backend.

## Physical backends

### Supported
- local filesystem
- S3-compatible object storage

### Not recommended as primary payload backend
- Postgres large binary storage

Reason: Postgres is excellent for metadata and transactional coordination, but chunk payloads belong in an object/file backend for operational simplicity and scale.

## Chunk object layout

Suggested storage key pattern:

```text
chunks/sha256/ab/cd/<full-hash>
```

Optional future packing layer:
- pack multiple chunks into a pack object for efficiency
- keep logical chunk identity independent from physical packing

Do not start with packfiles unless profiling justifies them.

## Manifest format

A manifest should contain:
- chunking profile ID
- ordered chunk list
- chunk hashes
- chunk sizes
- offsets
- full-file size
- full-file SHA-256
- manifest format version

Store canonical serialized manifest in Postgres, and optionally cache derived binary form later.

## Durability and corruption handling

### Rules
- Chunks are immutable after verification.
- A revision is committed only after every referenced chunk is durably present.
- Garbage collection removes only unreachable chunks after mark-and-sweep or equivalent reachability analysis.
- Scrub jobs re-read stored chunks and re-verify chunk hashes.

### Corruption response
- mark chunk as suspect
- identify affected manifests and revisions
- raise admin-visible integrity event
- block new materialization from suspect chunk until resolved, if policy requires

## Encryption model

### Recommended default
Server-side envelope encryption at rest.

Flow:
1. plaintext chunk arrives over TLS
2. server generates or obtains a data key
3. server encrypts chunk with that data key
4. server wraps the data key under a master/wrapping key
5. server stores ciphertext chunk plus encrypted data-key metadata

This follows the standard envelope encryption pattern described in official AWS KMS/S3 documentation: data is encrypted with a data key, and that data key is encrypted with a wrapping key. citeturn752943search1turn752943search4turn752943search14

### Why not default to client-side encryption?
Client-side encryption is appropriate for zero-knowledge storage, but it conflicts with several desired product behaviors:
- server-generated previews
- rich metadata extraction
- content-based search/indexing
- simpler cross-user sharing UX
- global dedupe across users/libraries

Therefore:
- default mode is trusted-server with encrypted-at-rest chunks
- architecture leaves room for future client-encrypted library mode

## Hashing and dedupe rule

Use plaintext content hash as logical chunk identity in the default trusted-server mode. Store encrypted chunk bytes physically. This keeps dedupe/integrity semantics stable while allowing encrypted-at-rest storage.

## Key management

### Baseline
- instance master key / wrapping key
- per-chunk or per-object data key
- key metadata versioning
- rotation support for wrapping keys

### Operators
- support static key files for self-hosters initially
- design a KMS/HSM abstraction for future support

## Garbage collection

### Strategy
- mark live chunks by traversing manifests referenced by live revisions under retention policy
- sweep unreachable chunks not referenced by any open upload session or pinned preview asset
- support dry-run mode and reporting

### Safety checks
- minimum age threshold before deletion
- double-check reachability in transaction before final delete
- structured audit event for every GC run
