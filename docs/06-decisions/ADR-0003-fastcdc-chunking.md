# ADR-0003: Use FastCDC-style content-defined chunking

## Status
Accepted

## Context
Milto needs:
- resumable uploads
- dedupe across revisions and files
- efficient reuse when files change slightly
- a chunking strategy that survives insertions and shifts better than fixed-size chunking

## Decision
Adopt **FastCDC-style content-defined chunking** as the recommended chunking strategy and hide the implementation behind an internal abstraction.

## Consequences
- stronger dedupe characteristics than fixed-size chunking
- more complexity than whole-file blobs, but better fit for the intended product
- chunking parameters must be versioned and treated as compatibility-sensitive
- the project should use an existing Go CDC library rather than writing a custom chunker initially

