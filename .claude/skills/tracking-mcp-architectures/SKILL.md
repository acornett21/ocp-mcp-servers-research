---
name: tracking-mcp-architectures
description: Inspect container images to identify supported CPU architectures (amd64, arm64, s390x, ppc64le) and multi-arch manifest availability. Use when documenting MCP server platform compatibility or planning OpenShift node requirements.
---

# Tracking MCP Server Architectures

Identify supported CPU architectures and multi-arch manifest availability for customer compatibility.

## When to use this skill

- After discovering container image
- Documenting platform compatibility
- Planning OpenShift node requirements
- Assessing customer deployment feasibility

## Quick reference

**Supported Architectures**:
- `linux/amd64` - Intel/AMD 64-bit (most common)
- `linux/arm64` - ARM 64-bit (AWS Graviton, edge computing, telco)
- `linux/s390x` - IBM Z mainframe (financial services, healthcare)
- `linux/ppc64le` - IBM Power (high-performance computing)

## Tracking workflow

Copy this checklist:

```
Architecture Tracking:
- [ ] Step 1: Pull container image
- [ ] Step 2: Inspect image architecture
- [ ] Step 3: Check for multi-arch manifest
- [ ] Step 4: Document findings in metadata.yaml
- [ ] Step 5: Add architecture tags
- [ ] Step 6: Assess customer impact
```

**Step 1: Pull container image**

```bash
podman pull IMAGE:TAG@sha256:DIGEST
```

**Step 2: Inspect image architecture**

```bash
podman inspect IMAGE:TAG@sha256:DIGEST | jq -r '.[0].Architecture'
```

Example output:
```
amd64
```

**Step 3: Check for multi-arch manifest**

```bash
podman manifest inspect IMAGE:TAG 2>/dev/null
```

**If multi-arch manifest exists**:
```json
{
  "manifests": [
    {
      "platform": {
        "architecture": "amd64",
        "os": "linux"
      }
    },
    {
      "platform": {
        "architecture": "arm64",
        "os": "linux"
      }
    }
  ]
}
```

**If NO multi-arch manifest**:
```
Error: IMAGE:TAG: image not known
```

**Step 4: Document findings in metadata.yaml**

**Single architecture** (most common):
```yaml
artifacts:
  - uri: quay.io/mcp-servers/SERVER-NAME:TAG@sha256:DIGEST
    architectures:
      - linux/amd64
    multiArchSupport: false
```

**Multi-architecture**:
```yaml
artifacts:
  - uri: quay.io/mcp-servers/SERVER-NAME:TAG@sha256:DIGEST
    architectures:
      - linux/amd64
      - linux/arm64
    multiArchSupport: true
```

**Step 5: Add architecture tags**

In `metadata.yaml` tags section:
```yaml
tags:
  - arch:amd64        # Add for each supported architecture
  - arch:arm64        # If multi-arch
  - multi-arch        # If manifest list available
```

**Step 6: Assess customer impact**

Document customer compatibility:

**amd64 only** (most common):
```markdown
### Architecture Support

**Supported**: linux/amd64 only
**Multi-arch**: No

**Customer Impact**:
- ✅ Compatible with standard x86_64 OpenShift clusters
- ❌ Not compatible with ARM-based deployments (AWS Graviton, edge)
- ❌ Not compatible with IBM Z (s390x)
- ❌ Not compatible with IBM Power (ppc64le)

**Node Affinity Required**: Yes - deployment.yaml includes amd64 node selector
```

**Multi-arch**:
```markdown
### Architecture Support

**Supported**: linux/amd64, linux/arm64
**Multi-arch**: Yes

**Customer Impact**:
- ✅ Compatible with standard x86_64 OpenShift clusters
- ✅ Compatible with ARM-based deployments (AWS Graviton, edge)
- ❌ Not compatible with IBM Z (s390x)
- ❌ Not compatible with IBM Power (ppc64le)

**Node Affinity Required**: No - multi-arch manifest allows automatic selection
```

## Output

Provide the following information:

1. **Supported Architectures**: List of platforms (e.g., linux/amd64)
2. **Multi-arch Support**: Boolean (true/false)
3. **Architecture Tags**: Tags to add to metadata.yaml
4. **Customer Impact**: Compatibility assessment by customer segment
5. **Node Affinity Requirement**: Whether deployment needs node selector

## Customer segment compatibility

**Financial Services** (banks, insurance):
- Require: `s390x` for IBM Z mainframe
- Impact: If not supported, cannot deploy on mainframe

**Telecommunications**:
- Prefer: `arm64` for edge computing
- Impact: If not supported, limited edge deployment

**Cloud-Native Startups**:
- Prefer: `amd64` + `arm64` for cost optimization (AWS Graviton)
- Impact: If arm64 not supported, higher cloud costs

**Enterprise IT**:
- Require: `amd64` (standard)
- Optional: `ppc64le` for IBM Power deployments

## Common mistakes

❌ **Assuming multi-arch from base image**
   Just because base image is multi-arch doesn't mean MCP server image is

❌ **Not documenting single-arch limitation**
   Customer expectations need to be set early

❌ **Forgetting node affinity**
   Single-arch deployments require node selector in deployment.yaml

## Deployment implications

**Single architecture (e.g., amd64 only)**:

In `deployment.yaml`, add node affinity:
```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/arch
          operator: In
          values:
          - amd64
```

**Multi-architecture**:

No node affinity needed - Kubernetes automatically selects compatible nodes.

## Reference

See [ARCHITECTURE_TRACKING.md](../../ARCHITECTURE_TRACKING.md) for:
- Complete architecture tracking process
- Customer segment requirements
- Multi-arch manifest detection
- Node affinity configuration examples
