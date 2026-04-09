# Previews, Search, and Sharing

## Preview pipeline

### Initial preview targets
- images: thumbnails and resized previews
- PDFs: first-page preview and optional page previews
- text-like docs: extracted text snippet
- videos are not a priority in this project phase

### Preview jobs
1. revision committed
2. job enqueued based on mime type
3. worker reads revision manifest and materializes temp file or stream
4. preview asset generated
5. preview stored in same backend abstraction as chunks, but separate keyspace
6. preview asset row updated in Postgres

## Search and metadata

### Initial search
- path/name search
- tag filtering
- mime type filters
- date filters
- size filters

### Metadata extraction
- mime sniffing
- image dimensions
- PDF page count
- text extraction status
- EXIF summary where safe

Full-text search can come later without changing the document/revision model.

## Sharing model

### Internal sharing
- library membership roles
- document-level share grants optional later

### Public links
- tokenized public URLs
- optional password protection
- expiration support
- permission modes: view/download
- revocation and access logging

## Files to implement

- `internal/previews/service.go`
- `internal/previews/jobs.go`
- `internal/search/service.go`
- `internal/tags/service.go`
- `internal/sharing/service.go`
- `internal/sharing/public_handler.go`
