# Research Notes - Confluent Kafka MCP Server (mcp-confluent)

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/mcp-confluent
- **Available tags**: `10-01-2025`, `10-2-2025`
- **Note**: Both tags point to the same image (identical config digest `sha256:6842cb4c4231076f31331a7d1f978b6c63084c738ef7a7ec18e53a51622c89e1`)
- **Selected tag**: `10-2-2025` (most recent naming)
- **Digest**: `sha256:314b69a43629a68c5075e33b05949f6c2d21eaa0534aa8e169c98940fa86aba4`
- **Base image**: `registry.redhat.io/ubi9/nodejs-20` (Red Hat UBI 9 with Node.js 20)
- **Build date**: 2025-10-01T15:37:55Z
- **Git revision**: `6534860d07244ddf0165aeee6113c78d194a0a72`
- **Note**: `skopeo inspect` returns HTTP 500 when fetching the config blob, but raw manifest inspection works. Digest was computed from manifest content.

## Architecture Support

- **Supported**: linux/amd64 only
- **Multi-arch**: Not available (no manifest list, single OCI image manifest)
- **Base image architecture**: amd64 (from UBI9/nodejs-20)
- **Deployment note**: Requires amd64 nodes; add node affinity in deployment.yaml

## Transport Mode Validation

- **stdio**: Supported (default mode)
- **HTTP**: Supported via `--transport http` flag
- **SSE**: Supported via `--transport sse` flag
- **Combined**: Can use `--transport http,sse` for both
- **Evidence**: Official README documentation explicitly describes HTTP and SSE transport modes
- **Decision**: SUITABLE for OpenShift remote deployment

### Transport Security
- HTTP/SSE require MCP_API_KEY authentication by default
- DNS rebinding protection via MCP_ALLOWED_HOSTS
- Default bind address is 127.0.0.1 (must be changed to 0.0.0.0 for container deployment)
- MCP_AUTH_DISABLED available for development only

## Deployment Suitability

**SUITABLE for OpenShift deployment**

Rationale:
- HTTP and SSE transport modes are explicitly supported
- Container image uses Red Hat UBI 9 base (OpenShift compatible)
- Built-in authentication for network transport (MCP_API_KEY)
- DNS rebinding protection available
- Tool filtering (allow-list/block-list) for access control
- Node.js 20 runtime (LTS version)

## Key Findings

1. **Extensive tool set**: 46 tools covering Kafka topics, Flink SQL, Schema Registry, connectors, and Tableflow
2. **Security features**: API key auth, DNS rebinding protection, tool filtering
3. **Multiple credential sets**: Different API keys for Kafka, Flink, Schema Registry, Tableflow, and Confluent Cloud platform
4. **Requires Confluent Cloud**: Not suitable for disconnected environments (needs Confluent Cloud REST API access)
5. **Tool filtering**: Supports allow-list and block-list for fine-grained tool access control
6. **Mixed access types**: Includes both read-only and read-write tools (topic creation/deletion, message production, etc.)

## Open Questions

1. What is the license for this project? Not clearly stated in the repository.
2. Does the image support any health check endpoint beyond TCP socket?
3. Is there a way to configure for Confluent Platform (self-managed) instead of Confluent Cloud?

## Decisions Made

- **Tag selection**: `10-2-2025` chosen as it appears to be the most recent tag name, though both tags are identical images
- **Digest method**: Computed from raw manifest since `skopeo inspect` returns 500 on config blob
- **Transport mode**: HTTP recommended for OpenShift deployment; SSE also available
- **Port**: Using default 8080; will need to avoid conflicts in ConfigMap
- **Authentication**: MCP_API_KEY is required for production HTTP/SSE deployment

---

**Research Date**: 2026-02-18
**Researcher**: Claude Code (researching-mcp-servers skill)
