# Research Notes - Azure DevOps MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete - DEFERRED (stdio-only)
**Researcher**: Researcher-2 (Agent Team)

---

## Overview

The Azure DevOps MCP Server provides AI assistants with secure access to Azure DevOps data. It is designed as a local development tool that runs within the user's secure environment. The server exposes tools for work items, pull requests, builds, pipelines, test plans, repositories, wiki, and security alerts.

---

## Container Image Discovery

### Tag Discovery

Available tags via `skopeo list-tags`:
- `10-01-2025` - Only available tag (no `runnable` or `latest`)

Manifest digest: `sha256:1a3adf443310802ddca529719c75002208ad23b0050bfc3f0cfe86dd33e9e94c`

### Image Annotations

- Base image: `registry.redhat.io/ubi9/nodejs-22-minimal` (Red Hat UBI9)
- Created: 2025-10-01T15:23:14Z

---

## Architecture Support

- **linux/amd64**: Yes (confirmed from base image)
- **linux/arm64**: No
- **linux/s390x**: No
- **linux/ppc64le**: No
- **Multi-arch manifest**: No (single-arch OCI manifest)

---

## Transport Mode Validation

### CRITICAL FINDING: stdio-only

The Azure DevOps MCP server **only supports stdio transport**.

**Evidence**:
- Microsoft documentation states: "runs locally within your secure environment"
- All configuration examples use `"type": "stdio"` transport
- No mention of HTTP, SSE, or streamable HTTP transport in any documentation
- Designed explicitly as a local process (npx-based execution)
- Security model relies on local execution: "No data leaves your environment"

### Deployment Suitability

**NOT SUITABLE for OpenShift deployment** - stdio-only transport, designed for local execution.

---

## Security Model

The server's security model is fundamentally based on local execution:
- **Local execution**: Data never leaves the user's environment
- **No external API calls**: Only communicates with Azure DevOps REST APIs
- **PAT authentication**: Uses Azure DevOps Personal Access Tokens
- **Domain filtering**: `-d` flag restricts which tool categories are loaded

This security model is incompatible with remote deployment as the entire value proposition relies on data staying local.

---

## Decisions Made

1. **Status**: Marked as "Deferred" - stdio-only transport
2. **No deployment manifests**: Not creating deployment.yaml, service.yaml, etc.
3. **Minimal documentation**: Only metadata.yaml, README.md, references.md, notes.md created
4. **Tool count**: Approximate (~30 tools) - tools are domain-grouped and exact count depends on loaded domains

---

## Known Limitations

1. **stdio-only transport**: Cannot be deployed as a remote network service
2. **Local execution design**: Security model depends on local execution
3. **Single tag**: Only `10-01-2025` tag available (no `runnable` tag)
4. **Single architecture**: amd64 only
5. **NPX dependency**: Designed to run via npx (package manager)

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Deployment Status**: DEFERRED - stdio-only transport, not suitable for OpenShift remote deployment
