# Research Notes - Postgres MCP Pro (PG Airman)

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/edb-postgres-mcp
- **Available Tags**: Only one tag available: `10-03-2025`
- **No `:latest` tag** - date-based versioning used
- **Digest**: `sha256:91f44f82f68b0329bc10ae17182db8536292748760b80c9d8a20b4c64a6b010c`
- **Base Image**: `registry.access.redhat.com/ubi9/python-312:latest` (Red Hat UBI 9)
- **Build Date**: 2025-10-03T22:09:35Z
- **Git Revision**: `1fb1b6c0bf8a92890e43ac1847c4a7d52c3ca3b9`
- **Note**: `skopeo inspect` returned 500 Internal Server Error for full metadata, but raw manifest was accessible

## Architecture Support

- **Architectures**: linux/amd64 only
- **Multi-arch manifest**: Not available (single OCI image manifest, not manifest list)
- **Impact**: Requires node affinity for amd64 nodes in OpenShift deployments
- **Base image UBI 9 Python 3.12** supports multi-arch but the built image is amd64 only

## Transport Mode Validation

- **stdio**: Default transport (no flag needed)
- **SSE**: Supported via `--transport=sse`, listens on port 8000 at `/sse`
- **Streamable HTTP**: Supported via `--transport=streamable-http`, listens on port 8000 at `/mcp`
- **Evidence**: Official README explicitly documents all three transport modes with examples
- **Validation Method**: Documentation analysis (local testing skipped due to amd64/arm64 mismatch)

## Deployment Suitability

**SUITABLE** for OpenShift remote deployment

**Rationale**:
- Streamable HTTP transport on port 8000 at `/mcp` endpoint
- SSE transport on port 8000 at `/sse` endpoint
- Red Hat UBI 9 base image (enterprise-ready)
- MIT license (permissive, no deployment restrictions)
- EnterpriseDB is a strategic Red Hat partner
- Restricted access mode provides production-safe read-only operation

## Key Findings

1. **Dual transport on same port**: Both SSE and streamable-http use port 8000 but different endpoints (`/sse` vs `/mcp`). Only one transport mode can be active at a time (set via `--transport` flag).

2. **Access modes are critical**: The `--access-mode=restricted` flag should always be used in production to prevent unintended write operations through `execute_sql`.

3. **PostgreSQL extension requirements**: The database being connected to must have `pg_stat_statements` and `hypopg` extensions installed and enabled. Without these, `get_top_queries`, `analyze_workload_indexes`, and `analyze_query_indexes` tools will not function.

4. **Optional LLM integration**: The `OPENAI_API_KEY` environment variable enables experimental LLM-based index tuning. This is optional and not required for core functionality.

5. **pglast SQL parsing**: In restricted mode, SQL queries are parsed using the pglast library to reject COMMIT, ROLLBACK, and other state-changing statements.

6. **No health check endpoint**: The server does not expose a dedicated health check endpoint. TCP socket probes on port 8000 should be used for liveness/readiness checks.

## Open Questions

- Exact resource consumption under load (index analysis on large databases)
- Compatibility with specific MCP Gateway versions
- Whether startup probe is needed (Python cold start time)

## Decisions Made

1. **Recommended transport**: streamable-http (more modern, better fit for OpenShift)
2. **Recommended access mode**: restricted (production safety)
3. **Port**: 8000 (server default, no need to override)
4. **Health checks**: TCP socket probes on port 8000 (no HTTP health endpoint available)
5. **Architecture**: amd64-only, node affinity required in deployment

## Research Date

- **Date**: 2026-02-18
- **Researcher**: Claude Code (researching-mcp-servers skill)
- **Method**: Documentation analysis + container inspection via skopeo
