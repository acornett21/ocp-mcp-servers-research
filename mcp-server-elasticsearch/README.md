# Elasticsearch MCP Server

## Overview

The Elasticsearch MCP Server enables AI agents to interact with Elasticsearch indices through natural language conversations via the Model Context Protocol (MCP). It provides read-only access to Elasticsearch data through five tools: listing indices, retrieving mappings, executing Query DSL searches, performing ES|QL queries, and inspecting shard distribution.

**Provider**: Elastic
**License**: Apache-2.0
**Elasticsearch Compatibility**: 8.x, 9.x
**Container Image**: `quay.io/mcp-servers/mcp-server-elasticsearch:10-01-2025`
**Base Image**: Red Hat UBI 9

> **Deprecation Notice**: This server is deprecated by Elastic and only receives critical security updates. It is superseded by the Elastic Agent Builder's MCP endpoint, available in Elastic 9.2.0+.

## Capabilities

### Tools

| Tool | Description | Access Type |
|------|-------------|-------------|
| `list_indices` | List all available Elasticsearch indices | read_only |
| `get_mappings` | Retrieve field mappings for a specific index | read_only |
| `search` | Execute Elasticsearch queries using Query DSL | read_only |
| `esql` | Perform ES\|QL queries against data | read_only |
| `get_shards` | Retrieve shard distribution information | read_only |

All tools are **read-only** - no data modification operations are exposed.

### Transport Modes

| Transport | Port | Status | Notes |
|-----------|------|--------|-------|
| stdio | N/A | Supported | Default mode for local use |
| Streamable-HTTP | 8080 | Supported | **Recommended for OpenShift** |
| SSE | 8080 | Deprecated | Deprecated in MCP spec |

## Deployment

This server supports **HTTP transport** and is suitable for OpenShift deployment.

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed step-by-step deployment instructions.

Quick overview:
1. Create namespace and secrets for Elasticsearch credentials
2. Apply ConfigMap for non-sensitive configuration
3. Deploy the MCP server with HTTP transport enabled
4. Create Service to expose port 8080
5. Apply NetworkPolicy for security hardening

### HTTP Endpoints

| Path | Purpose |
|------|---------|
| `/mcp` | MCP Streamable-HTTP endpoint |
| `/ping` | Health check endpoint |

### Local Development

```bash
# Using stdio transport
docker run -i --rm \
  -e ES_URL=https://your-elasticsearch:9200 \
  -e ES_API_KEY=your-api-key \
  quay.io/mcp-servers/mcp-server-elasticsearch:10-01-2025 stdio

# Using HTTP transport
docker run --rm \
  -e ES_URL=https://your-elasticsearch:9200 \
  -e ES_API_KEY=your-api-key \
  -p 8080:8080 \
  quay.io/mcp-servers/mcp-server-elasticsearch:10-01-2025 http
```

## Configuration

### Required Environment Variables

| Variable | Description | Source |
|----------|-------------|--------|
| `ES_URL` | Elasticsearch cluster endpoint URL | ConfigMap |
| `ES_API_KEY` | API key authentication (option 1) | Secret |
| `ES_USERNAME` | Username for basic auth (option 2) | Secret |
| `ES_PASSWORD` | Password for basic auth (option 2) | Secret |

**Authentication**: Either `ES_API_KEY` or both `ES_USERNAME` and `ES_PASSWORD` must be provided.

### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ES_SSL_SKIP_VERIFY` | Disable SSL certificate verification | `false` |

### Resource Recommendations

| Tier | CPU | Memory |
|------|-----|--------|
| Minimal | 100m | 128Mi |
| Recommended | 250m | 256Mi |
| High | 500m | 512Mi |

## Security

- All tools are **read-only** - no data modification possible
- Credentials managed via Kubernetes Secrets (never hardcoded)
- NetworkPolicy restricts ingress to MCP port only
- SSL/TLS certificate verification enabled by default
- Apache-2.0 licensed open source
- Base image: Red Hat UBI 9

## Architecture Support

- **linux/amd64**: Supported
- **linux/arm64**: Not available
- **linux/s390x**: Not available
- **linux/ppc64le**: Not available

Single-architecture image (amd64 only). Node affinity configured in deployment manifest.

## External Dependencies

- **Elasticsearch cluster** (8.x or 9.x) accessible via HTTPS
- Valid API key or username/password credentials for authentication

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
