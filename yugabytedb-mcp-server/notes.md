# Research Notes - YugabyteDB MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/yugabytedb-mcp-server
- **Status**: CONFIRMED
- **Tag**: `10-2-2025`
- **Digest**: `sha256:c0eb1104c3860ad6532e4c6bfd7287a6fe0d782c5f3d472d7b512c5a5d61ea0d`
- **Base Image**: UBI9
- **Full URI**: `quay.io/mcp-servers/yugabytedb-mcp-server:10-2-2025@sha256:c0eb1104c3860ad6532e4c6bfd7287a6fe0d782c5f3d472d7b512c5a5d61ea0d`
- **Previous Issue**: Quay.io returned 504 Gateway Timeout during initial research. This was caused by rate limiting from concurrent access to the registry, not broken images.
- **Upstream Dockerfile**: Uses `python:3.10-slim`, but the Quay image uses UBI9 as base
  - EXPOSE 8000
  - Entry: `uv --verbose run src/server.py`
  - Does NOT set a non-root user (OpenShift SCC will enforce)
  - WARNING: Hardcodes YUGABYTEDB_URL with credentials in ENV -- must override

## Architecture Support

- **Architecture**: linux/amd64 (confirmed)
- **Multi-arch**: No
- **Base Image**: UBI9

## Transport Mode Validation

- **stdio**: Default mode, used for local IDE integrations
- **HTTP (Streamable)**: Supported via `--transport http` flag or `YB_MCP_TRANSPORT=http` env var
  - Port: 8000 (matches Dockerfile EXPOSE)
  - MCP endpoint: `/mcp`
  - Supports stateful (default) and stateless modes
  - Stateless mode: `--stateless-http` flag or `YB_MCP_STATELESS_HTTP=true`
  - Stateless recommended for Kubernetes (no session state required)
  - **Confirmed via GitHub README documentation**

## Deployment Suitability

SUITABLE for OpenShift deployment (HTTP transport)

**Rationale**:
- HTTP transport on configurable port 8000
- Stateless mode eliminates session management complexity
- Python runtime is lightweight for containerized deployment
- Read-only tool set minimizes security risk

**Blockers**:
- Upstream Dockerfile runs as root and hardcodes credentials
- Must override YUGABYTEDB_URL with Secret in deployment

## Tool Set

Only 2 tools -- this is a simple, focused MCP server:
1. `summarize_database` -- Schema discovery (read-only)
2. `run_read_only_query` -- SQL execution (read-only, SELECT only)

Both tools are strictly read-only, making this server low-risk for deployment.

## Security Notes

- Connection string (`YUGABYTEDB_URL`) contains database credentials
- MUST store in Kubernetes Secret, never in ConfigMap
- Supports TLS via root certificate configuration (AWS Secrets Manager or file path)
- Read-only access only -- no data modification possible
- Upstream Dockerfile has hardcoded credentials (YUGABYTEDB_URL ENV) -- override in deployment

## Comparison with Similar Servers

Compared to other database MCP servers in the catalog:
- **vs MariaDB MCP**: YugabyteDB has 2 tools vs MariaDB's 11 (simpler)
- **vs Postgres MCP Pro**: YugabyteDB has 2 tools vs EDB's 10 (simpler)
- **vs MongoDB MCP**: YugabyteDB has 2 tools vs MongoDB's 39 (much simpler)
- YugabyteDB is PostgreSQL-compatible, so users familiar with PostgreSQL will find it natural

## Open Questions

1. Should we document YugabyteDB Aeon (managed) as a recommended deployment target?

## Quay.io Rate Limiting Resolution

The Quay.io 504 Gateway Timeout errors encountered during initial research on 2026-02-18 were caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working with tag `10-2-2025` and digest `sha256:c0eb1104c3860ad6532e4c6bfd7287a6fe0d782c5f3d472d7b512c5a5d61ea0d`.

## Decisions Made

1. **Transport**: HTTP mode via --transport http confirmed suitable for OpenShift
2. **Port**: Using default 8000 (matches Dockerfile EXPOSE)
3. **Mode**: Stateless HTTP recommended for Kubernetes (YB_MCP_STATELESS_HTTP=true)
4. **Image**: Quay image confirmed working with tag `10-2-2025` and SHA256 digest
5. **Architecture**: linux/amd64 (confirmed)
6. **Credentials**: YUGABYTEDB_URL in Secret (overrides Dockerfile hardcoded value)

