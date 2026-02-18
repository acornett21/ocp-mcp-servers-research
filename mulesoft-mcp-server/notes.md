# Research Notes - MuleSoft MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete - DEFERRED (stdio-only)
**Researcher**: Researcher-2 (Agent Team)

---

## Overview

The MuleSoft MCP Server enables LLMs to interact with the MuleSoft Anypoint Platform through natural language. It supports API specification development, application management, Exchange asset publication, and deployment to CloudHub 2.0 and Runtime Fabric.

---

## Container Image Discovery

### Tag Discovery

Available tags via `skopeo list-tags`:
- `10-07-2025` - Only available tag

Manifest digest: `sha256:81059f8c446ae88097d6602c0cd4dba709cb2048e1a9c9825f832eee0aebf620`

### Image Annotations

- Base image: `registry.access.redhat.com/ubi9/nodejs-20:latest` (Red Hat UBI9)
- Created: 2025-10-07T22:21:57Z
- Git revision: `6534860d07244ddf0165aeee6113c78d194a0a72`

---

## Architecture Support

- **linux/amd64**: Yes (confirmed from base image)
- **linux/arm64**: No
- **linux/s390x**: No
- **linux/ppc64le**: No
- **Multi-arch manifest**: No (single-arch OCI manifest)

---

## Transport Mode Validation

### CRITICAL FINDING: stdio-only (based on available documentation)

All documented IDE configurations use stdio transport:
- `"type": "stdio", "command": "npx", "args": ["@mulesoft/mcp-server", "start"]`

No mention of HTTP, SSE, or streamable HTTP transport in any available documentation.

### Deployment Suitability

**NOT SUITABLE for OpenShift deployment** - stdio-only transport documented.

### Documentation Limitations

- No public source repository available
- Proprietary npm package
- Tool reference documentation not publicly accessible (404)
- Detailed tool names/parameters not documented in public docs

---

## Decisions Made

1. **Status**: Marked as "Deferred" - stdio-only transport
2. **No deployment manifests**: Not creating deployment.yaml, service.yaml, etc.
3. **Minimal documentation**: Only metadata.yaml, README.md, references.md, notes.md
4. **Tool documentation**: Approximate based on documented capabilities (exact tool names not publicly available)

---

## Known Limitations

1. **stdio-only transport**: Cannot be deployed as a remote network service
2. **Proprietary software**: No public source code repository
3. **Single tag**: Only `10-07-2025` tag available
4. **Single architecture**: amd64 only
5. **Limited public documentation**: Tool reference not publicly accessible
6. **Subscription required**: Requires Anypoint Platform subscription
7. **Organization admin access**: Needed for connected app creation

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Deployment Status**: DEFERRED - stdio-only transport, not suitable for OpenShift remote deployment
