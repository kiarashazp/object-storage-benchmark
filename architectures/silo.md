# PGSTY Silo — Architecture and Data Engineering Implications

[Project repository](https://github.com/pgsty/silo) · [Documentation](https://silo.pgsty.com/docs/) · Role: **maintained MinIO-derived implementation**

> Research snapshot: 2026-12-27. The Silo server release and digest used in the benchmark are pending. Project documentation currently describes the maintained release line, but the exact code differences relevant to performance must be verified for the selected paired releases. No performance results are asserted.

## 1. Overview

PGSTY Silo is a community-maintained fork of the open-source MinIO server. The project continues the inherited S3 server and provides its own releases, packages and maintenance. [1], [2]

Unlike the independently implemented candidates, Silo preserves much of MinIO's storage model. It provides a separate comparison question: how do two maintained code histories based on a similar architecture behave under identical data engineering workloads?

Silo is not affiliated with MinIO, Inc. The comparison concerns the fork and the archived open-source MinIO baseline, not commercial AIStor.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] --> S["Silo server: MinIO-derived S3 layer"]
    S --> P["Server pool"]
    P --> E["Erasure set"]
    E --> D1["Drive: data / parity + metadata"]
    E --> D2["Drive: data / parity + metadata"]
    E --> DN["Other drives in set"]
    H["Maintenance and source changes"] -.-> S
```

| Component | Role |
|---|---|
| Silo S3 server | Object/bucket API and request processing |
| Server pool | Inherited grouping of contributing servers and drives |
| Erasure set | Object placement and protection unit |
| Drive | Data/parity shards and integrated object metadata |
| Healing and background services | Inherited and evolving inspection/recovery mechanisms |

The main architecture is deliberately drawn similarly to MinIO. Differences in the exact code paths or behavior are a separate release-level question, not evidence of a new storage design. [1], [3], [4]

## 3. Storage model and metadata

Silo retains the MinIO-derived pool and erasure-set model with object-level protection in distributed deployments. Object metadata is maintained within the inherited storage format rather than through a new external namespace database. [3], [4]

The project aims to preserve compatibility with established MinIO data and configurations. However, continued development can alter specific metadata behavior, operational rules, features or supported migration directions.

Do not infer that identical architecture diagrams imply identical request latency, security, application-level semantics, or complete backwards readability.

## 4. Write and read paths

### Writing

1. The Silo server receives and validates an S3 write request.
2. The storage engine resolves the applicable pool and erasure set.
3. The server writes and commits the object's data and metadata according to the selected protection configuration.
4. The request is acknowledged or fails under that version's commit behavior and quorum requirements.

### Reading

1. The server locates the logical object and selects its metadata and relevant data fragments.
2. The engine reads or reconstructs the requested data where redundancy permits.
3. The S3 layer returns the object or selected byte range.

These high-level paths follow the inherited model. A performance explanation must identify concrete release-level implementation differences or supporting measurements instead of assuming the fork is faster or slower by virtue of its maintenance status.

## 5. Data protection and durability

The fork's operational documentation describes server pools, erasure sets and the inherited erasure-coding concepts. [3], [4] Use the same feasible topology and effective protection configuration as the MinIO baseline for a paired experiment.

Even with identical data/parity geometry, verify persistence-related settings and observable consistency rather than assuming exact equivalence. Record any maintenance activity and storage-engine behavior that could affect runs.

For example, a paired 4+2 configuration has a nominal 1.5× data-and-parity payload ratio in both systems, before metadata, stripe utilization and filesystem overhead. This is an illustration, not a chosen experimental topology.

## 6. S3 and physical-format compatibility

Silo aims to preserve the S3 API and established MinIO storage contracts, but documents version-specific upgrade checks and migration boundaries. [2], [5]

Verify CRUD, object naming, listing and pagination, multipart upload, range reads, conditional operations, and the success of identical analytic-engine pipelines.

For the main performance benchmark, use fresh and isolated datasets on each system. Do not allow the MinIO baseline and Silo to share live data disks. An in-place migration, if ever evaluated, is a separate experiment requiring disposable copies, integrity checks, version-specific release notes and a recovery plan. This document is not a migration recommendation.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| How similar is the storage behavior? | Paired GET/PUT and Range GET metrics | Identical set geometry and client |
| Do namespace operations differ? | LIST/HEAD latency, correctness | Same object keys and versioning |
| Do data jobs behave differently? | Spark/DuckDB result validation and runtime | Identical datasets and query settings |
| Does the fork differ in resource use? | CPU/RAM, disk I/O and p99 | Same hardware/resource limits |
| What changed between builds? | Release note and source diff review | Pin exact MinIO and Silo revisions |

Report Silo separately as a shared-lineage candidate, not as an independent storage design. Keep performance conclusions separate from security/maintenance status. Where a measured difference is seen, investigate the release diff and profiling evidence before attributing causality.

Record both software versions, image digests, pool geometry, parity, drive mapping, filesystem, background work, cache, durability-related settings and build-specific differences. This paired comparison is especially sensitive to unrecorded configuration changes.

## 8. References

1. [PGSTY Silo repository: lineage and maintenance scope](https://github.com/pgsty/silo)
2. [Silo documentation and release information](https://silo.pgsty.com/docs/)
3. [Core operational concepts](https://silo.pgsty.com/operations/concepts/)
4. [Silo erasure coding](https://silo.pigsty.io/operations/concepts/erasure-coding/)
5. [Version-specific MinIO migration compatibility](https://silo.pgsty.com/compatibility/migration/)
6. [Upstream MinIO distributed storage design](https://github.com/minio/minio/blob/master/docs/distributed/DESIGN.md)

[Back to architecture index](README.md)
