# Migrating from IBM Analytics Engine to watsonx.data Spark Engine

This comprehensive guide provides detailed technical guidance for migrating Apache Spark workloads from IBM Analytics Engine to watsonx.data Spark Engine.

## Table of Contents

### [1. Overview & Architecture](./1-overview-architecture.md)
- Introduction and benefits of watsonx.data Spark Engine
- Platform comparison between IBM Analytics Engine and watsonx.data
- Architectural differences and their impact
- What changes and what remains the same
- Pre-migration checklist

### [2. Authentication & Authorization](./2-authentication-authorization.md)
- Authentication overview and IAM integration
- Token generation and usage patterns
- Role-based access control (RBAC)
- Identity mapping changes from IBM Analytics Engine to watsonx.data
- Service IDs and access groups

### [3. Migration Planning & Readiness](./3-migration-planning-rediness.md)
- Workload assessment and compatibility analysis
- Supported Spark versions and feature parity
- Migration strategies (big bang vs. phased)
- Readiness checklist and prerequisites
- Version selection guidelines

### [4. Spark Application Migration](./4-spark-application-migration.md)
- Application compatibility considerations
- Job submission API changes
- Dependency handling and library management
- Library set management
- Configuration updates and best practices

### [5. Spark API Guide](./5-spark-api-guide.md)
- Authentication prerequisites
- Spark engine management APIs
- Spark application management APIs
- Livy batch interface
- Storage and catalog management
- Deprecated and unsupported IBM Analytics Engine APIs
- IBM Analytics Engine interactive sessions reference

### [6. Data Migration & Validation](./6-data-migration-validation.md)
- Data sources and format considerations
- Migration strategies for different data types
- Validation techniques and testing approaches
- Performance optimization and benchmarking
- Cost optimization strategies

### [7. Risk, Rollback & Operations](./7-risk-rollback-operations.md)
- Migration risk assessment and mitigation
- Rollback strategies and contingency planning
- Post-migration monitoring and optimization
- Cost management and operational best practices
- Final migration checklist

## Quick Links

- **Getting Started**: Start with [Overview & Architecture](./1-overview-architecture.md)
- **API Reference**: See [Spark API Guide](./5-spark-api-guide.md)
- **Troubleshooting**: Check [Risk, Rollback & Operations](./7-risk-rollback-operations.md)

## Additional Resources

- [watsonx.data Documentation](https://cloud.ibm.com/docs/watsonxdata)
- [IBM Analytics Engine Documentation](https://cloud.ibm.com/docs/AnalyticsEngine)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
