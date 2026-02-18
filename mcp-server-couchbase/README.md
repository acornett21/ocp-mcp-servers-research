# Couchbase MCP Server

## Overview

The Couchbase MCP Server enables Large Language Models (LLMs) to interact directly with Couchbase clusters through the Model Context Protocol (MCP). It provides tools for data queries, document operations, cluster health monitoring, schema discovery, and query performance analysis.

**Provider**: Couchbase, Inc.
**License**: Apache-2.0
**Transport**: stdio, HTTP, SSE (HTTP/SSE suitable for OpenShift deployment)

## Capabilities

### Tool Categories (23 tools)

#### Cluster Setup & Health (3 tools)
- `get_server_configuration_status` - MCP server status
- `test_cluster_connection` - Validate cluster credentials
- `get_cluster_health_and_services` - Health status and running services

#### Data Model & Schema Discovery (5 tools)
- `get_buckets_in_cluster` - List all buckets
- `get_scopes_in_bucket` - List scopes per bucket
- `get_collections_in_scope` - List collections (requires Query service)
- `get_scopes_and_collections_in_bucket` - Combined listing
- `get_schema_for_collection` - Structure analysis

#### Document KV Operations (5 tools)
- `get_document_by_id` - Retrieve documents
- `upsert_document_by_id` - Create/update documents (disabled in read-only mode)
- `insert_document_by_id` - New document creation (disabled in read-only mode)
- `replace_document_by_id` - Full replacement (disabled in read-only mode)
- `delete_document_by_id` - Deletion (disabled in read-only mode)

#### Query & Indexing (3 tools)
- `list_indexes` - Display indexes with filtering
- `get_index_advisor_recommendations` - SQL++ optimization suggestions
- `run_sql_plus_plus_query` - Execute SQL++ queries

#### Query Performance Analysis (7 tools)
- `get_longest_running_queries` - By average service time
- `get_most_frequent_queries` - By execution frequency
- `get_queries_with_largest_response_sizes` - Largest response payloads
- `get_queries_with_large_result_count` - Largest result counts
- `get_queries_using_primary_index` - Performance concern detection
- `get_queries_not_using_covering_index` - Missing covering index detection
- `get_queries_not_selective` - Non-selective query detection

## Deployment

### OpenShift Deployment

This MCP server supports HTTP and SSE transport modes, making it suitable for remote deployment on OpenShift.

#### Prerequisites

1. A running Couchbase cluster accessible from OpenShift
2. Couchbase credentials (username/password or mTLS certificates)
3. OpenShift CLI (`oc`) configured

#### Deploy to OpenShift

```bash
# Create namespace
oc new-project mcp-servers

# Create credentials secret
oc create secret generic mcp-server-couchbase-credentials \
  --from-literal=cb-connection-string='couchbases://your-couchbase-host' \
  --from-literal=cb-username='your-username' \
  --from-literal=cb-password='your-password' \
  -n mcp-servers

# Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers

# Verify deployment
oc get pods -l app=mcp-server-couchbase -n mcp-servers
```

#### Verify Deployment

```bash
# Check pod status
oc get pods -l app=mcp-server-couchbase -n mcp-servers

# View logs
oc logs -l app=mcp-server-couchbase -n mcp-servers

# Test service connectivity
oc port-forward svc/mcp-server-couchbase 8000:8000 -n mcp-servers
```

## Configuration

### Required Environment Variables (from Secret)

| Variable | Description |
|----------|-------------|
| `CB_CONNECTION_STRING` | Couchbase cluster connection string (e.g., `couchbases://host`) |
| `CB_USERNAME` | Couchbase cluster username |
| `CB_PASSWORD` | Couchbase cluster password |

### Optional Environment Variables (from ConfigMap)

| Variable | Default | Description |
|----------|---------|-------------|
| `CB_MCP_TRANSPORT` | `stdio` | Transport mode: `stdio`, `http`, or `sse` |
| `CB_MCP_HOST` | `127.0.0.1` | Host address for HTTP/SSE transport |
| `CB_MCP_PORT` | `8000` | Port for HTTP/SSE transport |
| `CB_MCP_READ_ONLY_MODE` | `true` | Disable all write operations |
| `CB_MCP_DISABLED_TOOLS` | (empty) | Comma-separated tool names to disable |

### mTLS Authentication (Alternative)

For mTLS authentication instead of basic authentication, set:

| Variable | Description |
|----------|-------------|
| `CB_CLIENT_CERT_PATH` | Path to client certificate PEM file |
| `CB_CLIENT_KEY_PATH` | Path to client key file |
| `CB_CA_CERT_PATH` | Path to CA certificate PEM file (optional) |

## Security

### Authentication

- **Basic Auth**: Username/password stored in OpenShift Secrets
- **mTLS**: Client certificate authentication (mount certificates as volumes)

### Access Control

- **Read-only mode** enabled by default (`CB_MCP_READ_ONLY_MODE=true`)
- **Tool disabling** restricts LLM access to specific operations
- **RBAC** on Couchbase database user accounts provides primary security controls
- **NetworkPolicy** restricts ingress and egress traffic

### Security Indicators

- Verified source: Yes (official Couchbase Ecosystem repository)
- Secure endpoint: No (requires TLS configuration)
- SAST: Not documented
- Read-only tools: Configurable (read-only mode default)

## Container Image

- **Image**: `quay.io/mcp-servers/mcp-server-couchbase:runnable@sha256:935e862575d00d2e808d7358add0b20c512c0882247fee51b65a395a26acc899`
- **Base Image**: Red Hat UBI8 Python 3.12
- **Architecture**: linux/amd64 only
- **Created**: 2025-10-01

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes |
| linux/arm64 | No |
| linux/s390x | No |
| linux/ppc64le | No |

Multi-arch support: No (single-arch image, amd64 only)

## References

- [GitHub Repository](https://github.com/Couchbase-Ecosystem/mcp-server-couchbase)
- [PyPI Package](https://pypi.org/project/couchbase-mcp-server/)
- [Couchbase Documentation](https://www.couchbase.com/documentation/)
- [Container Image](https://quay.io/repository/mcp-servers/mcp-server-couchbase)
