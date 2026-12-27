# Garage — Architecture and Data Engineering Implications

[Project repository mirror](https://github.com/deuxfleurs-org/garage) · [Documentation](https://garagehq.deuxfleurs.fr/) · Role: **lightweight, replicated, distributed object storage**

> Research snapshot: 2026-12-27. Garage's main-v2 documentation is used for research; the tested release, cluster layout and all settings are pending. Diagrams are conceptual and do not assert a wire-level sequence. No performance results are asserted.

## 1. Overview

Garage is designed as an S3-compatible object store for small-to-medium self-hosted deployments, including clusters whose nodes are spread across physical locations. It separates object metadata from data blocks and uses replication, rather than the primary object-level erasure-coding approach used by MinIO. [1], [2]

Garage is particularly interesting because block-level deduplication and optional compression can influence measurements even when two systems receive the same number of logical bytes.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] --> S["Garage node: S3 endpoint"]
    S --> MD["Distributed metadata / object index"]
    S --> B["Block storage and content hashes"]
    L["Cluster layout: capacity and zones"] -.-> MD
    L -.-> B
    MD <-->|"Metadata replication and synchronization"| M2["Other nodes: metadata"]
    B <-->|"Replication of data blocks"| B2["Other nodes: block storage"]
```

| Logical responsibility | Role |
|---|---|
| S3 API | Handles requests, authentication and bucket/object operations |
| Metadata store | Tracks keys, object state and block references |
| Block storage | Stores content-addressed payload blocks |
| Cluster layout | Maps placement to nodes using capacity and configured zones |
| Replication and repair | Maintains copies and reconciles distributed state |

Metadata and data are kept in separately configured storage directories. These logical responsibilities can be hosted within the same Garage process; the metadata layer does not require a separately deployed database server. [2], [3]

## 3. Storage model and metadata

Garage divides non-inline object content into blocks of configurable size. A block's content hash is used in placement and deduplication, and compression using Zstd is optional. [2]

Object metadata links a logical bucket/key to its stored content. Blocks can be referenced by different logical objects. This challenges the assumption that uploading N bytes always generates N bytes of unique persisted payload.

For analytical data, the physical storage ratio and underlying I/O can vary with the repetition and entropy of input objects. A benchmark that fills every object with the same bytes could disproportionately favor deduplication rather than measuring the intended ingestion behavior.

The metadata engine and disk used for metadata can also affect LIST and HEAD independently of payload transfer. Record both storage paths and resource budgets.

## 4. Write and read paths

### Writing

1. An S3 request is received and authenticated by a Garage node.
2. The server determines the applicable object/metadata state and processes the payload.
3. Non-inline data is chunked, hashed and stored or reused according to content and placement rules.
4. Metadata is updated and the operation completes according to the effective replication and consistency mode.

### Reading

1. The endpoint retrieves the object's metadata and resolves its data representation.
2. The requested blocks or inline data are located and retrieved from available nodes under the configured read rules.
3. The server returns the requested bytes to the client.

The exact handling of small inline objects, range boundaries, compression, and metadata visibility should be checked against the pinned source version. Query latency from a single-host cluster does not demonstrate geographic access performance.

## 5. Data protection and consistency

Garage documents a configurable `replication_factor` and `consistency_mode`. For example, documentation for a three-replica cluster in the consistent mode describes read and write quorums of two. Degraded or dangerous modes can weaken visibility or persistence guarantees, and are not equivalent substitutes for the consistent profile. [3]

The benchmark must use a stated mode and replica factor, not assume all possible settings deliver equivalent protection. A one-copy test environment measures an unprotected setup.

Record the metadata backend, metadata and data disks, layout zones, block size, compression level, and repair/synchronization activity. If geographic or failure-domain tests are unavailable, do not claim to have evaluated those design goals.

## 6. S3 and application compatibility

Garage's S3 compatibility status lists supported core operations and multipart upload, but also documents omissions such as object versioning and legal-hold APIs. [4]

Run the common S3 correctness suite and real engine workloads. Test Range GET, LIST pagination, error responses, multipart completion and conditional operations needed by a workload. Do not treat the absence of an unused optional S3 feature as an automatic performance penalty, but report it in the compatibility matrix.

An object-versioning omission does not mean Garage lacks internal metadata history; internal version state is distinct from an exposed S3 versioning API.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| Do duplicate blocks affect results? | Physical/logical ratio and write latency | Distinct versus repeated payloads |
| How does compression affect costs? | CPU, throughput, physical storage | Document compression, input entropy |
| How do metadata-heavy workloads behave? | LIST/HEAD latency and PUT ops/s | Metadata store and disk |
| How do partial reads behave? | Range GET latency and logical bytes | Same offsets, block settings, cache |
| How does replication affect performance? | Write latency and network traffic | Replica factor and consistency mode |

Use deterministic but distinct payloads for the primary storage microbenchmark. A secondary repeated-content test may reveal deduplication behavior, clearly labeled. Keep logical contents identical across stores and account for compression/deduplication instead of treating them as invisible differences.

Record exact version/image, metadata backend, data and metadata paths, node/zone layout, replication factor, consistency mode, block size, compression, cache state, background repair, and full service resources.

## 8. References

1. [Garage repository and design goals](https://github.com/deuxfleurs-org/garage)
2. [Garage features and storage model](https://github.com/deuxfleurs-org/garage/blob/main-v2/doc/book/reference-manual/features.md)
3. [Configuration: replication, consistency and storage directories](https://github.com/deuxfleurs-org/garage/blob/main-v2/doc/book/reference-manual/configuration.md)
4. [S3 compatibility status](https://github.com/deuxfleurs-org/garage/blob/main-v2/doc/book/reference-manual/s3-compatibility.md)
5. [Garage main documentation](https://garagehq.deuxfleurs.fr/)

[Back to architecture index](README.md)
