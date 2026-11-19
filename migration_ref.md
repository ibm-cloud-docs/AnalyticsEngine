# Migrating from IBM Analytics Engine to watsonx.data Spark engine

This comprehensive guide provides detailed technical guidance for migrating Apache Spark workloads from IBM Analytics Engine to watsonx.data Spark engine.

## Purpose

The purpose of this migration guide is to:
- Help organizations understand the differences between IBM Analytics Engine and watsonx.data platforms.
- Provide clear guidance on architectural changes and their implications.
- Enable informed decision-making during the migration planning phase.
- Establish a foundation for successful platform transition.

## Scope

This migration guide is organized into seven comprehensive sections:

* [Overview and architecture]((wxd-ae-ovrvw.md))
   - Platform comparison between IBM Analytics Engine and watsonx.data
   - Architectural differences and their impact
   - What changes and what remains the same
   - Pre-migration checklist

* [Authentication and authorization](wxd_ae_auth.md)
   - Authentication overview and IAM integration
   - Token generation and usage patterns
   - Role-based access control (RBAC)
   - Identity mapping changes from IBM Analytics Engine to watsonx.data

* [Preparing your environment for migration](3wxd-ae-plan.md)
   - Workload assessment and compatibility analysis
   - Supported Spark versions and feature parity
   - Migration strategies (all-at-once vs phased)
   - Readiness checklist and prerequisites

* [Spark application migration](wxd-ae-appln.md)
   - Application compatibility considerations
   - Job submission API changes
   - Dependency handling and library management
   - Configuration updates and best practices

* [Spark API guide](wxd-ae-api.md)
   - Authentication prerequisites
   - Spark engine management APIs
   - Spark application management APIs
   - Storage and catalog management
   - Deprecated and unsupported IBM Analytics Engine APIs
   - IBM Analytics Engine interactive sessions reference

* [Data migration and validation](wxd-ae-migrtn.md)
   - Data sources and format considerations
   - Migration strategies for different data types
   - Validation techniques and testing approaches
   - Performance optimization and benchmarking

* [Risk, rollback, and operations](wxd-ae-rollbk.md)
   - Migration risk assessment and mitigation
   - Rollback strategies and contingency planning
   - Post-migration monitoring and optimization
   - Cost management and operational best practices

## Quick links

- **Getting started**: Start with [Overview and architecture](wxd-ae-ovrvw.md)
- **API reference**: See [Spark API guide](wxd-ae-api.md)
- **Troubleshooting**: Check [Risk, rollback, and operations](wxd-ae-rollbk.md)

## Additional resources

- [watsonx.data documentation](https://www.ibm.com/docs/en/watsonxdata/saas?topic=overview)
- [IBM Analytics Engine documentation](https://cloud.ibm.com/docs/AnalyticsEngine)
- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
