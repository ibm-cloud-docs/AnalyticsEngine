# Data migration and validation

## Overview

Data migration is a critical phase when transitioning from IBM Analytics Engine to watsonx.data Spark engine. While both platforms support similar data formats and storage systems, watsonx.data introduces enhanced capabilities through its lakehouse architecture, including catalog-based metadata management, support for modern table formats (Iceberg, Hudi, and Delta Lake), and improved data governance.

**Key migration principles:**
- Data remains in place—no physical data movement is required for most scenarios.
- Metadata migration is the primary focus.
- Catalog-based access provides enhanced governance.
- Validation ensures data integrity and performance.
- Incremental migration reduces risk.

**Documentation references:**
- [IBM Analytics Engine data sources](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-config-cluster-cos)
- [watsonx.data storage management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_mgmt)
- [watsonx.data Catalog API](https://cloud.ibm.com/apidocs/watsonxdata#list-catalogs)

## Data sources and formats

### Supported data sources

Both IBM Analytics Engine and watsonx.data support the same underlying data sources, but watsonx.data provides enhanced access patterns through its catalog layer:

| Data source | IBM Analytics Engine access | watsonx.data access | Migration impact | Documentation |
|---|---|---|---|---|
| **IBM Cloud Object Storage** | Direct S3A | Direct S3A + Catalog | Low - Add catalog registration | [IBM Analytics Engine COS configuration](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cos-concepts) |
| **Amazon S3** | Direct S3A | Direct S3A + Catalog | Low - Add catalog registration | [watsonx.data storage](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_mgmt) |
| **Azure Blob Storage** | Direct WASB | Direct WASB + Catalog | Low - Add catalog registration | [watsonx.data Azure storage](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_mgmt) |
| **HDFS** | Direct HDFS | Direct HDFS + Catalog | Medium - Consider migration to object storage | [Spark HDFS](https://spark.apache.org/docs/latest/hadoop-provided.html) |
| **JDBC databases** | Direct JDBC | Direct JDBC + Catalog | Low - Connection strings unchanged | [Spark JDBC](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html) |
| **Kafka** | Direct Kafka | Direct Kafka | None - Streaming sources unchanged | [Spark Streaming](https://spark.apache.org/docs/latest/structured-streaming-kafka-integration.html) |

### File format compatibility

All standard Spark file formats are fully compatible between platforms:

| Format | IBM Analytics Engine support | watsonx.data support | Recommended approach | Performance notes |
|---|---|---|---|---|
| **Parquet** | ✓ | ✓ | Direct migration, catalog registration recommended | Best for analytical queries |
| **ORC** | ✓ | ✓ | Direct migration, catalog registration recommended | Optimized for Hive compatibility |
| **CSV** | ✓ | ✓ | Consider converting to Parquet for better performance | Slower, no schema enforcement |
| **JSON** | ✓ | ✓ | Consider converting to Parquet for better performance | Flexible but less efficient |
| **Avro** | ✓ | ✓ | Direct migration, catalog registration recommended | Good for schema evolution |
| **Text** | ✓ | ✓ | Direct migration | Simple unstructured data |

**Format documentation:**
- [Spark data sources](https://spark.apache.org/docs/latest/sql-data-sources.html)
- [Parquet format](https://parquet.apache.org/docs/)
- [ORC format](https://orc.apache.org/docs/)

### Modern table formats (watsonx.data enhanced)

watsonx.data provides native support for modern lakehouse table formats with advanced capabilities:

| Format | IBM Analytics Engine support | watsonx.data support | Key benefits | Use cases |
|---|---|---|---|---|
| **Apache Iceberg** | Limited | ✓ Native | ACID transactions, time travel, and schema evolution | Critical datasets, frequent updates |
| **Apache Hudi** | Limited | ✓ Native | Incremental processing, record-level updates | CDC pipelines, streaming ingestion |
| **Delta Lake** | Limited | ✓ Native | ACID transactions, time travel, and unified batch/streaming | General-purpose lakehouse tables |

**Migration recommendation:** Consider migrating critical datasets to Iceberg format for enhanced capabilities.

**Format documentation:**
- [Apache Iceberg](https://iceberg.apache.org/docs/latest/)
- [Apache Hudi](https://hudi.apache.org/docs/overview)
- [Delta Lake](https://docs.delta.io/latest/index.html)

### Data access pattern comparison

| Access pattern | IBM Analytics Engine | watsonx.data | Benefits | When to use |
|---|---|---|---|---|
| **Direct file access** | Primary method | Supported | Simple, no metadata overhead | Ad-hoc analysis, temporary data |
| **Catalog-based access** | Not available | Recommended | Centralized metadata, governance, and optimization | Production workloads, shared datasets |
| **Hive metastore** | Supported | Supported | Compatible with existing tools | Legacy compatibility |
| **Iceberg tables** | Limited | Native | ACID, time travel, and schema evolution | Critical production data |

**Key difference:** watsonx.data's catalog-based approach provides centralized metadata management, schema evolution, data lineage tracking, and fine-grained access control that IBM Analytics Engine's direct file access cannot offer.

**Access pattern documentation:**
- [watsonx.data catalog management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-catalog_overview)
- [Spark SQL guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)

## Migration strategies

### Strategy comparison

| Strategy | Best for | Data movement | Downtime | Risk level | Complexity |
|---|---|---|---|---|---|
| **In-place migration** | Data in object storage | None | Minimal | Low | Low |
| **Copy and migrate** | Format conversion needed | Full copy | Medium | Medium | Medium |
| **Incremental migration** | Large datasets with continuous updates | Batch-based | Minimal | Low | Medium |
| **Parallel read and dual write** | Risk-averse migrations | Duplicate writes | None | Very Low | High |
| **Iceberg migration** | Critical datasets | Full copy | Medium | Medium | High |
| **Phased migration** | Large-scale migrations | Varies | Minimal | Low | Medium |

### Strategy 1: In-place migration (recommended)

**Best for:** Existing data in object storage (IBM Cloud Object Storage, Amazon S3, and Azure Blob Storage).

**Process overview:**
1. Data remains in current location.
2. Register existing data locations in watsonx.data catalog.
3. Update applications to use catalog references.
4. Validate data accessibility and performance.

**Advantages:**
- No data movement required
- Minimal downtime
- Lower risk
- Cost-effective
- Fastest migration path

**Key steps:**
- Register storage buckets in watsonx.data.
- Create catalog and schema structure.
- Register tables pointing to existing data locations.
- Update application connection strings.
- Validate data access and query performance.

**Documentation:**
- [watsonx.data storage registration](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_bucket)
- [watsonx.data catalog creation](https://cloud.ibm.com/apidocs/watsonxdata#create-catalog)

### Strategy 2: Copy and migrate

**Best for:** Data format conversion, HDFS to object storage migration, and data optimization.

**Process overview:**
1. Copy data to new location.
2. Optionally, convert to modern format (Iceberg or Parquet).
3. Register in watsonx.data catalog.
4. Validate and switch applications.
5. Keep original data as fallback.

**Advantages:**
- Opportunity to optimize data layout
- Can convert to better formats
- Original data remains as fallback
- Can improve partitioning strategy

**Considerations:**
- Requires storage for duplicate data (temporary)
- Takes longer than in-place migration
- Network bandwidth for data transfer
- Validation of data integrity required

**Documentation:**
- [Spark data sources](https://spark.apache.org/docs/latest/sql-data-sources.html)
- [Data migration best practices](https://spark.apache.org/docs/latest/sql-migration-guide.html)

### Strategy 3: Incremental migration

**Best for:** Large datasets with continuous updates, minimizing migration window.

**Process overview:**
1. Migrate data in batches or time-based increments.
2. Continue normal operations during migration.
3. Sync incremental changes periodically.
4. Final cutover with minimal downtime.

**Advantages:**
- Minimal impact on ongoing operations
- Reduces migration window for large datasets
- Allows testing and validation in stages
- Lower network bandwidth requirements per batch
- Can pause and resume migration as needed

**Considerations:**
- Requires tracking of migrated vs pending data
- More complex coordination and orchestration
- Need to handle data changes during migration
- Longer overall migration timeline

**Typical approach:**
- Migrate historical data first (older partitions).
- Continue migrating recent data in batches.
- Sync final incremental changes before cutover.
- Switch applications to watsonx.data after final sync.

**Use cases:**
- Multi-terabyte datasets
- Continuously updated tables
- Time-series data with natural partitions
- Scenarios requiring zero downtime

**Documentation:**
- [Spark incremental processing](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Data pipeline best practices](https://spark.apache.org/docs/latest/sql-data-sources.html)

### Strategy 4: Parallel read and dual write

**Best for:** Risk-averse migrations, validation-heavy scenarios, and gradual transition.

**Process overview:**
1. Configure applications to write to both IBM Analytics Engine and watsonx.data.
2. Read from IBM Analytics Engine (primary) while validating watsonx.data (secondary).
3. Compare results between both platforms.
4. Switch read operations to watsonx.data after validation.
5. Stop writing to IBM Analytics Engine after confidence is established.

**Advantages:**
- Zero downtime migration
- Continuous validation of watsonx.data behavior
- Easy rollback capability
- Gradual confidence building
- Real-world testing with production workloads

**Considerations:**
- Requires application code changes for dual writes
- Increased write latency and resource usage
- Temporary storage duplication costs
- Need to handle write failures gracefully
- More complex application logic

**Implementation phases:**

| Phase | IBM Analytics Engine role | watsonx.data role | Duration | Validation |
|---|---|---|---|---|
| **Phase 1** | Primary read and write | Secondary write only | 1–2 weeks | Data consistency checks |
| **Phase 2** | Primary write, secondary read | Primary write, primary read | 1–2 weeks | Performance comparison |
| **Phase 3** | Secondary write only | Primary read and write | 1 week | Final validation |
| **Phase 4** | Decommissioned | Primary read and write | Ongoing | Monitoring |

**Use cases:**
- Mission-critical applications
- Compliance-heavy environments
- Complex data pipelines requiring extensive validation
- Organizations with low risk tolerance

**Documentation:**
- [Multi-datacenter patterns](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Data consistency patterns](https://spark.apache.org/docs/latest/sql-data-sources.html)

### Strategy 5: Iceberg migration (advanced)

**Best for:** Critical datasets requiring ACID transactions, time travel, and schema evolution.

**Process overview:**
1. Convert existing data to Iceberg format.
2. Register Iceberg tables in watsonx.data catalog.
3. Enable advanced features (time travel and snapshots).
4. Update applications to leverage Iceberg capabilities.

**Advantages:**
- ACID transaction support
- Time travel and versioning
- Schema evolution without rewrites
- Better performance for updates and deletes
- Snapshot isolation

**Considerations:**
- Requires data conversion
- Learning curve for Iceberg features
- Initial migration takes longer
- Best for datasets with frequent updates

**Documentation:**
- [Apache Iceberg documentation](https://iceberg.apache.org/docs/latest/)
- [watsonx.data Iceberg support](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-iceberg_overview)

### Strategy 6: Phased migration

**Best for:** Large-scale migrations with multiple datasets and risk-averse organizations.

**Migration phases:**

| Phase | Timeline | Focus | Validation level | Rollback capability |
|---|---|---|---|---|
| **Phase 1: Pilot** | Weeks 1–2 | 2–3 non-critical datasets | Comprehensive | Full |
| **Phase 2: Critical** | Weeks 3–4 | High-priority production data | Extensive | Full |
| **Phase 3: Remaining** | Weeks 5–6 | All other datasets | Standard | Partial |
| **Phase 4: Optimization** | Weeks 7–8 | Performance tuning, cleanup | Ongoing | N/A |

**Phase 1 objectives:**
- Test migration process
- Validate performance
- Identify issues
- Refine procedures

**Phase 2 objectives:**
- Migrate critical workloads
- Implement comprehensive validation
- Monitor performance closely
- Maintain IBM Analytics Engine as fallback

**Phase 3 objectives:**
- Complete remaining migrations
- Consolidate catalog structure
- Optimize performance
- Prepare for IBM Analytics Engine decommission

**Phase 4 objectives:**
- Performance tuning
- Cost optimization
- Documentation updates
- Team training and knowledge transfer

## Validation techniques

### Validation approach comparison

| Validation type | Purpose | When to use | Effort level | Confidence level |
|---|---|---|---|---|
| **Row count** | Basic integrity check | All migrations | Low | Medium |
| **Schema validation** | Structure verification | All migrations | Low | High |
| **Checksum validation** | Data integrity | Critical datasets | Medium | Very High |
| **Sample comparison** | Content verification | Large datasets | Medium | High |
| **Performance testing** | Query optimization | All migrations | High | High |

### Data integrity validation methods

**1. Row count validation**
- Compare total row counts between source and target.
- Simplest validation method.
- Quick to execute.
- Catches major data loss issues.

**2. Schema validation**
- Verify column names, types, and order match.
- Ensures structural compatibility.
- Prevents application errors.
- Critical for downstream consumers.

**3. Data checksum validation**
- Calculate checksums for data integrity.
- Detects data corruption.
- Most thorough validation method.
- Computationally intensive.

**4. Sample data comparison**
- Compare representative data samples.
- Balances thoroughness with performance.
- Good for large datasets.
- Can identify subtle data issues.

**Validation documentation:**
- [Spark SQL functions](https://spark.apache.org/docs/latest/api/sql/index.html)
- [Data quality best practices](https://spark.apache.org/docs/latest/sql-data-sources.html)

### Performance validation

**Key performance metrics:**

| Metric | IBM Analytics Engine baseline | watsonx.data target | Acceptable range | Action if outside range |
|---|---|---|---|---|
| **Full table scan** | 1.0x | 0.9x–1.1x | ±10% | Investigate partitioning |
| **Partitioned query** | 1.0x | 0.8x–1.0x | -20% to 0% | Optimize catalog statistics |
| **Aggregations** | 1.0x | 0.9x–1.1x | ±10% | Review query plans |
| **Joins** | 1.0x | 0.9x–1.2x | -10% to +20% | Check data distribution |
| **Catalog queries** | N/A | 0.7x–0.9x | N/A | Expected improvement |

**Performance testing approach:**
1. Identify representative queries.
2. Run baseline tests on IBM Analytics Engine.
3. Run comparison tests on watsonx.data.
4. Compare execution times.
5. Analyze query plans.
6. Optimize as needed.

**Performance documentation:**
- [Spark performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [watsonx.data query optimization](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-spark_overview)

## Performance considerations

### Data layout optimization

**Partitioning strategy:**

| Data pattern | Recommended partitioning | Benefits | Considerations |
|---|---|---|---|
| **Time-series data** | Date columns (year, month, and day) | Efficient time-range queries | Avoid over-partitioning |
| **Geographic data** | Region, country | Location-based filtering | Balance partition size |
| **Multi-tenant** | Tenant ID | Tenant isolation | Ensure even distribution |
| **Event data** | Event type, date | Category-based queries | Monitor partition count |

**Partitioning best practices:**
- Target 128 MB–1 GB per partition.
- Avoid creating too many small partitions (< 10 MB).
- Avoid too few large partitions (> 2 GB).
- Partition by frequently filtered columns.
- Consider query patterns when designing partitions.

**File size optimization:**

| File size | Impact | Recommendation |
|---|---|---|
| **< 10 MB** | Too many small files, slow metadata operations | Coalesce files |
| **10 MB–128 MB** | Acceptable but not optimal | Consider consolidation |
| **128 MB–1 GB** | Optimal range | Maintain this range |
| **> 1 GB** | Large files, reduced parallelism | Repartition data |

**Compression comparison:**

| Codec | Compression ratio | Speed | CPU usage | Best for |
|---|---|---|---|---|
| **Snappy** | Moderate | Fast | Low | General purpose (recommended) |
| **Gzip** | High | Slow | High | Cold data, archival |
| **Zstd** | High | Moderate | Moderate | Balanced performance |
| **LZ4** | Low | Very Fast | Very Low | Hot data, frequent access |

**Documentation:**
- [Parquet compression](https://parquet.apache.org/docs/file-format/data-pages/compression/)
- [Spark partitioning guide](https://spark.apache.org/docs/latest/sql-performance-tuning.html#other-configuration-options)

### Catalog performance optimization

**Statistics collection:**

| Statistics type | Purpose | Collection cost | Query benefit | Recommendation |
|---|---|---|---|---|
| **Table statistics** | Row count, size | Low | High | Collect for all tables |
| **Column statistics** | Min, max, distinct count | Medium | Very High | Collect for filter columns |
| **Histogram statistics** | Data distribution | High | Very High | Collect for join columns |

**Caching strategy:**

| Cache type | Use case | Memory impact | Performance gain | When to use |
|---|---|---|---|---|
| **Table cache** | Frequently accessed tables | High | Very High | Small, hot tables |
| **Query result cache** | Repeated queries | Medium | High | Dashboard queries |
| **Metadata cache** | Catalog operations | Low | Medium | Always enabled |

**Documentation:**
- [Spark SQL statistics](https://spark.apache.org/docs/latest/sql-performance-tuning.html#statistics-collection)
- [watsonx.data catalog optimization](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-catalog_overview)

### Query optimization techniques

**Optimization comparison:**

| Technique | IBM Analytics Engine support | watsonx.data support | Performance impact | Implementation effort |
|---|---|---|---|---|
| **Predicate pushdown** | ✓ | ✓ Enhanced | High | Low |
| **Column pruning** | ✓ | ✓ Enhanced | High | Low |
| **Partition pruning** | ✓ | ✓ Enhanced | Very High | Low |
| **Adaptive query execution** | ✓ | ✓ Enhanced | High | Low (automatic) |
| **Cost-based optimization** | ✓ | ✓ Enhanced | High | Medium (requires statistics) |

**Query optimization best practices:**
- Select only required columns (avoid `SELECT *`).
- Filter early in query execution.
- Use appropriate join strategies.
- Leverage partitioning for filtering.
- Collect and maintain statistics.
- Enable adaptive query execution.

**Documentation:**
- [Spark SQL optimization](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Query execution plans](https://spark.apache.org/docs/latest/sql-ref-syntax-qry-explain.html)

### Cost optimization

**Cost factors comparison:**

| Factor | IBM Analytics Engine model | watsonx.data model | Optimization strategy |
|---|---|---|---|
| **Compute** | Dedicated clusters | Pay-per-use engines | Pause engines when idle |
| **Storage** | Separate billing | Separate billing | Use lifecycle policies |
| **Data transfer** | Egress charges | Egress charges | Minimize cross-region transfers |
| **Metadata** | Included | Included | Optimize catalog structure |

**Cost optimization strategies:**
1. **Engine management:** Pause engines during idle periods.
2. **Storage optimization:** Use compression and efficient formats.
3. **Query optimization:** Reduce data scanned through partitioning.
4. **Lifecycle policies:** Move cold data to cheaper storage tiers.
5. **Resource sizing:** Right-size engines for workload requirements.

**Documentation:**
- [watsonx.data pricing](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-pricing)
- [Cost optimization guide](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-cost_optimization)

## Migration checklist

### Pre-migration phase

**Data assessment:**
- [ ] Inventory all data sources and locations
- [ ] Document data volumes and growth rates
- [ ] Identify critical vs non-critical datasets
- [ ] Assess data formats and compression
- [ ] Review data retention and compliance requirements
- [ ] Document current access patterns and query workloads

**Planning:**
- [ ] Choose migration strategy (in-place, copy, or phased)
- [ ] Design catalog structure and naming conventions
- [ ] Plan partitioning strategy for key datasets
- [ ] Identify datasets for Iceberg conversion
- [ ] Create migration timeline and milestones
- [ ] Define success criteria and validation approach

**Infrastructure setup:**
- [ ] Set up watsonx.data storage buckets and permissions
- [ ] Configure catalog and schema structure
- [ ] Establish network connectivity
- [ ] Set up monitoring and logging
- [ ] Create test environment for validation
- [ ] Document rollback procedures

### During migration phase

**Execution:**
- [ ] Start with pilot datasets (non-critical)
- [ ] Register storage buckets in watsonx.data
- [ ] Create catalog entries for datasets
- [ ] Register tables pointing to data locations
- [ ] Update application connection strings
- [ ] Test data access from watsonx.data

**Validation:**
- [ ] Run row count validation
- [ ] Verify schema compatibility
- [ ] Execute sample data comparisons
- [ ] Perform checksum validation for critical data
- [ ] Run performance benchmark tests
- [ ] Compare query execution times

**Monitoring:**
- [ ] Monitor query performance metrics
- [ ] Track data access patterns
- [ ] Review error logs and issues
- [ ] Document deviations from plan
- [ ] Adjust strategy based on findings
- [ ] Communicate progress to stakeholders

### Post-migration phase

**Validation:**
- [ ] Run final comprehensive validation on all datasets
- [ ] Compare performance benchmarks against baseline
- [ ] Verify all applications can access data
- [ ] Test end-to-end data pipelines
- [ ] Validate data governance and access controls
- [ ] Confirm backup and recovery procedures

**Optimization:**
- [ ] Collect statistics on all tables
- [ ] Optimize partitioning based on usage
- [ ] Implement caching for hot datasets
- [ ] Tune query performance
- [ ] Right-size engine configurations
- [ ] Implement cost optimization measures

**Documentation and training:**
- [ ] Update technical documentation
- [ ] Create runbooks for common operations
- [ ] Document lessons learned
- [ ] Train team on watsonx.data catalog usage
- [ ] Update disaster recovery procedures
- [ ] Archive migration artifacts

**Decommissioning:**
- [ ] Plan IBM Analytics Engine resource decommissioning
- [ ] Archive IBM Analytics Engine configurations and logs
- [ ] Cancel IBM Analytics Engine subscriptions
- [ ] Update cost allocation
- [ ] Communicate migration completion
- [ ] Schedule post-migration review

## Best practices

### Data organization

**Naming conventions:**

| Component | Pattern | Example | Purpose |
|---|---|---|---|
| **Catalog** | `<domain>_catalog` | `sales_catalog` | Domain separation |
| **Schema** | `<team>_<environment>` | `analytics_prod` | Team and environment isolation |
| **Table** | `<entity>_<type>` | `customer_master` | Clear entity identification |

**Catalog structure best practices:**
- Use consistent naming across all components.
- Separate production and non-production data.
- Organize by business domain or team.
- Document catalog structure and conventions.
- Implement access controls at schema level.

### Validation best practices

**Multi-level validation approach:**

| Level | Validation type | Frequency | Automation | Purpose |
|---|---|---|---|---|
| **Level 1** | Row count | Every migration | Automated | Basic integrity |
| **Level 2** | Schema check | Every migration | Automated | Structure verification |
| **Level 3** | Sample data | Critical datasets | Semi-automated | Content validation |
| **Level 4** | Full checksum | Critical datasets | Manual | Complete integrity |
| **Level 5** | Performance | All datasets | Automated | Query optimization |

**Validation recommendations:**
- Automate validation wherever possible.
- Create reusable validation scripts.
- Log all validation results.
- Run validation after each migration batch.
- Establish clear pass and fail criteria.
- Document validation failures and resolutions.

### Performance best practices

**Data layout optimization:**
- Right-size file sizes (128 MB–1 GB optimal).
- Use appropriate compression (Snappy recommended).
- Partition strategically based on query patterns.
- Avoid over-partitioning (< 1 GB per partition).
- Consolidate small files regularly.

**Catalog optimization:**
- Collect and maintain table statistics.
- Use catalog-based queries for better optimization.
- Enable adaptive query execution.
- Cache frequently accessed datasets.
- Monitor and tune based on usage patterns.

**Query optimization:**
- Review and optimize query execution plans.
- Identify and optimize slow queries.
- Use predicate pushdown and column pruning.
- Leverage partitioning for filtering.
- Monitor query performance over time.

## Troubleshooting guide

### Common issues and solutions

| Issue | Symptoms | Likely cause | Solution | Prevention |
|---|---|---|---|---|
| **Row count mismatch** | Different counts between source and target | Incomplete migration, duplicate writes | Re-run migration with overwrite mode | Use transactional writes |
| **Schema mismatch** | Type errors, missing columns | Schema evolution, incompatible types | Use schema evolution or explicit schema | Document schema changes |
| **Performance degradation** | Slower queries than IBM Analytics Engine | Poor partitioning, small files | Optimize file layout, collect statistics | Plan partitioning upfront |
| **Catalog registration failure** | Cannot create tables | Permission issues, invalid paths | Verify storage permissions and paths | Test permissions before migration |
| **Access denied errors** | Cannot read data | IAM configuration issues | Review IAM policies and roles | Configure access controls early |

### Diagnostic approach

**Step 1: Identify the issue**
- Review error messages and logs.
- Check validation results.
- Compare expected vs actual behavior.
- Isolate affected datasets or queries.

**Step 2: Gather information**
- Check storage permissions.
- Verify catalog registration.
- Review query execution plans.
- Examine file sizes and partitioning.

**Step 3: Implement solution**
- Apply appropriate fix based on diagnosis.
- Re-run validation tests.
- Monitor for recurrence.
- Document resolution.

**Step 4: Prevent recurrence**
- Update procedures and documentation.
- Add validation checks.
- Implement monitoring alerts.
- Share lessons learned with team.

## Summary

Data migration from IBM Analytics Engine to watsonx.data focuses on metadata migration rather than physical data movement. Success depends on:

**Key success factors:**
1. **In-place migration** - Register existing data in watsonx.data catalog without moving files.
2. **Comprehensive validation** - Verify data integrity and performance at multiple levels.
3. **Phased approach** - Migrate incrementally to reduce risk and allow learning.
4. **Performance optimization** - Leverage catalog features and modern table formats.
5. **Continuous monitoring** - Track performance and optimize based on usage patterns.

**Migration benefits:**
- Enhanced data governance through catalog management
- Improved query performance with metadata optimization
- Support for modern table formats (Iceberg, Hudi, and Delta Lake)
- Better cost management with pay-per-use model
- Future-ready platform with active development

**Next steps:**
- Review migration strategies and choose appropriate approach.
- Complete pre-migration checklist.
- Start with pilot datasets to validate process.
- Scale to critical and remaining datasets.
- Optimize and monitor post-migration.

## Additional resources

### IBM documentation
- [IBM Analytics Engine getting started](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-getting-started)
- [IBM Analytics Engine data sources](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cos-concepts)
- [watsonx.data overview](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-getting-started)
- [watsonx.data storage management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_mgmt)
- [watsonx.data Catalog API](https://cloud.ibm.com/apidocs/watsonxdata#list-catalogs)
- [watsonx.data Spark engine](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-spark_overview)

### Apache Spark documentation
- [Spark SQL guide](https://spark.apache.org/docs/latest/sql-programming-guide.html)
- [Spark data sources](https://spark.apache.org/docs/latest/sql-data-sources.html)
- [Spark performance tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Spark migration guide](https://spark.apache.org/docs/latest/sql-migration-guide.html)

### Table format documentation
- [Apache Iceberg](https://iceberg.apache.org/docs/latest/)
- [Apache Hudi](https://hudi.apache.org/docs/overview)
- [Delta Lake](https://docs.delta.io/latest/index.html)
- [Parquet format](https://parquet.apache.org/docs/)
- [ORC format](https://orc.apache.org/docs/)
