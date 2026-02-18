# Container Image Discovery Process

## Overview

When researching MCP servers, we cannot assume that container images follow standard tagging conventions (like `:latest`). This document defines the process for discovering available container images and their tags.

---

## The Problem

**Initial Failure**: Attempting to pull `quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:latest` failed with "manifest unknown"

**Root Cause**: The image uses date-based tagging (`09-30-2025`) instead of semantic versioning or `latest` tag

**Impact**: Without proper tag discovery, we cannot:
- Determine if an image exists at the listed registry
- Identify the most recent/stable version
- Document reproducible deployments with specific SHAs

---

## Improved Discovery Process

### Step 1: Verify Repository Exists

Use `skopeo` to inspect the repository without pulling the image:

```bash
skopeo inspect docker://quay.io/mcp-servers/server-name | jq '{
  Name: .Name,
  Tags: .RepoTags,
  Created: .Created,
  Architecture: .Architecture,
  Os: .Os,
  Layers: (.Layers | length),
  Labels: .Labels
}'
```

**If repository doesn't exist**: Error will indicate "manifest unknown" or "repository not found"

### Step 2: List Available Tags

#### Option A: Using Skopeo (Recommended)

```bash
skopeo list-tags docker://quay.io/mcp-servers/server-name
```

**Example Output**:
```json
{
  "Repository": "quay.io/mcp-servers/server-name",
  "Tags": [
    "09-30-2025",
    "v0.9.1",
    "stable"
  ]
}
```

#### Option B: Using Podman

```bash
podman search --list-tags quay.io/mcp-servers/server-name
```

**Example Output**:
```
NAME                                           TAG
quay.io/mcp-servers/server-name                09-30-2025
quay.io/mcp-servers/server-name                v0.9.1
quay.io/mcp-servers/server-name                stable
```

#### Option C: Quay.io API (Fallback)

```bash
curl -s "https://quay.io/api/v1/repository/mcp-servers/server-name/tag/?onlyActiveTags=true" | \
  jq -r '.tags[] | "\(.name) - Modified: \(.last_modified) - Size: \(.size)"'
```

### Step 3: Select Appropriate Tag

**Tag Selection Priority**:
1. **Specific version tag** (e.g., `v0.9.1`, `1.2.3`) - Best for reproducibility
2. **Date-based tag** (e.g., `09-30-2025`, `2025-09-30`) - Good for tracking build dates
3. **Semantic tags** (e.g., `stable`, `production`) - Use with caution, may change
4. **latest** tag - Avoid if possible, not reproducible

**Avoid**:
- `dev`, `development`, `nightly` - Unstable
- `latest` - Not reproducible, may not exist
- Undocumented custom tags without clear meaning

### Step 4: Get Image Digest (SHA)

Once you've selected a tag, get its SHA256 digest:

```bash
skopeo inspect docker://quay.io/mcp-servers/server-name:TAG | jq -r '.Digest'
```

**Example Output**:
```
sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

### Step 5: Document Full Image Reference

Use the complete image reference with digest:

```yaml
artifacts:
  - uri: quay.io/mcp-servers/server-name:TAG@sha256:DIGEST
```

**Example**:
```yaml
artifacts:
  - uri: quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

---

## Automated Discovery Script

### discover-image.sh

```bash
#!/bin/bash
# Image Discovery Script
# Usage: ./discover-image.sh quay.io/mcp-servers/server-name

set -euo pipefail

IMAGE_REPO="$1"

echo "=== MCP Server Image Discovery ==="
echo "Repository: $IMAGE_REPO"
echo ""

# Step 1: Check if repository exists
echo "Step 1: Checking if repository exists..."
if ! skopeo inspect docker://"$IMAGE_REPO" >/dev/null 2>&1; then
    echo "❌ Repository not found or not accessible"
    echo "Attempting to list tags anyway..."
fi

# Step 2: List available tags
echo ""
echo "Step 2: Listing available tags..."
if command -v skopeo &> /dev/null; then
    TAGS=$(skopeo list-tags docker://"$IMAGE_REPO" 2>/dev/null || echo '{"Tags":[]}')
    echo "$TAGS" | jq -r '.Tags[]' | while read -r tag; do
        echo "  - $tag"
    done

    TAG_COUNT=$(echo "$TAGS" | jq -r '.Tags | length')
    echo ""
    echo "Total tags found: $TAG_COUNT"
else
    echo "⚠️  skopeo not installed. Using podman..."
    podman search --list-tags "$IMAGE_REPO" 2>/dev/null || echo "No tags found"
fi

# Step 3: Inspect latest or most recent tag
echo ""
echo "Step 3: Attempting to inspect common tags..."
for TAG in "latest" "stable" "production"; do
    if skopeo inspect docker://"$IMAGE_REPO:$TAG" >/dev/null 2>&1; then
        echo ""
        echo "Found tag: $TAG"
        skopeo inspect docker://"$IMAGE_REPO:$TAG" | jq '{
          Name: .Name,
          Digest: .Digest,
          Created: .Created,
          Architecture: .Architecture,
          Os: .Os,
          RepoTags: .RepoTags
        }'
        break
    fi
done

echo ""
echo "=== Discovery Complete ==="
```

**Usage**:
```bash
chmod +x discover-image.sh
./discover-image.sh quay.io/mcp-servers/alibaba-cloud-ops-mcp-server
```

---

## Updated Research Process

Add to Phase 1 - Container Analysis section of plan.md:

### 3. Container Analysis (Updated)

- [ ] **Image Discovery**:
  ```bash
  # List available tags
  skopeo list-tags docker://quay.io/mcp-servers/server-name

  # Select appropriate tag based on priority:
  # 1. Semantic version (v1.2.3)
  # 2. Date-based (YYYY-MM-DD or MM-DD-YYYY)
  # 3. Stable/production tags
  # 4. Avoid "latest" if possible
  ```

- [ ] **Get Image Digest**:
  ```bash
  # Get SHA256 digest for selected tag
  skopeo inspect docker://quay.io/mcp-servers/server-name:TAG | jq -r '.Digest'
  ```

- [ ] **Pull and Inspect Container**:
  ```bash
  # Pull with specific tag and digest
  podman pull quay.io/mcp-servers/server-name:TAG@sha256:DIGEST

  # Inspect architecture and configuration
  podman inspect quay.io/mcp-servers/server-name:TAG@sha256:DIGEST
  ```

- [ ] **Document in metadata.yaml**:
  ```yaml
  artifacts:
    - uri: quay.io/mcp-servers/server-name:TAG@sha256:DIGEST
      createdAt: "YYYY-MM-DDTHH:MM:SSZ"
      architectures:
        - linux/amd64
        - linux/arm64  # if multi-arch
      multiArchSupport: true/false
  ```

---

## Common Issues and Solutions

### Issue 1: "manifest unknown" Error

**Symptoms**: `podman pull` fails with "manifest unknown: manifest unknown"

**Causes**:
- Image doesn't exist at the specified repository
- Tag doesn't exist (e.g., no "latest" tag)
- Registry permissions issue
- Typo in repository name

**Solution**:
1. Use `skopeo list-tags` to find available tags
2. Verify repository URL on catalog page
3. Check registry permissions (some images may be private)
4. Try alternative registries (ghcr.io, docker.io, etc.)

### Issue 2: Multiple Registries

**Symptoms**: Catalog lists one registry, but image exists elsewhere

**Example**:
- Catalog says: `quay.io/mcp-servers/server-name`
- Actual location: `ghcr.io/vendor/server-name`

**Solution**:
1. Check GitHub repository for container registry badges
2. Look for `.github/workflows` for CI/CD publish steps
3. Check README for actual image location
4. Document both catalog URL and actual URL in references.md

### Issue 3: No Tags Listed

**Symptoms**: `skopeo list-tags` returns empty array or fails

**Possible Causes**:
- Repository is private
- Image hasn't been published yet (catalog lists future image)
- Registry API is restricted

**Solution**:
1. Check if repository is public on registry web UI
2. Verify with vendor if image is published
3. Document as "Container image not yet available" in notes.md
4. Mark server status as "Blocked" in tracking table

---

## Best Practices

### 1. Always Use Digests in Production

**❌ Don't**:
```yaml
image: quay.io/mcp-servers/server:latest
```

**✅ Do**:
```yaml
image: quay.io/mcp-servers/server:v1.2.3@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

**Reason**: Tags can be overwritten; digests are immutable

### 2. Document Tag Rationale

In notes.md, explain why a specific tag was chosen:

```markdown
**Container Image Selection**:
- Selected tag: `09-30-2025`
- Rationale: Most recent date-based tag; no semantic versioning available
- Digest: `sha256:a4c21de6...`
- Alternative tags considered: None available
```

### 3. Check for Updates Regularly

Container images may be updated. Document checking process:

```bash
# Check for newer tags
skopeo list-tags docker://quay.io/mcp-servers/server-name | \
  jq -r '.Tags[]' | sort -V | tail -5

# Compare digests to detect updates
OLD_DIGEST="sha256:a4c21de6..."
NEW_DIGEST=$(skopeo inspect docker://quay.io/mcp-servers/server-name:TAG | jq -r '.Digest')

if [ "$OLD_DIGEST" != "$NEW_DIGEST" ]; then
    echo "⚠️  Image has been updated!"
fi
```

---

## Tools Required

### Essential

- **skopeo**: Image inspection and tag listing
  ```bash
  # macOS
  brew install skopeo

  # RHEL/Fedora
  sudo dnf install skopeo

  # Ubuntu/Debian
  sudo apt install skopeo
  ```

- **podman**: Container runtime and inspection
  ```bash
  # macOS
  brew install podman

  # RHEL/Fedora
  sudo dnf install podman
  ```

### Optional

- **jq**: JSON parsing for formatted output
  ```bash
  brew install jq  # macOS
  sudo dnf install jq  # RHEL/Fedora
  ```

- **curl**: Direct registry API queries
  (Usually pre-installed)

---

## Registry-Specific Notes

### Quay.io (quay.io)

- **API Endpoint**: `https://quay.io/api/v1/repository/`
- **Public Tags**: Visible without authentication
- **Web UI**: `https://quay.io/repository/ORG/REPO?tab=tags`
- **Note**: May show "latest" in UI but not published

### GitHub Container Registry (ghcr.io)

- **API Endpoint**: Uses GitHub Packages API
- **Public Tags**: Visible for public repos
- **Web UI**: Package page on GitHub repository
- **Note**: Often used by GitHub Actions workflows

### Docker Hub (docker.io)

- **API Endpoint**: `https://hub.docker.com/v2/repositories/`
- **Public Tags**: Visible without authentication
- **Web UI**: `https://hub.docker.com/r/ORG/REPO/tags`
- **Note**: Most common, but Red Hat prefers Quay

---

## Example: Alibaba Cloud OPS MCP Server

**Discovery Process**:

```bash
# Step 1: List tags
$ skopeo list-tags docker://quay.io/mcp-servers/alibaba-cloud-ops-mcp-server
{
  "Repository": "quay.io/mcp-servers/alibaba-cloud-ops-mcp-server",
  "Tags": [
    "09-30-2025"
  ]
}

# Step 2: Get digest
$ skopeo inspect docker://quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025 | jq -r '.Digest'
sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44

# Step 3: Get architecture
$ skopeo inspect docker://quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025 | jq -r '.Architecture'
amd64

# Step 4: Pull with digest
$ podman pull quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

**Documented Result**:
```yaml
artifacts:
  - uri: quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
    createdAt: "2025-09-30T22:35:54.908605314Z"
    architectures:
      - linux/amd64
    multiArchSupport: false
```

---

## Summary Checklist

For each MCP server, complete these steps:

- [ ] Use `skopeo list-tags` to discover available tags
- [ ] Select most appropriate tag (not "latest" if avoidable)
- [ ] Get SHA256 digest for selected tag
- [ ] Check architecture support
- [ ] Pull image with tag@digest format
- [ ] Document full URI in metadata.yaml
- [ ] Note tag selection rationale in notes.md
- [ ] Verify image actually runs (basic smoke test)

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Owner**: Chris Hambridge
