# MongoDB MCP Server

## Overview

The MongoDB MCP Server enables AI assistants to interact with MongoDB databases and MongoDB Atlas clusters. It provides comprehensive database operations, Atlas cluster management, performance analysis, query execution, and data export capabilities.

**Provider**: MongoDB, Inc.
**License**: Apache-2.0
**Runtime**: Node.js 20.19.0+
**Base Image**: Red Hat UBI 9

## Capabilities

### Tools (39 total)

#### Atlas Management Tools (13)

| Tool | Access Type | Description |
|------|------------|-------------|
| `atlas-connect-cluster` | execute | Connect to MongoDB Atlas cluster |
| `atlas-create-access-list` | read_write | Allow IP/CIDR ranges to access Atlas clusters |
| `atlas-create-db-user` | read_write | Create an Atlas database user |
| `atlas-create-free-cluster` | read_write | Create a free Atlas cluster |
| `atlas-get-performance-advisor` | read_only | Retrieve performance suggestions and index recommendations |
| `atlas-inspect-access-list` | read_only | Inspect IP/CIDR access list |
| `atlas-inspect-cluster` | read_only | Inspect metadata of an Atlas cluster |
| `atlas-list-alerts` | read_only | List Atlas alerts |
| `atlas-list-clusters` | read_only | List Atlas clusters |
| `atlas-list-db-users` | read_only | List Atlas database users |
| `atlas-list-orgs` | read_only | List Atlas organizations |
| `atlas-list-projects` | read_only | List Atlas projects |

#### Atlas Local Tools (4)

| Tool | Access Type | Description |
|------|------------|-------------|
| `atlas-local-connect-deployment` | execute | Connect to a local Atlas deployment |
| `atlas-local-create-deployment` | read_write | Create a local Atlas deployment |
| `atlas-local-delete-deployment` | read_write | Delete a local Atlas deployment |
| `atlas-local-list-deployments` | read_only | List local Atlas deployments |

#### Database Tools (22)

| Tool | Access Type | Description |
|------|------------|-------------|
| `aggregate` | read_only | Run aggregation against a collection |
| `collection-indexes` | read_only | Describe indexes for a collection |
| `collection-schema` | read_only | Describe schema for a collection |
| `collection-storage-size` | read_only | Get size of a collection |
| `connect` | execute | Connect to a MongoDB instance |
| `count` | read_only | Count documents with optional filtering |
| `create-collection` | read_write | Create a new collection |
| `create-index` | read_write | Create an index for a collection |
| `db-stats` | read_only | Return database usage statistics |
| `delete-many` | read_write | Remove documents matching a filter |
| `drop-collection` | read_write | Remove a collection from the database |
| `drop-database` | read_write | Remove a database and its data files |
| `drop-index` | read_write | Drop an index |
| `explain` | read_only | Return query execution plan statistics |
| `export` | read_only | Export query results in EJSON format |
| `find` | read_only | Run a find query |
| `insert-many` | read_write | Insert documents into a collection |
| `list-collections` | read_only | List all collections in a database |
| `list-databases` | read_only | List all databases |
| `mongodb-logs` | read_only | Return recent mongod events |
| `rename-collection` | read_write | Rename a collection |
| `switch-connection` | execute | Switch to a different connection |
| `update-many` | read_write | Update documents matching a filter |

### Transport Modes

| Transport | Port | Endpoint | Status |
|-----------|------|----------|--------|
| stdio | N/A | N/A | Default |
| HTTP | 9002 (configurable) | `/` | Supported (Recommended for OpenShift) |

### Resources

- `config://config` - Server configuration (redacted)
- `debug://mongodb` - Connectivity diagnostics
- `exported-data://{name}` - Access exported query results

## Deployment

This server supports HTTP transport, making it suitable for OpenShift deployment.

### Container Image

```
quay.io/mcp-servers/mongodb-mcp-server:10-01-2025@sha256:db0af62ed8a85eb694969c167031129cfec7c6e12ab59fbb79317e7702355079
```

- **Architecture**: linux/amd64 only
- **Base Image**: registry.redhat.io/ubi9/ubi

### Prerequisites

- MongoDB database instance or Atlas cluster
- MongoDB connection string
- Optional: Atlas Service Account credentials for Atlas management tools

### Quick Start (Docker)

```bash
docker run -p 9002:9002 \
  -e MDB_MCP_CONNECTION_STRING='mongodb+srv://user:pass@cluster.mongodb.net/db' \
  -e MDB_MCP_READ_ONLY=true \
  quay.io/mcp-servers/mongodb-mcp-server:10-01-2025@sha256:db0af62ed8a85eb694969c167031129cfec7c6e12ab59fbb79317e7702355079 \
  --transport http --httpHost 0.0.0.0 --httpPort 9002 --readOnly
```

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for complete OpenShift deployment instructions.

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `MDB_MCP_CONNECTION_STRING` | Secret | MongoDB connection URI |

### Optional Environment Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `MDB_MCP_API_CLIENT_ID` | Secret | N/A | Atlas Service Account Client ID |
| `MDB_MCP_API_CLIENT_SECRET` | Secret | N/A | Atlas Service Account Client Secret |
| `MDB_MCP_READ_ONLY` | Config | `false` | Enable read-only mode |
| `MDB_MCP_HTTP_BODY_LIMIT` | Config | `102400` | Max HTTP request body size (bytes) |
| `MDB_MCP_HTTP_RESPONSE_TYPE` | Config | `sse` | Response format (sse or json) |

## Security

- **Read-Only Mode**: Use `--readOnly` flag to disable write operations in production
- **Credential Management**: Connection strings stored in Kubernetes Secrets
- **Header Validation**: Use `--httpHeaders` for request authentication
- **Network Isolation**: NetworkPolicy restricts traffic
- **Base Image**: Built on Red Hat UBI 9

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes |
| linux/arm64 | No |
| linux/s390x | No |
| linux/ppc64le | No |

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
