# Language and Runtime Decision

## Decision

Use Go for the server and desktop client.

## Why Go

- Primary language familiarity and faster execution of the project
- Strong standard library for HTTP, crypto, I/O, and concurrency
- Straightforward single-binary builds for Linux and Windows
- Excellent fit for networking, API, and background-job workloads
- Good ecosystem for Postgres, S3, and desktop sync plumbing

## GC concerns

Go's garbage collector is not a reason to avoid Go here. The official GC guide is explicit that GC costs should be managed through allocation behavior, pacing, and memory limits, and the runtime itself uses a concurrent mark-and-sweep collector. The practical implication for Milto Drive is to favor streaming I/O, bounded buffers, chunk pipelines, and low-allocation hot paths rather than assuming GC makes the system unsuitable. citeturn752943search2turn752943search11

## When Rust might still appear

Rust is worth considering later only for a truly hot subsystem such as:
- CDC-heavy local scanning if profiling proves it is a bottleneck
- packfile writer/validator if one is introduced
- highly specialized compression/encryption code

## Current rule

Do not split the codebase across Go and Rust without measured evidence that a Rust component is needed.
