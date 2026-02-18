# Cloudera Iceberg MCP Server

**Provider**: Cloudera
**Status**: ✅ **HTTP/SSE Supported - Ready for OpenShift Deployment**
**Container Image**: `quay.io/mcp-servers/iceberg-mcp-server:10-2-2025@sha256:f7253cd2801a3c17c6cd3d0114d456d15142d0efb1139beb9c793e5fd393e055`

---

## ✅ Transport Mode Support

**This MCP server supports HTTP and SSE transports and CAN be deployed to OpenShift!**

### Supported Transports

- ✅ **HTTP** - Network deployments (port 8080) - **RECOMMENDED for OpenShift**
- ✅ **SSE** - Server-Sent Events (port 3000) - Alternative for OpenShift
- ✅ **stdio** - Local execution (default mode)

### Configuration

Transport mode is configured via the `MCP_TRANSPORT` environment variable:
- `MCP_TRANSPORT=http` - Enable HTTP server on port 8080
- `MCP_TRANSPORT=sse` - Enable SSE server on port 3000
- `MCP_TRANSPORT=stdio` - Default stdio mode

---

## Overview

The Cloudera Iceberg MCP Server enables AI assistants to query Apache Iceberg tables through Apache Impala. It provides a standardized Model Context Protocol interface for data lakehouse operations.

### Key Capabilities

- Execute SQL queries on Apache Iceberg tables via Impala
- Retrieve table schemas and metadata
- Read-only access for data safety
- Support for complex analytic queries
- JSON-formatted query results

### Use Cases

- AI-assisted data exploration and analysis
- Natural language SQL query generation
- Data lakehouse schema discovery
- Ad-hoc analytics through AI agents
- Automated data quality checks

---

## Tools Exposed

The server provides **2 MCP tools**:

### 1. execute_query

**Description**: Executes SQL queries on Impala and returns results as JSON

**Access Type**: `execute` (read-only SELECT queries)

**Parameters**:
- `query` (string, required): SQL SELECT query to execute

**Example**:
```sql
SELECT customer_id, SUM(amount) as total
FROM sales_data
WHERE date >= '2025-01-01'
GROUP BY customer_id
ORDER BY total DESC
LIMIT 10;
```

**Security**: Read-only queries only. No INSERT, UPDATE, DELETE, or DDL operations permitted.

### 2. get_schema

**Description**: Retrieves a list of all available tables in the current database

**Access Type**: `read_only`

**Parameters**: None

**Returns**: List of table names in the configured database

---

## Deployment Options

### ✅ Recommended: OpenShift with HTTP Transport

Deploy as a network service in OpenShift with HTTP transport.

**Prerequisites**:
- OpenShift cluster with cluster-admin permissions
- Access to Apache Impala coordinator
- Network connectivity from OpenShift to Impala

**Deployment Files**:
- [deployment.yaml](./deployment.yaml) - Kubernetes Deployment with HTTP transport
- [service.yaml](./service.yaml) - ClusterIP Service exposing port 8080
- [secret-template.yaml](./secret-template.yaml) - Impala credentials template
- [configmap.yaml](./configmap.yaml) - Impala connection settings (host, port, database)
- [networkpolicy.yaml](./networkpolicy.yaml) - Network isolation with Impala egress

**Quick Start**:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Update configmap.yaml with your Impala connection details
# Edit: impala-host, impala-port, impala-database

# 3. Create secret with Impala credentials
oc create secret generic iceberg-mcp-server-credentials \
  --from-literal=impala-user=YOUR_IMPALA_USERNAME \
  --from-literal=impala-password=YOUR_IMPALA_PASSWORD \
  -n mcp-servers

# 4. Deploy all resources
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 5. Verify deployment
oc get pods -n mcp-servers -w
```

See [DEPLOYMENT.md](./DEPLOYMENT.md) for complete step-by-step instructions, troubleshooting, and advanced configuration.

### ✅ Alternative: OpenShift with SSE Transport

Use SSE transport instead of HTTP (port 3000).

Set `MCP_TRANSPORT=sse` in deployment.yaml and expose port 3000 in service.yaml.

### ✅ Local Execution (Development/Testing)

Run locally via stdio transport for development and testing.

#### Option 1: Direct GitHub Installation

```bash
# Set Impala connection details
export IMPALA_HOST=impala.example.com
export IMPALA_PORT=21050
export IMPALA_USER=your_username
export IMPALA_PASSWORD=your_password
export IMPALA_DATABASE=default

# Run with stdio transport (default)
uvx --from git+https://github.com/cloudera/iceberg-mcp-server@main run-server
```

#### Option 2: HTTP Mode Locally

```bash
# Run with HTTP transport
MCP_TRANSPORT=http uvx --from git+https://github.com/cloudera/iceberg-mcp-server@main run-server

# Server will listen on http://localhost:8080
```

#### Option 3: Container with stdio

```bash
podman run -i \
  -e IMPALA_HOST=impala.example.com \
  -e IMPALA_PORT=21050 \
  -e IMPALA_USER=your_username \
  -e IMPALA_PASSWORD=your_password \
  -e IMPALA_DATABASE=default \
  quay.io/mcp-servers/iceberg-mcp-server:10-2-2025@sha256:f7253cd2801a3c17c6cd3d0114d456d15142d0efb1139beb9c793e5fd393e055
```

---

## Configuration

### Required Environment Variables

**Impala Connection** (from ConfigMap):
```bash
IMPALA_HOST=impala.example.com      # Impala coordinator hostname
IMPALA_PORT=21050                    # Impala port (typically 21050 or 21000)
IMPALA_DATABASE=default              # Target database name
```

**Impala Credentials** (from Secret):
```bash
IMPALA_USER=your_username            # Impala username
IMPALA_PASSWORD=your_password        # Impala password
```

**Transport Mode** (from ConfigMap):
```bash
MCP_TRANSPORT=http                   # For OpenShift: http or sse
```

### Impala Configuration

Ensure your Impala coordinator is accessible:

1. **Network Access**: OpenShift pods must reach IMPALA_HOST:IMPALA_PORT
2. **Authentication**: Username/password must be valid
3. **Permissions**: User must have SELECT permissions on target database
4. **Iceberg Tables**: Database must contain Iceberg tables

---

## Security

### Credentials Management

**⚠️ CRITICAL**: Never hardcode Impala credentials in code or configuration files.

**Best Practices**:
1. Store IMPALA_USER and IMPALA_PASSWORD in Kubernetes Secrets
2. Store connection details in ConfigMap
3. Use least-privilege Impala user (SELECT-only permissions)
4. Rotate credentials regularly
5. Use NetworkPolicy to restrict egress to Impala coordinator

### Impala Permissions

Create a read-only Impala user:

```sql
-- In Impala or Hive
CREATE ROLE mcp_reader;
GRANT SELECT ON DATABASE your_database TO ROLE mcp_reader;
GRANT ROLE mcp_reader TO USER mcp_user;
```

### Tool Access Types

- **execute_query**: `execute` - Runs SQL queries (read-only SELECT only)
- **get_schema**: `read_only` - Retrieves metadata only

**Read-Only Mode**:
- Server enforces read-only queries
- No data modification possible
- No DDL operations allowed
- Only SELECT queries permitted

### Network Security

**NetworkPolicy Requirements**:
- Allow egress to Impala coordinator (IMPALA_HOST:IMPALA_PORT)
- Allow DNS resolution
- Allow ingress from MCP Gateway on port 8080
- Deny all other traffic

---

## Architecture Support

**Supported Architectures**: `linux/amd64` only
**Multi-arch**: No
**Base Image**: Red Hat UBI 8 with Python 3.12

### Compatibility

- ✅ x86_64 OpenShift clusters
- ❌ ARM-based deployments (AWS Graviton, edge)
- ❌ IBM Z mainframe (s390x)
- ❌ IBM Power (ppc64le)

**Deployment Requirement**: Use node affinity to target amd64 nodes.

---

## External Dependencies

### Apache Impala (Required)

**Purpose**: Execute SQL queries on Iceberg tables

**Configuration**:
- Hostname: Set via IMPALA_HOST
- Port: Set via IMPALA_PORT (typically 21050)
- Authentication: Username/password via IMPALA_USER and IMPALA_PASSWORD

**Network Requirements**:
- OpenShift must have network path to Impala coordinator
- Use NetworkPolicy to allow egress to Impala
- Ensure DNS resolution for IMPALA_HOST

### Apache Iceberg (Transparent)

**Purpose**: Table format for data lakehouse

**Access**: Via Impala (transparent to MCP server)

**Note**: Impala manages Iceberg table access - no direct Iceberg configuration needed in MCP server

---

## Resource Requirements

**Recommended Resources**:

**Minimal** (development/testing):
```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 200m
    memory: 512Mi
```

**Recommended** (production):
```yaml
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

**High** (heavy query workloads):
```yaml
resources:
  requests:
    cpu: 1000m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 2Gi
```

**Note**: Adjust based on query complexity and Impala response sizes.

---

## Health Checks

**HTTP Health Endpoints**: None documented

**Recommended**: Use TCP socket probes

**Liveness Probe**:
```yaml
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

**Readiness Probe**:
```yaml
readinessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3
```

---

## Troubleshooting

### Common Issues

**1. Connection refused to Impala**
- **Check**: IMPALA_HOST and IMPALA_PORT are correct
- **Check**: Network connectivity from OpenShift to Impala
- **Check**: NetworkPolicy allows egress to Impala
- **Check**: Impala coordinator is running

**2. Authentication failed**
- **Check**: IMPALA_USER and IMPALA_PASSWORD are correct
- **Check**: Impala user exists and has permissions
- **Check**: Credentials are properly mounted from Secret

**3. No tables found**
- **Check**: IMPALA_DATABASE is correct
- **Check**: Database exists in Impala
- **Check**: User has SELECT permissions on database
- **Check**: Database contains Iceberg tables

**4. Pod won't start**
- **Check**: All required environment variables are set
- **Check**: Image architecture matches node (amd64 required)
- **Check**: Resource limits are sufficient
- **Check**: Pod logs for error messages

**5. Query execution fails**
- **Check**: Query syntax is valid SQL
- **Check**: Only SELECT queries are used (no INSERT/UPDATE/DELETE)
- **Check**: Tables referenced exist in IMPALA_DATABASE
- **Check**: User has SELECT permission on tables

---

## Performance Considerations

### Query Optimization

- **Limit Result Sets**: Use LIMIT clause for large tables
- **Filter Early**: Apply WHERE clauses to reduce data scanned
- **Partition Pruning**: Filter on partition columns when possible
- **Column Selection**: SELECT only needed columns, not SELECT *

### Resource Allocation

- **Memory**: Allocate more for large query results
- **CPU**: Increase for complex queries with aggregations
- **Concurrency**: Scale replicas for multiple concurrent queries

### Impala Configuration

- **Query Timeout**: Configure Impala query timeout if needed
- **Result Cache**: Enable Impala result caching for repeated queries
- **Connection Pool**: Impala connection pooling handled by server

---

## Examples

### Example 1: Query Sales Data

```python
# Using MCP client
result = mcp_client.call_tool("execute_query", {
    "query": """
        SELECT product_id, SUM(quantity) as total_sold
        FROM sales_data
        WHERE sale_date >= '2025-01-01'
        GROUP BY product_id
        ORDER BY total_sold DESC
        LIMIT 20
    """
})
```

### Example 2: Get Available Tables

```python
# Using MCP client
tables = mcp_client.call_tool("get_schema", {})
print(f"Available tables: {tables}")
```

### Example 3: Complex Analytics Query

```sql
SELECT
    customer_region,
    product_category,
    COUNT(DISTINCT customer_id) as unique_customers,
    SUM(sale_amount) as total_revenue,
    AVG(sale_amount) as avg_order_value
FROM sales_data
WHERE sale_date BETWEEN '2025-01-01' AND '2025-03-31'
GROUP BY customer_region, product_category
HAVING total_revenue > 10000
ORDER BY total_revenue DESC;
```

---

## References

- [Official Repository](https://github.com/cloudera/iceberg-mcp-server)
- [Container Image](https://quay.io/mcp-servers/iceberg-mcp-server)
- [Apache Impala](https://impala.apache.org/)
- [Apache Iceberg](https://iceberg.apache.org/)
- [Research Notes](./notes.md)
- [All References](./references.md)
- [Transport Validation Process](../TRANSPORT_VALIDATION.md)

---

**Research Date**: 2026-02-18
**Container Image Built**: 2025-10-01
**Deployment Status**: ✅ Ready for OpenShift deployment (HTTP transport)
**Last Updated**: 2026-02-18
