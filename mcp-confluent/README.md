# Confluent Kafka MCP Server (mcp-confluent)

## Overview

The Confluent Kafka MCP Server enables AI assistants to interact with Confluent Cloud REST APIs. It provides tools for managing Kafka topics, connectors, Flink SQL statements, Schema Registry, and Tableflow resources through natural language.

- **Provider**: Confluent, Inc.
- **Server ID**: `mcp-confluent`
- **Container Image**: `quay.io/mcp-servers/mcp-confluent:10-2-2025@sha256:314b69a43629a68c5075e33b05949f6c2d21eaa0534aa8e169c98940fa86aba4`
- **Base Image**: Red Hat UBI 9 / Node.js 20
- **Architecture**: linux/amd64 (single-arch)
- **Transport**: stdio (default), HTTP, SSE
- **Deployment**: OpenShift compatible (HTTP/SSE transport)

## Capabilities

This server exposes **46 tools** across the following categories:

### Kafka Topic Management (6 tools)
- `list-topics` - Enumerate all topics
- `create-topics` - Provision topics
- `delete-topics` - Remove topics
- `search-topics-by-name` - Search topics by name pattern
- `get-topic-config` - Retrieve topic configuration
- `alter-topic-config` - Alter topic configuration

### Message Operations (2 tools)
- `produce-message` - Produce records with Schema Registry serialization (AVRO, JSON, PROTOBUF)
- `consume-messages` - Consume messages with automatic deserialization

### Tag Management (6 tools)
- `list-tags` - Retrieve all tag definitions
- `create-topic-tags` - Define new tags
- `delete-tag` - Remove tag definitions
- `add-tags-to-topic` - Assign tags to topics
- `search-topics-by-tag` - Find topics by tag
- `remove-tag-from-entity` - Unassign tags

### Flink SQL Management (4 tools)
- `create-flink-statement` - Create and execute Flink SQL
- `list-flink-statements` - List all statements
- `read-flink-statement` - Retrieve statement results
- `delete-flink-statements` - Remove statements

### Flink Catalog & Schema Inspection (5 tools)
- `list-flink-catalogs` - List catalogs
- `list-flink-databases` - List databases in a catalog
- `list-flink-tables` - Enumerate tables
- `describe-flink-table` - Get table schema
- `get-flink-table-info` - Get table metadata

### Flink Statement Diagnostics (4 tools)
- `get-flink-statement-exceptions` - Retrieve recent exceptions
- `check-flink-statement-health` - Aggregate health check
- `detect-flink-statement-issues` - Detect issues via analysis
- `get-flink-statement-profile` - Query Profiler data

### Connector Management (4 tools)
- `list-connectors` - List active connectors
- `read-connector` - Get connector details
- `create-connector` - Create new connector
- `delete-connector` - Delete connector

### Schema Registry (1 tool)
- `list-schemas` - Enumerate all schemas

### Infrastructure (3 tools)
- `list-clusters` - Get all clusters
- `list-environments` - Get all environments
- `read-environment` - Get environment details

### Tableflow Topics (6 tools)
- `create-tableflow-topic` - Create tableflow topic
- `list-tableflow-topics` - List tableflow topics
- `read-tableflow-topic` - Get topic details
- `update-tableflow-topic` - Modify topic config
- `delete-tableflow-topic` - Remove topic
- `list-tableflow-regions` - List available regions

### Tableflow Catalog Integration (5 tools)
- `create-tableflow-catalog-integration` - Create integration
- `list-tableflow-catalog-integrations` - List integrations
- `read-tableflow-catalog-integration` - Get integration details
- `update-tableflow-catalog-integration` - Modify integration
- `delete-tableflow-catalog-integration` - Delete integration

## Deployment

This server supports HTTP and SSE transport modes, making it suitable for OpenShift deployment.

### Prerequisites

- Confluent Cloud account with API access
- API keys for the services you want to use (Kafka, Flink, Schema Registry, etc.)
- MCP API key for HTTP/SSE authentication (generate with `--generate-key`)

### Quick Deploy to OpenShift

```bash
# Create namespace
oc new-project mcp-servers

# Create secrets (edit secret-template.yaml with your values first)
oc apply -f secret-template.yaml

# Create ConfigMap
oc apply -f configmap.yaml

# Create NetworkPolicy
oc apply -f networkpolicy.yaml

# Deploy
oc apply -f deployment.yaml

# Create Service
oc apply -f service.yaml

# Verify
oc get pods -l app=mcp-confluent
```

### Transport Configuration

For OpenShift deployment, the server must be configured with HTTP and/or SSE transport:

```yaml
env:
  - name: HTTP_HOST
    value: "0.0.0.0"  # Required: bind to all interfaces in container
  - name: HTTP_PORT
    value: "8080"
  - name: MCP_ALLOWED_HOSTS
    value: "mcp-confluent,mcp-confluent.mcp-servers.svc.cluster.local"
```

The server must be started with `--transport http,sse` to enable network transport.

### Security

- **MCP_API_KEY**: Required for HTTP/SSE authentication (64-character key)
- **DNS rebinding protection**: Configure MCP_ALLOWED_HOSTS with service hostnames
- **Localhost binding**: Default is 127.0.0.1; must set to 0.0.0.0 for containers
- **Tool filtering**: Supports allow-list and block-list for fine-grained access control

## Configuration

### Required Secrets

| Variable | Description |
|----------|-------------|
| `MCP_API_KEY` | API key for HTTP/SSE authentication |
| `CONFLUENT_CLOUD_API_KEY` | Confluent Cloud platform API key |
| `CONFLUENT_CLOUD_API_SECRET` | Confluent Cloud platform API secret |

### Optional Secrets (service-specific)

| Variable | Description |
|----------|-------------|
| `KAFKA_API_KEY` / `KAFKA_API_SECRET` | Kafka cluster authentication |
| `FLINK_API_KEY` / `FLINK_API_SECRET` | Flink service authentication |
| `SCHEMA_REGISTRY_API_KEY` / `SCHEMA_REGISTRY_API_SECRET` | Schema Registry authentication |
| `TABLEFLOW_API_KEY` / `TABLEFLOW_API_SECRET` | Tableflow service authentication |

### ConfigMap Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTP_HOST` | `127.0.0.1` | Bind address (set to `0.0.0.0` for containers) |
| `HTTP_PORT` | `8080` | HTTP transport port |
| `HTTP_MCP_ENDPOINT_PATH` | `/mcp` | HTTP endpoint path |
| `SSE_MCP_ENDPOINT_PATH` | `/sse` | SSE endpoint path |
| `SSE_MCP_MESSAGE_ENDPOINT_PATH` | `/messages` | SSE message endpoint path |
| `LOG_LEVEL` | `info` | Logging level |
| `BOOTSTRAP_SERVERS` | - | Kafka broker addresses |
| `KAFKA_CLUSTER_ID` | - | Kafka cluster identifier |
| `KAFKA_ENV_ID` | - | Kafka environment ID |

## Resource Requirements

| Profile | CPU | Memory |
|---------|-----|--------|
| Minimal | 100m | 256Mi |
| Recommended | 500m | 512Mi |
| High | 1000m | 1Gi |

## Health Checks

No dedicated HTTP health endpoint is documented. Use TCP socket probe on port 8080 for liveness and readiness checks.

## Architecture Support

- **linux/amd64**: Supported
- **Multi-arch**: Not available (single-arch image only)

Node affinity should be configured in deployment.yaml to ensure scheduling on amd64 nodes.

## External Dependencies

- **Confluent Cloud**: Required for all operations. The server communicates with Confluent Cloud REST APIs over HTTPS.

## Disconnected Environment Considerations

This server requires connectivity to Confluent Cloud REST APIs. It is not suitable for fully disconnected environments unless a Confluent Platform (self-managed) endpoint is configured.

---

**Research Date**: 2026-02-18
**Status**: Ready for OpenShift deployment (HTTP/SSE transport)
