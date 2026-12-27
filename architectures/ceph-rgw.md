# Ceph RGW — Architecture and Data Engineering Implications

[Project repository](https://github.com/ceph/ceph) · [Ceph documentation](https://docs.ceph.com/) · Role: **general-purpose distributed storage through the RADOS Gateway**

> Research snapshot: 2026-12-27. The Ceph release and actual cluster configuration are pending. The Tentacle documentation is used for architectural research, not a commitment to a benchmark version. The diagram is simplified. No performance results are asserted.

## 1. Overview

Ceph is a distributed storage platform for object, block, and file storage built on RADOS. This study concerns only the RADOS Gateway (RGW), which provides S3 and Swift-compatible access to the RADOS cluster. CephFS and RBD are outside the primary scope. [1], [2]

The aim is to examine the behavior of the S3 access layer and its underlying distributed engine under analytical workloads, not to compare general infrastructure functionality.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] --> G["RADOS Gateway (RGW)"]
    G -->|"Object metadata / indexes"| I["RADOS metadata and index pools"]
    G -->|"librados requests"| R["RADOS data pools"]
    R --> PG["Placement Groups (PGs)"]
    PG --> O1["Object Storage Daemon"]
    PG --> O2["Object Storage Daemon"]
    PG --> ON["Other OSDs"]
    MON["Monitor cluster maps"] -.-> G
    MON -.-> PG
    MGR["Manager: operational telemetry"] -.-> O1
```

| Component | Role |
|---|---|
| RGW | Translates object API operations into RADOS operations |
| Pool | Logical storage group and protection/placement policy |
| Placement group | Groups underlying RADOS objects for placement and recovery |
| OSD | Stores data, participates in recovery and data protection |
| Monitor | Maintains authoritative cluster maps |
| Manager | Provides cluster administration and telemetry |

Ceph computes placement from cluster maps rather than consulting a central location record for every RADOS object. An underlying object maps to a PG, and CRUSH determines the responsible OSDs according to placement rules and failure domains. [1], [3]

The CephFS Metadata Server is not required for the RGW object path.

## 3. Storage model and metadata

An S3 object is not necessarily a single RADOS object. RGW can represent it using a head object containing object metadata, a manifest and potentially some initial data, plus additional RADOS objects for the payload. [4]

Bucket indexes are a separate metadata structure containing object entries used during LIST operations. An index can be sharded across multiple underlying objects, enabling additional parallelism for index updates. The shard count and resharding state can change the cost of metadata-heavy workloads. [5]

Consequently, a query scanning data and a workload discovering many keys may place different demands on RGW and RADOS.

## 4. Write and read paths

### Writing

1. RGW receives and authenticates the S3 request.
2. It organizes content and metadata into the appropriate RADOS representations and associated pools.
3. RADOS maps underlying objects to PGs and applies the configured placement and redundancy rules.
4. RGW updates the relevant bucket index state and completes the API operation.

The precise ordering and transaction behavior are release-dependent and must be verified when testing failed operations.

### Reading

1. RGW resolves the object's logical metadata and payload layout.
2. It uses the RADOS client to access the required underlying objects.
3. The OSDs retrieve the data or reconstruct missing fragments where protection permits.
4. RGW returns the object or requested byte range through the S3 interface.

LIST requests exercise the bucket index rather than requiring client access to every payload. Range reads may also differ from full-object reads in how the underlying RADOS objects are retrieved.

## 5. Data protection and durability

Ceph supports replicated pools and erasure-coded pools with configurable placement and redundancy. In typical RGW configurations, payload data may use EC while metadata or indexes that require omap support use replicated pools. [4], [6]

For an example EC profile with four data and two parity shards, the nominal payload cost is 6/4 = 1.5× for fully populated stripes. The actual logical-to-physical ratio also includes metadata, index replication and storage overhead.

The configured pool size, minimum size, EC profile, CRUSH rule, failure domains, and current PG health matter. Recovery or rebalancing can consume disk and network bandwidth and affect application performance even on unchanged hardware.

Before steady-state tests, record cluster health and whether background recovery, scrubbing or rebalancing is active. Recovery-load experiments should be reported separately if included.

## 6. S3 and application compatibility

RGW documents support for a substantial subset of S3 operations. [2], [7] Validate the selected release's actual behavior using Spark S3A, DuckDB, and optionally Trino with the same required operation suite.

Do not compare S3 access to another candidate's native filesystem interface. If multiple gateways or a load balancer are used, record the topology and include their resource cost.

A single-host Ceph environment may be sufficient for a functional experiment, but cannot establish the performance or failure behavior of a multi-node colocation or production cluster.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| Does the bucket index constrain discovery? | LIST/HEAD and small PUT latency | Index shard count, key distribution |
| How does object layout handle reads? | Full and range GET latency, throughput | Object size, pool layout and client behavior |
| How does concurrency affect RGW and OSDs? | p99, aggregate throughput, errors | RGW count, CPU, network |
| How costly is protection? | Disk/network I/O, physical storage | Replicated index pools, payload policy |
| Does infrastructure overhead influence results? | Total service CPU and RAM | Account for all daemons, not RGW alone |

Record exact Ceph release/image, OSD and device layout, pool/PG profiles, CRUSH rules, bucket index sharding, RGW instances, cluster health, cache state, background work and all resource constraints.

## 8. References

1. [Ceph architecture](https://docs.ceph.com/en/tentacle/architecture/)
2. [Ceph Object Gateway](https://docs.ceph.com/en/tentacle/radosgw/)
3. [OSDs and PG placement](https://docs.ceph.com/en/tentacle/rados/operations/monitoring-osd-pg/)
4. [RGW data layout and pools](https://docs.ceph.com/en/tentacle/radosgw/layout/)
5. [Bucket index and sharding](https://docs.ceph.com/en/tentacle/dev/radosgw/bucket_index/)
6. [Ceph pool, PG and CRUSH configuration](https://docs.ceph.com/en/tentacle/rados/configuration/pool-pg-config-ref/)
7. [RGW S3 API](https://docs.ceph.com/en/tentacle/radosgw/s3/)

[Back to architecture index](README.md)
