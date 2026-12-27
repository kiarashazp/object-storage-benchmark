# Apache Ozone — Architecture and Data Engineering Implications

[Project repository](https://github.com/apache/ozone) · [Documentation](https://ozone.apache.org/docs/) · Role: **distributed object storage designed in the Hadoop ecosystem**

> Research snapshot: 2026-12-27. The tested release, S3 Gateway settings, bucket layout, and deployment topology are pending. The diagrams describe logical roles, not the final test topology. No performance results are asserted.

## 1. Overview

Apache Ozone provides a distributed object store with a namespace layer distinct from allocation and physical data storage. It groups storage blocks into containers and exposes an S3-compatible endpoint, as well as native filesystem access. [1], [2]

It is a useful candidate for analytical platforms that need predictable handling of large datasets, metadata-intensive operations, and parallel data transfer. This is an architectural research question, not evidence that Ozone outperforms other stores.

## 2. Architecture

```mermaid
flowchart TD
    C["Spark / Trino / DuckDB / S3 SDK"] --> G["Ozone S3 Gateway"]
    G -->|"Namespace requests"| OM["Ozone Manager"]
    OM --> OMD["Namespace / key metadata"]
    OM <-->|"Block allocation"| SCM["Storage Container Manager"]
    SCM -.-> DN1["DataNode: containers and blocks"]
    SCM -.-> DN2["DataNode: containers and blocks"]
    G <-->|"Payload reads and writes"| DN1
    DN1 <-->|"Write pipeline / data protection"| DN2
```

| Component | Role |
|---|---|
| Ozone Manager (OM) | Logical namespace: volumes, buckets, keys and associated metadata |
| Storage Container Manager (SCM) | Physical placement, block allocation, container management and cluster storage state |
| DataNode | Stores data blocks in containers, participates in replication or EC |
| S3 Gateway (S3G) | Converts S3 requests to native Ozone operations |
| Ratis | Consensus-based mechanisms for relevant replicated pipelines and highly available metadata services |

The gateway performs native Ozone client operations on behalf of S3 clients. It streams payload data to and from DataNodes; the metadata layers do not need to act as the bulk data storage layer. [1], [2]

## 3. Storage model and metadata

Ozone organizes the logical namespace into volumes, buckets and keys. Its physical representation consists of blocks grouped into storage containers; containers are not Docker or Kubernetes containers.

OM maintains key metadata and block references, whereas SCM manages container placement and storage allocation. This distinction can reduce the number of placement units the storage manager handles relative to individual keys. [1], [3]

Ozone also offers bucket-layout choices such as Object Store and File System Optimized. The S3 Gateway default and behavior should be recorded, since directory-oriented access and key naming can differ across layouts and releases. [2]

A dataset with many small Parquet files can exercise OM and namespace operations differently from the same number of bytes in a small set of large files.

## 4. Write and read paths

### Writing

1. A client sends a PUT or multipart upload to S3G.
2. OM handles the key-level creation/open operation and obtains the required block allocations from SCM.
3. The gateway's Ozone client streams payload data to the DataNode pipeline using the configured protection policy.
4. The corresponding key state is committed to OM and the operation returns success or error.

### Reading

1. S3G resolves the bucket and key through OM.
2. OM returns the information needed to locate the key's data blocks.
3. The underlying client accesses the DataNodes to retrieve requested data.
4. S3G streams the object or requested range to the S3 client.

Exact block boundaries, allocation behavior, read strategy, and multipart handling depend on configuration and the selected version. The metadata and data paths provide separate places to investigate performance constraints.

## 5. Data protection and durability

Ozone supports replicated data and erasure-coded data, with different write pipelines. Ratis is used for consensus-based replication and high-availability mechanisms in applicable components. [3]

A three-copy configuration has a nominal 3× payload space cost, while an illustrative 6+3 EC profile has a nominal cost of 1.5× for fully populated stripes. Actual overhead depends on object size, block/stripe utilization, metadata, and other storage factors.

The study must not equate different protection policies on the basis of their raw storage throughput. Record:

- Replication type, factor or EC policy, and DataNode placement.
- OM/SCM high-availability mode and total cost of all services.
- Effective write acknowledgment and observable read-after-write behavior.

Do not claim large-cluster scalability or fault tolerance from a single-host development deployment.

## 6. S3 and application compatibility

Ozone S3G documents common object/bucket operations and multipart support. [2] The selected S3 client's actual read, write, list, range and conditional behavior must still be verified.

Spark can access Ozone through both its native filesystem interface and the Hadoop S3A connector via S3G. [4] For comparability with MinIO, all primary tests should use the S3 interface. A native `ofs://` experiment is a separate access-path study, not a directly comparable S3 result.

If Iceberg is included, use the same table format, catalog and commit mechanism for all S3 systems unless the experiment explicitly tests native integration.

## 7. Benchmark implications

| Question | Proposed measurement | Key control |
|---|---|---|
| How does the namespace handle object count? | LIST latency and small PUT/HEAD ops/s | Key count, prefix layout, OM and bucket layout |
| How does bulk data transfer behave? | GET/PUT throughput | Same client, block settings, protection |
| How do partial Parquet reads behave? | Range GET latency, query duration | Identical Parquet files and query plans |
| How do parallel jobs use services? | Concurrent latency, throughput, CPU/RAM | Include S3G, OM, SCM and DataNodes in budget |
| How does protection affect efficiency? | Physical/logical ratio, disk/network I/O | Replication or EC configuration |

Record Ozone release, image digest, bucket layout, S3G count, OM/SCM topology, DataNode count and devices, block/container settings, protection policy, background state, client configuration and actual resource use.

## 8. References

1. [Apache Ozone architecture overview](https://ozone.apache.org/docs/core-concepts/architecture/overview/)
2. [Ozone S3 Gateway and bucket configuration](https://ozone.apache.org/docs/core-concepts/architecture/s3-gateway/)
3. [Data and metadata replication](https://ozone.apache.org/docs/core-concepts/replication/)
4. [Spark integration and access mechanisms](https://ozone.apache.org/docs/user-guide/integrations/spark/)
5. [Cluster components and deployment architectures](https://ozone.apache.org/docs/core-concepts/architecture/)

[Back to architecture index](README.md)
