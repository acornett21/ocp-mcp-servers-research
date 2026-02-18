# Research Notes - JFrog MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/jfrog-mcp-jfrog
- **Available Tags**: `10-01-2025`, `10-3-2025`, `runnable`
- **Confirmed Tag**: `runnable`
- **Manifest Digest**: `sha256:f46eb6fbda9e644c41ec0e1b3190c8e08522aa7aa66a39a4e6a2875d57f7b707`
- **Full URI**: `quay.io/mcp-servers/jfrog-mcp-jfrog:runnable@sha256:f46eb6fbda9e644c41ec0e1b3190c8e08522aa7aa66a39a4e6a2875d57f7b707`
- **Image Status**: CONFIRMED WORKING
- **Previous Issue**: All tags returned HTTP 500 errors during initial research. This was caused by rate limiting from concurrent access to the Quay.io registry, not broken images.
- **Upstream Dockerfile**: Multi-stage build using `node:current-alpine3.21`, EXPOSE 8080, entry `node dist/index.js`, does NOT set a non-root user (OpenShift SCC will enforce)

## Architecture Support

- **Quay Image**: linux/amd64 (confirmed)
  - Single architecture manifest (not a manifest list)
  - MediaType: `application/vnd.oci.image.manifest.v1+json`
- **Multi-arch Support**: No

## Transport Mode Validation

- **stdio**: Default mode, used for local IDE integrations
- **SSE**: Supported via `TRANSPORT=sse` environment variable
  - Default port: 8080 (configurable via PORT env var)
  - Endpoints available:
    - `/sse` - SSE connection endpoint for MCP clients
    - `/messages` - Client-to-server message submission
    - `/health` - Health check endpoint (returns server status)
    - `/connections` - Connection monitoring
  - Features:
    - Connection tracking with unique IDs
    - Automatic reconnection with exponential backoff
    - CORS support (configurable via CORS_ORIGIN)
    - Structured logging with timestamps and severity levels
    - Performance metrics for tool operations
  - **Confirmed via GitHub README documentation and source code**

## Deployment Suitability

SUITABLE for OpenShift deployment (SSE transport)

**Rationale**:
- SSE transport enables network-based access on configurable port
- Health endpoint at `/health` enables proper probe configuration
- Connection monitoring at `/connections` aids operations
- CORS support enables cross-origin access from web clients
- Express HTTP server architecture is well-suited for containerized deployment

**Advantages over Dynatrace**:
- Has a dedicated `/health` endpoint (Dynatrace does not)
- EXPOSE directive in Dockerfile

**Previous Blockers (Resolved)**:
- Quay.io returned 500 errors during initial research (caused by rate limiting, not broken images)
- Image confirmed working after rate limiting resolved
- Upstream Dockerfile runs as root (no USER directive) -- OpenShift SCC handles this

## Two JFrog MCP Server Versions

1. **Experimental/Community** (`jfrog/mcp-jfrog`):
   - Open source, self-hosted
   - Apache-2.0 license
   - Supports stdio and SSE transport
   - 22 tools across 6 categories
   - Not officially supported by JFrog
   - This is the version in the Quay registry

2. **Official Hosted** (`jfrog/jfrog-mcp-server`):
   - Cloud-managed by JFrog
   - OAuth authentication (no API keys needed)
   - No installation or upgrade required
   - Accessed via `https://<JFROG_PLATFORM_URL>/mcp`
   - Requires JFrog Cloud (SaaS) subscription
   - Tools constantly updated automatically

## Open Questions

1. Should the official hosted version be documented as an alternative deployment option?
2. The upstream Dockerfile does not include a USER directive -- will OpenShift's restricted SCC handle this gracefully?

## Quay.io Rate Limiting Resolution

The Quay.io 500 Internal Server errors encountered during initial research on 2026-02-18 were caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working with tag `runnable` and digest `sha256:f46eb6fbda9e644c41ec0e1b3190c8e08522aa7aa66a39a4e6a2875d57f7b707`.

## Decisions Made

1. **Transport**: SSE mode via TRANSPORT=sse confirmed suitable for OpenShift
2. **Port**: Using default 8080 (matches Dockerfile EXPOSE and is not a common conflict port for this project)
3. **Image**: Quay image confirmed working with tag `runnable` and SHA256 digest
4. **Health Probes**: Use HTTP GET on /health endpoint (available in SSE mode)
5. **Architecture**: linux/amd64 (confirmed)
6. **Official Alternative**: Document the hosted JFrog MCP server as an alternative option

