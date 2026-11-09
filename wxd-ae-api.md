# watsonx.data Spark Engine API Guide

This guide provides comprehensive documentation for the watsonx.data Spark engine APIs, designed to help customers—especially those migrating from IBM Analytics Engine—understand and effectively use the Spark capabilities on the watsonx.data platform.

**For IBM Analytics Engine customers:** This guide includes comparison tables and migration notes to help you transition smoothly. For complete IBM Analytics Engine API documentation, refer to the [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3) and [IBM Analytics Engine Documentation](https://cloud.ibm.com/docs/AnalyticsEngine).

**Primary Documentation:**
- [watsonx.data API Reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [watsonx.data Documentation](https://cloud.ibm.com/docs/watsonxdata)


## Table of Contents

1. [Authentication Prerequisites](#1-authentication-prerequisites)
2. [Spark Session APIs](#2-spark-session-apis)
3. [Job Submission APIs](#3-job-submission-apis)
4. [Storage and Catalog APIs](#4-storage-and-catalog-apis)
5. [Deprecated APIs](#5-deprecated-apis)


---

## 1. Authentication Prerequisites

watsonx.data uses IBM Cloud IAM for authentication with an additional instance identifier requirement. This section covers the authentication setup for watsonx.data Spark engine APIs.

### watsonx.data Authentication Overview

| Aspect | watsonx.data Spark Engine | IBM Analytics Engine Reference |
|--------|---------------------------|---------------|
| **Base URL** | `https://{region}.lakehouse.cloud.ibm.com` | `https://api.{region}.ae.cloud.ibm.com` |
| **API Path** | `/lakehouse/api/v3/spark_engines/{engine_id}` | `/v3/analytics_engines/{instance_id}` |
| **Resource Naming** | "engine" terminology | "instance" terminology |
| **Instance Identifier** | In URL path + `AuthInstanceId` header | In URL path only |

> **Migration Note:** IBM Analytics Engine customers should note that watsonx.data requires the `AuthInstanceId` header and pass instance CRN in addition to the standard IAM Bearer token. See [IBM Analytics Engine Authentication docs](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token-serverless) for comparison.

### 1.1 Getting IAM Access Token

watsonx.data uses the standard IBM Cloud IAM token generation process:

```bash
# Get IAM access token
curl -X POST \
  "https://iam.cloud.ibm.com/identity/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=urn:ibm:params:oauth:grant-type:apikey" \
  -d "apikey=<YOUR_IBM_CLOUD_API_KEY>"
```

Response includes:
```json
{
  "access_token": "eyJhbGc...",
  "refresh_token": "...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "expiration": 1234567890,
  "scope": "ibm openid"  
}
```

**Documentation:**
- [IBM Cloud IAM Authentication](https://cloud.ibm.com/docs/account?topic=account-iamoverview)
- [IBM Analytics Engine Authentication](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token-serverless)
- [watsonx.data Authentication](https://cloud.ibm.com/apidocs/watsonxdata#authentication)

### 1.2 watsonx.data Authentication Headers

watsonx.data requires two authentication headers for all API requests:

| Header | Value | Purpose | Where to find
|--------|-------|---------|------------|
| **Authorization** | `Bearer <IAM_ACCESS_TOKEN>` | IAM authentication token | `access_token` attribute found in IAM API Response |
| **AuthInstanceId** | `<INSTANCE_CRN>` | watsonx.data instance identifier | IBM Cloud UI under instance details

> **IBM Analytics Engine Comparison:** IBM Analytics Engine only requires the `Authorization` header. See [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#authentication) for details.

### 1.3 watsonx.data Authentication Example

```bash
# Set variables
export IAM_ACCESS_TOKEN="<your-iam-access-token>"
export WATSONX_DATA_INSTANCE_CRN="<your-instance-crn>"
export WATSONX_DATA_REGION="us-south"
export WATSONX_DATA_ENGINE_ID="<your-engine-id>"

# watsonx.data uses region-specific endpoints
export WATSONX_DATA_BASE_URL="https://${WATSONX_DATA_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3"

# Make authenticated request
curl -X GET \
  "${WATSONX_DATA_BASE_URL}/spark_engines/${WATSONX_DATA_ENGINE_ID}/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WATSONX_DATA_INSTANCE_CRN}" \
  -H "Content-Type: application/json"
```

**Regional Endpoints (Examples):**

| Region | Endpoint |
|--------|----------|
| **US South** | `https://us-south.lakehouse.cloud.ibm.com/lakehouse/api/v3` |
| **US East** | `https://us-east.lakehouse.cloud.ibm.com/lakehouse/api/v3` |
| **EU Germany** | `https://eu-de.lakehouse.cloud.ibm.com/lakehouse/api/v3` |

**Important Notes:**
- Always use the region where your watsonx.data instance is deployed
- The `AuthInstanceId` must be the full CRN of your watsonx.data instance
- Additional regions are available beyond those listed above

**Documentation:**
- [watsonx.data API Reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [watsonx.data Regions and Endpoints](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_wxd#reg_cld)

**For IBM Analytics Engine Customers:**
- IBM Analytics Engine authentication example: [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#authentication)

---

## 2. Spark Engine Management APIs

This section covers the core APIs for managing Spark engines in watsonx.data, including creation, configuration, lifecycle operations, and monitoring.

**Key Differences from IBM Analytics Engine:**
- watsonx.data uses `/lakehouse/api/v3` base path vs IBM Analytics Engine's `/v3/analytics_engines`
- watsonx.data requires `AuthInstanceId` header for all requests
- watsonx.data uses "engine" terminology vs IBM Analytics Engine's "instance" terminology
- IBM Analytics Engine template-based configuration replaced with direct configuration in watsonx.data
- watsonx.data provides additional lifecycle operations (pause/resume/scale)

### 2.1 Engine Management

#### 2.1.1 Create Spark Engine

The watsonx.data Spark engine can be created through both the UI and API, allowing you to provision a new Spark engine with customizable configuration, catalog associations, and resource allocation.

**Method 1: Using the watsonx.data UI**

1. Navigate to your watsonx.data instance in IBM Cloud
2. Go to **Infrastructure Manager** > **Engines**
3. Click **Create engine** > **Spark**
4. Configure the engine:
   - **Display name**: Enter a unique name
   - **Description**: Optional description
   - **Spark version**: Select version (e.g., 4.0, 3.5)
   - **Associated catalogs**: Select catalogs to connect
   - **Storage**: Configure engine home storage
   - **Resource allocation**: Set node type and count
5. Click **Create** to provision the engine

**Method 2: Using the API**

**watsonx.data - Create Spark Engine API:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "display_name": "my-spark-engine",
    "origin": "native",
    "type": "spark",
    "description": "Spark engine for data processing",
    "associated_catalogs": ["iceberg_data", "hive_data"],
    "tags": ["production", "analytics"],
    "configuration": {
      "default_version": "4.0",
      "default_config": {
        "spark.driver.memory": "4G",
        "spark.driver.cores": "2",
        "spark.executor.memory": "4G",
        "spark.executor.cores": "2"
      },
      "engine_home": {
        "storage_name": "my-bucket",
        "path": "spark/logs"
      },
      "scale_config": {
        "node_type": "small",
        "number_of_nodes": 1
      }
    }
  }'
```

**Key Parameters:**
- `display_name` (required): Human-readable name for the engine
- `origin` (required): Set to "native" for watsonx.data managed engines
- `type` (required): Set to "spark" for Spark engines
- `description` (optional): Engine description (max 50 characters)
- `associated_catalogs` (optional): Array of catalog names to associate
- `tags` (optional): Array of tags for organization and filtering
- `configuration.default_version` (optional): Spark version (e.g., "4.0", "3.5")
- `configuration.default_config` (optional): Spark configuration properties
- `configuration.engine_home` (optional): Storage configuration for logs and data
- `configuration.scale_config` (optional): Resource allocation settings

Response (202 Accepted):
```json
{
	"actions": null,
	"associated_catalogs": ["iceberg_data", "hive_data"],
	"id": "spark79",
	"is_capacity_supported": false,
	"origin": "native",
	"status": "provisioning",
	"tags": ["production", "analytics"]
}
```

**Documentation:**
- [watsonx.data Create Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine)
- [Managing custom configurations and environment variables](https://www.ibm.com/docs/en/watsonxdata/standard/2.3.x?topic=spark-managing-custom-configurations-environment-variables)

> **IBM Analytics Engine Comparison:** See [IBM Analytics Engine Create Instance](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-provisioning-serverless) for comparison.

#### 2.1.2 Get Spark Engine Details

Retrieve detailed information about a specific Spark engine through the UI or API.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click on the engine name to view details
3. View engine information including:
   - Status and health
   - Configuration settings
   - Associated catalogs
   - Resource utilization
   - Recent applications

**Method 2: Using the API**

**watsonx.data - Get Spark Engine API:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response:
```json
{
  "id": "spark123",
  "display_name": "my-spark-engine",
  "description": "Spark engine for data processing",
  "status": "running",
  "type": "spark",
  "origin": "native",
  "actions": [...],
  "associated_catalogs": ["iceberg_data", "hive_data"],
  "configuration": {...},
  "created_at": 1234567890,
  "created_by": "user@example.com",
  "tags": ["production"]
}
```

**Response Fields:**
- `id`: Unique engine identifier
- `display_name`: Human-readable engine name
- `status`: Current engine state (running, stopped, provisioning, etc.)
- `type`: Engine type (spark)
- `origin`: Engine origin (native, external)
- `actions`: Available actions for the current user
- `associated_catalogs`: Connected catalog names
- `configuration`: Engine configuration details
- `created_at`: Creation timestamp
- `created_by`: Creator user identifier

**Documentation:**
- [watsonx.data Get Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#get-spark-engine)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine returns instance details with project association. See [IBM Analytics Engine Get Instance](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-instance-details) for comparison.

#### 2.1.3 List Spark Engines

View all Spark engines in your watsonx.data instance through the UI or retrieve them programmatically via API.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. View the list of all engines with:
   - Engine name and type
   - Current status
   - Associated catalogs
   - Actions menu for management

**Method 2: Using the API**

**watsonx.data - List All Spark Engines API:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json"
```

Response:
```json
{
  "spark_engines": [
    {
			"actions": [ ... ],
			"associated_catalogs": [ ...],
			"configuration": { ... },
			"created_at": 1768821714,
			"created_by": "uuser@example.com",
			"description": "",
			"display_name": "Engine 1",
			"id": "spark714",
			"is_capacity_supported": false,
			"origin": "native",
			"status": "provisioning",
			"tags": null,
			"type": "spark"
    },
    {...}
  ]
}
```

**Query Parameters:**
- Filter by status, type, or other attributes as needed
- Results include summary information for each engine

**Documentation:**
- [watsonx.data List Spark Engines API](https://cloud.ibm.com/apidocs/watsonxdata#list-spark-engines)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine lists instances by project. See [IBM Analytics Engine List Instances](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-instance-details) for comparison.

#### 2.1.4 Update Engine Configuration

Update Spark engine configuration through the UI or API to modify settings, resource limits, and associated catalogs.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click on the engine name
3. Click **Edit**
4. Update desired settings:
   - Display name and description
   - Associated catalogs
   - Resource limits
   - Spark configuration properties
   - Manage associated catalogs
5. Click **Save** to apply changes

**Method 2: Using the API**

**watsonx.data - Update Spark Engine API:**

```bash
curl -X PATCH \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/merge-patch+json" \
  -d '{
    "display_name": "updated-engine-name",
    "description": "Updated description",
    "tags": ["updated-tag"],
    "configuration": {
      "default_config": {
        "spark.driver.memory": "8G"
      },
      "default_version": "3.5",
      "resource_limits": {
        "max_cores": "16",
        "max_memory": "64Gi"
      },
      "resource_limit_enabled": true
    }
  }'

```

**Documentation:**
- [watsonx.data Update Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#update-spark-engine)

> **IBM Analytics Engine Comparison:** See [Managing serverless instances using the IBM Cloud console](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-manage-serverless-console) for comparison.

#### 2.1.5 Delete Spark Engine

Delete a Spark engine through the UI or API. This operation is irreversible.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click on the engine name or select it from the list
3. Click **Delete** or select **Delete** from the actions menu
4. Confirm the deletion when prompted
5. The engine will be removed from the instance

**Method 2: Using the API**

**watsonx.data - Delete Spark Engine API:**

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

**Documentation:**
- [watsonx.data Delete Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#delete-spark-engine)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine deletes entire instances. See [Managing serverless instances using the IBM Cloud console](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-manage-serverless-console) for comparison on how to delete an instance using IBM Cloud Resource List.


### 2.2 Engine Lifecycle Management

watsonx.data provides advanced lifecycle management capabilities for Spark engines, including pause, resume, and scaling operations.

#### 2.2.1 Pause Engine (SaaS Only)

Pause a running Spark engine to save costs while preserving configuration.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the running engine
3. Click **Pause** from the actions menu
4. Confirm the pause operation
5. Engine status will change to "paused"

**Method 2: Using the API**

**watsonx.data - Pause Engine API:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/pause" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "force": true
  }'

# Optional parameters:
# - force: Force pause even if applications are running (boolean)
```

Response:
```json
{
  "message_code": "success",
  "message": "pause spark engine"
}
```

**Documentation:**
- [watsonx.data Pause Engine API](https://cloud.ibm.com/apidocs/watsonxdata#pause-spark-engine)

> **Note:** IBM Analytics Engine does not have an equivalent pause/resume capability.

#### 2.2.2 Resume Engine

Resume a paused Spark engine to restore it to running state.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the paused engine
3. Click **Resume** from the actions menu
4. Engine will restart and return to running state

**Method 2: Using the API**

**watsonx.data - Resume Engine API:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/resume" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json"
```

Response:
```json
{
  "message_code": "success",
  "message": "resume spark engine"
}
```

**Documentation:**
- [watsonx.data Resume Engine API](https://cloud.ibm.com/apidocs/watsonxdata#resume-spark-engine)

#### 2.2.3 Scale Engine

Dynamically scale the number of nodes in a Spark engine.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the engine to scale
3. Click **Scale** from the actions menu
4. Specify the target number of nodes
5. Click **Apply** to initiate scaling

**Method 2: Using the API**

**watsonx.data - Scale Engine API:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/scale" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "number_of_nodes": 5
  }'

# Required parameters:
# - number_of_nodes: Target number of nodes (integer)
```

Response (202 Accepted):
```json
{"message":"Scale Spark Engine","message_code":"Success"}
```


**Documentation:**
- [watsonx.data Scale Engine API](https://cloud.ibm.com/apidocs/watsonxdata#scale-spark-engine)

> **Note:** Scaling is available only in SaaS deployments. IBM Analytics Engine uses template-based sizing instead.

---

## 3. Spark Application Management APIs

This section covers the complete lifecycle of Spark applications in watsonx.data, including submission, monitoring, and management.

### 3.1 Application Management

#### 3.1.1 Submit Spark Application

Submit Spark applications (batch jobs or interactive sessions) to a watsonx.data Spark engine.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Query workspace** or **Infrastructure Manager** > **Engines**
2. Select your Spark engine
3. Click **Submit application** or **Run Spark job**
4. Configure the application:
   - **Application file**: Upload or specify path to JAR/Python file
   - **Main class**: For Java/Scala applications
   - **Arguments**: Application arguments
   - **Spark configuration**: Override default settings
5. Click **Submit** to run the application

**Method 2: Using the watsonx.data VSCode Extension**

The watsonx.data VSCode extension provides an integrated development experience for submitting and managing Spark applications directly from your IDE. For detailed instructions on installing and using the extension, refer to the [watsonx.data VSCode Extension documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-ide_integration).

**Method 3: Using the API**

**watsonx.data - Submit Application API:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/applications" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "application_details":
    {
        "application": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
        "spark_version": "4.0",
        "conf":
        {
            "spark.app.name": "wordcount"
        },
        "arguments":
        [
            "/opt/ibm/spark/examples/src/main/resources/people.txt"
        ]
    }
}'


```

Response (201 Created):
```json
{"id":"<application-id>","spark_ui":"","state":"accepted"}
```


**Documentation:**
- [watsonx.data Submit Application API](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-application)
- [Managing custom configurations and environment variables](https://www.ibm.com/docs/en/watsonxdata/standard/2.3.x?topic=spark-managing-custom-configurations-environment-variables)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine uses template-based engine configuration. See [IBM Analytics Engine Submit Application](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### 3.1.2 List Applications

List all Spark applications for a specific engine with optional filtering.

**Method 1: Using the watsonx.data UI**

1. Navigate to **Query workspace** or **Infrastructure Manager** > **Engines**
2. Select your Spark engine
3. View the **Applications** tab
4. See list of applications with:
   - Application name and ID
   - Current state
   - Submission and execution times
   - Resource usage

**Method 2: Using the API**

**watsonx.data - List Applications API:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/applications?state=running" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json"
```

Response:
```json
{
    "applications": [
        {
            "auto_termination_time": "2026-02-27T14:19:45.589Z",
            "end_time": "2026-01-28T14:20:02.333Z",
            "finish_time": "2026-01-28T14:20:02.333Z",
            "id": "f301c48b-a653-4b29-9e4a-239a6557fb0f",
            "spark_application_id": "app-20260128141945-0000",
            "spark_application_name": "PythonWordCount",
            "spark_ui": "",
            "spark_version": "4.0",
            "start_time": "2026-01-28T14:19:45.589Z",
            "state": "finished",
            "submission_time": "2026-01-28T14:19:20.347Z"
        }
    ],
    "limit": null
}
```

**Query Parameters:**
- `state`: Filter by application state (accepted, running, finished, failed, stopped)
- `start_time_from`: Filter by start time (ISO 8601 format)
- `start_time_to`: Filter by end time (ISO 8601 format)
- `limit`: Maximum number of results (default: 100)

**Documentation:**
- [watsonx.data List Applications API](https://cloud.ibm.com/apidocs/watsonxdata#list-spark-engine-applications)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine lists all applications for an instance. See [IBM Analytics Engine List Applications](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### 3.1.3 Get Application Details

Retrieve detailed information about a specific Spark application.

**Method 1: Using the watsonx.data UI**

1. Navigate to the **Applications** tab in your Spark engine
2. Click on an application name
3. View detailed information:
   - Application state and progress
   - Execution timeline
   - Resource utilization
   - Logs and output
   - Configuration details

**Method 2: Using the API**

**watsonx.data - Get Application Details API:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/applications/${APPLICATION_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response:
```json
{
    "auto_termination_time": "2026-02-27T14:19:45.589Z",
    "end_time": "2026-01-28T14:20:02.333Z",
    "finish_time": "2026-01-28T14:20:02.333Z",
    "id": "f301c48b-a653-4b29-9e4a-239a6557fb0f",
    "spark_application_id": "app-20260128141945-0000",
    "spark_application_name": "PythonWordCount",
    "spark_ui": "",
    "spark_version": "4.0",
    "start_time": "2026-01-28T14:19:45.589Z",
    "state": "finished",
    "submission_time": "2026-01-28T14:19:20.347Z"
}
```

**Response Fields:**
- `id`: Application identifier
- `state`: Current state (accepted, running, finished, failed, stopped)
- `submission_time`: When the application was submitted
- `start_time`: When execution started
- `end_time`: When execution completed (if finished)
- `spark_application_id`: Spark's internal application ID
- `application_details`: Configuration and parameters
- `runtime`: Runtime information including Spark version

**Documentation:**
- [watsonx.data Get Application API](https://cloud.ibm.com/apidocs/watsonxdata#get-spark-engine-application)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine provides similar application status information. See [IBM Analytics Engine Get Application Status](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### 3.1.4 Stop/Delete Application

Stop a running application or delete application records.

**Method 1: Using the watsonx.data UI**

1. Navigate to the **Applications** tab
2. Select the application to stop
3. Click **Stop** or **Delete** from the actions menu
4. Confirm the operation

**Method 2: Using the API**

**watsonx.data - Delete Application API:**

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/applications/${APPLICATION_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

**Documentation:**
- [watsonx.data Delete Application API](https://cloud.ibm.com/apidocs/watsonxdata#delete-spark-engine-application)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine deletes all applications for an instance. watsonx.data deletes individual applications. See [IBM Analytics Engine Delete Application](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

### 3.2 Livy Batch Interface

watsonx.data Spark engines provide a Livy-compatible batch interface for submitting Spark applications. This interface offers backward compatibility with Apache Livy and IBM Analytics Engine Livy implementations, making migration easier for existing Livy-based workflows.

#### 3.2.1 Livy Interface Overview

The Livy batch interface in watsonx.data allows you to submit Spark applications using a simplified payload structure similar to Apache Livy. This is particularly useful for:

- **IBM Analytics Engine Migration**: Migrate existing IBM Analytics Engine Livy-based applications with minimal changes
- **Legacy Compatibility**: Support existing tools and workflows that use Livy APIs
- **Simplified Submission**: Use a more concise payload format for common use cases
- **Tool Integration**: Integrate with third-party tools that expect Livy-style APIs

**Key Differences from IBM Analytics Engine:**

| Aspect | IBM Analytics Engine Livy | watsonx.data Livy |
|--------|----------|-------------------|
| **Endpoint Pattern** | `/v3/analytics_engines/{instance_id}/livy/batches` | `/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches` |
| **Authentication** | Bearer token only | Bearer token + `AuthInstanceId` header |
| **Resource Model** | Instance-based (one Spark cluster) | Engine-based (multiple engines per instance) |
| **Scaling** | Limited autoscaling | Dynamic scaling with pause/resume |
| **API Version** | v3 | v3 |
| **Response Format** | Livy-compatible | Livy-compatible with extensions |

#### 3.2.2 Livy Batch Endpoint

**watsonx.data Livy Batch Endpoint:**

```
POST https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches
GET  https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches
GET  https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches/{batch_id}
DELETE https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches/{batch_id}
```

**IBM Analytics Engine Livy Batch Endpoint (for comparison):**

```
POST https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches
GET  https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches
GET  https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches/{batch_id}
DELETE https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches/{batch_id}
```

#### 3.2.3 Livy Payload Structure

**Minimal Livy Payload Example:**

```json
{
    "file": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
}
```

**Full Livy Payload Example:**

```json
{
    "file": "/opt/ibm/spark/examples/jars/spark-examples*.jar",
    "className": "org.apache.spark.examples.SparkPi",
    "driverMemory": "4G",
    "driverCores": 1,
    "executorMemory": "4G",
    "executorCores": 1,
    "numExecutors": 1,
    "name": "livySparkPi",
    "conf": {
        "spark.app.name": "JSFVT",
        "spark.eventLog.enabled": "false"
    },
    "args": [2000]
}
```

#### 3.2.4 Livy Payload Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | string | **Yes** | Path to the application file (JAR, Python, or R script). Can be local path or COS path (cos://bucket/path) |
| `className` | string | No | Main class for Java/Scala applications |
| `args` | array | No | Command-line arguments for the application |
| `name` | string | No | Application name (displayed in UI and logs) |
| `driverMemory` | string | No | Driver memory (e.g., "4G", "512M") |
| `driverCores` | integer | No | Number of driver cores |
| `executorMemory` | string | No | Executor memory (e.g., "4G", "512M") |
| `executorCores` | integer | No | Number of executor cores |
| `numExecutors` | integer | No | Number of executors |
| `conf` | object | No | Spark configuration properties (key-value pairs) |

#### 3.2.5 Submit Livy Batch Job

**watsonx.data - Submit Livy Batch:**

```bash
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "file": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
  }'
```

**Response (202 Accepted):**
```json
{
    "id": 0,
    "state": "starting",
    "appId": null,
    "appInfo": {
        "driverLogUrl": null,
        "sparkUiUrl": null
    },
    "log": []
}
```

**IBM Analytics Engine - Submit Livy Batch (for comparison):**

```bash
curl -X POST \
  "https://api.${IAE_REGION}.ae.cloud.ibm.com/v3/analytics_engines/${IAE_INSTANCE_ID}/livy/batches" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "file": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
  }'
```

#### 3.2.6 Get Livy Batch Status

**watsonx.data - Get Batch Status:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches/${BATCH_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

**Response (200 OK):**
```json
{
    "id": 0,
    "state": "success",
    "appId": "app-20260128141945-0000",
    "appInfo": {
        "driverLogUrl": "https://...",
        "sparkUiUrl": "https://..."
    },
    "log": [
        "Application finished successfully"
    ]
}
```

**Livy Batch States:**
- `starting`: Batch is being initialized
- `running`: Batch is currently executing
- `success`: Batch completed successfully
- `dead`: Batch failed or was killed
- `error`: Batch encountered an error

#### 3.2.7 List Livy Batches

**watsonx.data - List All Batches:**

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

**Response (200 OK):**
```json
{
    "from": 0,
    "total": 2,
    "sessions": [
        {
            "id": 0,
            "state": "success",
            "appId": "app-20260128141945-0000"
        },
        {
            "id": 1,
            "state": "running",
            "appId": "app-20260128142130-0001"
        }
    ]
}
```

#### 3.2.8 Delete Livy Batch

**watsonx.data - Delete Batch:**

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches/${BATCH_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

**Response: 204 No Content**

**Note:** After deletion, subsequent GET requests will return 404 Not Found.

#### 3.2.9 Using Livy Interface with Library Sets

The Livy interface supports custom library sets for managing Python packages and dependencies. This is particularly useful for applications that require specific Python libraries.

**Create Library Set with Livy Interface:**

```json
{
    "file": "/opt/ibm/customization-scripts/customize_instance_app.py",
    "args": ["{\"library_set\":{\"action\":\"add\",\"name\":\"my_pip_libs\",\"libraries\":{\"pip\":{\"python\":{\"packages\":[\"numpy\",\"pandas\"]}}}}}"]
}
```

**Use Library Set in Livy Application:**

```json
{
    "file": "cos://my-bucket.dev-cos/my_application.py",
    "args": ["/home/spark/shared/user-libs/my_pip_libs/python"],
    "conf": {
        "ae.spark.librarysets": "my_pip_libs",
        "spark.hadoop.fs.cos.dev-cos.endpoint": "https://s3.private.us-south.cloud-object-storage.appdomain.cloud",
        "spark.hadoop.fs.cos.dev-cos.access.key": "YOUR_ACCESS_KEY",
        "spark.hadoop.fs.cos.dev-cos.secret.key": "YOUR_SECRET_KEY"
    }
}
```

**Library Set Configuration Options:**

- **pip packages**: Install Python packages using pip
  ```json
  "libraries": {"pip": {"python": {"packages": ["numpy", "pandas", "scikit-learn"]}}}
  ```

- **conda packages**: Install Python packages using conda
  ```json
  "libraries": {"conda": {"python": {"packages": ["numpy", "scipy"]}}}
  ```

#### 3.2.10 Livy vs Standard API Comparison

| Feature | Livy Interface | Standard watsonx.data API |
|---------|---------------|---------------------------|
| **Payload Structure** | Flat, Livy-style | Nested `application_details` |
| **Resource Specification** | `driverMemory`, `executorMemory` | `conf` object with Spark properties |
| **Endpoint Pattern** | `/livy/batches` | `/applications` |
| **Response Format** | Livy-compatible (id, state, appId) | watsonx.data format (id, state, spark_application_id) |
| **Use Case** | Legacy compatibility, IBM Analytics Engine migration | Full control, native watsonx.data features |
| **Library Sets** | Supported via `conf` | Supported via `conf` |
| **Spark Version** | Inherited from engine | Can be specified explicitly |
| **Batch ID** | Sequential integer (0, 1, 2...) | UUID string |

**Example Comparison:**

*Livy Interface:*
```json
{
    "file": "/path/to/app.py",
    "driverMemory": "4G",
    "executorMemory": "4G",
    "numExecutors": 2,
    "args": ["arg1"]
}
```

*Standard API:*
```json
{
    "application_details": {
        "application": "/path/to/app.py",
        "spark_version": "4.0",
        "conf": {
            "spark.driver.memory": "4G",
            "spark.executor.memory": "4G",
            "spark.executor.instances": "2"
        },
        "arguments": ["arg1"]
    }
}
```

#### 3.2.11 Migration from IBM Analytics Engine Livy to watsonx.data Livy

**Step 1: Update Endpoint URLs**

Replace IBM Analytics Engine endpoint with watsonx.data endpoint:

```bash
# IBM Analytics Engine
OLD_URL="https://api.us-south.ae.cloud.ibm.com/v3/analytics_engines/${INSTANCE_ID}/livy/batches"

# watsonx.data
NEW_URL="https://us-south.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${ENGINE_ID}/livy/batches"
```

**Step 2: Add AuthInstanceId Header**

watsonx.data requires an additional authentication header:

```bash
# IBM Analytics Engine (old)
curl -X POST "${OLD_URL}" \
  -H "Authorization: Bearer ${TOKEN}"

# watsonx.data (new)
curl -X POST "${NEW_URL}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "AuthInstanceId: ${INSTANCE_CRN}"
```

**Step 3: Update Resource Identifiers**

- Replace `instance_id` with `engine_id`
- Obtain the watsonx.data instance CRN for the `AuthInstanceId` header

**Step 4: Test Payload Compatibility**

Most Livy payloads work without changes, but test thoroughly:

```bash
# Test with minimal payload first
curl -X POST "${NEW_URL}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "AuthInstanceId: ${INSTANCE_CRN}" \
  -H "Content-Type: application/json" \
  -d '{
    "file": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
  }'
```

#### 3.2.12 Livy Interface Best Practices

1. **Use for IBM Analytics Engine Migration**: The Livy interface is ideal for migrating existing IBM Analytics Engine Livy-based applications with minimal changes

2. **Validate Required Fields**: Always include the `file` parameter, which is mandatory for all Livy submissions

3. **Handle Batch IDs**: watsonx.data uses sequential integer IDs (0, 1, 2...) for Livy batches, similar to Apache Livy

4. **Monitor Batch States**: Poll the batch status endpoint to track application progress and handle failures

5. **Clean Up Completed Batches**: Delete completed batches to keep the batch list manageable

6. **Use Library Sets**: Leverage library sets for managing custom Python packages across multiple applications

7. **Consider Standard API**: For new applications, consider using the standard watsonx.data API for access to advanced features

#### 3.2.13 Common Livy Interface Errors

**Missing Required File Parameter:**
```json
{
    "className": "org.apache.spark.examples.SparkPi",
    "name": "test"
}
```
*Error Response (400 Bad Request):*
```json
{
    "error": "file parameter is required"
}
```

**Invalid File Path:**
```json
{
    "file": "/opt/ibm/spark/examples/src/main/python/nofile.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
}
```
*Batch State: `dead`*
*Error: Application file not found*

**Missing AuthInstanceId Header:**
```bash
curl -X POST "${URL}" \
  -H "Authorization: Bearer ${TOKEN}"
  # Missing: -H "AuthInstanceId: ${INSTANCE_CRN}"
```
*Error Response (401 Unauthorized):*
```json
{
    "error": "AuthInstanceId header is required"
}
```

**Documentation:**
- [watsonx.data Spark Application Submission](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-application)
- [IBM Analytics Engine Livy API Reference](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-livy-api)

> **Migration Note**: The Livy interface in watsonx.data provides backward compatibility with IBM Analytics Engine and Apache Livy, making it easier to migrate existing workflows. However, for new applications or to leverage advanced watsonx.data features, consider using the standard watsonx.data API format described in section 3.1.


## 4. Storage and Catalog Management

watsonx.data provides integrated storage and catalog management, simplifying data access and metadata management compared to IBM Analytics Engine's external configuration approach.

### 4.1 Storage Configuration

watsonx.data uses integrated storage with automatic configuration through the engine setup.

**watsonx.data Storage Configuration:**

watsonx.data uses integrated storage with automatic configuration:

```bash
# Storage configured in engine configuration
{
  "configuration": {
    "default_config": {
      "spark.hadoop.fs.s3a.bucket.mybucket.endpoint": "s3.us-south.cloud-object-storage.appdomain.cloud",
      "spark.hadoop.fs.s3a.bucket.mybucket.aws.credentials.provider": "com.ibm.iae.s3.credentialprovider.WatsonxCredentialsProvider"
    },
    "engine_home": {
      "path": "spark/logs",
      "storage_name": "mybucket"
    }
  }
}
```

**Access in Spark:**

```python
# Python example - uses integrated catalog
spark.sql("SELECT * FROM iceberg_data.schema.table")
```

**Documentation:**
- [watsonx.data Storage Overview](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_overview)
- [watsonx.data Storage Configuration](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_bucket)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine requires manual COS configuration during instance creation. See [IBM Analytics Engine Storage Configuration](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-provisioning-serverless&q=cos&tags=AnalyticsEngine&offset=10#rest-api-provisioning) for comparison.

### 4.2 Catalog Management (Optional)

watsonx.data provides integrated catalog management with support for multiple catalog types (Iceberg, Hive, etc.).watsonx.data provides integrated catalog management:

**Associate Catalog with Engine:**

```bash
# Done during engine creation or update
{
  "associated_catalogs": ["iceberg_data", "hive_data"]
}
```

**Documentation:**
- [watsonx.data Catalog Management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_bucket)
- [watsonx.data Catalog API](https://cloud.ibm.com/apidocs/watsonxdata#list-catalogs)

> **IBM Analytics Engine Comparison:** IBM Analytics Engine requires external Hive metastore configuration. See [IBM Analytics Engine Metastore Configuration](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-working-with-hive) for comparison.

### 4.3 Spark History Server

The Spark History Server provides access to logs and metrics for completed Spark applications.

**Start History Server:**

```bash
# Start history server
curl -X POST \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/history_server" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Content-Type: application/json"
```

Response:
```json
{
  "message_code": "success",
  "message": "history server started"
}
```

**Stop history server:**

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/history_server" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

**Documentation:**
- [watsonx.data History Server API](https://cloud.ibm.com/apidocs/watsonxdata#start-spark-engine-history-server)

> **IBM Analytics Engine Comparison:** See [IBM Analytics Engine History Server](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-history-serverless) for comparison.

---

## 5. API Comparison Summary

This comprehensive section maps all IBM Analytics Engine APIs to their watsonx.data equivalents, organized by functionality. Use this as a quick reference guide for migration planning.

### 5.1 API Endpoint Mapping

#### Engine Management APIs

Core APIs for creating, managing, and configuring Spark engines:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|--------------|------------------------|--------|----------|
| `POST /v3/analytics_engines` | `POST /lakehouse/api/v3/spark_engines` | Replaced | Create Engine |
| `GET /v3/analytics_engines/{instance_id}` | `GET /lakehouse/api/v3/spark_engines/{id}` | Replaced | Get Engine |
| `GET /v3/analytics_engines` | `GET /lakehouse/api/v3/spark_engines` | Replaced | List Engines |
| `PATCH /v3/analytics_engines/{instance_id}` | `PATCH /lakehouse/api/v3/spark_engines/{id}` | Replaced | Update Engine |
| `DELETE /v3/analytics_engines/{instance_id}` | `DELETE /lakehouse/api/v3/spark_engines/{id}` | Replaced | Delete Engine |

#### Engine Lifecycle APIs

New watsonx.data capabilities for engine lifecycle management:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|--------------|------------------------|--------|----------|
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/pause` | New Feature | Pause Engine |
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/resume` | New Feature | Resume Engine |
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/scale` | New Feature | Scale Engine |

#### Application Management APIs

APIs for submitting and managing Spark applications:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|--------------|------------------------|--------|----------|
| `POST /v3/analytics_engines/{id}/spark_applications` | `POST /lakehouse/api/v3/spark_engines/{id}/applications` | Replaced | Submit Application |
| `GET /v3/analytics_engines/{id}/spark_applications` | `GET /lakehouse/api/v3/spark_engines/{id}/applications` | Replaced | List Applications |
| `GET /v3/analytics_engines/{id}/spark_applications/{app_id}` | `GET /lakehouse/api/v3/spark_engines/{id}/applications/{app_id}` | Replaced | Get Application |
| `DELETE /v3/analytics_engines/{id}/spark_applications/{app_id}` | `DELETE /lakehouse/api/v3/spark_engines/{id}/applications/{app_id}` | Replaced | Delete Application |

#### Storage and History Server APIs

APIs for storage configuration and Spark History Server management:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|--------------|------------------------|--------|----------|
| `POST /v3/analytics_engines/{id}/history_server` | `POST /lakehouse/api/v3/spark_engines/{id}/history_server` | Replaced | Start History Server |
| `DELETE /v3/analytics_engines/{id}/history_server` | `DELETE /lakehouse/api/v3/spark_engines/{id}/history_server` | Replaced | Stop History Server |


**Key Observations:**

- **Base Path Change**: IBM Analytics Engine uses `/v3/analytics_engines` while watsonx.data uses `/lakehouse/api/v3/spark_engines`
- **Terminology**: IBM Analytics Engine "instances" are now watsonx.data "engines"
- **New Features**: watsonx.data adds pause/resume/scale capabilities not available in IBM Analytics Engine
- **Interactive Sessions**: Kernel Gateway APIs are not supported; use watsonx.ai Notebooks or VSCode extension instead
- **Template System**: Replaced with direct configuration in watsonx.data
- **Project Management**: Not available; use engine tags for organization

---

## 6. IBM Analytics Engine Interactive Sessions Reference (Kernel)

> **For IBM Analytics Engine Customers:** This section provides reference information about IBM Analytics Engine's Kernel Gateway APIs for interactive Spark sessions. watsonx.data uses a different approach - see Section 3 for Spark Applications API.

### 6.1 IBM Analytics Engine Interactive Session (Kernel)

IBM Analytics Engine provides Jupyter Kernel Gateway APIs for managing interactive Spark sessions. These APIs are specific to IBM Analytics Engine and do not have direct equivalents in watsonx.data.

#### 6.1.1 Option 1: watsonx.ai Jupyter Notebooks (Recommended)

[Use watsonx.ai for notebook capabilities with watsonx.data integration](https://www.ibm.com/docs/en/watsonxdata/standard/2.3.x?topic=spark-working-watsonxai-jupyter-notebook)

#### 6.1.2 Option 2: VSCode Extension for watsonx.data

Use the watsonx.data VSCode extension for local development with Jupyter notebooks:

1. **Install the Extension:**
   - Open VSCode
   - Go to Extensions marketplace
   - Search for "watsonx.data" or visit: [VSCode Marketplace - watsonx.data](https://marketplace.visualstudio.com/items?itemName=IBM.watsonx-data)
   - Click **Install**

2. **Create and Run Jupyter Notebooks:**
   - Create a new `.ipynb` file in VSCode
   - Configure connection to your watsonx.data Spark engine
   - Write Spark code in notebook cells
   - Execute cells interactively against watsonx.data

3. **Features:**
   - Local development environment
   - Full VSCode IDE capabilities
   - Direct connection to watsonx.data Spark engines
   - IntelliSense and code completion
   - Integrated debugging

**watsonx.data Extension URL:** https://marketplace.visualstudio.com/items?itemName=IBM.watsonx-data
**Reference:** See [Section 6.1](#61-ibm-analytics-engine-kernel-management) for IBM Analytics Engine Kernel documentation



**Complete IBM Analytics Engine Kernel Documentation:**
- [IBM Analytics Engine Kernel Gateway Documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-kernel-gateway)
- [IBM Analytics Engine Kernel API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#list-kernel-specs)


### 6.2 Basic Differences in Kernel APIs

The kernel APIs between IBM Analytics Engine and watsonx.data have significant differences in their structure and capabilities:

#### 6.2.1 Kernel Creation Payload Structure

**IBM Analytics Engine Kernel Payload (Template-based):**
```json
{
  "name": "python310",
  "user_id": "intg-user",
  "engine": {
    "type": "spark",
    "template_id": "@TEMPLATE@"
  },
  "kernel_size": {
    "cpu": 2,
    "memory": "8g"
  },
  "engine": {
    "type": "spark",
    "template_id": "@TEMPLATE@",
    "size": {
      "num_workers": "2",
      "worker_size": {
        "cpu": 1,
        "memory": "4g"
      },
      "master_size": {
        "cpu": 1,
        "memory": "1g"
      }
    },
    "conf": {
      "spark.executor.memory": "3g",
      "spark.executor.instances": "2"
    },
    "env_variables": {
      "PROJECT_ID": "my_project"
    }
  }
}
```

**watsonx.data Serverless Kernel Payload (Simplified):**
```json
{
  "name": "python310",
  "conf": {
    "spark.executor.cores": 1,
    "spark.executor.memory": "4G",
    "spark.driver.cores": 2,
    "spark.driver.memory": "8G"
  },
  "env": {
    "PROJECT_ID": "my_project",
    "PROJECT1_ID": "my_project1"
  }
}
```

#### 6.2.2 Key Differences

| Feature | IBM Analytics Engine | watsonx.data Serverless |
|---------|-----|------------------------|
| **Template ID** | Required (`template_id`) | Not required (serverless auto-scaling) |
| **User ID** | Required (`user_id`) | Not required |
| **Engine Type** | Explicit (`engine.type: "spark"`) | Implicit (serverless) |
| **Resource Specification** | Hierarchical (`kernel_size`, `engine.size`, `worker_size`, `master_size`) | Direct Spark configs (`spark.driver.cores`, `spark.executor.cores`) |
| **Worker Count** | Explicit (`num_workers`) | Auto-scaled or via `spark.executor.instances` |
| **Environment Variables** | `engine.env_variables` | `env` (top-level) |
| **Spark Configurations** | `engine.conf` | `conf` (top-level) |

#### 6.2.3 Supported Kernel Types

**IBM Analytics Engine Kernels:**
- `scala` - Scala kernel with Spark
- `python310` - Python 3.10 kernel
- `python311` - Python 3.11 kernel
- `r42` - R 4.2 kernel
- `r43` - R 4.3 kernel

**watsonx.data Serverless Kernels:**
- `python310` - Python 3.10 kernel (primary)
- `python311` - Python 3.11 kernel
- R kernels (limited support)
- Scala kernels (check current documentation)

#### 6.2.4 API Endpoints Comparison

**Common Endpoints (Both Platforms):**
- `GET /api/kernelspecs` - List available kernel specifications
- `POST /api/kernels` - Create a new kernel
- `GET /api/kernels/{kernel_id}` - Get kernel details
- `DELETE /api/kernels/{kernel_id}` - Delete/stop a kernel
- `POST /api/kernels/{kernel_id}/restart` - Restart a kernel
- `POST /api/kernels/{kernel_id}/interrupt` - Interrupt kernel execution

**Key Behavioral Differences:**
1. **Authentication:** IBM Analytics Engine uses template-based authentication with user_id; watsonx.data uses IAM token-based authentication
2. **Resource Management:** IBM Analytics Engine requires explicit resource allocation; watsonx.data uses serverless auto-scaling
3. **Configuration Precedence:** watsonx.data supports instance-level immutable and default configurations that can be overridden at kernel level

#### 6.2.5 Migration Considerations

When migrating from IBM Analytics Engine kernels to watsonx.data:

1. **Remove Template References:** watsonx.data doesn't use template IDs
2. **Simplify Resource Specs:** Use direct Spark configuration properties instead of hierarchical size specifications
3. **Update Environment Variables:** Move from `engine.env_variables` to top-level `env`
4. **Adjust Spark Configs:** Move from `engine.conf` to top-level `conf`
5. **Remove User ID:** Not required in watsonx.data serverless
6. **Test Auto-scaling:** Verify that serverless auto-scaling meets your workload requirements

**Example Migration:**

```python
# IBM Analytics Engine Kernel Creation
iae_payload = {
    "name": "python310",
    "user_id": "intg-user",
    "engine": {
        "type": "spark",
        "template_id": "spark-3.3-template",
        "size": {"num_workers": "2"}
    }
}

# watsonx.data Equivalent
wxd_payload = {
    "name": "python310",
    "conf": {
        "spark.executor.cores": 1,
        "spark.executor.memory": "4G"
    }
}
```


## 7. Deprecated and Unsupported IBM Analytics Engine APIs

This section lists IBM Analytics Engine APIs that are no longer available or have been replaced in watsonx.data, along with their alternatives.

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|--------------|------------------------|--------|----------|
| `POST /v3/analytics_engines/{id}/jkg/api/kernels` | N/A - Use Applications API or Notebooks | Not Available | Interactive Sessions |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels` | N/A - Use Applications API | Not Available | List Kernels |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | N/A - Use Applications API | Not Available | Get Kernel |
| `DELETE /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | N/A - Use Applications API | Not Available | Delete Kernel |
| `GET /v3/analytics_engines/{id}/spark/templates` | Use direct configuration in engine | Deprecated | Template Config |
| `GET /v3/analytics_engines/project/{project_id}` | List engines and filter by tags | Not Available | Project Management |

### 7.1 Kernel Gateway APIs (No Direct Equivalent)

**Important:** IBM Analytics Engine's Jupyter Kernel Gateway APIs for interactive sessions are **not available** in watsonx.data. The Kernel Gateway API endpoints cannot be used with watsonx.data Spark engines.

| IBM Analytics Engine API | Status | watsonx.data Alternative |
|---------|--------|--------------------------|
| `POST /v3/analytics_engines/{id}/jkg/api/kernels` | Not Available | Use Spark Applications API (Section 3.1.1) |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels` | Not Available | List applications via Applications API |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | Not Available | Get application details |
| `DELETE /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | Not Available | Delete application |
| `POST /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}/interrupt` | Not Available | Stop application |
| `POST /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}/restart` | Not Available | Submit new application |
| `GET /v3/analytics_engines/{id}/jkg/api/kernelspecs` | Not Available | N/A - Use Spark Applications |

**Migration Path for Interactive Development:**

Since Kernel Gateway APIs are not supported in watsonx.data, use these alternatives for interactive Spark development:

### 7.2 Project-Based Instance Management (Not Available)

IBM Analytics Engine's project-specific instance APIs are not available in watsonx.data.

| IBM Analytics Engine API | Status | watsonx.data Alternative |
|---------|--------|--------------------------|
| `GET /v3/analytics_engines/project/{project_id}` | Not Available | List all engines and filter by tags/metadata |
| Project-based instance grouping | Not Available | Use engine tags for organization |

**Migration Path:**
- Use engine tags to organize engines by project or team
- Filter engines programmatically based on tags or naming conventions

### 7.3 HDFS-Based Storage APIs (Deprecated)

HDFS filesystem operations are not supported in watsonx.data.

| IBM Analytics Engine Feature | Status | watsonx.data Alternative |
|-------------|--------|--------------------------|
| HDFS path references (`hdfs://`) | Deprecated | Use S3-compatible paths (`s3://` or `s3a://`) |
| HDFS configuration properties | Deprecated | Use S3 configuration properties |
| Direct HDFS operations | Deprecated | Use object storage operations |

**Migration Path:**
```bash
# IBM Analytics Engine HDFS Approach (Deprecated)
hdfs://namenode:8020/user/data/file.parquet

# watsonx.data Object Storage
s3://bucket-name/user/data/file.parquet
```

## 8. Additional Resources

### Documentation Links

- **IBM Cloud IAM:** https://cloud.ibm.com/docs/account?topic=account-iamoverview
- **IBM Analytics Engine Documentation:** https://cloud.ibm.com/docs/AnalyticsEngine
- **IBM Analytics Engine API Reference:** https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3
- **watsonx.data Documentation:** https://cloud.ibm.com/docs/watsonxdata
- **watsonx.data API Reference:** https://cloud.ibm.com/apidocs/watsonxdata
- **Spark Configuration:** https://spark.apache.org/docs/latest/configuration.html
