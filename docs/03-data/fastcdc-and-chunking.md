# FastCDC and Chunking Design

## Recommendation

Use content-defined chunking (CDC) from the start. Do not write a custom chunking algorithm.

The recommended implementation path is a small internal abstraction around an existing Go CDC library. The strongest candidate right now is `github.com/PlakarKorp/go-cdc-chunkers`, which provides a unified interface for FastCDC, UltraCDC, and KFastCDC. Plakar describes it as a package for variable-sized, content-aware chunks designed for deduplication, delta encoding, and change tracking. citeturn752943search0turn752943search3

## Why CDC instead of fixed-size chunks

CDC preserves dedupe much better when bytes are inserted near the start of a file. Fixed-size chunking shifts all subsequent boundaries and destroys chunk reuse in many common edit patterns.

## Why FastCDC as default

FastCDC gives a good tradeoff between:
- throughput
- chunk-size distribution
- dedupe quality
- implementation availability in Go

## Internal abstraction

Do not bind business logic directly to the external library.

```go
package chunking

type Profile struct {
    ID          string
    Algorithm   string
    MinSize     int
    AvgSize     int
    MaxSize     int
}

type ChunkMeta struct {
    Ordinal   int
    Offset    int64
    Length    int
    Hash      []byte
}

type Chunker interface {
    BuildManifest(r io.Reader, profile Profile) (ManifestDraft, error)
}
```

## Profile recommendation

Initial default profile:
- algorithm: `fastcdc`
- min size: 256 KiB
- avg size: 1 MiB
- max size: 4 MiB

Store the chunking profile ID in the manifest so profile changes remain traceable.

## Important rules

- Version chunking profiles.
- Never silently change chunking profile defaults for an existing repository without explicit migration rules.
- Build manifests in a streaming fashion.
- Hash chunks while streaming; do not keep whole-file buffers.

## Pipeline

```text
file -> reader -> CDC chunker -> chunk hasher -> manifest builder -> missing-chunk query -> upload
```

## Expected files

- `internal/chunking/chunker.go`
- `internal/chunking/fastcdc.go`
- `internal/chunking/profile.go`
- `internal/chunking/manifest_builder.go`
- `internal/chunking/chunker_test.go`

## Notes on future algorithm changes

The abstraction should permit future alternatives, but FastCDC remains the default until real profiling proves another choice is better.
