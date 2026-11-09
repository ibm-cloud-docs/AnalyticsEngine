# Authentication and authorization model

## Overview

Both IBM Analytics Engine and watsonx.data use **IBM Cloud IAM (Identity and Access Management)** for authentication and authorization through role-based access control (RBAC). However, the two platforms differ in how they implement authentication and manage authorization.

### Key differences at a glance

| Aspect | IBM Analytics Engine | watsonx.data |
|---|---|---|
| **Authentication method** | IAM Bearer token | IAM Bearer token and instance CRN |
| **Required headers** | `Authorization` only | `Authorization` and `AuthInstanceId` |
| **Instance identifier** | Instance ID (UUID) in URL | Instance CRN in header |
| **Authorization scope** | Instance-level | Instance + engine + catalog-level |
| **Data governance** | Basic | Integrated catalog-based access control |

## IAM integration

### Authentication flow

Both platforms follow the same core IBM Cloud IAM authentication flow:

1. **Obtain an IBM Cloud API key**
   - Create an API key from the IBM Cloud console or CLI (see [Creating an API key](https://cloud.ibm.com/docs/account?topic=account-userapikey&interface=ui#create_user_key) for detailed steps).
   - Can be a user API key or Service ID API key.

2. **Exchange the API key for an IAM access token**
   - Call the IBM Cloud IAM token endpoint.
   - Token is valid for 1 hour.

3. **Use the access token in API requests**
   - Include the token in the `Authorization` header.
   - watsonx.data requires an additional `AuthInstanceId` header.

### IAM components

**Users and Service IDs:**
- **Users**: Individual IBM Cloud account users.
- **Service IDs**: Non-human identities for applications and services.
- Both can have API keys and access policies.

**Access policies:**
- Define what actions users or Service IDs can perform.
- Combine platform roles and service roles.
- Scoped to specific resources or resource groups.

**Access groups:**
- Collections of users and Service IDs.
- Simplify permission management.
- Policies applied at the group level.

For IAM details, see [IBM Cloud IAM overview](https://cloud.ibm.com/docs/account?topic=account-iamoverview).

## Token generation and usage

### Obtaining IAM access tokens

The process for obtaining IAM tokens is identical for both platforms. IBM Cloud IAM provides multiple methods for token generation and management.

For detailed token generation examples, see:
- [IBM Cloud IAM token management](https://cloud.ibm.com/docs/account?topic=account-iamtoken_from_apikey)
- [watsonx.data authentication guide](https://cloud.ibm.com/apidocs/watsonxdata#authentication)
- [IBM Analytics Engine authentication documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token)

**Key points:**
- IAM tokens are obtained by exchanging an API key for an access token.
- Tokens are valid for 1 hour (3600 seconds).
- Both user API keys and Service ID API keys can be used.
- IBM Cloud SDKs provide automatic token management.

**Key differences:**
- **IBM Analytics Engine**: Requires only the `Authorization: Bearer {IAM_TOKEN}` header.
- **watsonx.data**: Requires both `Authorization: Bearer {IAM_TOKEN}` and `AuthInstanceId: {INSTANCE_CRN}` headers.

## Role-based access control

### IAM roles overview

IBM Cloud IAM uses two types of roles:

#### Platform roles

Control access to IBM Cloud platform resources:

| Role | Permissions | Use case |
|---|---|---|
| **Viewer** | View instances and resources | Read-only access to instance details |
| **Operator** | View and perform platform actions | Start and stop instances, view configurations |
| **Editor** | Create, delete, edit, and view resources | Manage instance lifecycle |
| **Administrator** | All platform actions including access management | Full control including user management |

#### Service roles

Control access to service-specific operations:

| Role | Permissions | Use case |
|---|---|---|
| **Reader** | Read-only access to service resources | View applications, logs, and configurations |
| **Writer** | Read and write access to service resources | Submit and manage Spark applications |
| **Manager** | Full access including user management | Full service control and administration |

For role details, see [IBM Cloud IAM roles](https://cloud.ibm.com/docs/account?topic=account-userroles).

### IBM Analytics Engine authorization model

For IBM Analytics Engine access control, see [IBM Analytics Engine access management](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-grant-permissions).

### watsonx.data authorization model

#### Required roles for common operations

| Operation | Minimum platform role | Minimum service role |
|---|---|---|
| View instance details | Viewer | Reader |
| View engines | Viewer | Reader |
| View application status | Viewer | Reader |
| View application logs | Viewer | Reader |
| Submit Spark application | Viewer | Writer |
| Delete Spark application | Viewer | Writer |
| Create or delete engine | Editor | Manager |
| Manage catalogs | Editor | Manager |
| Configure buckets | Editor | Manager |

#### watsonx.data service actions

```
# Read actions
lakehouse.instance.read
lakehouse.engine.read
lakehouse.application.read
lakehouse.catalog.read

# Write actions
lakehouse.application.create
lakehouse.application.delete
lakehouse.application.update

# Management actions
lakehouse.engine.create
lakehouse.engine.update
lakehouse.engine.delete
lakehouse.catalog.create
lakehouse.catalog.update
lakehouse.catalog.delete
lakehouse.bucket.manage
```

For watsonx.data access control, see [watsonx.data access management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-role_priv).

### Authorization comparison

| Aspect | IBM Analytics Engine | watsonx.data |
|---|---|---|
| **Resource scope** | Instance-level only | Instance + engine + catalog-level |
| **Granularity** | Coarse-grained | Fine-grained with multiple resource types |
| **Catalog access** | Not applicable | Catalog permissions required for managed tables |
| **Multi-engine support** | Single instance | Multiple engines with separate permissions |
| **Data governance** | Basic file-level | Catalog-based with table and schema-level control |

### Granting access in watsonx.data

#### Using IBM Cloud console
1. Navigate to your watsonx.data instance in the IBM Cloud console.
2. Click **Manage** > **Access (IAM)**.
3. Click **Invite users**.
4. Enter user email addresses.
5. Select **Platform roles** and **Service roles**.
6. Optionally, grant access to specific engines or catalogs.
7. Click **Add** and **Invite**.

#### Using CLI
For CLI commands, see [IBM Cloud CLI IAM commands](https://cloud.ibm.com/docs/cli?topic=cli-ibmcloud_commands_iam).

### Using access groups

Access groups simplify permission management for multiple users:

```bash
# Create access group
ibmcloud iam access-group-create spark-developers \
  --description "Developers working with Spark applications"

# Add users to group
ibmcloud iam access-group-user-add spark-developers user1@example.com
ibmcloud iam access-group-user-add spark-developers user2@example.com

# Add Service IDs to group
ibmcloud iam access-group-service-id-add spark-developers my-service-id

# Assign policy to group (watsonx.data example)
ibmcloud iam access-group-policy-create spark-developers \
  --service-name lakehouse \
  --service-instance INSTANCE_ID \
  --roles Writer

# List group members
ibmcloud iam access-group-users spark-developers
```

**Benefits of access groups:**
- Manage permissions for multiple users at once.
- Ensure consistent access across team members.
- Enable easier onboarding and offboarding.
- Simplify audit and compliance.

For access groups, see [IBM Cloud access groups](https://cloud.ibm.com/docs/account?topic=account-groups).

## Identity mapping

### User identity in IBM Analytics Engine

In IBM Analytics Engine, user identity is straightforward:
- User's IBM Cloud IAM identity is used directly.
- Instance-level permissions apply to all operations.
- No additional identity mapping required.
- Authentication is performed using IBM Cloud IAM tokens.
- All API requests use the same identity for both authentication and data access.

### User identity in watsonx.data

watsonx.data introduces additional identity concepts:

#### Instance-level identity
- IBM Cloud IAM identity for API access
- Controls access to instance, engines, and catalogs
- Required for all API operations

#### Catalog-level identity
- Separate identity for data access within catalogs
- Can be mapped to different storage credentials
- Enables fine-grained data access control

#### Engine-level identity
- Identity used by Spark applications
- Can be different from API caller identity
- Configured through engine settings

### Identity mapping for data access

#### IBM Analytics Engine data access

```python
# Direct storage access with API key
spark.conf.set("fs.cos.service.iam.api.key", api_key)
spark.conf.set("fs.cos.service.endpoint", endpoint)

# Read data
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

#### watsonx.data data access

**Option 1: Direct storage access (similar to IBM Analytics Engine)**
```python
# Configure storage credentials
spark.conf.set("fs.cos.service.iam.api.key", api_key)
spark.conf.set("fs.cos.service.endpoint", endpoint)

# Read data directly
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

**Option 2: Catalog-managed access (recommended)**
```python
# No explicit credentials needed
# Access controlled through catalog permissions

# Read from catalog table
df = spark.sql("SELECT * FROM my_catalog.my_schema.my_table")

# Credentials managed by catalog configuration
```

### Service ID identity mapping

Service IDs provide non-human identities for applications:

```bash
# Create Service ID
ibmcloud iam service-id-create spark-automation \
  --description "Service ID for automated Spark jobs"

# Create API key for Service ID
ibmcloud iam service-api-key-create spark-automation-key spark-automation \
  --description "API key for Spark automation"

# Grant access to watsonx.data
ibmcloud iam service-policy-create spark-automation \
  --service-name lakehouse \
  --service-instance INSTANCE_ID \
  --roles Writer

# Use Service ID API key in applications
export IBM_API_KEY="service-id-api-key"
```

**Service ID best practices:**
- Create separate Service IDs for different applications.
- Use descriptive names and descriptions.
- Rotate API keys regularly.
- Apply the principle of least privilege.
- Monitor Service ID usage through IBM Cloud Activity Tracker.

For Service IDs, see [IBM Cloud Service IDs](https://cloud.ibm.com/docs/account?topic=account-serviceids).

## Reference links

- [IBM Cloud IAM overview](https://cloud.ibm.com/docs/account?topic=account-iamoverview)
- [IBM Analytics Engine authentication](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token)
- [watsonx.data authentication](https://cloud.ibm.com/apidocs/watsonxdata#authentication)
- [IBM Cloud IAM roles](https://cloud.ibm.com/docs/account?topic=account-userroles)
- [Service IDs](https://cloud.ibm.com/docs/account?topic=account-serviceids)
- [Access groups](https://cloud.ibm.com/docs/account?topic=account-groups)
- [IBM Cloud CRN](https://cloud.ibm.com/docs/account?topic=account-crn)
