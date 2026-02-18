# Terraform MCP Server

## Overview

The Terraform MCP Server provides AI models with real-time access to current Terraform provider documentation, modules, and Sentinel policies from the Terraform Registry. It also supports HCP Terraform and Terraform Enterprise workspace management including CRUD operations on workspaces, runs, variables, and policy sets.

**Provider**: HashiCorp
**License**: MPL-2.0
**Container Image**: `quay.io/mcp-servers/terraform-mcp-server:10-03-2025`
**Base Image**: Red Hat UBI 9
**Language**: Go

> **Beta Notice**: This is beta software. Do not use in production environments per HashiCorp guidance.

## Capabilities

### Toolsets

The server organizes 46 tools into three toolsets:

| Toolset | Tools | Access Pattern | Auth Required | Default |
|---------|-------|----------------|---------------|---------|
| `registry` | 9 | read-only | No | Yes |
| `registry-private` | 4 | read-only | Yes (TFE_TOKEN) | No |
| `terraform` | 33 | mixed (read/write/execute) | Yes (TFE_TOKEN) | No |

### Registry Tools (Default - Read-Only, No Auth)

| Tool | Description |
|------|-------------|
| `search_providers` | Search for Terraform providers |
| `get_provider_details` | Get provider details |
| `get_latest_provider_version` | Get latest provider version |
| `get_provider_capabilities` | Get provider capabilities |
| `search_modules` | Search for Terraform modules |
| `get_module_details` | Get module details |
| `get_latest_module_version` | Get latest module version |
| `search_policies` | Search for Sentinel policies |
| `get_policy_details` | Get policy details |

### Private Registry Tools (Read-Only, Requires TFE_TOKEN)

| Tool | Description |
|------|-------------|
| `search_private_modules` | Search private modules in HCP Terraform/TFE |
| `get_private_module_details` | Get private module details |
| `search_private_providers` | Search private providers |
| `get_private_provider_details` | Get private provider details |

### Terraform Workspace Tools (Mixed Access, Requires TFE_TOKEN)

Includes 33 tools for workspace, run, variable, tag, stack, and policy management. Notable tools include `create_workspace`, `delete_workspace_safely`, `create_run`, `action_run`, and variable/policy set management.

### Transport Modes

| Transport | Port | Status | Notes |
|-----------|------|--------|-------|
| stdio | N/A | Supported | Default mode |
| Streamable-HTTP | 8080 | Supported | **Recommended for OpenShift** |

## Deployment

This server supports **HTTP transport** and is suitable for OpenShift deployment.

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed step-by-step deployment instructions.

Quick overview:
1. Create namespace
2. Apply ConfigMap with transport and registry configuration
3. Optionally create Secret with TFE_TOKEN (only for workspace management)
4. Deploy the MCP server with streamable-http transport
5. Create Service to expose port 8080
6. Apply NetworkPolicy

### HTTP Endpoints

| Path | Purpose |
|------|---------|
| `/mcp` | MCP Streamable-HTTP endpoint |
| `/health` | Health check endpoint |

### Local Development

```bash
# Using stdio transport (registry tools only, no auth needed)
docker run -i --rm \
  quay.io/mcp-servers/terraform-mcp-server:10-03-2025 stdio

# Using HTTP transport
docker run --rm \
  -e TRANSPORT_MODE=streamable-http \
  -e TRANSPORT_HOST=0.0.0.0 \
  -p 8080:8080 \
  quay.io/mcp-servers/terraform-mcp-server:10-03-2025

# With HCP Terraform workspace management
docker run --rm \
  -e TRANSPORT_MODE=streamable-http \
  -e TRANSPORT_HOST=0.0.0.0 \
  -e TFE_TOKEN=your-token \
  -p 8080:8080 \
  quay.io/mcp-servers/terraform-mcp-server:10-03-2025
```

## Configuration

### Required Environment Variables (for HTTP transport)

| Variable | Description | Example |
|----------|-------------|---------|
| `TRANSPORT_MODE` | Transport mode | `streamable-http` |
| `TRANSPORT_HOST` | Bind address (must be 0.0.0.0 in containers) | `0.0.0.0` |

### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `TRANSPORT_PORT` | HTTP server port | `8080` |
| `MCP_ENDPOINT` | MCP endpoint path | `/mcp` |
| `MCP_SESSION_MODE` | Session mode | `stateful` |
| `MCP_CORS_MODE` | CORS mode | `strict` |
| `MCP_ALLOWED_ORIGINS` | CORS allowed origins | (empty) |
| `MCP_RATE_LIMIT_GLOBAL` | Global rate limit (rps:burst) | `10:20` |
| `MCP_RATE_LIMIT_SESSION` | Per-session rate limit | `5:10` |
| `TFE_ADDRESS` | HCP Terraform/TFE endpoint | `https://app.terraform.io` |
| `TFE_TOKEN` | API token (Secret) | (empty) |
| `TFE_SKIP_TLS_VERIFY` | Skip TLS verification | `false` |
| `ENABLE_TF_OPERATIONS` | Enable approval-required tools | `false` |

### Resource Recommendations

| Tier | CPU | Memory |
|------|-----|--------|
| Minimal | 100m | 128Mi |
| Recommended | 250m | 256Mi |
| High | 500m | 512Mi |

## Security

- Default toolset (`registry`) is **read-only** and requires no authentication
- `terraform` toolset includes write operations - requires TFE_TOKEN
- Built-in rate limiting (configurable global and per-session)
- CORS support with strict mode by default
- TLS support via certificate files
- Credentials managed via Kubernetes Secrets
- NetworkPolicy restricts ingress to MCP port only
- MPL-2.0 licensed open source

## Architecture Support

- **linux/amd64**: Supported
- **linux/arm64**: Not available (in Quay mirror)
- **linux/s390x**: Not available
- **linux/ppc64le**: Not available

Single-architecture image (amd64 only). Node affinity configured in deployment manifest.

## External Dependencies

- **Terraform Registry API** (registry.terraform.io) - always required for registry toolset
- **HCP Terraform / Terraform Enterprise** - optional, only for terraform and registry-private toolsets

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
