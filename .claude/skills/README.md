# MCP Server Research and Deployment Skills

This directory contains Claude Code skills for standardized MCP server research and deployment to OpenShift.

## Available Skills

### Phase 1: Core Validation Skills

**1. validating-mcp-transports** (CRITICAL - Use First)
- **Purpose**: Validate transport mode (stdio/HTTP/SSE) to determine OpenShift deployment suitability
- **When**: Before creating any deployment manifests
- **Output**: Go/No-Go decision for OpenShift deployment
- **Why Critical**: Prevents wasted effort on stdio-only servers that cannot be deployed remotely

**2. discovering-mcp-images**
- **Purpose**: Discover container image tags and retrieve SHA256 digests
- **When**: Starting research on any MCP server with known container image
- **Output**: Full image URI with tag and digest for reproducible deployments

**3. tracking-mcp-architectures**
- **Purpose**: Identify supported CPU architectures (amd64, arm64, s390x, ppc64le)
- **When**: After discovering container image
- **Output**: Architecture support documentation and customer impact assessment

### Phase 2: Orchestration

**4. researching-mcp-servers**
- **Purpose**: Complete Phase 1 research workflow (orchestrates skills 1-3)
- **When**: Starting research on a new MCP server from catalog
- **Output**: Complete documentation, metadata, and deployment decision
- **Workflow**: Creates directory → discovers image → tracks architecture → validates transport → creates docs

### Phase 3: Deployment

**5. deploying-mcp-openshift**
- **Purpose**: Create production-ready OpenShift deployment manifests
- **When**: After research complete AND HTTP/SSE transport validated
- **Prerequisites**: ✅ HTTP or SSE transport (NOT stdio-only)
- **Output**: Complete set of OpenShift manifests with security best practices

## Recommended Usage

### For Most Servers (Recommended)

Use the orchestrator skill:

```bash
# In Claude Code
Use skill: researching-mcp-servers
Provide: Server name from mcp_servers_catalog.json
```

This will handle all research steps automatically and stop with a clear decision if the server is stdio-only.

### For Complex Cases

Use individual skills in sequence:

```bash
# Step 1: CRITICAL - Validate transport first
Use skill: validating-mcp-transports

# If HTTP/SSE supported, continue:
# Step 2: Discover image
Use skill: discovering-mcp-images

# Step 3: Track architectures
Use skill: tracking-mcp-architectures

# Step 4: Create deployment manifests
Use skill: deploying-mcp-openshift
```

## Skill Relationships

```
researching-mcp-servers (orchestrator)
│
├─► discovering-mcp-images
│   └─► Output: Full image URI with digest
│
├─► tracking-mcp-architectures
│   └─► Output: Supported architectures, multi-arch support
│
└─► validating-mcp-transports (CRITICAL)
    │
    ├─► stdio-only? → Mark "Deferred", STOP
    │
    └─► HTTP/SSE? → Continue → deploying-mcp-openshift
```

## Decision Matrix

After `validating-mcp-transports`:

**stdio-only transport**:
- ❌ NOT suitable for OpenShift remote deployment
- Mark server as "Deferred" or "Blocked" in plan.md
- Create minimal documentation (metadata, README, notes)
- **STOP** - Do NOT create deployment manifests
- Consider: File upstream issue requesting HTTP/SSE support

**HTTP or SSE transport**:
- ✅ Suitable for OpenShift remote deployment
- Complete research documentation
- Proceed to `deploying-mcp-openshift` skill
- Create full set of OpenShift manifests

## Process Documentation

Each skill references detailed process documentation:

- [IMAGE_DISCOVERY.md](../IMAGE_DISCOVERY.md) - Container image discovery process
- [ARCHITECTURE_TRACKING.md](../ARCHITECTURE_TRACKING.md) - Architecture tracking process
- [TRANSPORT_VALIDATION.md](../TRANSPORT_VALIDATION.md) - Transport validation process

## Implementation Status

| Skill | Status | Priority | Notes |
|-------|--------|----------|-------|
| validating-mcp-transports | ✅ Implemented | Critical | Prevents wasted effort |
| discovering-mcp-images | ✅ Implemented | High | Required for all servers |
| tracking-mcp-architectures | ✅ Implemented | High | Customer requirement |
| researching-mcp-servers | ✅ Implemented | Medium | Orchestrates Phase 1 |
| deploying-mcp-openshift | ✅ Implemented | Medium | Only for HTTP/SSE servers |

## Benefits

### 1. Repeatability
- Apply same process to all 23 servers
- Consistent quality across research
- No forgotten steps

### 2. Efficiency
- Checklists track progress
- Progressive disclosure (load details only when needed)
- Clear stop conditions prevent wasted work

### 3. Learning
- Captures institutional knowledge
- New team members can use skills immediately
- Process improvements benefit all future servers

### 4. Composability
- Small skills combine into workflows
- Reusable beyond MCP servers (any container research)
- Individual skills can be used standalone

### 5. Validation
- Critical checks happen early (transport mode)
- Prevents wasted effort (stdio-only servers blocked early)
- Clear go/no-go decisions with rationale

## Next Steps

1. **Test skills** with next MCP server (AWS API MCP Server)
2. **Iterate** based on findings and user feedback
3. **Document lessons learned** to improve skills
4. **Share** with team for wider adoption

---

**Created**: 2026-02-18
**Status**: All skills implemented and ready for use
