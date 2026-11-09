# Migrating from IBM Analytics Engine to watsonx.data Spark engine

This comprehensive guide provides detailed technical guidance for migrating Apache Spark workloads from IBM Analytics Engine to watsonx.data Spark engine.

## Table of contents

### [1. Overview and architecture](wxd-ae-ovrvw.md)
- Introduction and benefits of watsonx.data Spark engine
- Platform comparison between IBM Analytics Engine and watsonx.data
- Architectural differences and their impact
- What changes and what remains the same
- Pre-migration checklist

### [2. Authentication and authorization](wxd_ae_auth.md)
- Authentication overview and IAM integration
- Token generation and usage patterns
- Role-based access control (RBAC)
- Identity-mapping changes from IBM Analytics Engine to watsonx.data
- Service IDs and access groups

### [3. Preparing your environment for migration](3wxd-ae-plan.md)
- Assess workload readiness: Evaluate workload compatibility and identify migration considerations before moving to watsonx.data Premium Spark.
- Understand version compatibility: Review supported Spark versions and feature parity to plan your migration path.
- Choose a migration approach: Determine whether an all-at-once or phased migration strategy best fits your environment.
- Prepare for migration: Complete prerequisite tasks and verify readiness with a migration checklist.
- Select the right version: Follow version selection guidelines to align with your workload and compatibility requirements.

### [4. Spark application migration](wxd-ae-appln.md)
- Application compatibility considerations
- Job submission API changes
- Dependency handling and library management
- Library set management
- Configuration updates and best practices

### [5. Spark API guide](wxd-ae-api.md)
- Authentication prerequisites
- Spark engine management APIs
- Spark application management APIs
- Livy batch interface
- Storage and catalog management
- Deprecated and unsupported IBM Analytics Engine APIs
- IBM Analytics Engine interactive sessions reference

### [6. Data migration and validation](wxd-ae-migrtn.md)
- Data sources and format considerations
- Migration strategies for different data types
- Validation techniques and testing approaches
- Performance optimization and benchmarking
- Cost optimization strategies

### [7. Risk, rollback, and operations](wxd-ae-rollbk.md)
- Migration risk assessment and mitigation
- Rollback strategies and contingency planning
- Post-migration monitoring and optimization
- Cost management and operational best practices
- Final migration checklist

## Quick links

- **Getting started**: Start with [Overview and architecture](wxd-ae-ovrvw.md)
- **API reference**: See [Spark API guide](wxd-ae-api.md)
- **Troubleshooting**: Check [Risk, rollback, and operations](wxd-ae-rollbk.md)

## Additional resources

- [watsonx.data documentation](https://www.ibm.com/docs/en/watsonxdata/saas?topic=overview)
- [IBM Analytics Engine documentation](https://cloud.ibm.com/docs/AnalyticsEngine)
- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
