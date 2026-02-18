# Research Notes - AWS API MCP Server

**Research Date**: 2026-02-18
**Researcher**: Claude Code (researching-mcp-servers skill)
**Server ID**: aws-api-mcp-server
**Provider**: AWS

---

## Container Image Discovery

**Image Location**: quay.io/mcp-servers/awslabs/aws-api-mcp-server

**Available Tags**:
- `10-01-2025`

**Selected Tag**: `10-01-2025`
**Selection Rationale**: Only available tag. Date-based versioning (October 1st, 2025 build).

**SHA256 Digest**: `de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3`

**Full Image URI**:
```
quay.io/mcp-servers/awslabs/aws-api-mcp-server:10-01-2025@sha256:de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3
```

**Image Verified**: ✅ Successfully pulled and verified
**Discovered**: 2026-02-18

---

## Architecture Support

**Supported Architectures**: `linux/amd64` only
**Multi-arch Support**: No
**Base Image**: `registry.redhat.io/ubi8/python-312:latest` (Red Hat UBI 8 with Python 3.12)
**Image Created**: 2025-10-01T18:56:16Z

**Customer Impact**:
- ✅ Compatible with standard x86_64 OpenShift clusters (most common deployment)
- ❌ Not compatible with ARM-based deployments (AWS Graviton, edge computing, telco)
- ❌ Not compatible with IBM Z mainframe (s390x) - financial services, healthcare
- ❌ Not compatible with IBM Power (ppc64le) - high-performance computing

**Node Affinity**: Required (if deployed) - deployment must target amd64 nodes only

---

## Transport Mode Validation

**Tested**: 2026-02-18
**Result**: ❌ **stdio-only transport**

### Evidence

**1. Official Documentation** (https://github.com/awslabs/mcp):
```
"The MCP servers in this repository are designed to support stdio only."
```

**Key Findings**:
- SSE support was **removed on May 26th, 2025** from all MCP servers
- Team is "actively working toward supporting Streamable HTTP as a **future** transport option"
- HTTP/SSE support is **planned but not yet available**
- All deployment examples use `uvx` invocation and stdio-based clients
- No HTTP server, network endpoints, or curl examples mentioned

**2. Container Configuration**:
```json
{
  "Entrypoint": ["awslabs.aws-api-mcp-server"],
  "Cmd": null,
  "ExposedPorts": {"8080/tcp": {}},
  "Env": []
}
```

**Analysis**:
- Port 8080 is **exposed but likely unused**
- No PORT or TRANSPORT environment variables configured
- Exposed port is probably:
  - Base image artifact, OR
  - Placeholder for future HTTP support not yet implemented

**3. Runtime Behavior**:
- Container runs successfully
- **No startup logs produced** (typical of stdio servers)
- Server waits for stdin input (stdio pattern)

### Deployment Suitability

**Decision**: ❌ **NOT suitable for OpenShift remote deployment**

**Rationale**:
1. Explicit documentation confirmation of stdio-only support
2. SSE support removed, HTTP support not yet available
3. stdio transport cannot operate as a network service in Kubernetes/OpenShift
4. No viable way to expose MCP server endpoints for remote Gateway access

**Recommendation**: **Mark as "Deferred"**

---

## Deployment Decision

**Status**: ❌ **Deferred - stdio-only limitation**

**Blocker**: MCP server uses stdio transport only, which is not compatible with OpenShift remote deployment model.

### Why stdio-only servers cannot be deployed to OpenShift

1. **No Network Endpoints**: stdio servers communicate via standard input/output streams, not network sockets
2. **No Service Exposure**: Cannot create Kubernetes Service to expose MCP endpoints
3. **Gateway Incompatibility**: MCP Gateway expects HTTP/SSE endpoints to connect to
4. **Pod Model Mismatch**: Kubernetes pods are designed for network-based services, not stdio IPC

### Alternatives for stdio-only servers

1. **Local Execution Only**: Run via `uvx` on developer workstations
2. **Client-Side Integration**: Direct stdio connection from MCP clients (Claude Desktop, VS Code, etc.)
3. **Wait for HTTP Support**: AWS team is working on HTTP transport (future release)

### Upstream Enhancement Request

Consider filing an issue requesting HTTP/SSE transport support:

**Issue Title**: "Request: Add HTTP/SSE transport support for containerized deployments"

**Issue Description**:
```
The AWS API MCP Server currently supports stdio transport only, which limits its
deployment options to local execution. To enable enterprise deployments on
Kubernetes/OpenShift platforms with the MCP Gateway, HTTP or SSE transport
support would be valuable.

Use case: Organizations want to deploy MCP servers as centralized services in
OpenShift clusters, accessible to multiple MCP Gateway instances across the
enterprise.

According to the documentation, HTTP support is planned. We'd like to track
progress and potentially contribute to the implementation.
```

---

## Open Questions

1. **Timeline for HTTP Support**: When will HTTP transport be available?
2. **Breaking Changes**: Will HTTP support be backward compatible with stdio?
3. **Configuration**: How will transport mode be selected (env var, CLI flag)?
4. **Port Selection**: Will port 8080 be the default, or configurable?

---

## Decisions Made

1. **Container Image**: Selected `10-01-2025` tag (only available tag)
2. **Architecture**: Documented amd64-only limitation
3. **Transport Mode**: Confirmed stdio-only via documentation and testing
4. **Deployment Status**: Marked as **Deferred** due to stdio-only limitation
5. **Documentation**: Creating minimal documentation set (no deployment manifests)
6. **Next Steps**: Monitor upstream for HTTP transport implementation

---

## Lessons Learned

1. **Check Transport Early**: Transport validation should be first step (before deep research)
2. **Trust Documentation**: When docs explicitly state "stdio only", believe them
3. **Exposed Ports ≠ Used Ports**: Container may expose ports without using them
4. **SSE Removal**: Many MCP servers removed SSE support in May 2025 - check dates
5. **Future-Proofing**: Teams are working on HTTP support - worth monitoring

---

## References

- Official Documentation: https://github.com/awslabs/mcp
- Container Image: quay.io/mcp-servers/awslabs/aws-api-mcp-server
- Transport Validation Process: [TRANSPORT_VALIDATION.md](../TRANSPORT_VALIDATION.md)
- Architecture Tracking Process: [ARCHITECTURE_TRACKING.md](../ARCHITECTURE_TRACKING.md)
- Image Discovery Process: [IMAGE_DISCOVERY.md](../IMAGE_DISCOVERY.md)
