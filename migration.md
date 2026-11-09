# Quick guide: Migrating from IBM Analytics Engine to watsonx.data Spark engine

## Purpose
The topic provides a high-level overview to help you migrate Spark applications and workloads from IBM Analytics Engine to watsonx.data Spark engine. It highlights key advantages, migration steps, and risk mitigation tips for a smooth transition.

## Table of contents

- [Benefits of migrating to watsonx.data Premium Spark](#why-move-to-watsonxdata-spark-engine)
- [What's changing?](#whats-changing)
- [What stays the same?](#what-stays-the-same)
- [Architecture differences](#architecture-differences)
- [Migration overview](#migration-overview)
- [Application migration considerations](#application-migration-considerations)
- [Data migration notes](#data-migration-notes)
- [Risk mitigation tips](#risk-mitigation-tips)
- [Next steps](#next-steps)



## Benefits of migrating to watsonx.data Premium Spark
watsonx.data Spark engine offers several advantages over IBM Analytics Engine:

- Improve performance and scalability: Faster Spark runtime and elastic scaling for large workloads.
- Simplify management: Unified monitoring, logging, and integration with the watsonx deployment.
- Optimize costs: Pay for what you use with efficient resource management.
- Strengthen security and compliance: Built-in enterprise-grade security features.
- Stay up to date: Continuous support for the latest Spark versions and libraries.



## What's changing?

| Area | IBM Analytics Engine | watsonx.data Spark engine |
|---|---|---|
| Spark runtime | Older version, fixed clusters | Optimized, up-to-date runtime |
| Data integration | Standard Spark connectors | Expanded connectors and storage options |
| Monitoring and logging | Platform-specific | Unified watsonx observability tools |
| Application deployment | Manual scaling | Flexible, automated scaling |
| Authentication | IAM authentication | IAM authentication + more header |
{: caption="Comparison" caption-side="bottom"}

---

## What stays the same?

- Spark versions: Same versions supported (3.5.x, 4.0.x)
- Application code: No changes that are needed to your Spark code
- Configuration: Same Spark properties work
- Data access: The s3A protocol still works
- SDKs: Same IBM Cloud SDKs supported

---

## Architecture differences

![IBM Analytics Engine vs watsonx.data architecture overview](iaeVsWxd.jpg)

**Key architectural changes:**
- Compute layer: Multiple independent engines vs single Spark cluster
- Storage integration: Support for multiple storage backends with open table formats
- Resource management: Engine-level allocation with dynamic scaling

---

## Migration overview


1. **Assess current workloads**
   - Identify running Spark applications and dependencies.
   - Document data sources and destinations.
   - Classify workloads by complexity.

2. **Plan migration**
   - Review Spark version compatibility and resource.
   - Select a migration strategy (all-at-once, phased, or parallel run).
   - Define success criteria and rollback procedures.

3. **Move applications and data**
   - Transfer jobs and datasets to watsonx.data Spark engine.
   - Update API endpoints and authentication headers.
   - Register data in watsonx.data catalog.

4. **Validate and test**
   - Run noncritical workloads first to help ensure compatibility.
   - Verify data integrity and performance.
   - Compare results against baseline.

5. **Go live**
   - Gradually switch production workloads.
   - Monitor performance and costs.
   - Optimize based on usage patterns.

---

## Application migration considerations

- Spark versions: Verify compatibility with target Spark version (3.5.x or 4.0.x).
- Library dependencies: Test all custom libraries and UDFs.
- API changes: Update job submission endpoints and add `AuthInstanceId` header.
- Configuration: Review and optimize Spark configurations for watsonx.data.
- Testing: Test workflows incrementally to reduce downtime.

---

## Data migration notes

- **Supported formats**: Parquet, ORC, CSV, JSON, Avro, and more
- **Modern table formats**: Enhanced support for Iceberg, Hudi, and Delta Lake
- **Migration strategies**:
  - In-place migration (recommended for data in object storage)
  - Copy and migrate (for format conversion)
  - Incremental migration (for large datasets)
- **Validation**: Verify data integrity post-migration that uses row counts, checksums, and schema validation.

---

## Risk mitigation tips

- Backup: Back up existing configurations and applications before migration.
- Pilot migration: Start with noncritical workloads as a pilot.
- Monitoring: Monitor performance and error logs closely during initial runs.
- Rollback strategy: Keep a rollback strategy ready if there are issues.
- Validation: Implement multi-level validation (row counts, schema, and checksums).
- Testing: Test in a nonproduction environment before production cutover.

---

## Next steps

### Detailed migration guide
- [**Migration reference guide**](migration_ref.md)

### IBM Documentation
- [watsonx.data architecture](https://www.ibm.com/docs/en/watsonxdata/saas?topic=overview)
- [IBM Analytics Engine architecture](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-serverless-architecture-concepts)
- [watsonx.data Spark engine](https://www.ibm.com/docs/en/watsonxdata/saas?topic=spark-introduction-watsonxdata)

### Support
- Engage IBM Support if needed.
- Plan a pilot migration to validate workloads before full-scale migration.

---
