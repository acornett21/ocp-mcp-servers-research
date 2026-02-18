# Research Notes - Elasticsearch MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/mcp-server-elasticsearch
- **Available Tags**: `10-01-2025` (only tag available)
- **Manifest Digest**: `sha256:fbd3b179160e1d60170e1012b140747446cda8e29192d078e79a120cab52ce1d`
- **Base Image**: `registry.access.redhat.com/ubi9/ubi:latest` (from OCI annotations)
- **Created**: 2025-10-01T16:33:48Z
- **Git Revision**: `a467c5c3b658cb31bf21105b08df3cffa0f60ca7`
- **Upstream Image**: `docker.elastic.co/mcp/elasticsearch` (official Elastic registry)

### Image Discovery Issues

The Quay registry returned HTTP 500 errors when attempting to fetch the config blob, preventing full image inspection and local pull. The manifest was readable, and all metadata was extracted from OCI annotations and raw manifest data. The base image annotation confirms Red Hat UBI 9 base.

### Tag Selection Rationale

Only one tag (`10-01-2025`) is available in the Quay mirror. This corresponds to the date-based versioning used for the MCP server images.

## Architecture Support

- **Supported**: linux/amd64 only
- **Multi-arch**: No manifest list available (single image manifest)
- **Verification**: Attempted `podman manifest inspect` which confirmed single-image manifest (not a manifest list)
- **Node Affinity**: Required in deployment.yaml to target amd64 nodes

## Transport Mode Validation

- **stdio**: Supported (default mode, via `stdio` command argument)
- **Streamable-HTTP**: Supported (via `http` command argument, port 8080)
- **SSE**: Supported but deprecated per MCP specification
- **Validation Evidence**: Official GitHub README explicitly documents HTTP transport with port 8080, `/mcp` endpoint, and `/ping` health check
- **Decision**: SUITABLE for OpenShift deployment via HTTP transport

### Transport Details

The server uses command arguments to select transport mode:
- `stdio` - Standard I/O transport
- `http` - Streamable HTTP on port 8080

HTTP mode exposes:
- `/mcp` - MCP protocol endpoint
- `/ping` - Health check endpoint

## Deployment Suitability

**SUITABLE** for OpenShift deployment

**Rationale**:
- HTTP transport explicitly supported with documented port and endpoints
- Health check endpoint (`/ping`) available for liveness/readiness probes
- Red Hat UBI 9 base image (OpenShift compatible)
- All tools are read-only (low risk)
- Apache-2.0 license (permissive)
- Elastic is a strategic Red Hat partner

## Deprecation Notice

The Elasticsearch MCP Server is **deprecated** by Elastic. It has been superseded by the Elastic Agent Builder's MCP endpoint, available starting with Elastic 9.2.0+. The server will only receive critical security updates going forward.

This is important context for deployment decisions - while the server is functional and deployable, organizations should plan migration to the Elastic Agent Builder MCP endpoint for long-term support.

## Open Questions

1. What is the exact version of the MCP specification this server implements?
2. How does the Elastic Agent Builder MCP endpoint differ in terms of tools and capabilities?
3. Will the Quay mirror be updated with newer versions, or only the official Elastic registry?

## Decisions Made

1. **Use Quay mirror image** for OpenShift deployment (consistent with other MCP servers in catalog)
2. **Target HTTP transport** for deployment (not SSE, which is deprecated)
3. **Document deprecation** prominently in all documentation
4. **Configure node affinity** for amd64 (single-arch image)
5. **Use /ping endpoint** for health probes (documented health check)
6. **Port 8080** as the service port (matches upstream documentation)
