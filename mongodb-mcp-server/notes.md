# Research Notes - MongoDB MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/mongodb-mcp-server
- **Available Tags**: `10-01-2025`
- **No `:latest` tag** - date-based versioning used
- **Digest**: `sha256:db0af62ed8a85eb694969c167031129cfec7c6e12ab59fbb79317e7702355079`
- **Base Image**: `registry.redhat.io/ubi9/ubi:latest` (Red Hat UBI 9, not Python-specific)
- **Build Date**: 2025-10-01T21:07:09Z
- **Git Revision**: `a467c5c3b658cb31bf21105b08df3cffa0f60ca7`
- **Image Size**: ~200MB compressed (relatively small, Node.js-based)

## Architecture Support

- **Architectures**: linux/amd64 only
- **Multi-arch manifest**: Not available (single OCI image manifest)
- **Impact**: Requires node affinity for amd64 nodes

## Transport Mode Validation

- **stdio**: Default transport (no flags needed)
- **HTTP**: Supported via `--transport http --httpHost 0.0.0.0 --httpPort PORT`
- **SSE**: Not a separate transport, but HTTP response type can be set to SSE via `--httpResponseType sse` (default)
- **Evidence**: Official GitHub README documents HTTP transport with configurable host/port
- **Health Check**: Configurable via `--healthCheckHost` and `--healthCheckPort` (separate from main port)
- **Validation Method**: Documentation analysis

## Deployment Suitability

**SUITABLE** for OpenShift remote deployment

**Rationale**:
- HTTP transport with configurable host and port
- Red Hat UBI 9 base image
- Apache-2.0 license (permissive)
- Read-only mode available via `--readOnly`
- Configurable health check endpoint
- Node.js runtime (lightweight)

## Key Findings

1. **Port selection**: Default upstream port is 3000, but per project standards (avoid common ports), using 9002 in deployment. The port is fully configurable via `--httpPort`.

2. **Health check endpoint**: MongoDB MCP uniquely offers a configurable health check server via `--healthCheckHost` and `--healthCheckPort`. This runs on a separate port from the main service.

3. **Three tool categories**:
   - 13 Atlas management tools (require Atlas API credentials)
   - 4 Atlas Local tools (for local development deployments)
   - 22 Database tools (require MongoDB connection string)

4. **Read-only mode**: `--readOnly` flag or `MDB_MCP_READ_ONLY=true` disables write operations. Should be enabled in production.

5. **HTTP response types**: When using HTTP transport, responses can be either SSE (default) or JSON, configurable via `--httpResponseType`.

6. **Header validation**: `--httpHeaders` allows setting required headers for request authentication, providing a basic auth mechanism for the HTTP endpoint.

7. **Atlas Local tools may not work in container**: Atlas Local tools create Docker deployments, which would require Docker-in-Docker or privileged access in OpenShift. These tools are primarily for local development.

8. **Resources available**: Server exposes MCP resources for configuration inspection, debug diagnostics, and exported data access.

## Open Questions

- Whether health check endpoint provides HTTP health response or just TCP
- Atlas Local tools behavior in containerized environment (likely non-functional)
- Exact Node.js version bundled in the UBI9-based container

## Decisions Made

1. **Port**: 9002 (avoids common port 3000 per project standards)
2. **Read-only mode**: Enabled via `--readOnly` flag
3. **Health checks**: TCP socket probes on port 9002 (health check endpoint could be configured separately if needed)
4. **Architecture**: amd64-only, node affinity required
5. **Transport**: HTTP with SSE response type (default)
6. **Atlas tools**: Documented but Atlas API credentials are optional

## Research Date

- **Date**: 2026-02-18
- **Researcher**: Claude Code (researching-mcp-servers skill)
- **Method**: Documentation analysis + container inspection via skopeo
