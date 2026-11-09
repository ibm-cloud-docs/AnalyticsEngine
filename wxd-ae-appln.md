# Spark application migration

## Overview

Migrating Spark applications from IBM Analytics Engine to watsonx.data requires understanding the differences in job submission, dependency management, and configuration. While the core Spark application code remains largely unchanged, the way applications are submitted and managed differs between platforms.

**Key migration principles:**
- Core Spark code (DataFrames, SQL, and RDDs) requires no changes.
- Job submission APIs and endpoints are different.
- Authentication headers must be updated.
- Configuration may need adjustments for watsonx.data features.
- Dependencies and libraries remain compatible.

## Application compatibility

### Core Spark API compatibility

All core Spark APIs are fully compatible between IBM Analytics Engine and watsonx.data.

For Spark API documentation, see [Apache Spark programming guide](https://spark.apache.org/docs/latest/programming-guide.html).

### Programming language compatibility

All Spark-supported languages work identically on both platforms.

### Application type compatibility

| Application type | IBM Analytics Engine | watsonx.data | Migration notes |
|---|---|---|---|
| **Batch processing** | Supported | Supported | Fully compatible |
| **Streaming** | Supported | Supported | Structured Streaming supported |
| **Interactive notebooks** | Supported | Supported | Notebook integration available |
| **Scheduled jobs** | Supported | Supported | External schedulers work the same |
| **Ad-hoc queries** | Supported | Supported | SQL queries unchanged |

### Data source compatibility

Applications using these data sources require no changes.

### Enhanced data access in watsonx.data

watsonx.data provides additional data access methods:

**Traditional approach (works in both IBM Analytics Engine and watsonx.data):**
```python
# Direct file access
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

**watsonx.data catalog approach (recommended):**
```python
# Catalog-managed table access
df = spark.sql("SELECT * FROM my_catalog.my_schema.my_table")
```

**Benefits of catalog approach:**
- Centralized metadata management
- Schema evolution support
- Time travel capabilities (with Iceberg)
- Better governance and access control

### Code migration impact

For most cases, zero code changes are required when migrating Spark applications from IBM Analytics Engine to watsonx.data. Your existing Spark application code using DataFrames, SQL, RDDs, Streaming, MLlib, or GraphX will work identically on both platforms without modification.

**Sections that remain unchanged:**
- Spark application logic and transformations
- Data processing code (Python, Scala, and Java)
- SQL queries and DataFrame operations
- Custom UDFs and functions
- Data source and sink configurations
- Spark configuration properties

**Sections that need updates:**
- Job submission scripts (API endpoints and authentication)

### Compatibility checklist

- [ ] **Verify Spark API usage**
  - Confirm all APIs used are standard Spark APIs
  - Identify any platform-specific code
  - Document custom extensions or UDFs

- [ ] **Check programming language**
  - Verify language version compatibility
  - Test with target Spark version
  - Validate library dependencies

- [ ] **Validate data sources**
  - Confirm all data sources are supported
  - Test connection strings and credentials
  - Verify data format compatibility

- [ ] **Test application logic**
  - Run applications in watsonx.data test environment
  - Validate output correctness
  - Compare performance metrics

- [ ] **Review custom code**
  - Test custom UDFs and functions
  - Validate custom data sources
  - Check external integrations

## Job submission changes

### API endpoint differences

The primary changes in job submission are the API endpoints and authentication headers:

| Aspect | IBM Analytics Engine | watsonx.data |
|---|---|---|
| **Base URL** | `api.{region}.ae.cloud.ibm.com` | `{region}.lakehouse.cloud.ibm.com` |
| **API path** | `/v3/analytics_engines/{instance_id}/spark_applications` | `/lakehouse/api/v3/spark_engines/{engine_id}/applications` |
| **Resource ID** | Instance ID (UUID) | Engine ID (UUID) |
| **Auth headers** | `Authorization: Bearer {token}` | `Authorization: Bearer {token}` + `AuthInstanceId: {crn}` |

**Key difference:** watsonx.data requires an additional `AuthInstanceId` header containing the instance CRN.

### Request structure

The request body structure remains nearly identical between platforms. Both use the same `application_details` object with fields like:
- `application`: Path to application file
- `arguments`: Application arguments
- `conf`: Spark configuration
- `jars`, `packages`, `files`, `py-files`: Dependencies

For detailed API examples, see:
- [IBM Analytics Engine API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)
- [watsonx.data API reference](https://cloud.ibm.com/apidocs/watsonxdata)

### Application lifecycle

Application states and lifecycle management are identical:

| State | Description |
|---|---|
| `accepted` | Application accepted, queued for execution |
| `running` | Application is currently executing |
| `finished` | Application completed successfully |
| `failed` | Application execution failed |
| `stopped` | Application was manually stopped |

### Migration steps

1. **Update base URL**: Change to region-specific watsonx.data endpoint.
2. **Update API path**: Use watsonx.data Spark engine path structure.
3. **Update resource IDs**: Replace instance ID with engine ID.
4. **Add `AuthInstanceId` header**: Include instance CRN in requests.
5. **Test submission**: Verify successful job submission and execution.

### Job submission checklist

- [ ] **Update submission scripts**
  - Update base URLs and API paths
  - Add `AuthInstanceId` header
  - Update resource identifiers

- [ ] **Update automation**
  - Update CI/CD pipelines
  - Update scheduling scripts
  - Update monitoring integrations

- [ ] **Test submissions**
  - Test with sample applications
  - Verify error handling
  - Validate monitoring and logging

- [ ] **Update documentation**
  - Document new endpoints
  - Update team procedures
  - Create troubleshooting guides

## Dependency handling

### JAR dependencies

JAR dependencies work identically on both platforms. You can specify dependencies through:

**Method 1: Direct JAR files**
- Include JAR files in the `jars` array.
- Upload JARs to accessible storage (IBM Cloud Object Storage or Amazon S3).

**Method 2: Maven packages**
- Specify Maven coordinates in the `packages` array.
- Dependencies are downloaded automatically.

**Method 3: Fat JAR (recommended)**
- Build the application with all dependencies included.
- Simplifies deployment and reduces conflicts.

### Python dependencies

Python dependencies are handled similarly on both platforms.

### Library compatibility

Common libraries are compatible across both platforms:

| Library | IBM Analytics Engine | watsonx.data | Notes |
|---|---|---|---|
| **pandas** | Supported | Supported | Pre-installed |
| **numpy** | Supported | Supported | Pre-installed |
| **scikit-learn** | Supported | Supported | Pre-installed |
| **boto3** | Supported | Supported | For AWS S3 access |
| **ibm-cos-sdk** | Supported | Supported | For IBM Cloud Object Storage access |
| **kafka-python** | Supported | Supported | For Kafka integration |

### Custom UDFs

Custom UDFs work identically on both platforms with no changes required.

### Dependency checklist

- [ ] **Inventory dependencies**
  - List all JAR and Python dependencies
  - Document version requirements

- [ ] **Test compatibility**
  - Verify compatibility with target Spark version
  - Test custom UDFs and functions

- [ ] **Package dependencies**
  - Create fat JARs or package Python dependencies
  - Upload to accessible storage

- [ ] **Update submissions**
  - Add dependencies to submission requests
  - Test dependency loading

## Library set management

Library sets allow you to package and manage custom Python libraries, JAR files, and other dependencies that your Spark applications need. Instead of uploading libraries with each application submission, you can create reusable library sets that can be referenced by multiple applications, improving deployment efficiency and consistency.

- **Library set**: A named collection of multiple library files grouped together for reuse.
- **Library file**: Individual files (wheel files, JARs, and others) that make up a library set.

> **Note:** `.whl` (wheel) is the standard Python package format for distributing Python libraries. Wheel files are pre-built binary packages that can be installed faster than source distributions.

### Creating a library set

**Prerequisite:** Upload your library files to IBM Cloud Object Storage (COS).

Example: Building custom Python packages:
```bash
# Project structure
my-custom-utils/
├── setup.py
├── README.md
└── custom_utils/
    ├── __init__.py
    ├── data_processor.py
    └── validators.py

# setup.py
from setuptools import setup, find_packages

setup(
    name="custom-utils",
    version="1.0.0",
    packages=find_packages(),
    install_requires=[
        "pandas>=2.0.0",
        "numpy>=1.24.0"
    ]
)

# Build the wheel file
python setup.py bdist_wheel
```

Upload the `.whl` file to your IBM Cloud Object Storage bucket (format: `cos://bucket-name/path/to/library.whl`).

**Customization scripts for library sets:**

IBM Analytics Engine supports [customization scripts](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cust-script)—bootstrap scripts that run during cluster initialization to install packages, configure environments, and set up dependencies.

For watsonx.data migration, submit a Spark application that performs similar setup tasks to create a library set. This application packages dependencies and registers them as a reusable library set for subsequent Spark jobs.

### Library sets in IBM Analytics Engine

Library sets are created once and then referenced by name when submitting Spark applications.

**Workflow overview:**
1. Create a library set.
2. Reference the library set by name when submitting Spark applications.

**Create a new library set:**

```bash
curl -X POST \
  "https://api.${IBM_ANALYTICS_ENGINE_REGION}.ae.cloud.ibm.com/v3/analytics_engines/${IBM_ANALYTICS_ENGINE_INSTANCE_ID}/spark/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
 "application_details": {
     "application": "/opt/ibm/customization-scripts/customize_instance_app.py",
     "arguments": [
         "{\"library_set\": {\"action\": \"add\",\"name\": \"my_library_set\",\"libraries\": {\"pip\": {\"python\": {\"packages\": [\"numpy\"] }}}}}"
     ]
 }
}'
```

**Using library sets in IBM Analytics Engine applications:**

Reference the library set by name when submitting your Python Spark application:

```bash
curl -X POST \
  "https://api.${IBM_ANALYTICS_ENGINE_REGION}.ae.cloud.ibm.com/v3/analytics_engines/${IBM_ANALYTICS_ENGINE_INSTANCE_ID}/spark/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
  "application_details": {
  "application":"cos://<BUCKET_NAME>/.../my_spark_app.py",
  "conf": {
    "spark.hadoop.fs.cos.<BUCKET_NAME>.endpoint":"s3.us-south.cloud-object-storage.appdomain.cloud",
    "spark.hadoop.fs.cos.<BUCKET_NAME>.access.key":"<ACCESS_KEY>",
    "spark.hadoop.fs.cos.<BUCKET_NAME>.secret.key":"<SECRET_KEY>",
    "ae.spark.librarysets":"my_library_set"
    }
}
}'
```

For more information, see:
- [IBM Analytics Engine create a custom library set using pip and conda documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-create-lib-set)
- [IBM Analytics Engine customization script documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cust-script)
- [IBM Analytics Engine API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)

### Library sets in watsonx.data

watsonx.data provides library set management at the engine level with support for multiple storage backends. Library sets can be referenced by name or ID when submitting applications.

**Creating library sets in watsonx.data:**

Create a library set for a specific Spark engine with your Python dependencies:

```bash
curl -X POST \
  "https://${WATSONX_DATA_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WATSONX_DATA_ENGINE_ID}/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WATSONX_DATA_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "application_details": {
        "application": "/opt/ibm/customization-scripts/customize_instance_app.py",
        "arguments": [
            "{\"library_set\": {\"action\": \"add\",\"name\": \"my_library_set\",\"libraries\": {\"pip\": {\"python\": {\"packages\": [\"numpy\"] }}}}}"
        ]
    }
}'
```

**Using library sets in watsonx.data applications:**

Reference the library set by name when submitting your Python Spark application:

```bash
curl -X POST \
  "https://${WATSONX_DATA_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WATSONX_DATA_ENGINE_ID}/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WATSONX_DATA_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "application_details": {
        "application":"cos://<BUCKET_NAME>/.../my_spark_app.py",
        "conf": {
            "ae.spark.librarysets":"customize_integration_custom_lib",
            "spark.hadoop.fs.cos.<BUCKET_NAME>.endpoint":"s3.us-south.cloud-object-storage.appdomain.cloud",
            "spark.hadoop.fs.cos.<BUCKET_NAME>.access.key":"<ACCESS_KEY>",
            "spark.hadoop.fs.cos.<BUCKET_NAME>.secret.key":"<SECRET_KEY>",            
            "spark.hadoop.wxd.apikey": "Basic {{encoded_api}}"
        }
    }
}'
```

**Additional operations:**

For listing, getting details, updating, and deleting library sets in watsonx.data, see:
- [watsonx.data library set management documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-use-lib-set-1)
- [watsonx.data library set API reference](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-library-set)

## Configuration updates

### Standard Spark configurations

Most Spark configurations work identically on both platforms.

For complete configuration reference, see [Spark configuration guide](https://spark.apache.org/docs/latest/configuration.html).

### Storage configuration

Storage configurations remain the same for direct access:

```json
{
  "conf": {
    "spark.hadoop.fs.cos.service.iam.api.key": "your-api-key",
    "spark.hadoop.fs.cos.service.endpoint": "s3.us-south.cloud-object-storage.appdomain.cloud"
  }
}
```

### watsonx.data-specific: Catalog configuration

watsonx.data provides enhanced catalog support for metadata management:

**Hive catalog:**
```json
{
  "conf": {
    "spark.sql.catalog.hive_catalog": "org.apache.iceberg.spark.SparkCatalog",
    "spark.sql.catalog.hive_catalog.type": "hive"
  }
}
```

**Iceberg catalog:**
```json
{
  "conf": {
    "spark.sql.catalog.iceberg_catalog": "org.apache.iceberg.spark.SparkCatalog",
    "spark.sql.catalog.iceberg_catalog.type": "hive",
    "spark.sql.catalog.iceberg_catalog.warehouse": "s3a://bucket/warehouse"
  }
}
```

### Performance tuning

Performance tuning configurations work identically:

**Memory management:**
- `spark.memory.fraction`
- `spark.memory.storageFraction`
- `spark.executor.memoryOverhead`

**Shuffle optimization:**
- `spark.sql.shuffle.partitions`
- `spark.shuffle.compress`
- `spark.shuffle.spill.compress`

**Adaptive execution:**
- `spark.sql.adaptive.enabled`
- `spark.sql.adaptive.coalescePartitions.enabled`

### Configuration best practices

1. **Start with defaults**: Use default configurations initially.
2. **Resource allocation**: Balance driver and executor resources.
3. **Catalog adoption**: Consider watsonx.data catalogs for new applications.
4. **Performance tuning**: Monitor and adjust based on metrics.

### Configuration checklist

- [ ] **Review current configurations**
  - Document all Spark configurations
  - Identify platform-specific settings

- [ ] **Update storage configurations**
  - Verify credentials and endpoints
  - Consider catalog-based access

- [ ] **Add catalog configurations**
  - Configure Hive or Iceberg catalogs if needed
  - Test catalog access

- [ ] **Test configurations**
  - Run applications with new configurations
  - Validate performance

- [ ] **Document changes**
  - Update configuration templates
  - Update team procedures

## Migration checklist

### Pre-migration

- [ ] **Application assessment**
  - Inventory all Spark applications
  - Classify by complexity
  - Identify dependencies

- [ ] **Compatibility verification**
  - Verify Spark API compatibility
  - Test custom UDFs and functions
  - Validate data source connections

- [ ] **Dependency preparation**
  - Package JAR dependencies
  - Package Python dependencies
  - Upload to accessible storage

### Migration execution

- [ ] **Update job submission**
  - Update API endpoints
  - Add `AuthInstanceId` header
  - Update resource identifiers

- [ ] **Update configurations**
  - Update Spark configurations
  - Add catalog configurations if needed
  - Update storage credentials

- [ ] **Test applications**
  - Submit test applications
  - Verify successful execution
  - Validate output correctness

- [ ] **Update automation**
  - Update CI/CD pipelines
  - Update scheduling scripts
  - Update monitoring tools

### Post-migration

- [ ] **Monitor performance**
  - Compare execution times
  - Monitor resource utilization
  - Track success rates

- [ ] **Optimize configurations**
  - Tune based on metrics
  - Adjust resource allocations
  - Enable watsonx.data-specific features

- [ ] **Update documentation**
  - Document migration changes
  - Update runbooks
  - Train team members

## Reference links

- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
- [watsonx.data Spark documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-spark_emr)
- [watsonx.data API reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [IBM Analytics Engine API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)
