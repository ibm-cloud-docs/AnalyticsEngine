# Quick Guide: Migrating from IBM Analytics Engine to watsonx.data Spark Engine

## Purpose
This guide provides a high-level overview to help customers **migrate Spark applications and workloads from IBM Analytics Engine to watsonx.data Spark Engine**. It highlights key advantages, migration steps, and risk mitigation tips to ensure a smooth transition.

## Table of Contents

- [Why Move to watsonx.data Spark Engine?](#why-move-to-watsonxdata-spark-engine)
- [What's Changing?](#whats-changing)
- [What Stays the Same?](#what-stays-the-same)
- [Architecture Differences](#architecture-differences)
- [Migration Overview](#migration-overview)
- [Application Migration Considerations](#application-migration-considerations)
- [Data Migration Notes](#data-migration-notes)
- [Risk Mitigation Tips](#risk-mitigation-tips)
- [Next Steps](#next-steps)

---

## Why Move to watsonx.data Spark Engine?
watsonx.data Spark Engine offers several advantages over IBM Analytics Engine:

- **Performance & Scalability**: Faster Spark execution and elastic scaling for large workloads
- **Simplified Management**: Unified monitoring, logging, and integration with the watsonx ecosystem
- **Cost Optimization**: Pay for what you use with efficient resource management
- **Enhanced Security & Compliance**: Built-in enterprise-grade security features
- **Future-Proof Platform**: Continuous support for latest Spark versions and libraries

---

## What's Changing?

| Area                     | IBM Analytics Engine              | watsonx.data Spark Engine        |
|--------------------------|----------------------------------|----------------------------------|
| **Spark Runtime**         | Older version, fixed clusters    | Optimized, up-to-date runtime    |
| **Data Integration**      | Standard Spark connectors        | Expanded connectors & storage options |
| **Monitoring & Logging**  | Platform-specific                | Unified watsonx observability tools |
| **Application Deployment**| Manual scaling                   | Flexible, automated scaling      |
| **Authentication**        | IAM Authentication               | IAM Authentication + additional header |

---

## What Stays the Same?

- **Spark Versions**: Same versions supported (3.5.x, 4.0.x)
- **Application Code**: No changes needed to your Spark code
- **Configuration**: Same Spark properties work
- **Data Access**: S3A protocol still works
- **SDKs**: Same IBM Cloud SDKs supported

---

## Architecture Differences

![IBM Analytics Engine Vs watsonx.data Architecture Overview](iaeVsWxd.jpg)

**Key Architectural Changes:**
- **Compute Layer**: Multiple independent engines vs. single Spark cluster
- **Storage Integration**: Support for multiple storage backends with open table formats
- **Resource Management**: Engine-level allocation with dynamic scaling

---

## Migration Overview

**High-level steps:**

1. **Assess Current Workloads**
   - Identify running Spark applications and dependencies
   - Document data sources and destinations
   - Classify workloads by complexity

2. **Plan Migration**
   - Review Spark version compatibility and resource sizing
   - Select migration strategy (big bang, phased, or parallel run)
   - Define success criteria and rollback procedures

3. **Move Applications & Data**
   - Transfer jobs and datasets to watsonx.data Spark Engine
   - Update API endpoints and authentication headers
   - Register data in watsonx.data catalog

4. **Validate & Test**
   - Run non-critical workloads first to ensure compatibility
   - Verify data integrity and performance
   - Compare results against baseline

5. **Go Live**
   - Gradually switch production workloads
   - Monitor performance and costs
   - Optimize based on usage patterns

---

## Application Migration Considerations

- **Spark Versions**: Verify compatibility with target Spark version (3.5.x or 4.0.x)
- **Library Dependencies**: Test all custom libraries and UDFs
- **API Changes**: Update job submission endpoints and add `AuthInstanceId` header
- **Configuration**: Review and optimize Spark configurations for watsonx.data
- **Testing**: Test workflows incrementally to reduce downtime

---

## Data Migration Notes

- **Supported Formats**: Parquet, ORC, CSV, JSON, Avro, and more
- **Modern Table Formats**: Enhanced support for Iceberg, Hudi, and Delta Lake
- **Migration Strategies**:
  - In-place migration (recommended for data in object storage)
  - Copy and migrate (for format conversion)
  - Incremental migration (for large datasets)
- **Validation**: Verify data integrity post-migration using row counts, checksums, and schema validation

---

## Risk Mitigation Tips

- **Backup**: Backup existing configurations and applications before migration
- **Pilot Migration**: Start with non-critical workloads as a pilot
- **Monitoring**: Monitor performance and error logs closely during initial runs
- **Rollback Strategy**: Keep rollback strategy ready in case of issues
- **Validation**: Implement multi-level validation (row counts, schema, checksums)
- **Testing**: Test in non-production environment before production cutover

---

## Next Steps

### For Detailed Migration
- 📖 [**Comprehensive Migration Guide**](../iae_to_wxd_migration/README.md) - Step-by-step technical documentation

### IBM Documentation
- [watsonx.data Architecture](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-overview)
- [IBM Analytics Engine Architecture](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-serverless-architecture-concepts)
- [watsonx.data Spark Engine](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-spark_overview)

### Support
- Engage IBM support or watsonx.data specialists if needed
- Plan pilot migration to validate workloads before full-scale migration

---

*This guide is intended for high-level awareness and initial planning. For technical execution, consult the [detailed migration guide](../iae_to_wxd_migration/README.md).*
