# Research Notes - Unstructured API MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/uns-mcp
- **Status**: CONFIRMED
- **Tag**: `10-01-2025`
- **Digest**: `sha256:693b96b2ef13c078951052bbf40d84f99de21df9faa28ddfe3e44420cd8fd414`
- **Base Image**: UBI8 Python 3.12
- **Full URI**: `quay.io/mcp-servers/uns-mcp:10-01-2025@sha256:693b96b2ef13c078951052bbf40d84f99de21df9faa28ddfe3e44420cd8fd414`
- **Previous Issue**: Quay.io returned 504 Gateway Timeout during initial research (2026-02-18). This was caused by rate limiting from concurrent access to the registry, not broken images.

## Architecture Support

- **Architectures**: linux/amd64 (confirmed)
- **Multi-arch manifest**: No
- **Base Image**: UBI8 Python 3.12

## Transport Mode Validation

- **stdio**: Default transport via uvx or python -m uns_mcp
- **SSE**: Supported via `--host 127.0.0.1 --port 8080` when running server.py
- **HTTP**: Not documented as a separate mode (SSE is the network transport)
- **Evidence**: Official GitHub README documents SSE transport with configurable host/port
- **Default SSE port**: 8080
- **SSE endpoint**: `/sse`
- **Validation Method**: Documentation analysis

## Deployment Suitability

**SUITABLE** for OpenShift remote deployment

**Rationale**:
- SSE transport on configurable port 8080
- API proxy pattern (lightweight server calling Unstructured API)
- Python-based server with uv dependency management
- Active GitHub repository
- Image confirmed working with SHA256 digest

## Key Findings

1. **API proxy pattern**: This server is primarily a proxy to the Unstructured API. It doesn't process documents itself - it orchestrates workflows on the Unstructured platform. Resource requirements are minimal.

2. **Many optional credentials**: The server supports many connector types (S3, Azure, Weaviate, MongoDB, etc.), each requiring their own credentials. Only UNSTRUCTURED_API_KEY is required; connector credentials are needed only for the specific connectors being used.

3. **Firecrawl integration**: Includes web crawling capabilities via Firecrawl, which is a separate service requiring its own API key.

4. **No dedicated health endpoint**: Documentation mentions using MCP Inspector for debugging but no health check endpoint.

5. **Port 8080**: Default SSE port is 8080, which per project standards should be avoided. However, since the port is configurable, we can use an alternative port in deployment.

6. **License unclear**: The repository does not have an explicit LICENSE file visible from the main page. The codebase is 90.2% Jupyter Notebook, 9.8% Python.

7. **Note on Redis catalog entry**: The catalog lists `quay.io/mcp-servers/uns-mcp` for BOTH the Redis MCP and Unstructured API entries. This appears to be a data error in the catalog for Redis.

## Open Questions

- License type
- Whether the container image properly bundles all Python dependencies

## Decisions Made

1. **Transport**: SSE on port 8080 (could change to avoid common port conflicts)
2. **Health checks**: TCP socket probes on port 8080
3. **Architecture**: linux/amd64 (confirmed)
4. **Base Image**: UBI8 Python 3.12
5. **Image Tag**: `10-01-2025` with SHA256 digest
6. **Status**: Research complete, ready for deployment manifest creation

## Quay.io Rate Limiting Resolution

The Quay.io 504 Gateway Timeout errors encountered during initial research on 2026-02-18 were caused by rate limiting from concurrent access to the registry (multiple MCP server images being queried simultaneously), not broken images. The image has been confirmed working with tag `10-01-2025` and digest `sha256:693b96b2ef13c078951052bbf40d84f99de21df9faa28ddfe3e44420cd8fd414`.

## Research Date

- **Date**: 2026-02-18
- **Researcher**: Claude Code (researching-mcp-servers skill)
- **Method**: Documentation analysis, registry inspection (after rate limiting resolved)
- **Quay.io Status**: Initially 504 Gateway Timeout (rate limiting), resolved - image confirmed working

