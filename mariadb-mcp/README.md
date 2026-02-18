# MCP MariaDB Server

## Overview

The MariaDB MCP Server provides a Model Context Protocol interface for managing and querying MariaDB databases. It supports standard SQL operations, schema inspection, and optional vector/embedding-based semantic search using OpenAI, Google Gemini, or Hugging Face models.

**Provider**: MariaDB Corporation
**License**: MIT
**Language**: Python 3.11
**Base Image**: Red Hat UBI 9 (Python 3.11)

## Capabilities

### Tools (11 total)

#### Standard Database Tools (6)

| Tool | Access Type | Description |
|------|------------|-------------|
| `list_databases` | read_only | Enumerate all accessible databases |
| `list_tables` | read_only | Show tables in a specified database |
| `get_table_schema` | read_only | Retrieve column definitions, types, and keys |
| `get_table_schema_with_relations` | read_only | Retrieve schema including foreign key relationships |
| `execute_sql` | read_write | Run SQL queries (read-only by default via MCP_READ_ONLY=true) |
| `create_database` | read_write | Create a new database |

#### Vector Store Tools (5, require EMBEDDING_PROVIDER)

| Tool | Access Type | Description |
|------|------------|-------------|
| `create_vector_store` | read_write | Initialize embedding storage with configurable distance functions |
| `delete_vector_store` | read_write | Remove a vector store table |
| `list_vector_stores` | read_only | Display available vector stores |
| `insert_docs_vector_store` | read_write | Batch insert documents with optional metadata |
| `search_vector_store` | read_only | Perform semantic similarity search |

### Transport Modes

| Transport | Port | Endpoint | Status |
|-----------|------|----------|--------|
| stdio | N/A | N/A | Default |
| SSE | 9001 | `/sse` | Supported |
| HTTP | 9001 | `/mcp` | Supported (Recommended for OpenShift) |

### Supported Embedding Providers

- OpenAI (requires `OPENAI_API_KEY`)
- Google Gemini (requires `GEMINI_API_KEY`)
- Hugging Face open models (requires `HF_MODEL`)

## Deployment

This server supports HTTP and SSE transports, making it suitable for OpenShift deployment.

### Container Image

```
quay.io/mcp-servers/mariadb-mcp:10-3-2025@sha256:95c179d08dad661bfb8fc0f6959976f9ad3f90d70a8ccb831978958e58bca73e
```

- **Architecture**: linux/amd64 only
- **Base Image**: registry.access.redhat.com/ubi9/python-311
- **Size Warning**: Large image (~8GB+ compressed) due to bundled Hugging Face model layers

### Prerequisites

- MariaDB database instance accessible from OpenShift cluster
- Database user with appropriate permissions
- Optional: API key for embedding provider (OpenAI, Gemini)

### Quick Start (Docker)

```bash
docker run -p 9001:9001 \
  -e DB_HOST=mariadb.example.com \
  -e DB_USER=mcp_user \
  -e DB_PASSWORD=secure_password \
  -e MCP_READ_ONLY=true \
  quay.io/mcp-servers/mariadb-mcp:10-3-2025@sha256:95c179d08dad661bfb8fc0f6959976f9ad3f90d70a8ccb831978958e58bca73e \
  --transport http --host 0.0.0.0 --port 9001 --path /mcp
```

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for complete OpenShift deployment instructions.

**Summary of manifests**:
- `deployment.yaml` - Deployment with HTTP transport on port 9001
- `service.yaml` - ClusterIP Service exposing port 9001
- `secret-template.yaml` - Template for database credentials
- `configmap.yaml` - Non-sensitive configuration
- `networkpolicy.yaml` - Network isolation policy

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `DB_HOST` | Config | MariaDB server hostname |
| `DB_USER` | Secret | MariaDB username |
| `DB_PASSWORD` | Secret | MariaDB password |

### Optional Environment Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `DB_PORT` | Config | `3306` | MariaDB server port |
| `DB_NAME` | Config | N/A | Default database name |
| `DB_CHARSET` | Config | N/A | Character encoding |
| `DB_SSL` | Config | `false` | Enable SSL/TLS connection |
| `MCP_READ_ONLY` | Config | `true` | Enforce read-only mode |
| `MCP_MAX_POOL_SIZE` | Config | `10` | Connection pool size |
| `EMBEDDING_PROVIDER` | Config | N/A | Embedding provider (openai, gemini, huggingface) |
| `OPENAI_API_KEY` | Secret | N/A | OpenAI API key for embeddings |
| `GEMINI_API_KEY` | Secret | N/A | Gemini API key for embeddings |
| `HF_MODEL` | Config | N/A | Hugging Face model identifier |
| `ALLOWED_HOSTS` | Config | `localhost,127.0.0.1` | Allowed hosts for connections |

### Command-Line Arguments

| Argument | Values | Description |
|----------|--------|-------------|
| `--transport` | `stdio`, `sse`, `http` | Transport protocol mode |
| `--host` | IP address | Listen address (use `0.0.0.0` for container) |
| `--port` | Port number | Listen port (default: 9001) |
| `--path` | URL path | HTTP endpoint path (default: `/mcp`) |

## Security

- **Read-Only Mode**: `MCP_READ_ONLY=true` (default) restricts to SELECT, SHOW, DESCRIBE queries
- **Credential Management**: DB_USER and DB_PASSWORD stored in Kubernetes Secrets
- **SSL/TLS Support**: Configure DB_SSL and related variables for encrypted connections
- **Network Isolation**: NetworkPolicy restricts traffic to authorized clients
- **Base Image**: Built on Red Hat UBI 9 for enterprise compliance
- **ALLOWED_HOSTS**: Must be configured to accept connections in containerized environments

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes |
| linux/arm64 | No |
| linux/s390x | No |
| linux/ppc64le | No |

Multi-arch manifest: Not available. Node affinity should be used in deployment.

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
