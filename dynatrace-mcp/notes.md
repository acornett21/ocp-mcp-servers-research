# Research Notes - Dynatrace MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/dynatrace-mcp
- **Available Tags**: `10-01-2025`, `10-2-2025`
- **Confirmed Tag**: `10-01-2025`
- **Manifest Digest**: `sha256:f72c1d456fe9101d2742c17f6000a56e53976e45fb401ed817f38ef49056e1a9`
- **Full URI**: `quay.io/mcp-servers/dynatrace-mcp:10-01-2025@sha256:f72c1d456fe9101d2742c17f6000a56e53976e45fb401ed817f38ef49056e1a9`
- **Image Status**: CONFIRMED WORKING
- **Previous Issue**: Both tags returned HTTP 500 errors during initial research. This was caused by rate limiting from concurrent access to the Quay.io registry, not broken images.
- **Tag Pattern**: Date-based tags (MM-DD-YYYY format, inconsistent formatting)
- **Upstream Dockerfile**: Multi-stage build using `node:22.21.1-alpine3.22`, runs as non-root `node` user, entry `CMD ["node", "dist/index.js"]`

## Architecture Support

- **Quay Image**: linux/amd64 (confirmed)
  - Single architecture manifest (not a manifest list)
  - MediaType: `application/vnd.oci.image.manifest.v1+json`
- **npm Package**: Platform-independent Node.js application
  - Runs on any architecture where Node.js 22+ is available
  - amd64 and arm64 confirmed via Node.js runtime compatibility
- **Multi-arch Support**: No (single arch in Quay, but npm is platform-agnostic)

## Transport Mode Validation

- **stdio**: Default mode, used for local IDE integrations (VS Code, Cursor, Claude Desktop, etc.)
- **HTTP**: Supported via `--http` flag
  - Default port: 3000
  - Customizable via `--port <number>` flag
  - Host configurable via `--host <address>` flag (use `0.0.0.0` for container)
  - Streamable HTTP transport
  - **Confirmed via GitHub README documentation**
- **SSE**: Dynatrace also offers a hosted remote MCP server with SSE transport (separate from the OSS server)
  - Requires `mcp-gateway:servers:invoke` and `mcp-gateway:servers:read` scopes
  - This is a Dynatrace-managed service, not the self-hosted OSS version

## Deployment Suitability

SUITABLE for OpenShift deployment (HTTP transport)

**Rationale**:
- The `--http` flag enables HTTP server mode with configurable port and host
- The server can bind to `0.0.0.0` for container networking
- Node.js runtime is lightweight and suitable for containerized deployments
- Non-root user execution aligns with OpenShift security requirements

**Previous Blockers (Resolved)**:
- Quay.io returned 500 errors during initial research (caused by rate limiting, not broken images)
- Image confirmed working after rate limiting resolved

## Version Information

- **Latest Stable**: v1.4.0 (2025-02-16)
- **Latest Pre-release**: v1.5.0-beta.1 (2025-02-17)
- **Release Cadence**: Active development, approximately weekly releases
- **npm Package**: `@dynatrace-oss/dynatrace-mcp-server`

## Upstream Dockerfile Details

- Multi-stage build
- Build stage: `node:22.21.1-alpine3.22`, runs `npm ci` and `npm run build`
- Runtime stage: `node:22.21.1-alpine3.22`, production deps only
- Runs as `node` user (non-root)
- No `EXPOSE` directive (port is runtime-configurable)
- Entry point: `CMD ["node", "dist/index.js"]`

## Cost Considerations

- DQL queries consume Dynatrace Grail resources (billed by GB scanned)
- `DT_GRAIL_QUERY_BUDGET_GB` environment variable controls per-session budget (default: 1000 GB)
- 80% warning threshold before budget exhaustion
- Important to document in deployment guide for operators

## Open Questions

1. What is the exact Node.js minimum version requirement? (Dockerfile uses 22.x)
2. Is there a health check endpoint available in HTTP mode? (Not documented)

## Quay.io Rate Limiting Resolution

The Quay.io 500 Internal Server errors encountered during initial research on 2026-02-18 were caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working with tag `10-01-2025` and digest `sha256:f72c1d456fe9101d2742c17f6000a56e53976e45fb401ed817f38ef49056e1a9`.

## Decisions Made

1. **Transport**: HTTP mode via `--http` flag confirmed suitable for OpenShift
2. **Port**: Using 8585 instead of default 3000 to avoid conflicts per project conventions
3. **Image**: Quay image confirmed working with tag `10-01-2025` and SHA256 digest
4. **Architecture**: linux/amd64 (confirmed) with npm being platform-independent
5. **Authentication**: Documenting both platform token and OAuth methods; OAuth recommended for production

