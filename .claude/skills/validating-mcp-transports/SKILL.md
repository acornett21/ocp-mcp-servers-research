---
name: validating-mcp-transports
description: Validate MCP server transport mode support (stdio, HTTP, SSE) to determine OpenShift deployment suitability. **CRITICAL** - Use BEFORE creating deployment manifests to avoid wasted effort on stdio-only servers. Use when researching MCP servers or when container image is known but transport mode is unclear.
---

# Validating MCP Transport Modes

**CRITICAL VALIDATION**: Determines if MCP server can be deployed to OpenShift.

## When to use this skill

- Before creating deployment manifests
- When researching a new MCP server
- When container exists but transport mode is unclear
- When catalog lists container but no HTTP/SSE documentation

## Quick reference

**Transport Decision**:
- stdio only → ❌ NOT suitable for OpenShift → Mark "Deferred"
- HTTP or SSE → ✅ Suitable for OpenShift → Proceed
- Unclear → Test manually

## Validation workflow

Copy this checklist:

```
Transport Validation:
- [ ] Step 1: Check documentation for HTTP/SSE support
- [ ] Step 2: Inspect container entrypoint and ports
- [ ] Step 3: Run container locally
- [ ] Step 4: Check logs for transport mode
- [ ] Step 5: Test port listening
- [ ] Step 6: Document findings
- [ ] Step 7: Make go/no-go decision
```

**Step 1: Check documentation**

Use WebFetch to search repository README for:
- ✅ "HTTP server", "port 8080", "SSE", curl examples
- ❌ Only `uvx` invocation, "local execution", "stdio"

**Step 2: Inspect container**

```bash
podman inspect IMAGE:TAG | jq '{
  Entrypoint: .[0].Config.Entrypoint,
  Cmd: .[0].Config.Cmd,
  ExposedPorts: .[0].Config.ExposedPorts
}'
```

⚠️ WARNING: Exposed ports do NOT guarantee MCP server uses them!

**Step 3: Run container locally**

```bash
podman run --name mcp-test IMAGE:TAG
```

**Step 4: Check logs**

```bash
podman logs mcp-test | head -20
```

Look for:
- ✅ "Starting HTTP server on port 8080"
- ✅ "SSE server listening"
- ❌ "Starting MCP server with transport 'stdio'"

**Step 5: Test port listening**

```bash
podman exec mcp-test ss -tlnp | grep 8080
```

If port is listening → ✅ HTTP/SSE supported
If no output → ❌ stdio only

**Step 6: Document findings**

In `metadata.yaml`:
```yaml
transports:
  - type: stdio
    description: "..."  # If stdio
  - type: http        # Only if VERIFIED
    description: "HTTP server on port 8080"

deploymentMode: local   # if stdio only
deploymentMode: remote  # if HTTP/SSE
```

In `notes.md`:
```markdown
### Transport Mode Validation

**Tested**: YYYY-MM-DD
**Result**: stdio only / HTTP supported / Both supported
**Evidence**: [paste log output]
**Deployment Suitability**: ✅ Suitable / ❌ Not suitable
```

**Step 7: Make decision**

**If stdio only**:
- Update plan.md: Mark server as "Deferred" or "Blocked"
- Add note: "stdio-only transport - not suitable for remote deployment"
- **STOP** - do NOT create deployment manifests
- Consider: File upstream issue requesting HTTP/SSE support

**If HTTP/SSE**:
- Update plan.md: Continue to deployment phase
- Proceed with creating OpenShift manifests
- Use `deploying-mcp-openshift` skill

## Common mistakes

❌ **Assuming exposed ports mean HTTP server**
   Many images expose ports from base image but MCP server doesn't use them

❌ **Skipping local testing**
   Documentation may not mention stdio limitation

❌ **Creating manifests before validation**
   Wastes time on servers that can't be deployed

## Reference

See [TRANSPORT_VALIDATION.md](../../TRANSPORT_VALIDATION.md) for:
- Complete decision matrix
- NetworkPolicy implications
- Customer impact analysis
- Upstream enhancement request template
