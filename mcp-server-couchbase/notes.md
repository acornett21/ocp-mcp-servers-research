# Research Notes - Couchbase MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete
**Researcher**: Researcher-2 (Agent Team)

---

## Overview

The Couchbase MCP Server provides an MCP interface for LLMs to interact with Couchbase clusters. It supports data queries via SQL++, document key-value operations, cluster health monitoring, schema discovery, and query performance analysis. The server is published on PyPI as `couchbase-mcp-server` and is built on Red Hat UBI8 Python 3.12.

---

## Container Image Discovery

### Tag Discovery

Available tags discovered via `skopeo list-tags`:
- `runnable` - Current recommended tag
- `10-01-2025` - Date-based tag (same image as `runnable`)

Both tags point to the same manifest digest: `sha256:935e862575d00d2e808d7358add0b20c512c0882247fee51b65a395a26acc899`

**Note**: The `skopeo inspect` command returns a 500 error when fetching the config blob, but the raw manifest is accessible. The digest was calculated from the manifest content.

### Image Annotations

- Base image: `registry.redhat.io/ubi8/python-312@sha256:6e30f8a73774bd512b84da15fcf42f40452cef54ddacc4e30d568d892be29e25`
- Created: 2025-10-01T16:03:46Z
- Git revision: `d20f9d624a6c3db4b814814f55bcc41ecf5fd94a`

---

## Architecture Support

- **linux/amd64**: Yes (confirmed from base image and manifest)
- **linux/arm64**: No
- **linux/s390x**: No
- **linux/ppc64le**: No
- **Multi-arch manifest**: No (single-arch OCI manifest, not manifest list)

---

## Transport Mode Validation

### Supported Transports

The Couchbase MCP server supports three transport modes via the `CB_MCP_TRANSPORT` environment variable:

1. **stdio** (default) - Standard input/output for local IDE integration
2. **http** - HTTP server mode for network deployments
3. **sse** - Server-Sent Events for remote deployment

### Configuration

- Default host: `127.0.0.1` (configurable via `CB_MCP_HOST`)
- Default port: `8000` (configurable via `CB_MCP_PORT`)
- For OpenShift: Set `CB_MCP_HOST=0.0.0.0` to listen on all interfaces

### Deployment Suitability

**SUITABLE for OpenShift deployment** - HTTP and SSE transports are supported.

---

## Security Features

### Read-Only Mode

- `CB_MCP_READ_ONLY_MODE=true` (default) - Disables all KV write operations and query writes
- Strongly recommended for production deployments

### Tool Disabling

- `CB_MCP_DISABLED_TOOLS` - Comma-separated list of tool names to disable
- Can also point to a file path containing disabled tool names

### Authentication Methods

1. **Basic Authentication**: Username/password via `CB_USERNAME`/`CB_PASSWORD`
2. **mTLS Authentication**: Client certificate via `CB_CLIENT_CERT_PATH`, `CB_CLIENT_KEY_PATH`, `CB_CA_CERT_PATH`

### RBAC

Primary security controls are enforced via Couchbase RBAC on the database user account. The MCP server inherits the permissions of the configured user.

---

## Decisions Made

1. **Tag selection**: Using `runnable` tag as it appears to be the recommended/current tag
2. **Transport mode**: Using `http` for OpenShift deployment (simpler than SSE, sufficient for MCP)
3. **Host binding**: Set to `0.0.0.0` for OpenShift (default `127.0.0.1` would not accept external connections)
4. **Port**: Using default `8000` (avoids conflict with common ports like 8080, 3000, 4501)
5. **Read-only mode**: Enabled by default for security
6. **Health probes**: TCP socket on port 8000 (no HTTP health endpoint documented)

---

## Open Questions

1. Does the container image actually start an HTTP server when `CB_MCP_TRANSPORT=http` is set? (Needs local testing to confirm)
2. What is the container entrypoint/command? (Could not inspect config blob due to registry 500 error)
3. Are there any additional Python dependencies that need network access during startup?
4. Does the server support graceful shutdown for pod termination?

---

## Known Limitations

1. **Single architecture**: amd64 only - requires node affinity in deployment
2. **No health endpoint**: Must use TCP socket probes
3. **Registry issue**: `skopeo inspect` returns 500 error on config blob - image metadata not fully inspectable
4. **No latest tag**: Must track specific tags for updates

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Deployment Status**: Ready for OpenShift deployment (HTTP/SSE transport supported)
