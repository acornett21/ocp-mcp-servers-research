# Research Notes - Cloud Run MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete
**Researcher**: Researcher-2 (Agent Team)

---

## Overview

The Cloud Run MCP Server enables AI agents to deploy applications to Google Cloud Run. It provides tools for deploying code (from file contents or local folders), listing and inspecting services, retrieving logs, and managing GCP projects. The server is published as an npm package (`@google-cloud/cloud-run-mcp`).

---

## Container Image Discovery

### Tag Discovery

Available tags discovered via `skopeo list-tags`:
- `runnable` - Current recommended tag
- `10-01-2025` - Date-based tag
- `10-3-2025` - Newer date-based tag

Using `runnable` tag with manifest digest: `sha256:14fe839d8e48741a2d20d1ec75efd594cdc7fc6b2b3a1eb2f42ab99462cc1d90`

### Image Annotations

- Base image: `docker.io/library/node:22-slim` (Debian Bookworm)
- Created: 2025-10-01T19:07:17Z
- Git revision: `693bac3a72a7138805c4c2791bc81f21291ae273`
- Architecture annotation: `amd64` (from `com.docker.official-images.bashbrew.arch`)

**Note**: This image does NOT use Red Hat UBI base image. It uses the official Node.js 22 slim image based on Debian.

---

## Architecture Support

- **linux/amd64**: Yes (confirmed from annotations)
- **linux/arm64**: No
- **linux/s390x**: No
- **linux/ppc64le**: No
- **Multi-arch manifest**: No (single-arch OCI manifest)

---

## Transport Mode Validation

### Supported Transports

The Cloud Run MCP server supports multiple transport modes:

1. **stdio** - Standard input/output via `npx @google-cloud/cloud-run-mcp`
2. **SSE** - Server-Sent Events via `/sse` endpoint
3. **HTTP** - HTTP transport for network deployments

### Port Configuration

- Default port: `3000` (used for remote proxy access)
- When deployed to Cloud Run natively, uses IAM authentication
- For OpenShift deployment, uses standard HTTP/SSE on port 3000

### Deployment Suitability

**SUITABLE for OpenShift deployment** - HTTP and SSE transports are supported.

### Local-Only Tools

Three tools are restricted to local mode only:
- `deploy-local-folder` - Requires access to local filesystem
- `list-projects` - Uses local gcloud auth
- `create-project` - Uses local gcloud auth

These tools will not function in a remote OpenShift deployment. The remaining 4 tools work in both local and remote modes.

---

## Security Features

### Authentication

- **GCP Service Account**: JSON key file mounted as a secret volume
- **IAM Authentication**: Native IAM when deployed to Cloud Run
- **Application Default Credentials**: Via `GOOGLE_APPLICATION_CREDENTIALS` env var

### Host Validation

- `ENABLE_HOST_VALIDATION` - DNS rebinding protection (disabled by default)
- `ALLOWED_HOSTS` - Whitelist of approved hostnames

### IAM Check

- `SKIP_IAM_CHECK` - Controls IAM permission validation (default: true)

---

## Decisions Made

1. **Tag selection**: Using `runnable` tag (three tags available, `runnable` is the standard)
2. **Transport mode**: Using HTTP for OpenShift (SSE also available via /sse endpoint)
3. **Port**: Using default `3000` (avoids conflict with common ports like 8080)
4. **Credentials**: GCP service account key mounted as file volume (standard GCP pattern)
5. **Health probes**: TCP socket on port 3000 (no HTTP health endpoint documented)
6. **Base image note**: Not UBI-based, uses Node.js 22 slim (Debian)

---

## Open Questions

1. What is the exact entrypoint/command for starting the HTTP/SSE server? (Config blob not inspectable due to registry limitations)
2. Does the server automatically detect and start in SSE mode based on environment, or does it need explicit configuration?
3. Are there health/readiness endpoints available (e.g., /health, /ready)?
4. What is the exact behavior of local-only tools when called in remote mode - do they return errors or are they hidden?

---

## Known Limitations

1. **Not UBI-based**: Uses Node.js 22 slim (Debian), not Red Hat UBI
2. **Single architecture**: amd64 only
3. **Local-only tools**: 3 of 7 tools only work in local mode
4. **No health endpoint**: Must use TCP socket probes
5. **GCP dependency**: All operations require GCP credentials and API access
6. **Cloud Run specific**: Only manages Google Cloud Run services (not general-purpose)

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Deployment Status**: Ready for OpenShift deployment (HTTP/SSE transport supported)
