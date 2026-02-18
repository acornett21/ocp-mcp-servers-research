# Container Architecture Tracking

## Overview

Container architecture support is critical for enterprise customers who run OpenShift on various platforms including x86_64 (amd64), ARM, IBM Z (s390x), and IBM Power (ppc64le). This document defines how we track and document architecture support for MCP servers.

---

## Supported OpenShift Architectures

Red Hat OpenShift supports multiple architectures:

### Primary Architectures
- **amd64** (x86_64): Intel/AMD 64-bit processors - most common
- **arm64** (aarch64): ARM 64-bit processors - growing adoption (AWS Graviton, Apple Silicon)
- **s390x**: IBM Z mainframe - enterprise workloads, zOS compatibility
- **ppc64le**: IBM Power (little-endian) - high-performance computing

### Architecture Identification

When inspecting container images, use the following platform identifiers:

| Platform String | Architecture | Common Names | Use Cases |
|----------------|--------------|--------------|-----------|
| `linux/amd64` | x86_64 | amd64, x86-64 | General purpose, most cloud providers |
| `linux/arm64` | aarch64 | arm64, aarch64, ARM64 | AWS Graviton, Apple Silicon, edge computing |
| `linux/s390x` | s390x | IBM Z, z/Architecture | Mainframe, zOS, enterprise mission-critical |
| `linux/ppc64le` | ppc64le | IBM Power (LE) | High-performance computing, AI workloads |

---

## Multi-Architecture Support

### Multi-Arch Manifests

Modern container registries support **manifest lists** (OCI Index) that allow a single image tag to reference multiple architecture-specific images.

**Benefits**:
- Single image reference works across all platforms
- Automatic architecture selection at runtime
- Simplified deployment manifests

**Detection**:
```bash
podman manifest inspect quay.io/repository/image:tag
```

Look for `manifests` array with multiple `platform` entries.

---

## Metadata Schema Updates

### metadata.yaml Structure

```yaml
artifacts:
  - uri: quay.io/mcp-servers/example-server:tag@sha256:digest
    createdAt: "2025-09-30T22:35:54Z"
    updatedAt: "2025-09-30T22:35:54Z"
    architectures:
      - linux/amd64        # List all supported architectures
      - linux/arm64
      - linux/s390x
      - linux/ppc64le
    multiArchSupport: true  # true if manifest list, false if single arch

tags:
  - category-tag
  - arch:amd64              # Add arch: prefix tags for each supported arch
  - arch:arm64
  - arch:s390x
  - arch:ppc64le
```

### Catalog JSON Structure

```json
{
  "id": "example-server",
  "name": "Example MCP Server",
  "container_image": "quay.io/mcp-servers/example-server:tag@sha256:digest",
  "architectures": [
    "linux/amd64",
    "linux/arm64",
    "linux/s390x",
    "linux/ppc64le"
  ],
  "multi_arch_support": true
}
```

---

## Architecture Tags

Use consistent tagging in metadata.yaml to enable filtering and searching:

### Tag Format

```yaml
tags:
  - arch:amd64      # x86_64 support
  - arch:arm64      # ARM 64-bit support
  - arch:s390x      # IBM Z support
  - arch:ppc64le    # IBM Power support
```

### Special Tags

```yaml
tags:
  - arch:multi      # Multi-architecture manifest available
  - arch:single     # Single architecture only
```

---

## Container Inspection Process

### Step 1: Pull Image

```bash
podman pull quay.io/mcp-servers/server-name:tag
```

**Note**: You may see platform mismatch warnings if the image doesn't support your local architecture. This is expected and doesn't affect inspection.

### Step 2: Inspect Image

```bash
podman inspect quay.io/mcp-servers/server-name:tag --format json | \
  jq '.[0] | {Architecture: .Architecture, Os: .Os, Platform: "\(.Os)/\(.Architecture)"}'
```

**Example Output**:
```json
{
  "Architecture": "amd64",
  "Os": "linux",
  "Platform": "linux/amd64"
}
```

### Step 3: Check for Multi-Arch Manifest

```bash
podman manifest inspect quay.io/mcp-servers/server-name:tag 2>/dev/null
```

**If multi-arch**:
```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.index.v1+json",
  "manifests": [
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:...",
      "platform": {
        "architecture": "amd64",
        "os": "linux"
      }
    },
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:...",
      "platform": {
        "architecture": "arm64",
        "os": "linux"
      }
    }
  ]
}
```

**If single-arch**: Command will fail or return image manifest (not index)

### Step 4: Document Findings

Record in both metadata.yaml and catalog JSON:
- List of supported architectures
- Whether multi-arch manifest exists
- Add appropriate arch: tags

---

## Customer Impact Analysis

### Architecture Requirements by Customer Segment

| Customer Type | Primary Arch | Secondary Arch | Notes |
|--------------|--------------|----------------|-------|
| Cloud-native startups | amd64, arm64 | - | Cost optimization with ARM |
| Financial services | amd64, s390x | - | Mainframe integration required |
| Government/Defense | amd64, s390x | ppc64le | Security compliance, legacy systems |
| Telecommunications | amd64, arm64 | - | Edge computing, 5G infrastructure |
| Enterprise hybrid | amd64 | arm64, s390x | Multi-platform strategy |

### Deployment Considerations

**amd64-only Servers**:
- ⚠️ Cannot run on ARM-based OpenShift nodes
- ⚠️ Cannot run on IBM Z (s390x) or IBM Power (ppc64le)
- ✅ Works on majority of cloud and on-premises deployments

**Multi-arch Servers**:
- ✅ Flexible deployment across heterogeneous clusters
- ✅ Supports cost optimization with ARM instances
- ✅ Enables mainframe integration scenarios

---

## Requesting Multi-Architecture Support

If an MCP server only supports single architecture, consider:

1. **Upstream Contribution**: File GitHub issue requesting multi-arch builds
2. **Red Hat Builds**: Request Red Hat to provide multi-arch builds for catalog
3. **Documentation**: Clearly document architecture limitations
4. **Alternatives**: Identify alternative MCP servers with broader arch support

### Example GitHub Issue Template

```markdown
**Title**: Request multi-architecture container builds

**Description**:
We would like to request multi-architecture container image builds for this MCP server to support Red Hat OpenShift customers running on diverse platforms.

**Requested Architectures**:
- [ ] linux/amd64 (already supported)
- [ ] linux/arm64 (AWS Graviton, edge computing)
- [ ] linux/s390x (IBM Z mainframe)
- [ ] linux/ppc64le (IBM Power)

**Business Justification**:
Red Hat OpenShift supports multiple architectures, and enterprise customers often require deployment flexibility across x86, ARM, IBM Z, and IBM Power platforms.

**Technical Approach**:
- Use multi-stage Docker builds with buildx
- Leverage GitHub Actions or CI/CD for automated multi-arch builds
- Publish manifest list to container registry

**References**:
- Docker Buildx: https://docs.docker.com/build/building/multi-platform/
- Red Hat UBI Multi-arch: https://catalog.redhat.com/software/containers/ubi8/python-312
```

---

## Testing Multi-Architecture Images

### Cross-Platform Testing

**Option 1: QEMU Emulation** (for basic testing)
```bash
podman run --platform linux/arm64 quay.io/mcp-servers/server:tag
```

**Option 2: Native Hardware**
- Test on actual ARM, s390x, or ppc64le OpenShift nodes
- Use OpenShift node selectors to target specific architectures

**Option 3: Multi-Arch CI/CD**
- GitHub Actions with matrix builds
- Red Hat CI infrastructure (for Red Hat-built images)

---

## Reporting

### Architecture Support Summary

Create summary reports showing architecture coverage:

```markdown
## MCP Server Architecture Coverage

**Total Servers**: 23
- **amd64 only**: 18 servers (78%)
- **Multi-arch**: 5 servers (22%)

**Multi-Arch Breakdown**:
- amd64 + arm64: 4 servers
- amd64 + arm64 + s390x + ppc64le: 1 server

**Architecture Gaps**:
- s390x support: 1 server (4%)
- ppc64le support: 1 server (4%)
- arm64 support: 5 servers (22%)
```

---

## Best Practices

1. **Always document architecture** in metadata.yaml and catalog JSON
2. **Test on native hardware** when possible for multi-arch validation
3. **Use SHA digests** for architecture-specific image references
4. **Prefer multi-arch manifests** for simplified deployments
5. **Tag consistently** using arch:* prefix for filtering
6. **Communicate limitations** clearly in README and documentation
7. **Advocate for multi-arch** support with upstream projects

---

## References

- **OpenShift Architectures**: https://docs.openshift.com/container-platform/latest/architecture/architecture.html
- **OCI Image Index**: https://github.com/opencontainers/image-spec/blob/main/image-index.md
- **Docker Multi-Platform**: https://docs.docker.com/build/building/multi-platform/
- **Red Hat UBI**: https://catalog.redhat.com/software/base-images

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Owner**: Chris Hambridge
