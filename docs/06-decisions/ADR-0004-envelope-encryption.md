# ADR-0004: Use server-side envelope encryption at rest

## Status
Accepted

## Context
Milto requires a strong security baseline while preserving:
- server-side previews
- metadata extraction
- sharing
- central authoritative sync
- practical dedupe

Full client-side zero-knowledge encryption would complicate or degrade those features.

## Decision
Use **server-side envelope encryption at rest** as the default model.

## Consequences
- data is encrypted at rest using data keys protected by a wrapping/master key
- the default product remains compatible with previews, sharing, and server-side processing
- future client-encrypted library modes may be added later, but are not the base model
- logical chunk identity and physical encrypted representation must remain separate

