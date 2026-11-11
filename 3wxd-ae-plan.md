# Preparing your environment for migration

## Overview

Successful migration from IBM Analytics Engine to watsonx.data requires careful planning and thorough assessment of your current workloads. The topic provides a structured approach to evaluate your readiness, understand compatibility considerations, and select the appropriate migration strategy.

A successful migration depends on the following factors:

- Assess your workloads comprehensively
- Understand compatibility requirements and feature parity
- Define a migration strategy with business objectives
- Validate through testing
- Plan for rollback and contingencies

## Workload assessment

### Inventory your current environment

Before you begin the migration activity, create a complete inventory of your IBM Analytics Engine environment:

#### 1. Instance inventory

Document all IBM Analytics Engine instances:
- Instance IDs and names
- Instance configurations (size, region, and settings)
- Usage patterns (frequency, peak times, and resource utilization)
- Cost and billing information
- Associated teams and owners

#### 2. Application inventory

Create a comprehensive inventory of your Spark applications and workloads:
- Application names and purposes
- Programming languages used (Python, Scala, and Java)
- Spark versions in use
- Application dependencies and libraries
- Execution frequency (batch, streaming, and ad hoc)
- Resource requirements (driver and executor memory, cores)
- Runtime duration and performance metrics

#### 3. Data inventory

Map all data sources and destinations:
- Storage locations (IBM Cloud Object Storage buckets, S3, and databases)
- Data formats (Parquet, ORC, CSV, JSON, and Avro)
- Data volumes and growth rates
- Data access patterns (read and write frequency)
- Data sensitivity and compliance requirements

#### 4. Integration inventory

Identify all integrations and dependencies:
- External systems and APIs
- Scheduling tools (cron, Airflow, and others)
- Monitoring and logging systems
- CI/CD pipelines
- Notification systems

### Workload classification

Classify workloads by complexity and migration priority:

#### Simple workloads (low risk)
- Standard Spark applications with minimal dependencies
- Use common data formats (Parquet, CSV)
- No custom libraries or configurations
- Well-documented and tested
- Migration priority: High (migrate first for quick wins)

#### Moderate workloads (medium risk)
- Applications with external dependencies
- Custom Spark configurations
- Multiple data sources
- Moderate complexity in business logic
- Migration priority: Medium (migrate after simple workloads)

#### Complex workloads (high risk)
- Custom libraries and UDFs
- Complex data pipelines with multiple stages
- Real-time streaming of applications
- Integration with legacy systems
- Performance-critical applications
- Migration priority: Low (migrate last with extensive testing)

### Assessment checklist

- [ ] **Complete instance inventory**
  - List all IBM Analytics Engine instances with configurations
  - Document how each Spark instance is used across your environment.
  - Identify instance owners and stakeholders

- [ ] **Complete application inventory**
  - Catalog all Spark applications
  - Document application dependencies
  - Identify critical vs noncritical applications

- [ ] **Complete data inventory**
  - Map all data sources and destinations
  - Document data formats and volumes
  - Identify data compliance requirements

- [ ] **Classify workloads**
  - Categorize by complexity (simple, moderate, or complex)
  - Assign migration priority
  - Identify high-risk applications

- [ ] **Identify dependencies**
  - Map external system integrations
  - Document scheduling dependencies
  - List monitoring and alerting systems

## Compatibility considerations

### API compatibility

#### Core Spark APIs

All core Spark APIs are fully compatible:

| API | Compatibility | Notes |
|---|---|---|
| DataFrame API | Full | No changes required |
| SQL API | Full | Same SQL syntax and functions |
| RDD API | Full | Low-level API unchanged |
| Streaming API | Full | Structured Streaming supported |
| MLlib | Full | Machine learning library compatible |
| GraphX | Full | Graph processing unchanged |
{: caption="Core Spark APIs" caption-side="bottom"}


#### Platform-specific APIs

Changes required for platform-specific operations:

| Operation | IBM Analytics Engine approach | watsonx.data approach | Impact |
|---|---|---|---|
| Instance management | Instance ID in URL | Engine ID + instance CRN | Update resource identifiers |
| Authentication | Bearer token only | Bearer token + `AuthInstanceId` | Add header to requests |
| Storage access | Direct Cloud Object Storage access | Catalog-managed (recommended) | Consider catalog adoption |
{: caption="Platform-specific APIs" caption-side="bottom"}


### Data format compatibility

#### Fully compatible formats

These formats work identically on both platforms:

- Parquet: Columnar format, fully compatible
- ORC**: Optimized Row Columnar, fully compatible
- CSV: Text format, fully compatible
- JSON: Nested data format, fully compatible
- Avro: Schema evolution support, fully compatible

#### Enhanced format support in watsonx.data

watsonx.data provides enhanced support for modern table formats:

| Format | IBM Analytics Engine support | watsonx.data support | Benefits in watsonx.data |
|---|---|---|---|
| Apache Iceberg | Limited | Full | ACID transactions, time travel, and schema evolution |
| Delta Lake | Limited | Full | ACID transactions and versioning |
| Apache Hudi | Limited | Full | Incremental processing and upserts |
{: caption="Enhanced format support in watsonx.data" caption-side="bottom"}

**Migration opportunity**: Consider converting data to Iceberg format for enhanced capabilities.

### Library and dependency compatibility

#### Standard libraries

Most standard Spark libraries are compatible:

- **PySpark**: Python API fully compatible
- **Spark SQL**: SQL engine unchanged
- **Spark Streaming**: Structured Streaming compatible
- **MLlib**: Machine learning library compatible
- **GraphX**: Graph processing compatible

#### Custom libraries

For custom libraries and dependencies:

1. **JAR dependencies**
   - Verify JAR compatibility with target Spark version.
   - Test custom UDFs and functions.
   - Update library versions if needed.

2. **Python packages**
   - Make sure Python version compatibility (3.x).
   - Verify pip package availability.
   - Test custom Python UDFs.

3. **External connectors**
   - Validate database connectors (JDBC and ODBC).
   - Test cloud storage connectors.
   - Verify streaming source connectors (Kafka and Kinesis).

### Configuration compatibility

#### Compatible configurations

Most Spark configurations work identically.

#### Platform-specific configurations

Some configurations require updates:

| Configuration | IBM Analytics Engine | watsonx.data | Action required |
|---|---|---|---|
| Storage credentials | `spark.hadoop.fs.cos.*` | Catalog-managed or same | If you are using catalogs, update the settings. |
| Catalog configuration | Basic Hive | Iceberg or Hive catalogs | Add catalog configs |
| Instance settings | Instance-level | Engine-level | Update resource references |
{: caption="Platform-specific configurations" caption-side="bottom"}

### Feature parity assessment

#### Fully supported features

| Feature | Status |
|---|---|
| Batch processing |  Full parity |
| Streaming |  Full parity |
| SQL queries |  Full parity |
| Machine learning |  Full parity |
| Graph processing |  Full parity |
| Python, Scala, Java, and R |  Full parity |
{: caption="Fully supported features" caption-side="bottom"}

#### Enhanced features in watsonx.data

| Feature | IBM Analytics Engine | watsonx.data | Benefit |
|---|---|---|---|
| Multiple engines | No | Yes | Run Presto and Spark in the same instance |
| Catalog management | Basic | Advanced | Better metadata management |
| Table formats | Limited | Full | Iceberg, Delta Lake, and Hudi support |
|  Pause and resume engine| No | Yes | Cost optimization |
| Fine-grained RBAC | Basic | Advanced | Better access control |
{: caption="Enhanced features in watsonx.data" caption-side="bottom"}


### Compatibility checklist

- [ ] **Verify Spark version compatibility**
  - Check current Spark versions in use
  - Confirm watsonx.data supports required versions
  - Plan version upgrades if needed

- [ ] **Assess API compatibility**
  - Review application code for platform-specific APIs
  - Identify required API changes
  - Document API migration tasks

- [ ] **Assess format of the data**
  - Confirm that all data formats are supported
  - Identify opportunities for format upgrades (Iceberg)
  - Plan format migrations if beneficial

- [ ] **Check library dependencies**
  - List all custom libraries and versions
  - Verify compatibility with target Spark version
  - Test custom UDFs and functions

- [ ] **Assess configuration compatibility**
  - Document all Spark configurations in use
  - Identify platform-specific configurations
  - Plan configuration updates

## Supported Spark versions

### Version support matrix

| Spark version | Recommendation |
|---|---|---|---|---|---|
| 3.5.x |  Recommended for production workloads requiring ecosystem maturity and compatibility with existing Spark applications. |
| 4.0.x | Recommended for new deployments to take advantage of the latest Spark capabilities, performance improvements, and future roadmap investments. |
{: caption="Version support matrix" caption-side="bottom"}

### Version selection guidelines

#### Choose Spark 3.5.x if:
- You want the stable features and improvements.
- Your applications can benefit from performance enhancements.
- You are starting a new development.
- You want to keep your applications aligned with evolving Spark capabilities.

#### Choose Spark 4.0.x if:
- You want the updated features and capabilities.
- You can invest in testing and validation.
- Your workloads can benefit from new capabilities.
- You are ready for the newest Spark version.

### Version-specific considerations

#### Spark 3.5.x to 4.0.x migration

**Key changes:**
- Significant performance optimizations
- Enhanced Python API (PySpark)
- Improved streaming capabilities
- Better integration with modern data formats
- New features and capabilities

**Action items:**
- Test with Spark 4.0.x in a development environment.
- Validate performance benchmarks.
- Update any deprecated features.
- Review new features for adoption.

### Version compatibility testing

**Testing checklist:**

- [ ] **Functional testing**
  - Run all applications with target Spark version
  - Verify output correctness
  - Check for runtime errors or warnings

- [ ] **Performance testing**
  - Compare execution times
  - Monitor resource utilization
  - Validate throughput and latency

- [ ] **Integration testing**
  - Test data source connections
  - Verify external system integrations
  - Validate end-to-end workflows

- [ ] **Regression testing**
  - Run existing test suites
  - Verify edge cases
  - Check error handling

For Spark version details, see:
- [Apache Spark release notes](https://spark.apache.org/releases/)
- [watsonx.data Spark documentation](https://www.ibm.com/docs/en/watsonxdata/saas?topic=spark-watsonxdata-engine)

## Migration strategies

### Strategy 1: All-at-once migration

**Description**: Migrate all workloads simultaneously in a single cutover event.

**Best for:**
- Small to medium-sized environments (< 10 applications)
- Simple, well-understood workloads
- Organizations with flexible downtime windows
- Teams with strong testing capabilities

**Advantages:**
- Faster overall migration timeline
- Single cutover reduces complexity
- No need to maintain dual environments
- Immediate access to all watsonx.data features

**Disadvantages:**
- Higher risk if issues occur
- Requires comprehensive testing upfront
- Potential for extended downtime
- All-or-nothing approach

**Timeline**: 2–4 weeks

**Steps:**
1. **Week 1**: Complete assessment and testing.
2. **Week 2**: Prepare watsonx.data environment and migrate data.
3. **Week 3**: Migrate all applications and configurations.
4. **Week 4**: Validate and cut over.

### Strategy 2: Phased migration

**Description**: Migrate workloads in stages, starting with low-risk applications.

**Best for:**
- Medium to large environments (10–50 applications)
- Mixed complexity workloads
- Organizations requiring minimal disruption
- Teams wanting to learn and adapt during migration

**Advantages:**
- Lower risk per phase
- Learn from each phase
- Easier rollback if issues occur
- Gradual team adaptation

**Disadvantages:**
- Longer overall timeline
- Need to maintain dual environments
- More complex coordination
- Potential for configuration drift

**Timeline**: 6–12 weeks

**Phases:**
1. **Phase 1 (Weeks 1–3)**: Migrate simple, noncritical workloads.
2. **Phase 2 (Weeks 4–6)**: Migrate moderate complex workloads.
3. **Phase 3 (Weeks 7–9)**: Migrate complex workloads.
4. **Phase 4 (Weeks 10–12)**: Migrate critical production workloads.

### Strategy 3: Parallel run migration

**Description**: Run workloads on both IBM Analytics Engine and watsonx.data simultaneously for validation.

**Best for:**
- Large, complex environments (50+ applications)
- Mission-critical workloads
- Organizations with strict validation requirements
- Teams needing extensive proof of correctness

**Advantages:**
- Lowest risk approach
- Extensive validation period
- Easy rollback capability
- High confidence in results

**Disadvantages:**
- Longest timeline
- Highest cost (dual environments)
- Most complex to manage
- Requires significant resources

**Timeline**: 12–16 weeks

**Phases:**
1. **Phase 1 (Weeks 1–4)**: Set up parallel environment.
2. **Phase 2 (Weeks 5–8)**: Run workloads in parallel.
3. **Phase 3 (Weeks 9–12)**: Validate and compare the results.
4. **Phase 4 (Weeks 13–16)**: Gradual cutover and decommission IBM Analytics Engine.

### Strategy 4: Hybrid approach

**Description**: Combine strategies based on workload characteristics.

**Best for:**
- Diverse environments with varying requirements
- Organizations with both simple and complex workloads
- Teams wanting flexibility in approach
- Situations requiring customized migration paths

**Advantages:**
- Tailored to specific needs
- Optimizes risk vs timeline
- Flexible and adaptable
- Can prioritize business value

**Disadvantages:**
- More complex planning
- Requires careful coordination
- Creates confusion
- Needs strong project management

**Timeline**: 8–14 weeks (varies by mix)

**Approach:**
- **Simple workloads**: All-at-once migration (Weeks 1–2)
- **Moderate workloads**: Phased migration (Weeks 3–6)
- **Complex or critical workloads**: Parallel run (Weeks 7–14)

### Strategy selection framework

Use this decision matrix to select the appropriate strategy:

| Factor | All-at-once | Phased | Parallel run | Hybrid |
|---|---|---|---|---|
| **Number of applications** | < 10 | 10–50 | 50+ | Any |
| **Workload complexity** | Simple | Mixed | Complex | Mixed |
| **Risk tolerance** | High | Medium | Low | Variable |
| **Timeline pressure** | High | Medium | Low | Medium |
| **Budget** | Low | Medium | High | Medium |
| **Downtime tolerance** | Hours | Minutes | None | Variable |
| **Team experience** | High | Medium | Any | High |

### Migration strategy checklist

- [ ] **Assess environment size**
  - Count total applications
  - Estimate migration effort per application
  - Calculate total migration timeline

- [ ] **Evaluate risk tolerance**
  - Identify critical vs noncritical workloads
  - Assess the business impact of downtime
  - Determine acceptable risk levels

- [ ] **Consider timeline requirements**
  - Identify business deadlines
  - Assess team availability
  - Plan for holidays and blackout periods

- [ ] **Evaluate budget constraints**
  - Calculate the cost of dual environments
  - Assess team resource costs
  - Consider opportunity costs

- [ ] **Select migration strategy**
  - Choose a primary strategy
  - Identify any hybrid approaches needed
  - Document strategy rationale

- [ ] **Create detailed migration plan**
  - Define phases and milestones
  - Assign responsibilities
  - Set success criteria

- [ ] **Establish rollback procedures**
  - Define rollback triggers
  - Document rollback steps
  - Test rollback procedures

## Readiness checklist

### Pre-migration readiness

- [ ] **Assessment complete**
  - Workload inventory completed
  - Performance baselines established
  - Dependencies mapped
  - Risks identified

- [ ] **Compatibility verified**
  - Spark versions confirmed compatible
  - APIs reviewed for changes
  - Data formats validated
  - Libraries tested

- [ ] **Strategy selected**
  - Migration strategy chosen
  - Timeline defined
  - Resources allocated
  - Stakeholders aligned

- [ ] **Environment prepared**
  - watsonx.data instance provisioned
  - Engines are configured
  - Catalogs set up
  - Storage buckets registered

- [ ] **Team prepared**
  - Training completed
  - Documentation reviewed
  - Roles and responsibilities assigned
  - Communication plan established

### Migration execution readiness

- [ ] **Testing environment ready**
  - Development environment is configured
  - Test data prepared
  - Test cases defined
  - Validation criteria established

- [ ] **Migration tools ready**
  - Scripts and automation prepared
  - Monitoring tools are configured
  - Logging enabled
  - Backup procedures tested

- [ ] **Communication plan active**
  - Stakeholders notified
  - Status reporting established
  - Escalation procedures defined
  - Support channels ready

- [ ] **Rollback plan tested**
  - Rollback procedures documented
  - Rollback triggers defined
  - Rollback tested in nonproduction
  - Recovery time objectives (RTO) established

## Reference links

- [IBM Analytics Engine documentation](https://cloud.ibm.com/docs/AnalyticsEngine)
- [watsonx.data documentation](https://cloud.ibm.com/docs/watsonxdata)
- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
- [Spark migration guide](https://spark.apache.org/docs/latest/migration-guide.html)
