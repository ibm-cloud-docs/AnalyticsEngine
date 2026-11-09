# Spark Application Migration

## Overview

Migrating Spark applications from IBM Analytics Engine to watsonx.data requires understanding the differences in job submission, dependency management, and configuration. While the core Spark application code remains largely unchanged, the way applications are submitted and managed differs between platforms.

**Key Migration Principles:**
- Core Spark code (DataFrames, SQL, RDDs) requires no changes
- Job submission APIs and endpoints are different
- Authentication headers must be updated
- Configuration may need adjustments for watsonx.data features
- Dependencies and libraries remain compatible

## Application Compatibility

### Core Spark API Compatibility

**All core Spark APIs are fully compatible between IBM Analytics Engine and watsonx.data**

**For Spark API documentation, see:** [Apache Spark Programming Guide](https://spark.apache.org/docs/latest/programming-guide.html)

### Programming Language Compatibility

**All Spark-supported languages work identically on both platforms**

### Application Type Compatibility

| Application Type | IBM Analytics Engine | watsonx.data | Migration Notes |
|------------------|-----|-----|-----------------|
| **Batch Processing** | Supported | Supported | Fully compatible |
| **Streaming** | Supported | Supported | Structured Streaming supported |
| **Interactive Notebooks** | Supported | Supported | Notebook integration available |
| **Scheduled Jobs** | Supported | Supported | External schedulers work the same |
| **Ad-hoc Queries** | Supported | Supported | SQL queries unchanged |

### Data Source Compatibility

**Applications using these data sources require no changes**

### Enhanced Data Access in watsonx.data

watsonx.data provides additional data access methods:

**Traditional Approach (Works in both IBM Analytics Engine and watsonx.data):**
```python
# Direct file access
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

**watsonx.data Catalog Approach (Recommended):**
```python
# Catalog-managed table access
df = spark.sql("SELECT * FROM my_catalog.my_schema.my_table")
```

**Benefits of Catalog Approach:**
- Centralized metadata management
- Schema evolution support
- Time travel capabilities (with Iceberg)
- Better governance and access control

### Code Migration Impact

**For most cases, zero code changes are required when migrating Spark applications from IBM Analytics Engine to watsonx.data.** Your existing Spark application code using DataFrames, SQL, RDDs, Streaming, MLlib, or GraphX will work identically on both platforms without modification.

**Sections that remain unchanged:**
- Spark application logic and transformations
- Data processing code (Python, Scala, Java)
- SQL queries and DataFrame operations
- Custom UDFs and functions
- Data source and sink configurations
- Spark configuration properties

**Sections that need updates:**
- Job submission scripts (API endpoints and authentication)

### Compatibility Checklist

- [ ] **Verify Spark API Usage**
  - Confirm all APIs used are standard Spark APIs
  - Identify any platform-specific code
  - Document custom extensions or UDFs

- [ ] **Check Programming Language**
  - Verify language version compatibility
  - Test with target Spark version
  - Validate library dependencies

- [ ] **Validate Data Sources**
  - Confirm all data sources are supported
  - Test connection strings and credentials
  - Verify data format compatibility

- [ ] **Test Application Logic**
  - Run applications in watsonx.data test environment
  - Validate output correctness
  - Compare performance metrics

- [ ] **Review Custom Code**
  - Test custom UDFs and functions
  - Validate custom data sources
  - Check external integrations

## Job Submission Changes

### API Endpoint Differences

The primary changes in job submission are the API endpoints and authentication headers:

| Aspect | IBM Analytics Engine | watsonx.data |
|--------|-----|-----|
| **Base URL** | `api.{region}.ae.cloud.ibm.com` | `{region}.lakehouse.cloud.ibm.com` |
| **API Path** | `/v3/analytics_engines/{instance_id}/spark_applications` | `/lakehouse/api/v3/spark_engines/{engine_id}/applications` |
| **Resource ID** | Instance ID (UUID) | Engine ID (UUID) |
| **Auth Headers** | `Authorization: Bearer {token}` | `Authorization: Bearer {token}` + `AuthInstanceId: {crn}` |

**Key Difference:** watsonx.data requires an additional `AuthInstanceId` header containing the instance CRN.

### Request Structure

The request body structure remains nearly identical between platforms. Both use the same `application_details` object with fields like:
- `application`: Path to application file
- `arguments`: Application arguments
- `conf`: Spark configuration
- `jars`, `packages`, `files`, `py-files`: Dependencies

**For detailed API examples, see:**
- [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)
- [watsonx.data API Reference](https://cloud.ibm.com/apidocs/watsonxdata)

### Application Lifecycle

Application states and lifecycle management are identical:

| State | Description |
|-------|-------------|
| `accepted` | Application accepted, queued for execution |
| `running` | Application is currently executing |
| `finished` | Application completed successfully |
| `failed` | Application execution failed |
| `stopped` | Application was manually stopped |

### Migration Steps

1. **Update Base URL**: Change to region-specific watsonx.data endpoint
2. **Update API Path**: Use watsonx.data Spark engine path structure
3. **Update Resource IDs**: Replace instance ID with engine ID
4. **Add AuthInstanceId Header**: Include instance CRN in requests
5. **Test Submission**: Verify successful job submission and execution

### Job Submission Checklist

- [ ] **Update Submission Scripts**
  - Update base URLs and API paths
  - Add AuthInstanceId header
  - Update resource identifiers

- [ ] **Update Automation**
  - Update CI/CD pipelines
  - Update scheduling scripts
  - Update monitoring integrations

- [ ] **Test Submissions**
  - Test with sample applications
  - Verify error handling
  - Validate monitoring and logging

- [ ] **Update Documentation**
  - Document new endpoints
  - Update team procedures
  - Create troubleshooting guides

## Dependency Handling

### JAR Dependencies

JAR dependencies work identically on both platforms. You can specify dependencies through:

**Method 1: Direct JAR Files**
- Include JAR files in the `jars` array
- Upload JARs to accessible storage (S3/COS)

**Method 2: Maven Packages**
- Specify Maven coordinates in `packages` array
- Dependencies downloaded automatically

**Method 3: Fat JAR (Recommended)**
- Build application with all dependencies included
- Simplifies deployment and reduces conflicts

### Python Dependencies

**Python dependencies are handled similarly on both platforms**

### Library Compatibility

Common libraries are compatible across both platforms:

| Library | IBM Analytics Engine | watsonx.data | Notes |
|---------|-----|-----|-------|
| **pandas** | Supported | Supported | Pre-installed |
| **numpy** | Supported | Supported | Pre-installed |
| **scikit-learn** | Supported | Supported | Pre-installed |
| **boto3** | Supported | Supported | For AWS S3 access |
| **ibm-cos-sdk** | Supported | Supported | For IBM COS access |
| **kafka-python** | Supported | Supported | For Kafka integration |

### Custom UDFs

**Custom UDFs work identically on both platforms with no changes required.**


### Dependency Checklist

- [ ] **Inventory Dependencies**
  - List all JAR and Python dependencies
  - Document version requirements

- [ ] **Test Compatibility**
  - Verify compatibility with target Spark version
  - Test custom UDFs and functions

- [ ] **Package Dependencies**
  - Create fat JARs or package Python dependencies
  - Upload to accessible storage

- [ ] **Update Submissions**
  - Add dependencies to submission requests
  - Test dependency loading

## Library Set Management

Library sets allow you to package and manage custom Python libraries, JAR files, and other dependencies that your Spark applications need. Instead of uploading libraries with each application submission, you can create reusable library sets that can be referenced by multiple applications, improving deployment efficiency and consistency.

> - **Library Set**: A named collection of multiple library files grouped together for reuse
> - **Library File**: Individual files (wheel files, JARs, etc.) that make up a library set
> **Note:** `.whl` (wheel) is the standard Python package format for distributing Python libraries. Wheel files are pre-built binary packages that can be installed faster than source distributions. They contain all the necessary files and metadata for a Python package.

### Creating The Library Set

**Prerequsite:** Upload your library files to IBM Cloud Object Storage (COS) - see [3.1.1](#311-uploading-library-files-to-ibm-cloud-object-storage-cos) for details.
> Example: Building Custom Python Packages:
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
> This creates: dist/custom_utils-1.0.0.whl

> Upload this .whl file to your storage bucket

> Package your Python libraries (e.g., `.whl` or `.egg` files)

> Upload them to a COS bucket accessible by your instance

> Note the Library URI (format: `cos://bucket-name/path/to/library.whl`)

**When Preparing Library Set Request, a Customization Scripts must be added to install Library Set in Server**

IBM Analytics Engine supports [customization scripts](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cust-script) - bootstrap scripts that run during cluster initialization to install packages, configure environments, and set up dependencies. These scripts can install Python packages via pip/conda, download JAR files, and perform other setup tasks.

For watsonx.data migration, we will submit a Spark application that performs similar setup tasks to create a library set. This application will package dependencies and register them as a reusable library set for subsequent Spark jobs.


### Library Set in IBM Analytics Engine

Library sets are created once and then referenced by name when submitting Spark applications.

**Workflow Overview:**
1. **Creating a library set**
2. **Reference the library set by name when submitting Spark applications** 


**Create a new library set**
   
   Include library sets in the instance creation request:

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

**Using Library Sets in IBM Analytics Engine Applications**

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
    "spark.hadoop.fs.cos.<BUCKET_NAME>.secret.key":"<SECRECT_KEY>",
    "ae.spark.librarysets":"my_library_set"
    }
}
}'
```

For more information, refer to:
- [IBM Analytics Engine Create a Custom Library Set using pip and conda Documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-create-lib-set)
- [IBM Analytics Engine Create a Custom Library Set Documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-cust-script)
- [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)

### Library Set in watsonx.data

watsonx.data provides library set management at the engine level with support for multiple storage backends. Library sets can be referenced by name or ID when submitting applications.

**Creating Library Sets in watsonx.data:**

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

**Using Library Sets in watsonx.data Applications:**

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
            "spark.hadoop.fs.cos.<BUCKET_NAME>.secret.key":"<SECRECT_KEY>",            
            "spark.hadoop.wxd.apikey": "Basic {{encoded_api}}"
        }
    }
}'
```

**Additional Operations:**

For listing, getting details, updating, and deleting library sets in watsonx.data, refer to:
- [watsonx.data Library Set Management Documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-use-lib-set-1)
- [watsonx.data Library Set API Reference](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-library-set)


## Configuration Updates

### Standard Spark Configurations

**Most Spark configurations work identically on both platforms**

**For complete configuration reference, see:** [Spark Configuration Guide](https://spark.apache.org/docs/latest/configuration.html)

### Storage Configuration

Storage configurations remain the same for direct access:

```json
{
  "conf": {
    "spark.hadoop.fs.cos.service.iam.api.key": "your-api-key",
    "spark.hadoop.fs.cos.service.endpoint": "s3.us-south.cloud-object-storage.appdomain.cloud"
  }
}
```

### watsonx.data-Specific: Catalog Configuration

watsonx.data provides enhanced catalog support for metadata management:

**Hive Catalog:**
```json
{
  "conf": {
    "spark.sql.catalog.hive_catalog": "org.apache.iceberg.spark.SparkCatalog",
    "spark.sql.catalog.hive_catalog.type": "hive"
  }
}
```

**Iceberg Catalog:**
```json
{
  "conf": {
    "spark.sql.catalog.iceberg_catalog": "org.apache.iceberg.spark.SparkCatalog",
    "spark.sql.catalog.iceberg_catalog.type": "hive",
    "spark.sql.catalog.iceberg_catalog.warehouse": "s3a://bucket/warehouse"
  }
}
```

### Performance Tuning

Performance tuning configurations work identically:

**Memory Management:**
- `spark.memory.fraction`
- `spark.memory.storageFraction`
- `spark.executor.memoryOverhead`

**Shuffle Optimization:**
- `spark.sql.shuffle.partitions`
- `spark.shuffle.compress`
- `spark.shuffle.spill.compress`

**Adaptive Execution:**
- `spark.sql.adaptive.enabled`
- `spark.sql.adaptive.coalescePartitions.enabled`

### Configuration Best Practices

1. **Start with Defaults**: Use default configurations initially
2. **Resource Allocation**: Balance driver and executor resources
3. **Catalog Adoption**: Consider watsonx.data catalogs for new applications
4. **Performance Tuning**: Monitor and adjust based on metrics

### Configuration Checklist

- [ ] **Review Current Configurations**
  - Document all Spark configurations
  - Identify platform-specific settings

- [ ] **Update Storage Configurations**
  - Verify credentials and endpoints
  - Consider catalog-based access

- [ ] **Add Catalog Configurations**
  - Configure Hive/Iceberg catalogs if needed
  - Test catalog access

- [ ] **Test Configurations**
  - Run applications with new configurations
  - Validate performance

- [ ] **Document Changes**
  - Update configuration templates
  - Update team procedures

## Migration Checklist

### Pre-Migration

- [ ] **Application Assessment**
  - Inventory all Spark applications
  - Classify by complexity
  - Identify dependencies

- [ ] **Compatibility Verification**
  - Verify Spark API compatibility
  - Test custom UDFs and functions
  - Validate data source connections

- [ ] **Dependency Preparation**
  - Package JAR dependencies
  - Package Python dependencies
  - Upload to accessible storage

### Migration Execution

- [ ] **Update Job Submission**
  - Update API endpoints
  - Add AuthInstanceId header
  - Update resource identifiers

- [ ] **Update Configurations**
  - Update Spark configurations
  - Add catalog configurations if needed
  - Update storage credentials

- [ ] **Test Applications**
  - Submit test applications
  - Verify successful execution
  - Validate output correctness

- [ ] **Update Automation**
  - Update CI/CD pipelines
  - Update scheduling scripts
  - Update monitoring tools

### Post-Migration

- [ ] **Monitor Performance**
  - Compare execution times
  - Monitor resource utilization
  - Track success rates

- [ ] **Optimize Configurations**
  - Tune based on metrics
  - Adjust resource allocations
  - Enable watsonx.data-specific features

- [ ] **Update Documentation**
  - Document migration changes
  - Update runbooks
  - Train team members

## Reference Links

- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [watsonx.data Spark Documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-spark_emr)
- [watsonx.data API Reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3)
