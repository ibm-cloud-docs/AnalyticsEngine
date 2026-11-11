# watsonx.data Spark engine API guide

The watsonx.data Spark engine API documentation is designed to help you understand Spark capabilities on the watsonx.data platform and migrate workloads from IBM Analytics Engine.

The topic includes comparison tables and migration notes to help you transition smoothly. For complete IBM Analytics Engine API documentation, see the [IBM Analytics Engine API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3) and [IBM Analytics Engine documentation](https://cloud.ibm.com/docs/AnalyticsEngine).

Primary documentation:
- [watsonx.data API reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [watsonx.data documentation](https://www.ibm.com/docs/en/watsonxdata/saas?topic=overview)

The topic includes the following sections:

- [Authentication prerequisites](#authentication-prerequisites)
- [Spark engine management APIs](#spark-engine-management-apis)
- [Spark application management APIs](#spark-application-management-apis)
- [Storage and catalog management](#storage-and-catalog-management)
- [API comparison summary](#api-comparison-summary)
- [IBM Analytics Engine interactive sessions reference (kernel)](#ibm-analytics-engine-interactive-sessions-reference-kernel)
- [Deprecated and unsupported IBM Analytics Engine APIs](#deprecated-and-unsupported-ibm-analytics-engine-apis)

---

## Authentication prerequisites

watsonx.data uses IBM Cloud IAM for authentication with an extra instance identifier requirement. The following section covers the authentication setup for watsonx.data Spark engine APIs.

### watsonx.data authentication overview

| Aspect | watsonx.data Spark engine | IBM Analytics Engine reference |
|---|---|---|
| Base URL | `https://{region}.lakehouse.cloud.ibm.com` | `https://api.{region}.ae.cloud.ibm.com` |
| API path | `/lakehouse/api/v3/spark_engines/{engine_id}` | `/v3/analytics_engines/{instance_id}` |
| Resource naming | "engine" terminology | "instance" terminology |
| Instance identifier | In URL path + `AuthInstanceId` header | In URL path only |

When you migrate from IBM Analytics Engine to watsonx.data, update your authentication workflow to pass the AuthInstanceId header and instance CRN along with the IAM Bearer token. See [IBM Analytics Engine authentication docs](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token-serverless).
{: important}

### Getting an IAM access token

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
For more information, see:
- [IBM Cloud IAM Authentication](https://cloud.ibm.com/docs/account?topic=account-iamoverview)
- [IBM Analytics Engine Authentication](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token-serverless)
- [watsonx.data Authentication](https://cloud.ibm.com/apidocs/watsonxdata#authentication)

### watsonx.data authentication headers

watsonx.data requires two authentication headers for all API requests:

| Header | Value | Purpose | Where to find |
|---|---|---|---|
| Authorization | `Bearer <IAM_ACCESS_TOKEN>` | IAM authentication token | `access_token` attribute found in IAM API response |
| AuthInstanceId | `<INSTANCE_CRN>` | watsonx.data instance identifier | IBM Cloud console under instance details |

IBM Analytics Engine comparison: IBM Analytics Engine requires only the `Authorization` header. For more information, see [IBM Analytics Engine API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#authentication).


### watsonx.data authentication example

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

Regional endpoints (examples):

| Region | Endpoint |
|---|---|
| US South | `https://us-south.lakehouse.cloud.ibm.com/lakehouse/api/v3` |
| US East | `https://us-east.lakehouse.cloud.ibm.com/lakehouse/api/v3` |
| EU Germany | `https://eu-de.lakehouse.cloud.ibm.com/lakehouse/api/v3` |

Important notes:
- Always use the region where your watsonx.data instance is deployed
- The `AuthInstanceId` must be the full CRN of your watsonx.data instance


Documentation:
- [watsonx.data API Reference](https://cloud.ibm.com/apidocs/watsonxdata)
- [watsonx.data Regions and Endpoints](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_wxd#reg_cld)

For IBM Analytics Engine customers:
- IBM Analytics Engine authentication example: [IBM Analytics Engine API Reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#authentication)

---

## Spark engine management APIs

The following section covers the core APIs for managing Spark engines in watsonx.data, including creation, configuration, lifecycle operations, and monitoring.

Key differences from IBM Analytics Engine:
- watsonx.data uses `/lakehouse/api/v3` base path vs IBM Analytics Engine's `/v3/analytics_engines`.
- watsonx.data requires `AuthInstanceId` header for all requests.
- watsonx.data uses "engine" terminology vs IBM Analytics Engine's "instance" terminology.
- IBM Analytics Engine template-based configuration is replaced with direct configuration in watsonx.data.
- watsonx.data provides more lifecycle operations (pause, resume, and scale).

### Engine management

#### Create Spark engine

The watsonx.data Spark engine can be created through both the UI and API. You can provision a new Spark engine with customizable configuration, catalog associations, and resource allocation.

Method 1: Using the watsonx.data console

1. Access watsonx.data instance in IBM Cloud
2. Go to **Infrastructure Manager** > **Engines**
3. Click **Create engine** > **Spark**
4. Configure the engine:
   - Display name: Enter a unique name
   - Description: Optional description
   - Spark version: Select version (for example, 4.0, 3.5)
   - Associated catalogs: Select catalogs to connect
   - Storage: Configure engine home storage
   - Resource allocation: Set node type and count
5. Click **Create** to provision the engine

Method 2: Using the API

watsonx.data - Create Spark Engine API:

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

Key parameters:
- `display_name` (required): Human-readable name for the engine
- `origin` (required): Set to "native" for watsonx.data managed engines
- `type` (required): Set to "spark" for Spark engines
- `description` (optional): Engine description (max 50 characters)
- `associated_catalogs` (optional): Array of catalog names to associate
- `tags` (optional): Array of tags for organization and filtering
- `configuration.default_version` (optional): Spark version (for example, "4.0", "3.5")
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

Documentation:
- [watsonx.data Create Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine)


> IBM Analytics Engine comparison: See [IBM Analytics Engine Create Instance](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-provisioning-serverless) for comparison.

#### Get Spark engine details

Retrieve detailed information about a specific Spark engine through the UI or API.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click the engine name to view details
3. View the following information related to the engine:
   - Status and health
   - Configuration settings
   - Associated catalogs
   - Resource utilization
   - Recent applications

Method 2: Using the API

watsonx.data - Get Spark Engine API:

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

Response fields:
- `id`: Unique engine identifier
- `display_name`: Human-readable engine name
- `status`: Current engine state
- `type`: Engine type (spark)
- `origin`: Engine origin (native, external)
- `actions`: Available actions for the current user
- `associated_catalogs`: Connected catalog names
- `configuration`: Engine configuration details
- `created_at`: Creation timestamp
- `created_by`: Creator user identifier

Documentation:
- [watsonx.data Get Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#get-spark-engine)

> IBM Analytics Engine comparison: IBM Analytics Engine returns instance details with project association. See [IBM Analytics Engine Get Instance](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-instance-details) for comparison.

#### List Spark engines

View all Spark engines in your watsonx.data instance through the UI or retrieve them programmatically uisng the API.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. View the list of all engines with:
   - Engine name and type
   - Status
   - Associated catalogs
   - Actions menu for management

Method 2: Using the API

watsonx.data - List All Spark Engines API:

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

Query parameters:
- Filter by status, type, or other attributes as needed
- Results include summary information for each engine

Documentation:
- [watsonx.data List Spark Engines API](https://cloud.ibm.com/apidocs/watsonxdata#list-spark-engines)

> IBM Analytics Engine comparison: IBM Analytics Engine lists instances by project. See [IBM Analytics Engine List Instances](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-instance-details) for comparison.

#### Update engine configuration

Update Spark engine configuration through the UI or API to modify settings, resource limits, and associated catalogs.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click the engine name
3. Click **Edit**
4. Update the required settings:
   - Display name and description
   - Associated catalogs
   - Resource limits
   - Spark configuration properties
   - Manage associated catalogs
5. Click **Save** to apply changes

Method 2: Using the API

watsonx.data - Update Spark Engine API:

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

Documentation:
- [watsonx.data Update Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#update-spark-engine)

> IBM Analytics Engine comparison: See [Managing serverless instances by using the IBM Cloud console](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-manage-serverless-console) for comparison.

#### Delete Spark engine

Delete a Spark engine through the UI or API. This operation is irreversible.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Click the engine name or select it from the list
3. Click **Delete** or select **Delete** from the actions menu
4. Confirm the deletion when prompted
5. The engine is removed from the instance

Method 2: Using the API

watsonx.data - Delete Spark Engine API:

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

Documentation:
- [watsonx.data Delete Spark Engine API](https://cloud.ibm.com/apidocs/watsonxdata#delete-spark-engine)

> IBM Analytics Engine comparison: IBM Analytics Engine deletes entire instances. See [Managing serverless instances by using the IBM Cloud console](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-manage-serverless-console) for comparison on how to delete an instance by using IBM Cloud Resource List.


### Engine lifecycle management

watsonx.data provides advanced lifecycle management capabilities for Spark engines, including pause, resume, and scaling operations.

#### Pause engine (SaaS only)

Pause a running Spark engine to save costs and to retain the configuration.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the running engine
3. Click **Pause** from the actions menu
4. Confirm the pause operation
5. Engine status changes to "paused"

Method 2: Using the API

watsonx.data - Pause Engine API:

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

Documentation:
- [watsonx.data Pause Engine API](https://cloud.ibm.com/apidocs/watsonxdata#pause-spark-engine)

> Note: IBM Analytics Engine does not have an equivalent pause or resume capability.

#### Resume engine

Resume a paused Spark engine to restore it to a running state.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the paused engine
3. Click **Resume** from the actions menu
4. The engine restarts and returns to running state

Method 2: Using the API

watsonx.data - Resume Engine API:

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

Documentation:
- [watsonx.data Resume Engine API](https://cloud.ibm.com/apidocs/watsonxdata#resume-spark-engine)

#### Scale engine

Dynamically scale the number of nodes in a Spark engine.

Method 1: Using the watsonx.data console

1. Navigate to **Infrastructure Manager** > **Engines**
2. Select the engine to scale
3. Click **Scale** from the actions menu
4. Specify the target number of nodes
5. Click **Apply** to initiate scaling

Method 2: Using the API

watsonx.data - Scale Engine API:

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


Documentation:
- [watsonx.data Scale Engine API](https://cloud.ibm.com/apidocs/watsonxdata#scale-spark-engine)

> Note: Scaling is available only in SaaS deployments. IBM Analytics Engine uses template-based sizing instead.

---

## Spark application management APIs

The following section covers the complete lifecycle of Spark applications in watsonx.data, including submission, monitoring, and management.

### Application management

#### Submit Spark application

Submit Spark applications (batch jobs or interactive sessions) to a watsonx.data Spark engine.

Method 1: Using the watsonx.data console

1. Navigate to **Query workspace** or **Infrastructure Manager** > **Engines**
2. Select your Spark engine
3. Click **Submit application** or **Run Spark job**
4. Configure the application:
   - Application file: Upload or specify a path to a JAR/Python file
   - Main class: For Java/Scala applications
   - Arguments: Application arguments
   - Spark configuration: Override default settings
5. Click **Submit** to run the application

Method 2: Using the watsonx.data VS Code extension

The watsonx.data VS Code extension provides an integrated development experience for submitting and managing Spark applications directly from your IDE. For detailed instructions on installing and by using the extension, refer to the [watsonx.data VS Code extension documentation](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-ide_integration).

Method 3: Using the API

watsonx.data - Submit Application API:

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


Documentation:
- [watsonx.data Submit Application API](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-application)
- [Managing custom configurations and environment variables](https://www.ibm.com/docs/en/watsonxdata/standard/2.3.x?topic=spark-managing-custom-configurations-environment-variables)

> IBM Analytics Engine comparison: IBM Analytics Engine uses template-based engine configuration. See [IBM Analytics Engine Submit Application](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### List applications

List all Spark applications for a specific engine with optional filtering.

Method 1: Using the watsonx.data console

1. Navigate to **Query workspace** or **Infrastructure Manager** > **Engines**
2. Select your Spark engine
3. View the **Applications** tab
4. See list of applications with:
   - Application name and ID
   - Current state
   - Submission and execution times
   - Resource usage

Method 2: Using the API

watsonx.data - List Applications API:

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

Query parameters:
- `state`: Filter by application state (accepted, running, finished, failed, stopped)
- `start_time_from`: Filter by start time (ISO 8601 format)
- `start_time_to`: Filter by end time (ISO 8601 format)
- `limit`: Maximum number of results (default: 100)

Documentation:
- [watsonx.data List Applications API](https://cloud.ibm.com/apidocs/watsonxdata#list-spark-engine-applications)

> IBM Analytics Engine comparison: IBM Analytics Engine lists all applications for an instance. See [IBM Analytics Engine List Applications](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### Get application details

Retrieve detailed information about a specific Spark application.

Method 1: Using the watsonx.data console

1. Navigate to the **Applications** tab in your Spark engine
2. Click an application name
3. View detailed information:
   - Application state and progress
   - Execution timeline
   - Resource utilization
   - Logs and output
   - Configuration details

Method 2: Using the API

watsonx.data - Get Application Details API:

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

Response fields:
- `id`: Application identifier
- `state`: Current state (accepted, running, finished, failed, stopped)
- `submission_time`: When the application was submitted
- `start_time`: When execution started
- `end_time`: When execution is completed (if finished)
- `spark_application_id`: Spark's internal application ID
- `application_details`: Configuration and parameters
- `runtime`: Runtime information, including Spark version

Documentation:
- [watsonx.data Get Application API](https://cloud.ibm.com/apidocs/watsonxdata#get-spark-engine-application)

> IBM Analytics Engine comparison: IBM Analytics Engine provides similar application status information. See [IBM Analytics Engine Get Application Status](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

#### Stop or delete the application

Stop a running application or delete application records.

Method 1: Using the watsonx.data console

1. Navigate to the **Applications** tab
2. Select the application to stop
3. Click **Stop** or **Delete** from the actions menu
4. Confirm the operation

Method 2: Using the API

watsonx.data - Delete Application API:

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/applications/${APPLICATION_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

Documentation:
- [watsonx.data Delete Application API](https://cloud.ibm.com/apidocs/watsonxdata#delete-spark-engine-application)

> IBM Analytics Engine comparison: IBM Analytics Engine deletes all applications for an instance. watsonx.data deletes individual applications. See [IBM Analytics Engine Delete Application](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-app-rest-api) for comparison.

### Livy batch interface

watsonx.data Spark engines provide a Livy-compatible batch interface for submitting Spark applications. The interface offers compatibility with an earlier version with Apache Livy and IBM Analytics Engine Livy implementations, making migration easier for existing Livy-based workflows.

#### Livy interface overview

The Livy batch interface in watsonx.data allows you to submit Spark applications by using a simplified payload structure similar to Apache Livy. This is useful for:

- IBM Analytics Engine migration: Migrate existing IBM Analytics Engine Livy-based applications with minimal changes
- Legacy compatibility: Support existing tools and workflows that use Livy APIs
- Simplified submission: Use a more concise payload format for common use cases
- Tool integration: Integrate with third-party tools that expect Livy-style APIs

Key differences from IBM Analytics Engine:

| Aspect | IBM Analytics Engine Livy | watsonx.data Livy |
|---|---|---|
| Endpoint pattern | `/v3/analytics_engines/{instance_id}/livy/batches` | `/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches` |
| Authentication | Bearer token only | Bearer token + `AuthInstanceId` header |
| Resource model | Instance-based (one Spark cluster) | Engine-based (multiple engines per instance) |
| Scaling | Limited autoscaling | Dynamic scaling with pause or resume |
| API version | v3 | v3 |
| Response format | Livy-compatible | Livy-compatible with extensions |

#### Livy batch endpoint

watsonx.data Livy batch endpoint:

```
POST https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches
GET  https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches
GET  https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches/{batch_id}
DELETE https://{region}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/{engine_id}/livy/batches/{batch_id}
```

IBM Analytics Engine Livy batch endpoint (for comparison):

```
POST https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches
GET  https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches
GET  https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches/{batch_id}
DELETE https://api.{region}.ae.cloud.ibm.com/v3/analytics_engines/{instance_id}/livy/batches/{batch_id}
```

#### Livy payload structure

Minimal Livy payload example:

```json
{
    "file": "/opt/ibm/spark/examples/src/main/python/wordcount.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
}
```

Full Livy payload example:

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

#### Livy payload parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `file` | string | Yes | Path to the application file (JAR, Python, or R script). Can be local path or Cloud Object Storage path (cos://bucket/path) |
| `className` | string | No | Main class for Java/Scala applications |
| `args` | array | No | Command-line arguments for the application |
| `name` | string | No | Application name (displayed in UI and logs) |
| `driverMemory` | string | No | Driver memory (for example, "4G", "512 M") |
| `driverCores` | integer | No | Number of driver cores |
| `executorMemory` | string | No | Executor memory (for example, "4G", "512 M") |
| `executorCores` | integer | No | Number of executor cores |
| `numExecutors` | integer | No | Number of executors |
| `conf` | object | No | Spark configuration properties (key-value pairs) |

#### Submit Livy batch job

watsonx.data - Submit Livy batch:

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

Response (202 Accepted):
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

IBM Analytics Engine - Submit Livy batch (for comparison):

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

#### Get Livy batch status

watsonx.data - Get batch status:

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches/${BATCH_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

Response (200 OK):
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

Livy batch states:
- `starting`: Batch is being initialized
- `running`: The batch is running
- `success`: Batch completed successfully
- `dead`: Batch failed or was terminated
- `error`: Batch encountered an error

#### List Livy batches

watsonx.data - List all batches:

```bash
curl -X GET \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

Response (200 OK):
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

#### Delete Livy batch

watsonx.data - Delete batch:

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/livy/batches/${BATCH_ID}" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}"
```

Response: 204 No Content

Note: After deletion, subsequent GET requests will return 404 Not Found.

#### Using Livy interface with library sets

The Livy interface supports custom library sets for managing Python packages and dependencies. It is useful for applications that require specific Python libraries.

Create library set with Livy interface:

```json
{
    "file": "/opt/ibm/customization-scripts/customize_instance_app.py",
    "args": ["{\"library_set\":{\"action\":\"add\",\"name\":\"my_pip_libs\",\"libraries\":{\"pip\":{\"python\":{\"packages\":[\"numpy\",\"pandas\"]}}}}}"]
}
```

Use library set in the Livy application:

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

Library set configuration options:

- pip packages: Install Python packages by using pip
  ```json
  "libraries": {"pip": {"python": {"packages": ["numpy", "pandas", "scikit-learn"]}}}
  ```

- conda packages: Install Python packages by using conda
  ```json
  "libraries": {"conda": {"python": {"packages": ["numpy", "scipy"]}}}
  ```

#### Livy vs standard API comparison

| Feature | Livy Interface | Standard watsonx.data API |
|---|---|---|
| Payload Structure | Flat, Livy-style | Nested `application_details` |
| Resource Specification | `driverMemory`, `executorMemory` | `conf` object with Spark properties |
| Endpoint Pattern | `/livy/batches` | `/applications` |
| Response Format | Livy-compatible (ID, state, appId) | watsonx.data format (ID, state, spark_application_id) |
| Use Case | Legacy compatibility, IBM Analytics Engine migration | Full control, native watsonx.data features |
| Library Sets | Supported by using `conf` | Supported by using `conf` |
| Spark Version | Inherited from engine |  Specify explicitly |
| Batch ID | Sequential integer (0, 1, 2...) | UUID string |

Example comparison:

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

#### Migration from IBM Analytics Engine Livy to watsonx.data Livy

Step 1: Update endpoint URLs

Replace IBM Analytics Engine endpoint with watsonx.data endpoint:

```bash
# IBM Analytics Engine
OLD_URL="https://api.us-south.ae.cloud.ibm.com/v3/analytics_engines/${INSTANCE_ID}/livy/batches"

# watsonx.data
NEW_URL="https://us-south.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${ENGINE_ID}/livy/batches"
```

Step 2: Add AuthInstanceId header

watsonx.data requires an extra authentication header:

```bash
# IBM Analytics Engine (old)
curl -X POST "${OLD_URL}" \
  -H "Authorization: Bearer ${TOKEN}"

# watsonx.data (new)
curl -X POST "${NEW_URL}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "AuthInstanceId: ${INSTANCE_CRN}"
```

Step 3: Update resource identifiers

- Replace `instance_id` with `engine_id`
- Obtain the watsonx.data instance CRN for the `AuthInstanceId` header

Step 4: Test payload compatibility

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

#### Livy interface best practices

1. Use for IBM Analytics Engine migration: The Livy interface is ideal for migrating existing IBM Analytics Engine Livy-based applications with minimal changes

2. Validate the required fields: Always include the `file` parameter, which is mandatory for all Livy submissions

3. Handle batch IDs: watsonx.data uses sequential integer IDs (0, 1, 2...) for Livy batches, similar to Apache Livy

4. Monitor batch states: Poll the batch status endpoint to track application progress and handle failures

5. Clean up completed batches: Delete completed batches to keep the batch list manageable

6. Use library sets: Use library sets for managing custom Python packages across multiple applications

7. Consider the standard API: For new applications, consider by using the standard watsonx.data API for access to advanced features

#### Common Livy interface errors

Missing required file parameter:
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

Invalid file path:
```json
{
    "file": "/opt/ibm/spark/examples/src/main/python/nofile.py",
    "args": ["/opt/ibm/spark/examples/src/main/resources/people.txt"]
}
```
*Batch State: `dead`*
*Error: Application file not found*

Missing AuthInstanceId header:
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

Documentation:
- [watsonx.data Spark Application Submission](https://cloud.ibm.com/apidocs/watsonxdata#create-spark-engine-application)
- [IBM Analytics Engine Livy API Reference](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-livy-api)

> Migration note: The Livy interface in watsonx.data provides compatibility with an earlier version with IBM Analytics Engine and Apache Livy, making it easier to migrate existing workflows. However, for new applications or to use advanced watsonx.data features, consider by using the standard watsonx.data API format that is described in section 3.1.


## Storage and catalog management

watsonx.data provides integrated storage and catalog management, simplifying data access and metadata management compared to IBM Analytics Engine's external configuration approach.

### Storage configuration

watsonx.data uses integrated storage with automatic configuration through the engine setup.

watsonx.data storage configuration:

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

Access in Spark:

```python
# Python example - uses integrated catalog
spark.sql("SELECT * FROM iceberg_data.schema.table")
```

Documentation:
- [watsonx.data Storage Overview](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-storage_overview)
- [watsonx.data Storage Configuration](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_bucket)

> IBM Analytics Engine comparison: IBM Analytics Engine requires manual Cloud Object Storage configuration during instance creation. See [IBM Analytics Engine Storage Configuration](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-provisioning-serverless&q=cos&tags=AnalyticsEngine&offset=10#rest-api-provisioning) for comparison.

### Catalog management (optional)

watsonx.data provides integrated catalog management with support for multiple catalog types (Iceberg, Hive, and so on).watsonx.data provides integrated catalog management:

Associate catalog with engine:

```bash
# Done during engine creation or update
{
  "associated_catalogs": ["iceberg_data", "hive_data"]
}
```

Documentation:
- [watsonx.data Catalog Management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-reg_bucket)
- [watsonx.data Catalog API](https://cloud.ibm.com/apidocs/watsonxdata#list-catalogs)

> IBM Analytics Engine comparison: IBM Analytics Engine requires an external Hive metastore configuration. See [IBM Analytics Engine Metastore Configuration](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-working-with-hive) for comparison.

### Spark history server

The Spark History Server provides access to logs and metrics for completed Spark applications.

Start the history server:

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

Stop the history server:

```bash
curl -X DELETE \
  "https://${WXD_REGION}.lakehouse.cloud.ibm.com/lakehouse/api/v3/spark_engines/${WXD_ENGINE_ID}/history_server" \
  -H "Authorization: Bearer ${IAM_ACCESS_TOKEN}" \
  -H "AuthInstanceId: ${WXD_INSTANCE_CRN}" \
  -H "Accept: application/json"
```

Response: 204 No Content

Documentation:
- [watsonx.data History Server API](https://cloud.ibm.com/apidocs/watsonxdata#start-spark-engine-history-server)

> IBM Analytics Engine comparison: See [IBM Analytics Engine History Server](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-spark-history-serverless) for comparison.

---

## API comparison summary

The following section maps IBM Analytics Engine APIs to their watsonx.data equivalents, which are organized by function, and serves as a quick reference for migration planning.

### API endpoint mapping

#### Engine Management APIs

Core APIs for creating, managing, and configuring Spark engines:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|---|---|---|---|
| `POST /v3/analytics_engines` | `POST /lakehouse/api/v3/spark_engines` | Replaced | Create Engine |
| `GET /v3/analytics_engines/{instance_id}` | `GET /lakehouse/api/v3/spark_engines/{id}` | Replaced | Get Engine |
| `GET /v3/analytics_engines` | `GET /lakehouse/api/v3/spark_engines` | Replaced | List Engines |
| `PATCH /v3/analytics_engines/{instance_id}` | `PATCH /lakehouse/api/v3/spark_engines/{id}` | Replaced | Update Engine |
| `DELETE /v3/analytics_engines/{instance_id}` | `DELETE /lakehouse/api/v3/spark_engines/{id}` | Replaced | Delete Engine |

#### Engine Lifecycle APIs

New watsonx.data capabilities for engine lifecycle management:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|---|---|---|---|
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/pause` | New Feature | Pause Engine |
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/resume` | New Feature | Resume Engine |
| N/A | `POST /lakehouse/api/v3/spark_engines/{id}/scale` | New Feature | Scale Engine |

#### Application Management APIs

APIs for submitting and managing Spark applications:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|---|---|---|---|
| `POST /v3/analytics_engines/{id}/spark_applications` | `POST /lakehouse/api/v3/spark_engines/{id}/applications` | Replaced | Submit Application |
| `GET /v3/analytics_engines/{id}/spark_applications` | `GET /lakehouse/api/v3/spark_engines/{id}/applications` | Replaced | List Applications |
| `GET /v3/analytics_engines/{id}/spark_applications/{app_id}` | `GET /lakehouse/api/v3/spark_engines/{id}/applications/{app_id}` | Replaced | Get an Application |
| `DELETE /v3/analytics_engines/{id}/spark_applications/{app_id}` | `DELETE /lakehouse/api/v3/spark_engines/{id}/applications/{app_id}` | Replaced | Delete Application |

#### Storage and History Server APIs

APIs for storage configuration and Spark History Server management:

| IBM Analytics Engine Endpoint | watsonx.data Equivalent | Status | Category |
|---|---|---|---|
| `POST /v3/analytics_engines/{id}/history_server` | `POST /lakehouse/api/v3/spark_engines/{id}/history_server` | Replaced | Start History Server |
| `DELETE /v3/analytics_engines/{id}/history_server` | `DELETE /lakehouse/api/v3/spark_engines/{id}/history_server` | Replaced | Stop History Server |


Key observations:

- Base path change: IBM Analytics Engine uses `/v3/analytics_engines` while watsonx.data uses `/lakehouse/api/v3/spark_engines`
- Terminology: IBM Analytics Engine "instances" are now watsonx.data "engines"
- New features: watsonx.data adds pause/resume/scale capabilities not available in IBM Analytics Engine
- Interactive sessions: Kernel Gateway APIs are not supported; use watsonx.ai Notebooks or VS Code extension instead
- Template system: Replaced with direct configuration in watsonx.data
- Project management: Not available; use engine tags for organization

---

## IBM Analytics Engine interactive sessions reference (kernel)

> For IBM Analytics Engine customers: The following section provides reference information about IBM Analytics Engine's Kernel Gateway APIs for interactive Spark sessions. watsonx.data uses a different approach.

### IBM Analytics Engine interactive session (kernel)

IBM Analytics Engine provides Jupyter Kernel Gateway APIs for managing interactive Spark sessions. These APIs are specific to IBM Analytics Engine and do not have direct equivalents in watsonx.data.

#### Option 1: watsonx.ai Jupyter Notebooks (recommended)

[Use watsonx.ai for notebook capabilities with watsonx.data integration](https://www.ibm.com/docs/en/watsonxdata/standard/2.3.x?topic=spark-working-watsonxai-jupyter-notebook)

#### Option 2: VS Code extension for watsonx.data

Use the watsonx.data VS Code extension for local development with Jupyter Notebooks:

1. Install the extension:
   - Open VS Code.
   - Go to the Extensions marketplace.
   - Search for "watsonx.data" or visit [VS Code marketplace - watsonx.data](https://marketplace.visualstudio.com/items?itemName=IBM.watsonx-data).
   - Click **Install**.

2. Create and run Jupyter Notebooks:
   - Create a new `.ipynb` file in VS Code.
   - Configure connection to your watsonx.data Spark engine.
   - Write Spark code in notebook cells.
   - Run the notebook cells that are interacting against watsonx.data.

3. Features:
   - Local development environment
   - Full VS Code IDE capabilities
   - Direct connection to watsonx.data Spark engines
   - IntelliSense and code completion
   - Integrated debugging

Complete IBM Analytics Engine kernel documentation:
- [IBM Analytics Engine Kernel Gateway documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-kernel-gateway)
- [IBM Analytics Engine kernel API reference](https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3#list-kernel-specs)

### Basic differences in kernel APIs

The kernel APIs between IBM Analytics Engine and watsonx.data have significant differences in their structure and capabilities:

#### Creating a kernel payload

IBM Analytics Engine kernel payload (template-based):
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

watsonx.data serverless kernel payload (simplified):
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

#### Key differences

| Feature | IBM Analytics Engine | watsonx.data Serverless |
|---|---|---|
| Template ID | Required (`template_id`) | Not required (serverless auto-scaling) |
| User ID | Required (`user_id`) | Not required |
| Engine Type | Explicit (`engine.type: "spark"`) | Implicit (serverless) |
| Resource Specification | Hierarchical (`kernel_size`, `engine.size`, `worker_size`, `master_size`) | Direct Spark configs (`spark.driver.cores`, `spark.executor.cores`) |
| Worker Count | Explicit (`num_workers`) | Auto-scaled or by using `spark.executor.instances` |
| Environment Variables | `engine.env_variables` | `env` (top-level) |
| Spark Configurations | `engine.conf` | `conf` (top-level) |

#### Supported kernel types

IBM Analytics Engine kernels:
- `scala` - Scala kernel with Spark
- `python310` - Python 3.10 kernel
- `python311` - Python 3.11 kernel
- `r42` - R 4.2 kernel
- `r43` - R 4.3 kernel

watsonx.data serverless kernels:
- `python310` - Python 3.10 kernel (primary)
- `python311` - Python 3.11 kernel
- R kernels (limited support)
- Scala kernels (check current documentation)

#### API endpoints comparison

Common endpoints (both platforms):
- `GET /api/kernelspecs` - List available kernel specifications
- `POST /api/kernels` - Create a new kernel
- `GET /api/kernels/{kernel_id}` - Get kernel details
- `DELETE /api/kernels/{kernel_id}` - Delete/stop a kernel
- `POST /api/kernels/{kernel_id}/restart` - Restart a kernel
- `POST /api/kernels/{kernel_id}/interrupt` - Interrupt kernel execution

Key behavioral differences:
1. Authentication: IBM Analytics Engine uses template-based authentication with user ID; watsonx.data uses IAM token-based authentication
2. Resource management: IBM Analytics Engine requires explicit resource allocation; watsonx.data uses serverless auto-scaling
3. Configuration precedence: watsonx.data supports instance-level immutable and default configurations that can be overridden at kernel level

#### Migration considerations

When you migrate from IBM Analytics Engine kernels to watsonx.data:

1. Remove template references: watsonx.data doesn't use template IDs
2. Simplify resource specs: Use direct Spark configuration properties instead of hierarchical size specifications
3. Update environment variables: Move from `engine.env_variables` to top-level `env`
4. Adjust Spark configs: Move from `engine.conf` to top-level `conf`
5. Remove user ID: Not required in watsonx.data serverless
6. Test auto-scaling: Verify that serverless auto-scaling meets your workload requirements

Example migration:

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


## Deprecated and unsupported IBM Analytics Engine APIs

The following section lists IBM Analytics Engine APIs that are no longer available or replaced in watsonx.data, along with their alternatives.

| IBM Analytics Engine endpoint | watsonx.data equivalent | Status | Category |
|---|---|---|---|
| `POST /v3/analytics_engines/{id}/jkg/api/kernels` | Use Applications API or Notebooks | Not available | Interactive sessions |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels` |  Use Applications API | Not available | List kernels |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` |  Use Applications API | Not available | Get kernel |
| `DELETE /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` |  Use Applications API | Not available | Delete kernel |
| `GET /v3/analytics_engines/{id}/spark/templates` | Use direct configuration in engine | Deprecated | Template config |
| `GET /v3/analytics_engines/project/{project_id}` | List engines and filter by tags | Not available | Project management |

### Kernel Gateway APIs (no direct equivalent)

Important: IBM Analytics Engine's Jupyter Kernel Gateway APIs for interactive sessions are not available in watsonx.data. The Kernel Gateway API endpoints cannot be used with watsonx.data Spark engines.

| IBM Analytics Engine API | Status | watsonx.data Alternative |
|---|---|---|
| `POST /v3/analytics_engines/{id}/jkg/api/kernels` | Not Available | Use Spark Applications API (Section 3.1.1) |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels` | Not Available | List applications by using Applications API |
| `GET /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | Not Available | Get application details |
| `DELETE /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}` | Not Available | Delete application |
| `POST /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}/interrupt` | Not Available | Stop application |
| `POST /v3/analytics_engines/{id}/jkg/api/kernels/{kernel_id}/restart` | Not Available | Submit new application |
| `GET /v3/analytics_engines/{id}/jkg/api/kernelspecs` | Not Available | Use Spark Applications |

Migration path for interactive development:

Since Kernel Gateway APIs are not supported in watsonx.data, use these alternatives for interactive Spark development:

### Project-based instance management (not available)

IBM Analytics Engine's project-specific instance APIs are not available in watsonx.data.

| IBM Analytics Engine API | Status | watsonx.data Alternative |
|---|---|---|
| `GET /v3/analytics_engines/project/{project_id}` | Not Available | List all engines and filter by tags or metadata |
| Project-based instance grouping | Not Available | Use engine tags for organization |

Migration path:
- Use engine tags to organize engines by project or team
- Filter engines are programmatically based on tags or naming conventions

### HDFS-based storage APIs (deprecated)

HDFS file system operations are not supported in watsonx.data.

| IBM Analytics Engine Feature | Status | watsonx.data Alternative |
|---|---|---|
| HDFS path references (`hdfs://`) | Deprecated | Use S3-compatible paths (`s3://` or `s3a://`) |
| HDFS configuration properties | Deprecated | Use S3 configuration properties |
| Direct HDFS operations | Deprecated | Use object storage operations |

Migration path:
```bash
# IBM Analytics Engine HDFS Approach (Deprecated)
hdfs://namenode:8020/user/data/file.parquet

# watsonx.data Object Storage
s3://bucket-name/user/data/file.parquet
```

### Documentation links

- IBM Cloud IAM: https://cloud.ibm.com/docs/account?topic=account-iamoverview
- IBM Analytics Engine documentation: https://cloud.ibm.com/docs/AnalyticsEngine
- IBM Analytics Engine API reference: https://cloud.ibm.com/apidocs/ibm-analytics-engine-v3
- watsonx.data documentation: https://www.ibm.com/docs/en/watsonxdata/saas?topic=overview
- watsonx.data API reference: https://cloud.ibm.com/apidocs/watsonxdata
- Spark configuration: https://spark.apache.org/docs/latest/configuration.html
