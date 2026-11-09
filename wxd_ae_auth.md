# Authentication & Authorization Model

## Overview

Both IBM Analytics Engine and watsonx.data use **IBM Cloud IAM (Identity and Access Management)** for authentication and authorization through role-based access control (RBAC). However, the two platforms differ significantly in how they implement authentication and manage authorization.

### Key Differences at a Glance

| Aspect | IBM Analytics Engine | watsonx.data |
|--------|-----|--------------|
| **Authentication Method** | IAM Bearer token | IAM Bearer token and Instance CRN |
| **Required Headers** | `Authorization` only | `Authorization` and `AuthInstanceId` |
| **Instance Identifier** | Instance ID (UUID) in URL | Instance CRN in header |
| **Authorization Scope** | Instance-level | Instance + Engine + Catalog-level |
| **Data Governance** | Basic | Integrated catalog-based access control |

## IAM Integration

### Authentication Flow

Both platforms follow the same core IBM Cloud IAM authentication flow:

1. **Obtain an IBM Cloud API Key**
   - Create from IBM Cloud Console or CLI (see [Creating an API key](https://cloud.ibm.com/docs/account?topic=account-userapikey&interface=ui#create_user_key) for detailed steps).
   - Can be user API key or Service ID API key.

2. **Exchange API Key for IAM Access Token**
   - Call IBM Cloud IAM token endpoint.
   - Token valid for 1 hour.

3. **Use Access Token in API Requests**
   - Include in `Authorization` header.
   - watsonx.data requires additional `AuthInstanceId` header.

### IAM Components

**Users and Service IDs:**
- **Users**: Individual IBM Cloud account users
- **Service IDs**: Non-human identities for applications and services
- Both can have API keys and access policies

**Access Policies:**
- Define what actions users/Service IDs can perform
- Combine platform roles and service roles
- Scoped to specific resources or resource groups

**Access Groups:**
- Collections of users and Service IDs
- Simplify permission management
- Policies applied at group level

**For IAM details, see:** [IBM Cloud IAM Overview](https://cloud.ibm.com/docs/account?topic=account-iamoverview)

## Token Generation and Usage

### Obtaining IAM Access Tokens

The process for obtaining IAM tokens is identical for both platforms. IBM Cloud IAM provides multiple methods for token generation and management.

**For detailed token generation examples and code samples, please refer to:**
- [IBM Cloud IAM Token Management](https://cloud.ibm.com/docs/account?topic=account-iamtoken_from_apikey)
- [watsonx.data Authentication Guide](https://cloud.ibm.com/apidocs/watsonxdata#authentication)
- [IBM Analytics Engine Authentication Documentation](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token)

**Key Points:**
- IAM tokens are obtained by exchanging an API key for an access token
- Tokens are valid for 1 hour (3600 seconds)
- Both user API keys and Service ID API keys can be used
- IBM Cloud SDKs provide automatic token management


**Key Differences:**
- **IBM Analytics Engine**: Requires only `Authorization: Bearer {IAM_TOKEN}` header
- **watsonx.data**: Requires both `Authorization: Bearer {IAM_TOKEN}` and `AuthInstanceId: {INSTANCE_CRN}` headers

## Role-Based Access Control

### IAM Roles Overview

IBM Cloud IAM uses two types of roles:

#### Platform Roles

Control access to IBM Cloud platform resources:

| Role | Permissions | Use Case |
|------|-------------|----------|
| **Viewer** | View instances and resources | Read-only access to instance details |
| **Operator** | View and perform platform actions | Start/stop instances, view configurations |
| **Editor** | Create, delete, edit, and view resources | Manage instance lifecycle |
| **Administrator** | All platform actions including access management | Full control including user management |

#### Service Roles

Control access to service-specific operations:

| Role | Permissions | Use Case |
|------|-------------|----------|
| **Reader** | Read-only access to service resources | View applications, logs, and configurations |
| **Writer** | Read and write access to service resources | Submit and manage Spark applications |
| **Manager** | Full access including user management | Full service control and administration |

**For role details, see:** [IBM Cloud IAM Roles](https://cloud.ibm.com/docs/account?topic=account-userroles)

### IBM Analytics Engine Authorization Model

**For IBM Analytics Engine access control, see:** [IBM Analytics Engine Access Management](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-grant-permissions)

### watsonx.data Authorization Model

#### Required Roles for Common Operations

| Operation | Minimum Platform Role | Minimum Service Role |
|-----------|----------------------|---------------------|
| View instance details | Viewer | Reader |
| View engines | Viewer | Reader |
| View application status | Viewer | Reader |
| View application logs | Viewer | Reader |
| Submit Spark application | Viewer | Writer |
| Delete Spark application | Viewer | Writer |
| Create/delete engine | Editor | Manager |
| Manage catalogs | Editor | Manager |
| Configure buckets | Editor | Manager |

#### watsonx.data Service Actions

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

**For watsonx.data access control, see:** [watsonx.data Access Management](https://cloud.ibm.com/docs/watsonxdata?topic=watsonxdata-role_priv)

### Authorization Comparison

| Aspect | IBM Analytics Engine | watsonx.data |
|--------|-----|--------------|
| **Resource Scope** | Instance-level only | Instance + Engine + Catalog-level |
| **Granularity** | Coarse-grained | Fine-grained with multiple resource types |
| **Catalog Access** | Not applicable | Catalog permissions required for managed tables |
| **Multi-Engine Support** | Single instance | Multiple engines with separate permissions |
| **Data Governance** | Basic file-level | Catalog-based with table/schema-level control |

### Granting Access in watsonx.data

#### Using IBM Cloud UI
1. Navigate to your watsonx.data instance in IBM Cloud Console.
2. Click **Manage** → **Access (IAM)**.
3. Click **Invite users**.
4. Enter user email addresses.
5. Select **Platform roles** and **Service roles**.
6. Optionally grant access to specific engines or catalogs.
7. Click **Add** and **Invite**.

#### Using CLI
**For CLI commands, see:** [IBM Cloud CLI IAM Commands](https://cloud.ibm.com/docs/cli?topic=cli-ibmcloud_commands_iam)

### Using Access Groups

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

**Benefits of Access Groups:**
- Manage permissions for multiple users at once
- Consistent access across team members
- Easier onboarding and offboarding
- Simplified audit and compliance

**For access groups, see:** [IBM Cloud Access Groups](https://cloud.ibm.com/docs/account?topic=account-groups)

## Identity Mapping

### User Identity in IBM Analytics Engine

In IBM Analytics Engine, user identity is straightforward:
- User's IBM Cloud IAM identity is used directly.
- Instance-level permissions apply to all operations.
- No additional identity mapping required.
- Authentication is performed using IBM Cloud IAM tokens.
- All API requests use the same identity for both authentication and data access.

### User Identity in watsonx.data

watsonx.data introduces additional identity concepts:

#### Instance-Level Identity
- IBM Cloud IAM identity for API access
- Controls access to instance, engines, and catalogs
- Required for all API operations

#### Catalog-Level Identity
- Separate identity for data access within catalogs
- Can be mapped to different storage credentials
- Enables fine-grained data access control

#### Engine-Level Identity
- Identity used by Spark applications
- Can be different from API caller identity
- Configured through engine settings

### Identity Mapping for Data Access

#### IBM Analytics Engine Data Access

```python
# Direct storage access with API key
spark.conf.set("fs.cos.service.iam.api.key", api_key)
spark.conf.set("fs.cos.service.endpoint", endpoint)

# Read data
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

#### watsonx.data Data Access

**Option 1: Direct Storage Access (Similar to IBM Analytics Engine)**
```python
# Configure storage credentials
spark.conf.set("fs.cos.service.iam.api.key", api_key)
spark.conf.set("fs.cos.service.endpoint", endpoint)

# Read data directly
df = spark.read.parquet("s3a://bucket/path/data.parquet")
```

**Option 2: Catalog-Managed Access (Recommended)**
```python
# No explicit credentials needed
# Access controlled through catalog permissions

# Read from catalog table
df = spark.sql("SELECT * FROM my_catalog.my_schema.my_table")

# Credentials managed by catalog configuration
```

### Service ID Identity Mapping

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

**Service ID Best Practices:**
- Create separate Service IDs for different applications
- Use descriptive names and descriptions
- Rotate API keys regularly
- Apply principle of least privilege
- Monitor Service ID usage through Activity Tracker

**For Service IDs, see:** [IBM Cloud Service IDs](https://cloud.ibm.com/docs/account?topic=account-serviceids)

## Reference Links

- [IBM Cloud IAM Overview](https://cloud.ibm.com/docs/account?topic=account-iamoverview)
- [IBM Analytics Engine Authentication](https://cloud.ibm.com/docs/AnalyticsEngine?topic=AnalyticsEngine-retrieve-iam-token)
- [watsonx.data Authentication](https://cloud.ibm.com/apidocs/watsonxdata#authentication)
- [IBM Cloud IAM Roles](https://cloud.ibm.com/docs/account?topic=account-userroles)
- [Service IDs](https://cloud.ibm.com/docs/account?topic=account-serviceids)
- [Access Groups](https://cloud.ibm.com/docs/account?topic=account-groups)
- [IBM Cloud CRN](https://cloud.ibm.com/docs/account?topic=account-crn)

