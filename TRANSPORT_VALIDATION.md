# MCP Server Transport Validation

## Overview

This document defines the process for validating MCP server transport modes before attempting OpenShift deployment. Transport mode compatibility is a **critical validation step** that must be completed during the research phase.

> **Lesson Learned (2026-02-27)**: The Alibaba Cloud OPS server was initially misclassified as stdio-only (2026-02-18) because the `--transport` CLI option was not discovered. Always run `--help` against the container entrypoint to check for transport flags - don't rely solely on README documentation.

---

## Transport Modes Explained

### stdio (Standard Input/Output)
- **Use Case**: Local execution on developer workstations
- **Communication**: Command-line interface via stdin/stdout
- **Invocation**: `uvx mcp-server-name` or similar CLI tools
- **Target**: Desktop IDE integrations (Cursor, Cline, VSCode, etc.)
- **Network**: ❌ No network listening - NOT suitable for OpenShift remote deployment

### HTTP (Hypertext Transfer Protocol)
- **Use Case**: Remote network-based MCP services
- **Communication**: HTTP REST API
- **Invocation**: HTTP client connects to server endpoint
- **Target**: Centralized MCP server deployments, cloud services
- **Network**: ✅ Listens on network ports - suitable for OpenShift deployment

### SSE (Server-Sent Events)
- **Use Case**: Remote network-based MCP services with streaming
- **Communication**: HTTP with server-sent event stream
- **Invocation**: SSE client connects to server endpoint
- **Target**: Real-time MCP applications, streaming responses
- **Network**: ✅ Listens on network ports - suitable for OpenShift deployment

---

## Why Transport Validation Matters

### Deployment Failure Pattern

**Scenario**: OpenShift deployment of stdio-only MCP server

1. ✅ Container starts successfully
2. ✅ Container passes initial checks
3. ❌ **Container crashes** - stdio mode expects CLI input, not network requests
4. ❌ **Health probes fail** - no network port listening
5. ❌ **CrashLoopBackOff** - continuous restart cycle
6. ❌ **Deployment blocked** - server fundamentally incompatible

**Root Cause**: Server only supports stdio transport, but OpenShift deployment requires network-based transport (HTTP/SSE).

**Impact**:
- Wasted research and documentation effort
- Failed deployment attempts
- Time spent troubleshooting wrong problem
- Cannot use server in OpenShift environment

---

## Transport Validation Process

### Step 1: Check Documentation

**During initial research**, look for transport mode documentation:

**Positive Indicators** (HTTP/SSE support):
- Documentation mentions "HTTP server" or "HTTP endpoint"
- Configuration shows port numbers (8080, 3000, etc.)
- Examples show curl/HTTP client usage
- Mentions "remote" or "network" deployment
- Environment variables for HOST/PORT configuration

**Negative Indicators** (stdio only):
- Only shows `uvx` or CLI invocation
- No mention of ports or HTTP servers
- Examples only show command-line usage
- Documentation focuses on "local" or "desktop" usage
- No network configuration options

**Example - misleading documentation**:
```json
// README only shows stdio example, but container supports --transport sse
// ALWAYS verify with: container-entrypoint --help
{
  "command": "uvx",
  "args": ["alibaba-cloud-ops-mcp-server@latest"]
}
```

### Step 2: Inspect Source Code

If documentation is unclear, check the repository:

**Look for**:
- HTTP server framework imports (Flask, FastAPI, Express, etc.)
- Transport configuration options in source
- Server startup code with port binding
- Command-line arguments for transport selection

**Check files**:
- `server.py` / `server.js` / `main.go` - server entry point
- `README.md` - usage examples
- `config.py` / `settings.js` - configuration options
- `Dockerfile` - CMD/ENTRYPOINT may show transport mode

### Step 3: Inspect Container Image

For containerized servers, inspect the image:

```bash
# Pull and inspect image
podman pull quay.io/mcp-servers/server-name:tag

# Check entry point and command
podman inspect quay.io/mcp-servers/server-name:tag | jq '.[0].Config.Entrypoint'
podman inspect quay.io/mcp-servers/server-name:tag | jq '.[0].Config.Cmd'

# Check exposed ports
podman inspect quay.io/mcp-servers/server-name:tag | jq '.[0].Config.ExposedPorts'
```

**⚠️ WARNING**: Exposed ports in base image **do NOT guarantee** the MCP server uses them by default!

**Important**: Also check `--help` for transport flags:
```bash
# Critical step - check for transport CLI options
podman run --rm --entrypoint="" IMAGE entrypoint-command --help
# Look for: --transport [stdio|sse|streamable-http]
```

**Example - Alibaba Cloud OPS** (initially misclassified):
```json
{
  "Entrypoint": ["python", "-m", "alibaba_cloud_ops_mcp_server"],
  "ExposedPorts": {
    "8000/tcp": {},  // From base image
    "8080/tcp": {}   // Used when --transport sse --port 8080 is passed
  }
}
// Running with --help reveals: --transport [stdio|sse|streamable-http]
```

### Step 4: Test Container Locally

**Quick validation test**:

```bash
# Run container
podman run -d --name mcp-test quay.io/mcp-servers/server-name:tag

# Check if port is listening
podman exec mcp-test ss -tlnp | grep 8080

# Check logs for transport mode
podman logs mcp-test

# Look for output like:
# ✅ "Starting HTTP server on port 8080"
# ✅ "SSE server listening on :3000"
# ❌ "Starting MCP server with transport 'stdio'"

# Cleanup
podman stop mcp-test && podman rm mcp-test
```

### Step 5: Document Findings

In `metadata.yaml`:

```yaml
transports:
  - type: stdio
    description: "..."
  - type: http    # Only if verified!
    description: "..."
  - type: sse     # Only if verified!
    description: "..."

deploymentMode: local   # if stdio only
deploymentMode: remote  # if HTTP/SSE supported

notes:
  - "Transport mode verified: stdio only"
  # OR
  - "Transport modes supported: stdio, HTTP on port 8080"
```

In `notes.md`:

```markdown
### Transport Mode Validation

**Tested**: 2026-02-18
**Result**: stdio only / HTTP supported / Both supported
**Evidence**: [log output, documentation links, test results]
**Deployment Suitability**: ✅ Suitable for OpenShift / ❌ Not suitable - stdio only
```

---

## Decision Matrix

| Transport Support | OpenShift Deployment | Use Case |
|-------------------|---------------------|----------|
| stdio only | ❌ **NOT SUITABLE** | Local developer tools only |
| HTTP only | ✅ Suitable | Remote network deployment |
| SSE only | ✅ Suitable | Remote network deployment |
| HTTP + SSE | ✅ Suitable | Remote network deployment (flexible) |
| stdio + HTTP | ✅ Suitable | Both local and remote deployment |
| stdio + SSE | ✅ Suitable | Both local and remote deployment |
| stdio + HTTP + SSE | ✅ Suitable | Maximum flexibility |

---

## Handling stdio-Only Servers

### Option 1: Mark as Deferred

Update tracking table:

| Server Name | Status | Notes |
|-------------|--------|-------|
| Example Server | Deferred | stdio-only transport - not suitable for remote deployment |

**Rationale**: Server cannot be deployed to OpenShift in current state.

### Option 2: Request Upstream Enhancement

File GitHub issue requesting HTTP/SSE transport support:

```markdown
**Title**: Feature Request: HTTP/SSE Transport Support for OpenShift Deployment

**Description**:
We would like to deploy this MCP server to OpenShift as a remote network service.
Currently, the server only supports stdio transport, which is not suitable for
network-based deployments.

**Requested Enhancement**:
Add HTTP or SSE transport mode to enable:
- Centralized MCP server deployment
- Multi-user access
- Cloud/Kubernetes deployment
- Integration with OpenShift AI

**Configuration Suggestion**:
Environment variable or command-line flag to select transport:
- `--transport=stdio` (current default)
- `--transport=http --port=8080` (new)
- `--transport=sse --port=8080` (new)

**Business Value**:
Enables enterprise deployment scenarios and broader adoption in cloud environments.
```

### Option 3: Create Wrapper Service

**Advanced**: Create a lightweight HTTP wrapper that:
1. Accepts HTTP requests
2. Spawns stdio MCP server process
3. Forwards requests via stdin
4. Returns responses from stdout

**Note**: This is complex and may not preserve full MCP protocol semantics.

---

## NetworkPolicy Implications

### stdio-Only Servers

**Note for stdio-only servers**:

- NetworkPolicy **cannot be enforced** for stdio-only servers
- No network ports to restrict
- Security isolation not applicable
- NetworkPolicy manifests become irrelevant

> **Update (2026-02-27)**: Alibaba Cloud OPS was reclassified from stdio-only to SSE/HTTP-capable after discovering the `--transport` CLI flag. NetworkPolicy now applies correctly.

**Recommendation**:
- Do NOT create NetworkPolicy for stdio-only servers
- Document lack of network isolation capability
- Note security consideration in notes.md

### HTTP/SSE Servers

**Standard NetworkPolicy applies**:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mcp-server-policy
spec:
  podSelector:
    matchLabels:
      app: mcp-server
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: mcp-servers
    ports:
    - protocol: TCP
      port: 8080
  egress:
  # Allow DNS
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
  # Allow HTTPS for external APIs
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 443
```

**DNS Resolution Fix**:
- Use `namespaceSelector: {}` (empty selector = all namespaces)
- **DO NOT** use specific namespace labels for DNS egress
- OpenShift DNS may be in differently labeled namespace

---

## Updated Research Checklist

Add to research phase checklist:

- [ ] **Validate transport modes**:
  - [ ] Check documentation for HTTP/SSE support
  - [ ] Inspect source code for server framework
  - [ ] Test container locally for listening ports
  - [ ] Verify logs show transport mode
  - [ ] Document findings in metadata.yaml and notes.md

- [ ] **Determine deployment suitability**:
  - [ ] stdio only → Mark as "Deferred" or "Local-Only"
  - [ ] HTTP/SSE supported → Proceed with OpenShift deployment
  - [ ] Unclear → Contact vendor or test manually

- [ ] **NetworkPolicy planning**:
  - [ ] stdio only → Skip NetworkPolicy creation
  - [ ] HTTP/SSE → Create NetworkPolicy with proper DNS egress

---

## Examples

### ✅ Example: HTTP/SSE Server (Suitable)

**Documentation**:
```markdown
## Running the Server

Start the HTTP server:
```bash
npm start --port 8080 --transport http
```

Server will listen on http://localhost:8080
```

**Entrypoint**:
```json
{
  "Entrypoint": ["node", "server.js"],
  "Cmd": ["--transport", "http", "--port", "8080"]
}
```

**Verdict**: ✅ Suitable for OpenShift deployment

### ❌ Example: stdio-Only Server (Not Suitable)

**Documentation**:
```markdown
## Installation

Install via uvx:
```bash
uvx mcp-server-name@latest
```

Configure in your IDE's MCP settings.
```

**Entrypoint**:
```json
{
  "Entrypoint": ["python", "-m", "mcp_server"],
  "Cmd": []
}
```

**Logs**:
```
Starting MCP server with transport 'stdio'
```

**Verdict**: ❌ NOT suitable for OpenShift deployment - stdio only

---

## Summary

**Key Takeaways**:

1. **Validate transport EARLY** - during research phase, not deployment phase
2. **Run `--help` on container entrypoint** - CLI flags may not be documented in README
3. **stdio-only servers** cannot be deployed to OpenShift as network services
4. **HTTP/SSE servers** are suitable for OpenShift remote deployment
5. **NetworkPolicy** only applies to network-based servers
6. **Exposed ports** in base image do NOT guarantee server uses them by default
7. **Test locally** to confirm listening ports before OpenShift deployment

**Process Improvement**:
- Add transport validation to standard research checklist
- Document transport findings in metadata.yaml
- Mark stdio-only servers as "Deferred" or "Local-Only"
- Skip NetworkPolicy for stdio-only servers

---

**Document Version**: 1.1
**Last Updated**: 2026-02-27
**Related**: [IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md), [ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md)
