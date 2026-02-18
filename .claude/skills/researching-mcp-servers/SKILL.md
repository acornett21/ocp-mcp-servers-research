---
name: researching-mcp-servers
description: Complete Phase 1 research for an MCP server including image discovery, architecture tracking, transport validation, and documentation creation. Use when starting research on a new MCP server from the Red Hat catalog.
---

# Researching MCP Servers - Complete Workflow

Orchestrates complete Phase 1 research workflow for MCP servers.

## When to use this skill

- Starting research on a new MCP server from catalog
- Need complete documentation and metadata
- Want consistent research process across all servers
- Preparing for deployment decision

## Quick reference

This skill orchestrates three sub-skills:
1. `discovering-mcp-images` - Find container image and digest
2. `tracking-mcp-architectures` - Document platform support
3. `validating-mcp-transports` - **CRITICAL** - Determine deployment suitability

**Stop Condition**: If transport validation reveals stdio-only, mark server as "Deferred" and skip deployment manifests.

## Research workflow

Copy this checklist:

```
MCP Server Research:
- [ ] Step 1: Create server directory
- [ ] Step 2: Discover container image (use discovering-mcp-images)
- [ ] Step 3: Track architecture support (use tracking-mcp-architectures)
- [ ] Step 4: Validate transport modes (use validating-mcp-transports) - CRITICAL
- [ ] Step 5: Research server capabilities from documentation
- [ ] Step 6: Document all tools with access types
- [ ] Step 7: Identify configuration requirements
- [ ] Step 8: Create metadata.yaml
- [ ] Step 9: Create README.md
- [ ] Step 10: Create references.md and notes.md
- [ ] Step 11: Update plan.md tracking table
```

## Prerequisites

1. **Server information** from [mcp_servers_catalog.json](../../mcp_servers_catalog.json):
   - Server name
   - Provider
   - Repository URL
   - Container image URL (if available)

2. **Access to tools**:
   - skopeo (image discovery)
   - podman (container inspection and testing)
   - WebFetch (documentation analysis)

## Workflow steps

**Step 1: Create server directory**

```bash
mkdir -p <server-name>
cd <server-name>
```

**Step 2: Discover container image**

Use skill: `discovering-mcp-images`

**Input**: Container image location from catalog
**Output**: Full image URI with tag and SHA256 digest

**Step 3: Track architecture support**

Use skill: `tracking-mcp-architectures`

**Input**: Full image URI from Step 2
**Output**:
- List of supported architectures
- Multi-arch support boolean
- Architecture tags for metadata

**Step 4: Validate transport modes** - **CRITICAL**

Use skill: `validating-mcp-transports`

**Input**: Full image URI from Step 2
**Output**:
- Transport modes (stdio, HTTP, SSE)
- Deployment suitability decision
- Go/No-Go for OpenShift deployment

**DECISION POINT**:

**If stdio-only**:
- Update `plan.md`: Mark server as "Deferred" or "Blocked"
- Add note: "stdio-only transport - not suitable for remote deployment"
- Create minimal documentation (metadata.yaml, README.md, notes.md)
- Document the limitation clearly
- **STOP** - Do NOT create deployment manifests
- Consider filing upstream issue requesting HTTP/SSE support

**If HTTP/SSE**:
- Continue with Steps 5-11
- Proceed to deployment phase after research complete

**Step 5: Research server capabilities**

Use WebFetch to analyze:
- Repository README
- Official documentation
- Tool descriptions
- Configuration requirements

**Step 6: Document all tools**

For each tool exposed by the MCP server:
```yaml
tools:
  - name: tool_name
    description: "What the tool does"
    accessType: read_only | read_write | execute
    parameters:
      - name: param_name
        type: string
        required: true
        description: "Parameter description"
```

**Access Types**:
- `read_only`: Queries only, no state changes
- `read_write`: Can modify resources
- `execute`: Runs operations, may have side effects

**Step 7: Identify configuration requirements**

**Required environment variables** (from Secrets):
- API keys, access tokens, passwords
- Document in `requiredEnvironmentVariables`

**Optional environment variables** (from ConfigMap):
- Region, endpoint URLs, feature flags
- Document in `optionalEnvironmentVariables`

**Step 8: Create metadata.yaml**

Use complete McpServer schema:
```yaml
id: server-name
name: "Server Display Name"
version: "1.0.0"
provider:
  name: "Provider Name"
  url: "https://provider.com"

# Include findings from Steps 2-7
artifacts:
  - uri: [from Step 2]
    architectures: [from Step 3]
    multiArchSupport: [from Step 3]

transports: [from Step 4]
deploymentMode: local | remote [from Step 4]

tools: [from Step 6]

runtimeMetadata:
  requiredEnvironmentVariables: [from Step 7]
  optionalEnvironmentVariables: [from Step 7]
  recommendedResources:
    minimal: {cpu: "100m", memory: "128Mi"}
    recommended: {cpu: "250m", memory: "256Mi"}
    high: {cpu: "500m", memory: "512Mi"}

tags:
  - [architecture tags from Step 3]
  - [capability tags]
```

**Step 9: Create README.md**

Structure:
```markdown
# Server Name

## Overview
[What it does]

## Capabilities
[Tools and features]

## Deployment
[If HTTP/SSE: OpenShift deployment instructions]
[If stdio-only: Local execution instructions + limitation notice]

## Configuration
[Required and optional settings]

## Security
[Credentials, permissions, access control]
```

**Step 10: Create references.md and notes.md**

**references.md**:
```markdown
# References - Server Name

## Official Resources
- Repository: [URL]
- Documentation: [URL]
- Container Image: [URL]

## Related Projects
[Any related tools or integrations]

## Issues and Discussions
[Relevant GitHub issues, PRs]
```

**notes.md**:
```markdown
# Research Notes - Server Name

## Container Image Discovery
[Findings from Step 2]

## Architecture Support
[Findings from Step 3]

## Transport Mode Validation
[Findings from Step 4]

## Deployment Suitability
✅ Suitable / ❌ Not suitable
[Rationale]

## Open Questions
[Unresolved items]

## Decisions Made
[Key decisions and rationale]
```

**Step 11: Update plan.md**

Update tracking table with:
- Research status: "Complete"
- Deployment status: "Pending" (if HTTP/SSE) or "Blocked" (if stdio-only)
- Supported architectures
- Notes about limitations

## Output files

**Minimum** (stdio-only servers):
- `metadata.yaml` - Complete schema with deploymentMode: local
- `README.md` - With stdio-only limitation notice
- `references.md` - All resource links
- `notes.md` - Research findings including transport limitation

**Complete** (HTTP/SSE servers):
- All above files
- Ready for deployment phase (use `deploying-mcp-openshift` skill)

## Common mistakes

❌ **Creating deployment manifests before transport validation**
   Wastes time on stdio-only servers

❌ **Assuming HTTP support from exposed ports**
   Must verify with logs and port listening tests

❌ **Incomplete tool documentation**
   All tools need access types and parameters

❌ **Missing configuration requirements**
   Document ALL environment variables needed

❌ **Not updating plan.md**
   Tracking table must be kept current

## Success criteria

Research is complete when:
- ✅ All 11 checklist items completed
- ✅ metadata.yaml validates against schema
- ✅ Transport mode definitively determined
- ✅ Deployment decision made (proceed or defer)
- ✅ plan.md updated with findings
- ✅ All documentation files created

## Next steps

**If stdio-only**:
- Consider: File upstream issue requesting HTTP/SSE support
- Move to next server in catalog

**If HTTP/SSE**:
- Proceed to deployment phase
- Use skill: `deploying-mcp-openshift`

## Reference

- [mcp_servers_catalog.json](../../mcp_servers_catalog.json) - Server catalog
- [plan.md](../../plan.md) - Project tracking
- [IMAGE_DISCOVERY.md](../../IMAGE_DISCOVERY.md) - Image discovery reference
- [ARCHITECTURE_TRACKING.md](../../ARCHITECTURE_TRACKING.md) - Architecture reference
- [TRANSPORT_VALIDATION.md](../../TRANSPORT_VALIDATION.md) - Transport validation reference
