# TASK_INDEX

This file is the top-level milestone dispatch board for Milto.

## Milestone sequence

1. **M01 — Foundation**
   - repo bootstrap
   - configuration
   - app wiring
   - migrations framework
   - logging / metrics scaffolding
   - authentication and user bootstrap groundwork

2. **M02 — Storage and revisions**
   - document model
   - revisions
   - manifests
   - chunk catalog
   - storage backend interfaces
   - local filesystem backend
   - S3-compatible backend
   - upload sessions
   - envelope encryption services
   - garbage collection design

3. **M03 — Sync engine**
   - device registration
   - client state DB
   - scan / watch / journal
   - manifest creation
   - missing-chunk negotiation
   - upload finalization
   - event stream / cursor flow
   - conflict handling

4. **M04 — Sharing, previews, and search**
   - sharing model
   - public links
   - preview pipeline
   - metadata extraction
   - filters and search
   - permissions integration

5. **M05 — Hardening and release**
   - observability
   - repair tooling
   - scrubbing
   - backup / restore
   - release packaging
   - performance profiling
   - security review
   - docs hardening

## Dependency notes

- M02 depends on M01 being in place.
- M03 depends heavily on M02.
- M04 depends on M02 and parts of M03.
- M05 spans all previous milestones.

## Recommended reading order by milestone

### For M01
Read:
- `docs/01-product/product-requirements.md`
- `docs/02-architecture/system-architecture.md`
- `docs/02-architecture/repository-structure.md`
- `docs/02-architecture/language-runtime-decision.md`
- `plans/active/M01-foundation/README.md`

### For M02
Read:
- `docs/02-architecture/system-architecture.md`
- `docs/03-data/database-schema.md`
- `docs/03-data/storage-encryption.md`
- `docs/03-data/fastcdc-and-chunking.md`
- `plans/active/M02-storage-and-revisions/README.md`

### For M03
Read:
- `docs/02-architecture/system-architecture.md`
- `docs/03-data/database-schema.md`
- `docs/04-protocols/sync-protocol.md`
- `docs/04-protocols/api-surface.md`
- `plans/active/M03-sync-engine/README.md`

### For M04
Read:
- `docs/01-product/product-requirements.md`
- `docs/03-data/database-schema.md`
- `docs/04-protocols/api-surface.md`
- `docs/04-protocols/sharing-preview-search.md`
- `plans/active/M04-sharing-previews-and-search/README.md`

### For M05
Read:
- all milestone docs
- `docs/05-operations/operations-observability.md`
- relevant ADRs
- `plans/active/M05-hardening-and-release/README.md`

## Parallel work guidance

Safe-ish parallel tracks once implementation begins:
- M02 schema work and storage backend interface design
- M02 encryption service design and upload session design
- M03 client journal and server event stream work, once shared contracts are stable
- M04 preview pipeline and sharing model, once core revision model is stable

Avoid parallelizing:
- schema changes across multiple uncoordinated sessions
- sync contract changes without a single source of truth
- retention/GC logic before reachability rules are documented

## Next repo step after initialization

After the Git repo exists:
- break each milestone into task files under `plans/active/<milestone>/`
- assign one Codex session per task packet
- record dependencies and expected outputs directly inside each task file

