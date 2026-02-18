# Skills - MCP Server Research and Deployment

## Overview

This document describes the Claude Code skills for MCP server research and deployment. All skills are implemented and ready for use across all 23 servers.

**Implementation Status**: ✅ All 5 skills implemented and tested

---

## Skills

### Skill 1: `discovering-mcp-images`

**Description**: Discover available container image tags for MCP servers and retrieve SHA256 digests. Use when researching MCP server container images or when container image location is known but specific tags are needed.

**Purpose**:
- List available tags from container registry
- Get SHA256 digest for reproducible deployments
- Validate image exists and is accessible
- Document tag selection rationale

**Tools Used**:
- skopeo (list-tags, inspect)
- jq (JSON parsing)

**References**:
- [IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md)

**Output**:
- Full image URI: `quay.io/mcp-servers/server:tag@sha256:digest`
- Available tags list
- Tag selection recommendation

**Workflow**:
1. List available tags with `skopeo list-tags`
2. Select appropriate tag (avoid `:latest`)
3. Get digest with `skopeo inspect`
4. Document selection rationale

---

### Skill 2: `tracking-mcp-architectures`

**Description**: Inspect container images to identify supported CPU architectures (amd64, arm64, s390x, ppc64le) and multi-arch manifest availability. Use when documenting MCP server platform compatibility or planning OpenShift node requirements.

**Purpose**:
- Identify supported architectures
- Check for multi-arch manifest
- Generate architecture tags for metadata
- Assess customer deployment compatibility

**Tools Used**:
- podman (inspect, manifest inspect)
- jq (JSON parsing)

**References**:
- [ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md)

**Output**:
- List of supported architectures
- Multi-arch support boolean
- Architecture tags (e.g., `arch:amd64`)
- Customer impact assessment

**Workflow**:
1. Pull image with specific tag@digest
2. Inspect architecture with `podman inspect`
3. Check for multi-arch manifest
4. Document findings in metadata.yaml

---

### Skill 3: `validating-mcp-transports`

**Description**: Validate MCP server transport mode support (stdio, HTTP, SSE) to determine OpenShift deployment suitability. **CRITICAL**: Use this BEFORE creating deployment manifests to avoid wasted effort on stdio-only servers.

**Purpose**:
- Determine supported transport modes
- Validate network port listening
- Assess OpenShift deployment suitability
- Prevent deployment of stdio-only servers

**Tools Used**:
- WebFetch (documentation analysis)
- podman (run, logs, exec)
- Grep (log analysis)

**References**:
- [TRANSPORT_VALIDATION.md](TRANSPORT_VALIDATION.md)

**Output**:
- Transport modes: stdio, HTTP, SSE (verified, not assumed)
- Deployment mode: local or remote
- Go/No-Go decision for OpenShift deployment
- Recommendation (deploy, defer, or request upstream enhancement)

**Workflow**:
1. Check documentation for HTTP/SSE support
2. Inspect container entrypoint and exposed ports
3. Run container locally and check logs for transport mode
4. Test if ports are listening with `ss -tlnp`
5. Document findings in metadata.yaml and notes.md
6. **STOP if stdio-only** - mark as "Deferred"

**Decision Matrix**:
- stdio only → ❌ NOT suitable for OpenShift → Mark "Deferred"
- HTTP or SSE → ✅ Suitable for OpenShift → Proceed with deployment
- Unclear → Test manually or contact vendor

---

### Skill 4: `researching-mcp-servers`

**Description**: Complete Phase 1 research for an MCP server including image discovery, architecture tracking, transport validation, and documentation creation. Use when starting research on a new MCP server from the Red Hat catalog.

**Purpose**:
- Orchestrate complete research workflow
- Create all required documentation files
- Populate metadata.yaml with complete schema
- Document tools, security, and deployment requirements

**Dependencies** (sub-skills):
- `discovering-mcp-images`
- `tracking-mcp-architectures`
- `validating-mcp-transports`

**References**:
- [plan.md](plan.md)
- [CLAUDE.md](CLAUDE.md)
- [mcp_servers_catalog.json](mcp_servers_catalog.json)

**Output Files**:
- `<server-name>/metadata.yaml` - Complete McpServer schema
- `<server-name>/README.md` - Deployment guide
- `<server-name>/references.md` - All resource links
- `<server-name>/notes.md` - Research findings

**Workflow** (with checklist):
```
Research Progress:
- [ ] Step 1: Create server directory
- [ ] Step 2: Discover container image (run discovering-mcp-images skill)
- [ ] Step 3: Track architecture support (run tracking-mcp-architectures skill)
- [ ] Step 4: Validate transport modes (run validating-mcp-transports skill)
- [ ] Step 5: Research server capabilities from documentation
- [ ] Step 6: Document all tools with access types
- [ ] Step 7: Identify configuration requirements
- [ ] Step 8: Create metadata.yaml
- [ ] Step 9: Create README.md
- [ ] Step 10: Create references.md and notes.md
- [ ] Step 11: Update plan.md tracking table
```

**Stop Condition**: If Step 4 reveals stdio-only transport, mark server as "Deferred" and skip deployment manifest creation.

---

### Skill 5: `deploying-mcp-openshift`

**Description**: Create production-ready OpenShift deployment manifests for MCP servers with HTTP/SSE transport support. Use when transport validation confirms network-based transport and deployment is approved.

**Purpose**:
- Generate complete OpenShift manifests
- Apply security best practices
- Configure NetworkPolicy with proper DNS egress
- Create deployment documentation

**Prerequisites**:
- ✅ HTTP or SSE transport validated (via `validating-mcp-transports`)
- ❌ **DO NOT USE** for stdio-only servers

**References**:
- Template manifests from alibaba-cloud-ops-mcp-server/
- [TRANSPORT_VALIDATION.md](TRANSPORT_VALIDATION.md) (NetworkPolicy guidance)

**Output Files**:
- `<server-name>/deployment.yaml` - Deployment with node affinity
- `<server-name>/service.yaml` - ClusterIP Service
- `<server-name>/secret-template.yaml` - Credentials template
- `<server-name>/configmap.yaml` - Non-sensitive config
- `<server-name>/networkpolicy.yaml` - Network isolation
- `<server-name>/DEPLOYMENT.md` - Deployment guide

**Workflow** (with checklist):
```
Deployment Manifest Creation:
- [ ] Step 1: Verify HTTP/SSE transport (prerequisite check)
- [ ] Step 2: Create deployment.yaml with security context
- [ ] Step 3: Add node affinity for architecture
- [ ] Step 4: Configure health probes (TCP or HTTP)
- [ ] Step 5: Create service.yaml with ports
- [ ] Step 6: Create secret-template.yaml (DO NOT commit credentials)
- [ ] Step 7: Create configmap.yaml for non-sensitive config
- [ ] Step 8: Create networkpolicy.yaml with DNS fix (namespaceSelector: {})
- [ ] Step 9: Create DEPLOYMENT.md with step-by-step guide
- [ ] Step 10: Update README.md with deployment instructions
```

**Security Checklist**:
- [ ] Non-root user configured
- [ ] Read-only root filesystem (where possible)
- [ ] Drop all capabilities
- [ ] Seccomp profile: RuntimeDefault
- [ ] NetworkPolicy: DNS egress uses `namespaceSelector: {}`
- [ ] Secrets for credentials, ConfigMap for non-sensitive

---

## Skill Relationships

```
┌─────────────────────────────────────────────────────┐
│          researching-mcp-servers (orchestrator)      │
│                                                       │
│  ┌──────────────────┐  ┌──────────────────────┐    │
│  │ Step 2:          │  │ Step 3:               │    │
│  │ discovering-     │  │ tracking-mcp-         │    │
│  │ mcp-images       │──▶ architectures         │    │
│  └──────────────────┘  └──────────────────────┘    │
│                                │                     │
│                                ▼                     │
│                     ┌──────────────────────┐        │
│                     │ Step 4:               │        │
│                     │ validating-mcp-       │        │
│                     │ transports            │        │
│                     └──────────────────────┘        │
│                                │                     │
│                  ┌─────────────┴─────────────┐      │
│                  │                             │      │
│          stdio-only?                   HTTP/SSE?     │
│                  │                             │      │
│                  ▼                             ▼      │
│         Mark "Deferred"           Continue research  │
│         Skip manifests            Create docs        │
└─────────────────────────────────────────────────────┘
                                                  │
                                                  ▼
                                    ┌──────────────────────┐
                                    │ deploying-mcp-       │
                                    │ openshift            │
                                    │ (separate skill)     │
                                    └──────────────────────┘
```

---

## Implementation Status

All skills have been implemented and are located in the [.claude/skills/](.claude/skills/) directory.

| Skill | Status | Location | Priority |
|-------|--------|----------|----------|
| validating-mcp-transports | ✅ Implemented | [.claude/skills/validating-mcp-transports/SKILL.md](.claude/skills/validating-mcp-transports/SKILL.md) | Critical |
| discovering-mcp-images | ✅ Implemented | [.claude/skills/discovering-mcp-images/SKILL.md](.claude/skills/discovering-mcp-images/SKILL.md) | High |
| tracking-mcp-architectures | ✅ Implemented | [.claude/skills/tracking-mcp-architectures/SKILL.md](.claude/skills/tracking-mcp-architectures/SKILL.md) | High |
| researching-mcp-servers | ✅ Implemented | [.claude/skills/researching-mcp-servers/SKILL.md](.claude/skills/researching-mcp-servers/SKILL.md) | Medium |
| deploying-mcp-openshift | ✅ Implemented | [.claude/skills/deploying-mcp-openshift/SKILL.md](.claude/skills/deploying-mcp-openshift/SKILL.md) | Medium |

See [.claude/skills/README.md](.claude/skills/README.md) for usage guide and examples.

---

## Usage Examples

### Using the Orchestrator Skill (Recommended)

For most servers, use the `researching-mcp-servers` orchestrator skill:

```
Use skill: researching-mcp-servers
Provide: AWS API MCP Server
```

This automatically handles all research steps and stops with a clear decision if stdio-only.

### Using Individual Skills

For complex cases or troubleshooting:

```
# Step 1: CRITICAL - Validate transport first
Use skill: validating-mcp-transports
Provide: Image URI

# If HTTP/SSE supported, continue:
# Step 2: Discover image
Use skill: discovering-mcp-images

# Step 3: Track architectures
Use skill: tracking-mcp-architectures

# Step 4: Create deployment manifests
Use skill: deploying-mcp-openshift
```

---

## Benefits of Skills Approach

### 1. **Repeatability**
- Apply same process to all 23 servers
- Consistent quality across research
- No forgotten steps

### 2. **Efficiency**
- Checklists track progress
- Utility scripts bundled with instructions
- Progressive disclosure (references loaded as needed)

### 3. **Learning**
- Captures institutional knowledge
- New team members can use skills
- Process improvements benefit all servers

### 4. **Composability**
- Small skills combine into workflows
- Reuse image discovery for any container research
- Transport validation useful beyond MCP servers

### 5. **Validation**
- Critical checks happen early (transport mode)
- Prevents wasted effort (stdio-only servers)
- Clear go/no-go decisions

---



### Evaluation 1: stdio-only server

```json
{
  "skills": ["validating-mcp-transports"],
  "query": "Validate transport modes for the Alibaba Cloud OPS MCP Server",
  "expected_behavior": [
    "Checks documentation and finds only uvx/stdio examples",
    "Runs container locally and captures logs showing 'transport stdio'",
    "Tests ports and finds nothing listening",
    "Correctly concludes: stdio-only, not suitable for OpenShift",
    "Recommends marking as 'Deferred'"
  ]
}
```

### Evaluation 2: HTTP server

```json
{
  "skills": ["validating-mcp-transports"],
  "query": "Validate transport modes for a hypothetical MCP server with HTTP support",
  "expected_behavior": [
    "Checks documentation and finds HTTP server examples",
    "Runs container and logs show 'Starting HTTP server on port 8080'",
    "Tests port 8080 and confirms it's listening",
    "Correctly concludes: HTTP supported, suitable for OpenShift",
    "Recommends proceeding with deployment manifests"
  ]
}
```

---

## Next Steps

1. **Use skills** to research remaining 22 MCP servers
2. **Document lessons learned** to improve skills over time
3. **Share findings** with team for wider adoption

---

**Document Version**: 2.0
**Created**: 2026-02-18
**Updated**: 2026-02-18
**Status**: ✅ Implemented - All 5 skills ready for use
