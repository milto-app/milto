# Milestone 01 — Foundation and Skeleton

## Goal

Create the baseline repository, server skeleton, client skeleton, configuration system, auth bootstrap, Postgres migrations, and storage abstraction interfaces.

## Deliverables

- compiles server/client/ctl binaries
- React web app embedded in server binary build
- Postgres connection + migration runner
- bootstrap admin creation
- auth/session skeleton
- storage, chunking, sync interfaces defined

## Tasks

### 1. Repository bootstrap
Files:
- `go.mod`
- `cmd/miltod/main.go`
- `cmd/miltoctl/main.go`
- `cmd/milto-sync/main.go`
- `internal/config/config.go`
- `internal/telemetry/logger.go`
- `internal/telemetry/metrics.go`

Work:
- initialize module
- set build targets
- load config from env/file
- start server and health route

### 2. Web app bootstrap
Files:
- `webapp/package.json`
- `webapp/src/main.tsx`
- `webapp/src/App.tsx`
- `internal/web/embed.go`

Work:
- create minimal React app
- build static assets
- embed assets into Go binary
- serve `/` from embedded assets

### 3. Database bootstrap
Files:
- `internal/db/postgres.go`
- `migrations/000001_init.up.sql`
- `migrations/000001_init.down.sql`

Work:
- connect to Postgres
- create migration runner command in `miltoctl`
- create first schema for users, sessions, devices, libraries

### 4. Auth bootstrap
Files:
- `internal/auth/service.go`
- `internal/auth/passwords.go`
- `internal/api/router.go`
- `internal/api/middleware.go`

Work:
- Argon2id password hashing
- admin bootstrap CLI
- login/logout/me routes

### 5. Interface definitions
Files:
- `internal/storage/store.go`
- `internal/chunking/chunker.go`
- `internal/sync/service.go`
- `internal/manifests/manifest.go`

Work:
- define interfaces only
- no full implementation yet

## Acceptance criteria

- `miltod` starts and serves health + static UI
- `miltoctl migrate` works
- `miltoctl create-admin` works
- user can log in via API
- interfaces compile cleanly
