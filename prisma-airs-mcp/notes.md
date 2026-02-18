# Research Notes - Prisma AIRS MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/prisma-airs-mcp
- **Tag**: `10-06-2025`
- **Manifest Digest**: `sha256:97bf03f9f40d5efbe48c747b7702ffc88b544aa8882b22b4e95d647b258dd318`
- **Base Image**: UBI9 Node.js 20
- **Full URI**: `quay.io/mcp-servers/prisma-airs-mcp:10-06-2025@sha256:97bf03f9f40d5efbe48c747b7702ffc88b544aa8882b22b4e95d647b258dd318`
- **Status**: VERIFIED

### Previous Registry Issue

Quay.io experienced 502/504 errors during the initial research period (2026-02-18). This was caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working.

## Architecture Support

- **Architecture**: linux/amd64 (confirmed)
- **Multi-arch**: No
- **Verification Status**: VERIFIED

## Transport Mode Validation

- **stdio**: Supported (default mode, via --transport=stdio or MCP_RELAY_TRANSPORT=stdio)
- **HTTP**: Supported (via --transport=http or MCP_RELAY_TRANSPORT=http, port 8000)
- **SSE**: Supported (via --transport=sse or MCP_RELAY_TRANSPORT=sse, port 8000)
- **Validation Evidence**: GitHub README and Palo Alto Networks documentation confirm HTTP/SSE support
- **Decision**: SUITABLE for OpenShift deployment via HTTP transport

### Transport Details

The relay uses command flags or environment variables:
- `--transport http` or `MCP_RELAY_TRANSPORT=http` - Streamable HTTP
- `--host 0.0.0.0` or `MCP_RELAY_HOST=0.0.0.0` - Bind address (critical for containers)
- `--port 8000` or `MCP_RELAY_PORT=8000` - HTTP port (default 8000)

**Note**: Default port is 8000, not 8080 like most other servers.

### Health Endpoint

No documented health endpoint found. TCP socket probe on port 8000 recommended.

## Server Architecture

This is a **security relay/proxy**, not a standard data-access MCP server:

1. Sits between MCP clients and downstream MCP servers
2. Proxies all MCP tool interactions through Prisma AIRS threat detection
3. Scans tool descriptions, call parameters, and responses
4. Blocks threats: prompt injections, malicious URLs, sensitive data, etc.
5. Exposes one native tool: `pan_inline_scan` for explicit text scanning

### Two Deployment Models from Palo Alto Networks

1. **Managed MCP Server** (cloud-hosted): Palo Alto Networks hosts the MCP server in their cloud. Clients connect to regional endpoints (US, EU, IN, SG).

2. **pan-mcp-relay** (self-hosted): The relay runs in your infrastructure (or OpenShift) and proxies to downstream MCP servers. This is what the Quay image contains.

## Deployment Suitability

**SUITABLE** for OpenShift deployment

**Rationale**:
- HTTP transport explicitly supported
- Self-hosted relay model fits container deployment
- Palo Alto Networks is a strategic Red Hat partner
- Security-focused product adds value to MCP deployment pipeline
- Can be deployed alongside other MCP servers as a security gateway

**Concerns**:
- Polyform Internal Use License (not open source) - requires license review
- Requires Prisma AIRS subscription (commercial dependency)
- No documented health endpoint (TCP probe needed)

## License Considerations

The Polyform Internal Use License 1.0.0 is **not** an open source license. Key restrictions:
- Internal use only
- No redistribution
- No competitive use

Organizations should review license terms with legal counsel before deployment.

## Open Questions

1. Is there a health endpoint not documented?
2. What are the license implications for OpenShift deployment?
3. How does downstream MCP server configuration work in container mode?

## Quay.io Rate Limiting Resolution

The Quay.io 502/504 errors encountered during initial research on 2026-02-18 were caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working with tag `10-06-2025` and digest `sha256:97bf03f9f40d5efbe48c747b7702ffc88b544aa8882b22b4e95d647b258dd318`.

## Decisions Made

1. **Proceed with documentation** despite initial Quay outage - sufficient info from docs
2. **Use port 8000** (not 8080) - matches upstream default
3. **Image verified** - tag `10-06-2025` with SHA256 digest confirmed
4. **TCP socket probe** for health checks (no HTTP health endpoint documented)
5. **Document license restriction** prominently
6. **Note as security relay** not standard MCP server
