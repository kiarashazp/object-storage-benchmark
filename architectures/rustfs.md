# RustFS — Architecture and Data Engineering Implications

[Project repository](https://github.com/rustfs/rustfs) · [Documentation](https://docs.rustfs.com/) · Role: **independent implementation with a MinIO-like storage model**

> Research snapshot: 2026-12-27. The selected test release and image digest are pending. Features documented on the development branch may differ from a released binary; confirm each feature against the pinned revision before testing. No performance results are asserted.

## 1. Overview

RustFS is an S3-compatible distributed object store implemented in Rust. It shares several storage design concepts with MinIO but is not merely a continuation of the same server binary. Its `ecstore` storage engine, metadata handling, and I/O layers form a useful comparison with the MinIO baseline. [1], [2]

The study should examine whether similar storage organization results in similar behavior under analytical workloads, and whether implementation differences measurably affect that behavior.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] --> S["RustFS S3 server"]
    S --> A["Application / storage API"]
    A --> E["ecstore engine"]
    E --> M["filemeta / object metadata"]
    E --> P["Pool and erasure set"]
    P --> D1["Drive: encoded shard"]
    P --> D2["Drive: encoded shard"]
    P --> DN["Other drives"]
    M -.-> P
```

| Component | Role |
|---|---|
| Server and application layer | S3 request and authorization handling |
| ecstore | Object storage, placement, coding, and disk operations |
| Metadata and I/O layers | Object state, version information, checksums, and storage I/O |
| Pool and erasure set | Placement and protection boundary |
| Healing and background services | Inspection and repair |

The diagram shows logical code and storage responsibilities; these are not all separately deployed network services. [1]

## 3. Storage model and metadata

RustFS uses pools, erasure sets, and per-object data/parity shards. It stores metadata in the `xl.meta` layout and can inline eligible data in metadata. Inline eligibility and the encoding formats can depend on shard geometry, stored size, versioning, and the selected release or feature gates. [2]

These similarities to MinIO do not imply identical performance or physical-format compatibility. The exact framing, integrity checks, synchronization operations, and file access patterns must be verified on the tested version.

## 4. Write and read paths

### Writing

1. The S3 layer validates the request and resolves the object.
2. The storage engine selects a layout and encodes the payload into the specified geometry.
3. Shards and metadata are committed using the required write quorum and effective durability settings.
4. The client receives an acknowledgment or an error.

### Reading

1. The server resolves the object's metadata and version.
2. The engine selects usable shards, validates integrity information as required, and reads the requested data.
3. If necessary and possible within the protection geometry, unavailable data fragments are reconstructed.
4. The data or requested range is returned to the client.

RustFS documents evolving encoding and framing behavior, including mechanisms relevant to small byte-range reads. Do not assume support or activation in the eventual benchmark image merely because a feature appears on the main branch. [2]

## 5. Data protection and durability

RustFS uses erasure coding for redundancy. Its documented configurable synchronization modes also control when files and relevant filesystem directory entries are synchronized before acknowledging writes. For example, strict and reduced-sync configurations do not necessarily provide the same protection against unexpected power loss. [3]

This is one of the main experimental confounders. A reduction in write latency obtained by weakening persistence semantics must not be reported as an unconditional improvement.

Record the effective durability setting and any bucket overrides, not only a global environment variable. If comparable persistence guarantees cannot be demonstrated across systems, report the configurations separately instead of claiming equivalence.

The exact read/write quorum depends on the selected geometry and release. Failure recovery and visibility after an unsuccessful write should be treated as correctness questions, not inferred from successful throughput tests.

## 6. S3 and application compatibility

RustFS publishes an executable S3 compatibility test matrix that distinguishes tested, planned, and excluded behavior. [4] It is evidence of test coverage, not proof that every S3 client or pipeline works unchanged.

Test the operations used by Spark, DuckDB, and Trino against the selected image. Include multipart completion and abort, READ/LIST visibility, valid range responses, and error handling.

### Physical compatibility with MinIO

S3 interface compatibility is distinct from interpreting existing MinIO disks. RustFS documentation identifies a feature-gated `m-compatible` I/O layer that is not included in default builds. [1], [5] Existing compressed, encrypted, or versioned data and the selected source format must be verified separately.

The main S3 benchmark should provision fresh isolated storage for each candidate. An in-place migration experiment, if ever included, requires a disposable copied dataset and a documented version matrix; it is not needed to measure query performance.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| Does the similar layout behave similarly? | Same S3 PUT/GET and LIST/HEAD profile | Comparable pool/drive geometry |
| How do synchronization policies affect results? | Write latency and throughput | Effective durability mode |
| How is partial I/O served? | Range GET p95/p99, transferred bytes | Selected encoding format and client offsets |
| How do small objects behave? | Ops/s and actual disk consumption | Inline eligibility, object sizes, key depth |
| Do applications execute correctly? | Validated Spark/DuckDB jobs | Same S3 client settings and dataset |

Record release commit, digest, feature flags, pool size, erasure policy, sync mode, versioning, namespace depth, filesystem, cache state, compression, and all measured resource limits. Do not infer Rust-driven performance advantages without measurements.

## 8. References

1. [RustFS architecture](https://github.com/rustfs/rustfs/blob/main/ARCHITECTURE.md)
2. [Erasure coding and object format specification](https://github.com/rustfs/rustfs/blob/main/docs/architecture/erasure-coding.md)
3. [Durability modes](https://github.com/rustfs/rustfs/blob/main/docs/operations/durability-modes.md)
4. [S3 compatibility matrix](https://docs.rustfs.com/en/reference/s3-compatibility)
5. [MinIO file-format compatibility](https://github.com/rustfs/rustfs/blob/main/docs/architecture/minio-file-format-compat.md)
6. [Developer integration guides](https://docs.rustfs.com/en/developer/integration)

[Back to architecture index](README.md)
