---
name: discovering-mcp-images
description: Discover available container image tags for MCP servers and retrieve SHA256 digests. Use when researching MCP server container images or when container image location is known but specific tags are needed.
---

# Discovering MCP Container Images

Discover available tags and retrieve SHA256 digests for reproducible deployments.

## When to use this skill

- Starting research on a new MCP server
- Container image location is known but tag is unclear
- Need to verify available versions
- Want to ensure reproducible deployments with SHA256 digest

## Quick reference

**Never assume `:latest` tag exists** - many MCP server images use date-based or semantic versioning.

**Always use SHA256 digest** for reproducible deployments.

## Discovery workflow

Copy this checklist:

```
Image Discovery:
- [ ] Step 1: List available tags
- [ ] Step 2: Select appropriate tag
- [ ] Step 3: Get SHA256 digest
- [ ] Step 4: Document selection rationale
- [ ] Step 5: Construct full image URI
```

**Step 1: List available tags**

```bash
skopeo list-tags docker://quay.io/mcp-servers/SERVER-NAME
```

Example output:
```json
{
  "Repository": "quay.io/mcp-servers/alibaba-cloud-ops-mcp-server",
  "Tags": [
    "09-30-2025",
    "latest"
  ]
}
```

**Step 2: Select appropriate tag**

**Tag Selection Priority**:
1. ✅ **Semantic version** (e.g., `v1.2.3`) - BEST for production
2. ✅ **Date-based tag** (e.g., `09-30-2025`) - Good for tracking builds
3. ⚠️ **Latest tag** - Avoid for production (non-reproducible)

**Rationale to document**:
- Why this tag was selected
- Any version compatibility requirements
- Release notes or changelog reference

**Step 3: Get SHA256 digest**

```bash
skopeo inspect docker://quay.io/mcp-servers/SERVER-NAME:TAG | jq -r '.Digest'
```

Example output:
```
sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

**Step 4: Document selection rationale**

In `notes.md`:
```markdown
### Container Image Discovery

**Image Location**: quay.io/mcp-servers/SERVER-NAME
**Available Tags**: [list tags]
**Selected Tag**: TAG
**SHA256 Digest**: sha256:...
**Selection Rationale**: [Why this tag was chosen]
**Discovered**: YYYY-MM-DD
```

**Step 5: Construct full image URI**

Full URI format:
```
quay.io/mcp-servers/SERVER-NAME:TAG@sha256:DIGEST
```

Example:
```
quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

## Output

Provide the following information:

1. **Full Image URI**: Complete URI with tag and digest
2. **Available Tags**: List of all available tags
3. **Selected Tag**: The chosen tag
4. **SHA256 Digest**: The digest for reproducibility
5. **Tag Selection Recommendation**: Why this tag was selected

## Common mistakes

❌ **Using `:latest` without SHA digest**
   Not reproducible, image content can change

❌ **Assuming `:latest` tag exists**
   Many images don't publish a latest tag

❌ **Forgetting to document rationale**
   Team members won't understand why this tag was chosen

❌ **Not verifying image accessibility**
   Ensure you can actually pull the image

## Verification

After discovery, verify the image is accessible:

```bash
podman pull quay.io/mcp-servers/SERVER-NAME:TAG@sha256:DIGEST
```

If pull succeeds, proceed to architecture tracking.

## Reference

See [IMAGE_DISCOVERY.md](../../IMAGE_DISCOVERY.md) for:
- Complete discovery process
- Tag naming conventions
- Registry-specific considerations
- Troubleshooting pull errors
