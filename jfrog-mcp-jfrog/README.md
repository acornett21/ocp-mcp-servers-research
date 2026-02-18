# JFrog MCP Server

## Overview

The JFrog MCP Server enables AI assistants to interact with the JFrog Platform API via the Model Context Protocol (MCP). It provides repository management, build tracking, release lifecycle management, runtime monitoring, security scanning via Xray, and package intelligence across multiple ecosystems.

- **Provider**: JFrog
- **License**: Apache-2.0 (experimental, community-supported)
- **Repository**: https://github.com/jfrog/mcp-jfrog
- **Transport**: stdio (default), SSE (for remote/OpenShift deployment)
- **SSE Port**: 8080 (configurable via PORT env var)
- **Health Endpoint**: `/health`

> **Note**: JFrog also offers an official hosted MCP server at `https://<JFROG_PLATFORM_URL>/mcp` for JFrog Cloud subscribers, using OAuth authentication with no local setup required.

## Deployment Suitability

**SUITABLE for OpenShift deployment** -- The server supports SSE transport mode via the `TRANSPORT=sse` environment variable, with built-in health endpoints.

> **Note**: The Quay.io container image (`quay.io/mcp-servers/jfrog-mcp-jfrog`) is currently broken (HTTP 500 errors on blob fetch). Deployment requires building from source.

## Capabilities

### Repository Management (7 tools)
| Tool | Description | Access |
|------|-------------|--------|
| `check_jfrog_availability` | Verify platform readiness | read_only |
| `create_local_repository` | Create local artifact storage | read_write |
| `create_remote_repository` | Create proxy for external registries | read_write |
| `create_virtual_repository` | Aggregate multiple repositories | read_write |
| `list_repositories` | List and filter repositories | read_only |
| `set_folder_property` | Set key-value properties on folders | read_write |
| `execute_aql_query` | Run Artifactory Query Language searches | read_only |

### Build Management (2 tools)
| Tool | Description | Access |
|------|-------------|--------|
| `list_jfrog_builds` | List all platform builds | read_only |
| `get_specific_build` | Get build details by name | read_only |

### Runtime Management (3 tools)
| Tool | Description | Access |
|------|-------------|--------|
| `list_jfrog_runtime_clusters` | List runtime clusters | read_only |
| `get_jfrog_runtime_specific_cluster` | Get cluster details by ID | read_only |
| `list_jfrog_running_images` | List running container images | read_only |

### Access Control (4 tools)
| Tool | Description | Access |
|------|-------------|--------|
| `list_jfrog_environments` | List environment types | read_only |
| `list_jfrog_projects` | List all projects | read_only |
| `get_specific_project` | Get project details by key | read_only |
| `create_project` | Create new project | read_write |

### Catalog & Curation (5 tools)
| Tool | Description | Access |
|------|-------------|--------|
| `jfrog_get_package_info` | Get public package data (pypi/npm/maven/golang/nuget/huggingface/rubygems) | read_only |
| `jfrog_get_package_versions` | List package versions | read_only |
| `jfrog_get_package_version_vulnerabilities` | Show CVEs for package version | read_only |
| `jfrog_get_vulnerability_info` | Get CVE details | read_only |
| `jfrog_get_package_curation_status` | Check package approval status | read_only |

### Xray Security (1 tool)
| Tool | Description | Access |
|------|-------------|--------|
| `jfrog_get_artifacts_summary` | Vulnerability counts by severity | read_only |

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `JFROG_ACCESS_TOKEN` | secret | JFrog Platform access token |
| `JFROG_URL` | config | JFrog Platform URL (e.g., `https://your-instance.jfrog.io`) |
| `TRANSPORT` | config | Transport mode: `sse` for OpenShift deployment |

### Optional Environment Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `PORT` | config | 8080 | SSE server port |
| `CORS_ORIGIN` | config | * | CORS allowed origin |
| `LOG_LEVEL` | config | INFO | Logging verbosity |
| `MAX_RECONNECT_ATTEMPTS` | config | 5 | SSE reconnection limit |
| `RECONNECT_DELAY_MS` | config | 2000 | Base reconnection delay (ms) |

## Deployment to OpenShift

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete deployment guide.

### Quick Start

```bash
# Create namespace
oc new-project mcp-servers || oc project mcp-servers

# Create secret
oc create secret generic jfrog-mcp-jfrog-credentials \
  --from-literal=jfrog-access-token=YOUR_TOKEN \
  -n mcp-servers

# Update configmap.yaml with your JFrog URL, then apply
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers
```

## Security

- Authentication via JFrog Access Token with appropriate permissions
- SSE connections tracked with unique IDs
- CORS configurable for cross-origin requests
- Runs as non-root user in OpenShift deployment
- NetworkPolicy restricts ingress/egress

## Architecture Support

- `linux/amd64` (from Quay manifest and Dockerfile base image)
- Multi-arch manifest: No (single architecture)

## Known Issues

1. **Quay.io image broken**: All tags return HTTP 500 errors. Build from source Dockerfile.
2. **Experimental project**: Not officially supported by JFrog. Official hosted alternative available.
3. **Dockerfile runs as root**: The upstream Dockerfile does not set a non-root user. OpenShift's SCC will enforce non-root.

## References

- [JFrog Integration Docs](https://jfrog.com/help/r/jfrog-integrations-documentation/jfrog-mcp-server)
- [GitHub Repository](https://github.com/jfrog/mcp-jfrog)
- [Official JFrog MCP Server](https://github.com/jfrog/jfrog-mcp-server) (hosted version)
- [Quay.io Image](https://quay.io/repository/mcp-servers/jfrog-mcp-jfrog) (currently broken)
