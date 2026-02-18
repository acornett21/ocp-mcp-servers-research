# YugabyteDB MCP Server

## Overview

The YugabyteDB MCP Server enables LLMs to interact directly with YugabyteDB databases via the Model Context Protocol (MCP). It provides read-only SQL query execution and database schema summarization capabilities.

- **Provider**: Yugabyte
- **License**: Apache-2.0
- **Repository**: https://github.com/yugabyte/yugabytedb-mcp-server
- **Transport**: stdio (default), HTTP (for remote/OpenShift deployment)
- **HTTP Port**: 8000
- **MCP Endpoint**: `/mcp`
- **Language**: Python 3.10 (with uv package manager)

## Deployment Suitability

**SUITABLE for OpenShift deployment** -- The server supports HTTP transport mode via the `--transport http` flag or `YB_MCP_TRANSPORT=http` environment variable. Supports both stateful and stateless modes.

> **Note**: The Quay.io registry was experiencing 504 Gateway Timeout errors during research. Image availability and tag information could not be confirmed. Building from source may be required.

## Capabilities

| Tool | Description | Access |
|------|-------------|--------|
| `summarize_database` | Lists all tables including schema and row counts | read_only |
| `run_read_only_query` | Runs read-only SQL queries, returns JSON results | read_only |

Both tools are **read-only** -- no data modification is possible.

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `YUGABYTEDB_URL` | secret | YugabyteDB connection string (e.g., `dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=pass`) |
| `YB_MCP_TRANSPORT` | config | Transport mode: `http` for OpenShift deployment |

### Optional Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `YB_MCP_STATELESS_HTTP` | config | Enable stateless HTTP mode (recommended for k8s) |
| `YB_AWS_SSL_ROOT_CERT_SECRET_ARN` | secret | AWS Secrets Manager ARN for TLS cert |
| `YB_AWS_SSL_ROOT_CERT_KEY` | config | JSON key selecting cert from AWS secret |
| `YB_SSL_ROOT_CERT_PATH` | config | Filesystem path for TLS root cert (default: /tmp/yb-root.crt) |
| `YB_AWS_SSL_ROOT_CERT_SECRET_REGION` | config | AWS region for Secrets Manager |

## Deployment to OpenShift

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete deployment guide.

### Quick Start

```bash
# Create namespace
oc new-project mcp-servers || oc project mcp-servers

# Create secret with YugabyteDB connection string
oc create secret generic yugabytedb-mcp-server-credentials \
  --from-literal=yugabytedb-url="dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=YOUR_PASSWORD" \
  -n mcp-servers

# Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers
```

## Security

- All tools are read-only (no data modification)
- Database credentials stored in Kubernetes Secrets
- Supports TLS connections via root certificate configuration
- No privileged access required
- NetworkPolicy restricts ingress/egress

## Architecture Support

- `linux/amd64` (from upstream Dockerfile base image python:3.10-slim)
- Multi-arch manifest: Unknown (Quay unavailable during research)

## Known Issues

1. **Quay.io unavailable**: Registry returning 504 errors. Tags and image status unknown.
2. **Upstream Dockerfile runs as root**: No USER directive. OpenShift SCC will enforce non-root.
3. **Hardcoded credentials in Dockerfile**: Upstream Dockerfile sets YUGABYTEDB_URL with credentials. Override in deployment via Secret.
4. **Small tool set**: Only 2 tools (summarize_database, run_read_only_query). Suitable for basic database interaction.

## References

- [GitHub Repository](https://github.com/yugabyte/yugabytedb-mcp-server)
- [YugabyteDB Documentation](https://docs.yugabyte.com/)
- [Quay.io Image](https://quay.io/repository/mcp-servers/yugabytedb-mcp-server) (status unknown)
