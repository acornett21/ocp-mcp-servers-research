# Prisma AIRS MCP Server

## Overview

The Prisma AIRS MCP Server is a security-enhanced MCP relay/proxy that provides real-time AI threat protection for MCP clients. Built with Palo Alto Networks' Prisma AIRS AI Runtime API Intercept, it sits between MCP clients and downstream MCP servers, scanning all tool descriptions, call parameters, and responses to detect and block threats.

**This is NOT a standard data-access MCP server** - it is a security intermediary that protects other MCP server interactions.

**Provider**: Palo Alto Networks
**License**: Polyform Internal Use License 1.0.0 (not open source)
**Container Image**: `quay.io/mcp-servers/prisma-airs-mcp` (tag/digest pending verification)
**Source**: https://github.com/PaloAltoNetworks/pan-mcp-relay

## How It Works

The Prisma AIRS MCP server acts as a relay/proxy:

1. MCP clients connect to the Prisma AIRS relay instead of directly to MCP servers
2. The relay forwards requests to downstream MCP servers
3. All tool descriptions, parameters, and responses are scanned through Prisma AIRS
4. Threats are blocked (prompt injections, malicious URLs, sensitive data, etc.)
5. Clean responses are returned to the MCP client

## Security Capabilities

The relay detects and blocks:
- Prompt injections
- Malicious URLs
- Insecure outputs
- AI agentic threats
- Sensitive data loss (DLP)
- Tool description manipulation

## Tools

| Tool | Description | Access Type |
|------|-------------|-------------|
| `pan_inline_scan` | Scans text through Prisma AIRS threat detection, returns allow/block | read_only |

The relay also proxies all tools from configured downstream MCP servers.

## Transport Modes

| Transport | Port | Status | Notes |
|-----------|------|--------|-------|
| stdio | N/A | Supported | Default mode |
| HTTP | 8000 | Supported | **Recommended for OpenShift** |
| SSE | 8000 | Supported | Backwards compatibility |

## Deployment

This server supports **HTTP transport** and is suitable for OpenShift deployment.

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed step-by-step deployment instructions.

Quick overview:
1. Create namespace and secrets for Prisma AIRS API key
2. Apply ConfigMap with transport and profile configuration
3. Deploy the MCP relay with HTTP transport
4. Create Service to expose port 8000
5. Apply NetworkPolicy
6. Configure downstream MCP servers

### Local Development

```bash
# Using HTTP transport
pan-mcp-relay --transport http --host 0.0.0.0 --port 8000

# With environment variables
export PRISMA_AIRS_API_KEY=your-api-key
export PRISMA_AIRS_AI_PROFILE=your-profile
export MCP_RELAY_TRANSPORT=http
export MCP_RELAY_HOST=0.0.0.0
pan-mcp-relay
```

## Configuration

### Required Environment Variables

| Variable | Description | Source |
|----------|-------------|--------|
| `PRISMA_AIRS_API_KEY` | API key for Prisma AIRS | Secret |
| `PRISMA_AIRS_AI_PROFILE` | AI security profile name | ConfigMap |
| `MCP_RELAY_TRANSPORT` | Transport mode (`http`) | ConfigMap |
| `MCP_RELAY_HOST` | Bind address (`0.0.0.0`) | ConfigMap |

### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MCP_RELAY_PORT` | HTTP port | `8000` |
| `PRISMA_AIRS_API_ENDPOINT` | API endpoint URL | `https://service.api.aisecurity.paloaltonetworks.com` |
| `MCP_RELAY_TOOL_CACHE_TTL` | Tool cache TTL (seconds) | `86400` |
| `MCP_RELAY_MAX_SERVERS` | Max downstream servers | `32` |
| `MCP_RELAY_MAX_TOOLS` | Max tools | `64` |
| `MCP_RELAY_LOG_LEVEL` | Log level | `INFO` |

### Regional API Endpoints

| Region | Endpoint |
|--------|----------|
| US | `https://service.api.aisecurity.paloaltonetworks.com` |
| EU | `https://service-de.api.aisecurity.paloaltonetworks.com` |
| IN | `https://service-in.api.aisecurity.paloaltonetworks.com` |
| SG | `https://service-sg.api.aisecurity.paloaltonetworks.com` |

### Resource Recommendations

| Tier | CPU | Memory |
|------|-----|--------|
| Minimal | 100m | 128Mi |
| Recommended | 250m | 256Mi |
| High | 500m | 512Mi |

## Security

- Requires Prisma AIRS subscription and API key
- Polyform Internal Use License (review terms before deployment)
- All MCP traffic scanned for threats
- Credentials managed via Kubernetes Secrets
- NetworkPolicy for network isolation

## Architecture Support

- **linux/amd64**: Assumed (verification pending due to Quay outage)

**Note**: Image tag and digest could not be verified during research due to Quay.io 502/504 errors. Must be updated when registry is available.

## External Dependencies

- **Prisma AIRS API** - Required for threat detection (HTTPS)
- **Downstream MCP Servers** - At least one MCP server to proxy

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
