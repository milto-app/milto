# ADR-0002: Use a central authoritative sync model

## Status
Accepted

## Context
Milto is not a pure peer-to-peer file exchange tool. It needs:
- revisions
- sharing
- previews
- metadata extraction
- public links
- permissions
- a server-side document model

Generic peer sync engines create tension with these requirements.

## Decision
Use a **central authoritative server** as the sync coordinator and source of truth for metadata state.

## Consequences
- simpler and more coherent revision, sharing, and preview semantics
- easier public-link and permission handling
- desktop clients synchronize through the server rather than directly with each other
- the sync engine becomes part of the product identity rather than an external bolt-on

