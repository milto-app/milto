# ADR-0001: Use Go over Rust for the primary codebase

## Status
Accepted

## Context
Milto needs:
- fast iteration
- cross-platform server and desktop client support
- single-binary distribution
- production-grade concurrency and networking
- a realistic chance of being finished well by a Go-first developer

Rust offers strong memory-safety guarantees without garbage collection, but it would slow down implementation across the whole product if adopted as the default language prematurely.

## Decision
Use **Go** as the primary language for the server and desktop client.

## Consequences
- faster iteration and simpler cross-compilation
- good fit for HTTP APIs, background workers, filesystem integration, and packaging
- GC must be handled sensibly in hot paths, but is not considered a blocker
- Rust may still be considered later for highly specific hot subsystems if justified by profiling

