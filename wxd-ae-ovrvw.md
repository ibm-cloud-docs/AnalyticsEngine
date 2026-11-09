# Overview & Architecture

## Introduction

This document provides detailed technical guidance for migrating Apache Spark workloads from **IBM Analytics Engine** to **watsonx.data Spark Engine**. It serves as a comprehensive overview of the architectural differences, key changes, and considerations for organizations planning to transition their analytics workloads.

This guide is designed for architects, developers, and operations teams who need to understand the migration landscape and prepare for a successful transition.

### Benefits of Moving to the watsonx.data Spark Engine

watsonx.data Spark Engine is a modern, managed Spark execution environment designed to support scalable, secure, and cost-efficient analytics workloads within a unified lakehouse architecture.

**Key benefits include:**
- **Elastic, on-demand execution**: Scale Spark resources dynamically based on workload demands
- **Modern lakehouse architecture**: Unified data lake and warehouse capabilities with multiple query engines
- **Improved performance**: Optimized for modern data formats (Iceberg, Hudi, Delta Lake) and workloads
- **Enhanced data governance**: Integrated catalog management with versioning and lineage tracking
- **Enterprise-grade security**: Advanced IAM integration and role-based access control
- **Cost optimization**: Pay-per-use model with engine pause/resume capabilities
- **Future-ready platform**: Active development with continuous feature enhancements

## Purpose and Scope

### Purpose

The purpose of this migration guide is to:
- Help organizations understand the differences between IBM Analytics Engine and watsonx.data platforms
- Provide clear guidance on architectural changes and their implications
- Enable informed decision-making during the migration planning phase
- Establish a foundation for successful platform transition

### Scope

This migration guide is organized into seven comprehensive sections:

**1. Overview & Architecture**
- Platform comparison between IBM Analytics Engine and watsonx.data
- Architectural differences and their impact
- What changes and what remains the same
- Pre-migration checklist

**2. Authentication & Authorization**
- Authentication overview and IAM integration
- Token generation and usage patterns
- Role-based access control (RBAC)
- Identity mapping changes from IBM Analytics Engine to watsonx.data

**3. Migration Planning & Readiness**
- Workload assessment and compatibility analysis
- Supported Spark versions and feature parity
- Migration strategies (big bang vs. phased)
- Readiness checklist and prerequisites

**4. Spark Application Migration**
- Application compatibility considerations
- Job submission API changes
- Dependency handling and library management
- Configuration updates and best practices

**5. Spark API Guide**
- Authentication prerequisites
- Spark engine management APIs
- Spark application management APIs
- Storage and catalog management
- Deprecated and unsupported IBM Analytics Engine APIs
- IBM Analytics Engine interactive sessions reference

**6. Data Migration & Validation**
- Data sources and format considerations
- Migration strategies for different data types
- Validation techniques and testing approaches
- Performance optimization and benchmarking

**7. Risk, Rollback & Operations**
- Migration risk assessment and mitigation
- Rollback strategies and contingency planning
- Post-migration monitoring and optimization
- Cost management and operational best practices


## Platform Comparison

### IBM Analytics Engine

IBM Analytics Engine is a managed Apache Spark and Apache Hadoop service that provides:
- **Dedicated** compute clusters for big data processing
- Support for Spark, Hadoop, and related ecosystem tools
- Customizable cluster configurations
- Integration with IBM Cloud Object Storage

### watsonx.data

watsonx.data is a next-generation data lakehouse platform that offers:
- **Unified data lakehouse architecture**
- **Multiple** query engines (Presto, Spark, and more)
- Separation of compute and storage
- Open formats and interoperability (Iceberg, Hudi, Delta Lake, etc...)

### Key Differences

| Area | IBM Analytics Engine | watsonx.data |
|------|----------------------------|---------------------|
| **Execution Model** | Persistent Spark clusters | Elastic, engine-based execution |
| **Architecture** | Cluster-based compute | Lakehouse with multiple engines |
| **Primary Engine** | Apache Spark only | Presto, Spark, and more |
| **Scaling** | Manual or limited autoscaling | Automatic and dynamic scaling |
| **Storage Model** | Coupled with compute | Decoupled storage and compute |
| **Data Formats** | Traditional formats (Parquet, ORC) | Open table formats (Iceberg, Hudi, Delta Lake) |
| **Spark Runtime** | Fixed per cluster | Continuously updated |
| **Security Model** | Cluster-scoped | IAM-based with instance-level control |
| **Governance** | Basic Hive metastore | Advanced catalog with versioning |
| **Resource Allocation** | Static | Static & Dynamic with pause/resume |

## Architecture Differences

### IBM Analytics Engine Architecture

![IBM Analytics Engine Architecture Overview](./assets/IAE_Arch.jpg)


### watsonx.data Architecture

![watsonx.data Architecture Overview](./assets/WXD_Arch.jpg)


### Key Architectural Changes

1. **Compute Layer**
   - IBM Analytics Engine: Single Spark cluster per instance, users can have multiple instances if needed
   - watsonx.data: Multiple independent engines (Presto, Spark, etc.) that can be managed separately in one watsonx.data instance users can have multiple instances if needed

2. **Storage Integration**
   - IBM Analytics Engine: Direct integration with IBM Cloud Object Storage
   - watsonx.data: Support for multiple storage backends with open table formats

3. **Resource Management**
   - IBM Analytics Engine: Cluster-level resource allocation
   - watsonx.data: Engine-level resource allocation with dynamic scaling

## What Changed and What Remains the Same

### What Changed

#### 1. **Authentication & Authorization Model**
- **IBM Analytics Engine**: Simple Bearer token authentication
- **watsonx.data**: Bearer token and `AuthInstanceId` header with instance CRN
- Enhanced IAM integration with instance-level access control
- More granular role-based access control (RBAC)
- Different service credential management approach

#### 2. **API Structure & Endpoints**
- **IBM Analytics Engine**: `https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}`
- **watsonx.data**: `https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}`
- New REST API endpoints with different resource paths
- Enhanced monitoring and observability APIs
- Different response structures and error handling

#### 3. **Resource Model & Instance Management**
- **IBM Analytics Engine**: One instance = One Spark cluster
- **watsonx.data**: One instance can have multiple engines (Spark, Presto, etc.)
- Shift from cluster-based to engine-based provisioning
- New concepts: engines, catalogs, buckets, and schemas
- Engine lifecycle management (pause/resume for cost optimization)
- Different scaling and configuration options

#### 4. **Job Submission Mechanism**
- **IBM Analytics Engine**: `POST /v3/analytics_engines/{instance_id}/spark_applications`
- **watsonx.data**: `POST /lakehouse/api/v3/spark_engines/{engine_id}/applications`
- Different application lifecycle management
- Enhanced application monitoring and logging capabilities
- New application state tracking and history

#### 5. **Data Formats & Storage Integration**
- Emphasis on open table formats (Iceberg, Hudi, Delta Lake)
- Catalog-managed tables recommended over direct storage access
- Better support for schema evolution and versioning
- Improved data versioning and time travel capabilities

#### 6. **Operational & Monitoring Workflows**
- Different monitoring dashboards and metrics
- New cost tracking and optimization tools
- Enhanced logging and debugging capabilities
- Different performance tuning approaches

### What Remains the Same

#### 1. **Core Apache Spark Programming Model**
- **Spark SQL, DataFrames, and Datasets**: All APIs remain unchanged
- **RDD API**: Low-level RDD operations work identically
- **Spark Streaming**: Structured Streaming and DStreams supported
- **MLlib**: Machine learning libraries fully compatible
- **GraphX**: Graph processing APIs unchanged
- Spark application code is largely compatible with minimal changes

#### 2. **Programming Languages & Development Tools**
- **Languages**: Scala, Python (PySpark), Java, and R (SparkR)
- **Development Tools**: Same IDEs (IntelliJ, PyCharm, VS Code, Jupyter)
- **Build Tools**: Maven, SBT, Gradle continue to work
- **Package Management**: pip, conda for Python dependencies

#### 3. **Data Sources & Connectors**
- **File Formats**: Parquet, ORC, CSV, JSON, Avro
- **Object Storage**: S3A protocol for accessing COS and S3
- **Databases**: JDBC/ODBC connectivity to relational databases
- **Streaming Sources**: Kafka, Kinesis, and other streaming connectors
- **Data Source API**: Custom data source implementations compatible

#### 4. **Spark Configurations & Tuning**
- Most Spark configuration properties (`spark.*`) remain valid
- Memory management settings (executor/driver memory)
- Shuffle and partition configurations
- Similar performance tuning and optimization approaches
- Broadcast variables and accumulators work the same

#### 5. **IAM Authentication Mechanism**
- Both platforms use IBM Cloud IAM for authentication
- Same token generation process
- Compatible with existing IAM policies and service IDs
- Same SDK authentication methods

#### 6. **Spark Versions**
- Same Spark versions supported (3.5.x, 4.0.x)
- Version-specific features and APIs remain consistent
- Upgrade paths similar between platforms
