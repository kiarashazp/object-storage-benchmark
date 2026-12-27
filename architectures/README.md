# Object Storage Architecture Notes

Companion documentation for **Benchmarking Open-Source Object Storage for Data Processing: Finding a MinIO Alternative**.

The purpose is to connect architectural mechanisms to data engineering workload behavior. These documents are architecture research and an experimental planning aid, not deployment guides, migration instructions or performance rankings.

## Candidates

| System | Architecture notes | Role in study |
|---|---|---|
| MinIO | [minio.md](minio.md) | Baseline |
| RustFS | [rustfs.md](rustfs.md) | Independent implementation with a similar storage model |
| SeaweedFS | [seaweedfs.md](seaweedfs.md) | Volume-oriented storage |
| Apache Ozone | [apache-ozone.md](apache-ozone.md) | Dedicated metadata and storage management |
| Ceph RGW | [ceph-rgw.md](ceph-rgw.md) | S3 access over general-purpose RADOS |
| Garage | [garage.md](garage.md) | Replicated, content-addressed storage |
| PGSTY Silo | [silo.md](silo.md) | Maintained MinIO-derived implementation |

## Reading the notes

Every candidate file uses the same structure:

1. Overview and role in the study.
2. Conceptual Mermaid architecture diagram.
3. Storage model and metadata.
4. Write and read paths.
5. Data protection and durability.
6. S3 and application compatibility.
7. Benchmark implications and controls.
8. Linked primary references.

## Methodological boundaries

- **Documented does not mean experimentally verified.** Observations in these files are based on project documentation and source material; they are not reported measurements.
- **Version-specific behavior matters.** The research snapshot is dated 2026-12-27. Pin each release, source commit and image digest before running experiments. Some reference pages track development branches or future releases and are not version locks.
- **S3 only in primary comparisons.** Native filesystem or catalog interfaces belong to separate integration experiments.
- **Control protection and persistence.** Replication factor, erasure coding, write acknowledgment and persistence semantics are distinct. Report non-equivalent protection profiles clearly.
- **Use identical logical data and requests.** Compression, deduplication, key patterns, cache state, background work and metadata services can change physical I/O.
- **Verify correctness first.** An unsupported operation or wrong analytical result is a finding, not a slow performance sample.
- **Do not infer cluster scalability from a single-host test.** Record actual hardware and deployment conditions.
- **Silo has shared lineage with MinIO.** Include it in measured comparisons but label its architectural relationship explicitly.

Benchmarks have not been executed. The selected configurations, results, and interpretation will be documented separately once the experimental environment is agreed.
