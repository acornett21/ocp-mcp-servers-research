# Research Notes - MCP MariaDB Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/mariadb-mcp
- **Available Tags**: `10-01-2025`, `10-3-2025`
- **Selected Tag**: `10-3-2025` (most recent)
- **No `:latest` tag** - date-based versioning used
- **Digest**: `sha256:95c179d08dad661bfb8fc0f6959976f9ad3f90d70a8ccb831978958e58bca73e`
- **Base Image**: `registry.access.redhat.com/ubi9/python-311:latest` (Red Hat UBI 9)
- **Build Date**: 2025-10-03T20:34:43Z
- **Git Revision**: `4165370eda504ef2313abb39897caf5753aefd58`
- **Image Size**: Very large (~8GB+ compressed) due to bundled Hugging Face model layers in two massive layers (~4.3GB each)

## Architecture Support

- **Architectures**: linux/amd64 only
- **Multi-arch manifest**: Not available (single OCI image manifest)
- **Impact**: Requires node affinity for amd64 nodes in OpenShift deployments

## Transport Mode Validation

- **stdio**: Default transport (no flags needed)
- **SSE**: Supported via `--transport sse --host 0.0.0.0 --port 9001`
- **HTTP**: Supported via `--transport http --host 0.0.0.0 --port 9001 --path /mcp`
- **Evidence**: Official README explicitly documents all three transport modes with CLI examples
- **Configurable**: Host, port, and path are all configurable via command-line arguments
- **Validation Method**: Documentation analysis

## Deployment Suitability

**SUITABLE** for OpenShift remote deployment

**Rationale**:
- HTTP transport on configurable port at `/mcp` endpoint
- SSE transport on configurable port at `/sse` endpoint
- Red Hat UBI 9 base image (enterprise-ready)
- MIT license (permissive)
- MariaDB is a strategic Red Hat partner
- Read-only mode available by default (MCP_READ_ONLY=true)

## Key Findings

1. **Large image size**: The container image is approximately 8GB+ compressed due to bundled Hugging Face model layers. This will impact initial pull time and registry storage. Consider using `imagePullPolicy: IfNotPresent` to avoid repeated pulls.

2. **Vector search is optional**: The 5 vector store tools only activate when an EMBEDDING_PROVIDER environment variable is configured. Without it, only the 6 standard database tools are available.

3. **ALLOWED_HOSTS configuration**: By default, ALLOWED_HOSTS restricts to `localhost,127.0.0.1`. For OpenShift deployment, this must be updated to include the service name or use `0.0.0.0` to accept connections from within the cluster.

4. **Read-only mode is default**: MCP_READ_ONLY defaults to `true`, which restricts execute_sql to SELECT, SHOW, and DESCRIBE queries. This is appropriate for production.

5. **SSL/TLS support**: The server supports SSL/TLS connections to MariaDB via DB_SSL and related environment variables. This should be enabled in production environments.

6. **Connection pooling**: MCP_MAX_POOL_SIZE defaults to 10 connections, configurable for different workload patterns.

7. **Port selection**: Default examples use port 9001, which avoids conflicts with common development ports (8080, 3000, 4501).

8. **No health check endpoint**: No dedicated health endpoint documented. TCP socket probes on the configured port should be used.

## Open Questions

- Exact memory requirements when using Hugging Face embeddings locally (model loaded into memory)
- Whether ALLOWED_HOSTS needs explicit configuration or if binding to 0.0.0.0 is sufficient
- Compatibility with specific MariaDB versions (documentation mentions VECTOR type which requires MariaDB 11.7+)

## Decisions Made

1. **Recommended transport**: HTTP with `--transport http --host 0.0.0.0 --port 9001 --path /mcp`
2. **Port**: 9001 (avoids common port conflicts per project standards)
3. **Read-only mode**: Enabled by default (MCP_READ_ONLY=true)
4. **Health checks**: TCP socket probes on port 9001
5. **Architecture**: amd64-only, node affinity required
6. **Embedding provider**: Not configured by default (optional feature)

## Research Date

- **Date**: 2026-02-18
- **Researcher**: Claude Code (researching-mcp-servers skill)
- **Method**: Documentation analysis + container inspection via skopeo
