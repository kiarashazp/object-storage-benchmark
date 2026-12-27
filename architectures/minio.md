# MinIO — Architecture and Data Engineering Implications

[Project repository](https://github.com/minio/minio) · [Community documentation](https://minio.community/community/minio-object-store/) · Role: **benchmark baseline**

> Research snapshot: 2026-12-27. This document summarizes the open-source Community Edition, not commercial AIStor. The exact release, image digest, and storage configuration used for benchmarking are pending. Diagrams are conceptual; No performance results are asserted.

## 1. Overview

MinIO is an S3-compatible object store with an integrated storage engine. Object requests, namespace operations, data placement, and object metadata are handled by MinIO itself rather than by a separate namespace database. Its distributed storage model uses pools, erasure sets, and drives. [1], [2], [3]

This is the baseline for the study because the purpose is to compare alternatives to an existing MinIO-based data platform. A query engine that uses the S3 API interacts with the same type of endpoint throughout the evaluation.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] -->|"S3 requests"| S["MinIO server / cluster endpoint"]
    S --> P["Server pool selection"]
    P --> E["Selected erasure set"]
    E --> D1["Drive: data / parity + metadata"]
    E --> D2["Drive: data / parity + metadata"]
    E --> DN["Other drives in set"]
```

| Component | Architectural responsibility |
|---|---|
| S3 server | Authentication, request handling, object and bucket operations |
| Server pool | A group of servers and drives contributing storage capacity |
| Erasure set | The placement and redundancy unit for an object |
| Drive | Stores object shards and associated metadata |
| Scanner and healing | Background inspection and recovery, where configured |

A pool may contain multiple erasure sets. An object is assigned to one set rather than sprayed across every drive in the entire cluster. Pool expansion can add sets and capacity but does not necessarily redistribute previous objects immediately. [2], [3]

## 3. Storage model and metadata

MinIO splits an erasure-coded object into data and parity shards using Reed–Solomon coding. Each set provides its own protection and quorum boundary.

The internal metadata format includes an `xl.meta` file, which records the information needed to locate object versions, parts, and erasure-coded data. Small eligible objects may have their payload included directly in this metadata rather than in separate shard files. Eligibility is dependent on the release and configuration; it is not a universal fixed-size threshold. [3], [4]

This has two distinct implications for analytical platforms:

- A small-object workload may exercise object creation and filesystem metadata differently from a large sequential scan.
- Listing and HEAD requests should be measured separately from GET transfers, because payload throughput is not a substitute for namespace performance.

## 4. Write and read paths

### Writing an object

1. An S3 client sends PUT or multipart upload requests.
2. The server authenticates the request, resolves the destination pool and erasure set, and applies the relevant write policy.
3. The storage engine encodes data and writes shards and metadata to the set. An eligible small object may use inline storage.
4. The object becomes visible according to the operation's commit and quorum behavior; the client receives success or failure.

### Reading an object

1. The server locates the object and reads the relevant metadata.
2. It selects data shards and reconstructs missing fragments if necessary and sufficient valid shards remain available.
3. The requested payload or byte range is returned through the S3 endpoint.

For Parquet, query engines can request footers, indexes, and column ranges instead of downloading an entire file. The logical bytes delivered to the client can therefore be much smaller than the underlying I/O. Range alignment, erasure-block reconstruction, read-ahead settings, and client concurrency are relevant.

## 5. Data protection and durability

With a set of eight drives using four data shards and four parity shards, the nominal payload storage ratio is 8/4 = 2 before additional metadata, filesystem, and small-object overhead. Four valid shards can reconstruct the data, while the special equal-data-and-parity geometry requires a higher write quorum to avoid split-brain writes. [2]

This example is illustrative, not the proposed experiment topology. The benchmark must distinguish:

- Configured EC geometry and placement across failure domains.
- Read availability versus successful write availability.
- Write acknowledgment versus persistence after a power loss.
- Nominal protection versus measured physical storage consumption.

A single-node single-drive test provides no equivalent distributed fault tolerance.

## 6. S3 and application compatibility

The Community Edition documents supported and unsupported S3 APIs. [5] Verify the actual selected release using a fixed client and common test suite:

- Core CRUD, HEAD and LIST with pagination.
- Valid and invalid byte ranges, multipart upload and abort.
- Read-after-write behavior and conditional operations required by the workload.
- Actual Spark S3A, DuckDB and (if included) Trino workflows.

Verify the output using independent expected values, byte hashes, or row counts. Do not assume that an ETag is a universal content checksum, especially for multipart objects.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| Does object count change performance? | PUT/GET ops/s and p95/p99 | Total logical data, key structure |
| How are large ranges served? | Sequential GET MiB/s, Range GET latency | Same object bytes and requested offsets |
| How expensive is data discovery? | LIST/HEAD latency | Prefix depth and pagination |
| How do requests scale? | Throughput and errors by concurrency | Same client, CPU and network budget |
| How costly is protection? | Physical/logical ratio, CPU, disk I/O | EC geometry, drive topology, healing state |

Record release/tag, image digest, pool/drive layout, set size and parity, filesystem, cache state, compression or encryption settings, versioning, and background activity for every run. Do not compare a no-redundancy setup against a protected setup as if their guarantees were equal.

## 8. References

1. [MinIO open-source repository and archived status](https://github.com/minio/minio)
2. [Core operational concepts](https://minio.community/community/minio-object-store/operations/concepts.html) and [erasure coding](https://github.com/minio/docs/blob/main/source/operations/concepts/erasure-coding.rst)
3. [Distributed storage design](https://github.com/minio/minio/blob/master/docs/distributed/DESIGN.md)
4. [Maintainer discussion: inline objects and xl.meta](https://github.com/minio/minio/discussions/16411)
5. [Community S3 API compatibility](https://minio.community/community/minio-object-store/reference/s3-api-compatibility.html)
6. [Expansion behavior](https://minio.community/community/minio-object-store/operations/deployments/baremetal-expand-minio-deployment.html)

[Back to architecture index](README.md)
