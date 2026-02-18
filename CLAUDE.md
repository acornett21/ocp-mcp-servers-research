# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository is an in-depth exploration of MCP (Model Context Protocol) servers for deployment to OpenShift clusters. The goal is to document, validate, and create deployment artifacts for each MCP server from the curated list at https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers.

## Repository Structure

Each MCP server should be organized in its own subdirectory:

```
ocp_mcp_deploy/
├── CLAUDE.md                     # This file
├── SKILLS.md                     # Skills documentation (all implemented)
├── plan.md                       # Project plan and server tracking
├── mcp_servers_catalog.json     # Complete catalog of all 23 MCP servers
├── ARCHITECTURE_TRACKING.md     # Architecture support reference
├── IMAGE_DISCOVERY.md           # Container image discovery reference
├── TRANSPORT_VALIDATION.md      # Transport mode validation reference
├── .claude/                      # Claude Code configuration
│   └── skills/                  # Invocable Claude Code skills
│       ├── validating-mcp-transports/
│       │   └── SKILL.md         # Transport validation skill
│       ├── discovering-mcp-images/
│       │   └── SKILL.md         # Image discovery skill
│       ├── tracking-mcp-architectures/
│       │   └── SKILL.md         # Architecture tracking skill
│       ├── researching-mcp-servers/
│       │   └── SKILL.md         # Research orchestration skill
│       └── deploying-mcp-openshift/
│           └── SKILL.md         # OpenShift deployment skill
├── <mcp-server-name>/           # One directory per MCP server
│   ├── README.md                # Server-specific documentation
│   ├── metadata.yaml            # McpServer schema YAML
│   ├── deployment.yaml          # OpenShift Deployment manifest
│   ├── service.yaml             # OpenShift Service manifest
│   ├── secret-template.yaml     # Secret template (credentials)
│   ├── configmap.yaml           # ConfigMap for non-sensitive config
│   ├── networkpolicy.yaml       # NetworkPolicy for security
│   ├── DEPLOYMENT.md            # Detailed deployment guide
│   ├── references.md            # Links and references
│   └── notes.md                 # Investigation notes
└── templates/                   # Reusable templates for new servers
    ├── README.template.md
    ├── metadata.template.yaml
    ├── deployment.template.yaml
    └── service.template.yaml
```

## MCP Server Metadata Schema

This repository uses a standardized YAML schema to capture MCP server information. The schema is based on the McpServer OpenAPI specification with the following key objects:

### McpServer (Primary Schema)

**Required Fields**: `id`, `name`, `toolCount`

**Key Sections**:
- **Basic Info**: id, name, description, version, provider, license
- **Discovery**: repositoryUrl, sourceCode, documentationUrl, tags
- **Security**: securityIndicators (verifiedSource, secureEndpoint, sast, readOnlyTools)
- **Deployment**: deploymentMode (local/remote), artifacts (OCI images), transports (stdio/sse/http)
- **Tools**: Array of McpTool objects describing exposed tools
- **Runtime**: runtimeMetadata with deployment configuration guidance
- **Endpoints**: Network endpoints for remote servers

### McpTool

**Required Fields**: `name`, `accessType`

Describes individual tools exposed by the MCP server:
- name, description
- accessType: read_only, read_write, or execute
- parameters: Array of McpToolParameter objects

### McpRuntimeMetadata

Provides deployment guidance for OpenShift:
- **defaultPort**: Default listening port (maps to MCPServer.spec.mcpPort)
- **defaultArgs**: Default command-line arguments
- **requiredEnvironmentVariables**: Must be set (from Secrets/ConfigMaps)
- **optionalEnvironmentVariables**: Optional configuration
- **recommendedResources**: CPU/memory recommendations (minimal, recommended, high)
- **healthEndpoints**: Liveness and readiness probe paths
- **capabilities**: Runtime requirements (network, filesystem, GPU)

### McpArtifact

**Required Fields**: `uri`

Describes container artifacts:
- uri: OCI image location with tag and digest (e.g., quay.io/org/image:tag@sha256:digest)
- Timestamps for creation and updates
- **architectures**: List of supported platforms (e.g., linux/amd64, linux/arm64, linux/s390x, linux/ppc64le)
- **multiArchSupport**: Boolean indicating if manifest list is available

**Important**: Always use SHA256 digest for reproducible deployments. See [IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md) for tag discovery process.

## Process Documentation

This repository includes comprehensive process documentation for researching and deploying MCP servers:

### Image Discovery Process
See [IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md) for the complete container image discovery process.

**Key Points**:
- **Never assume `:latest` tag exists** - many images use date-based or semantic versioning
- Use `skopeo list-tags` to discover available tags
- Always use SHA256 digest for reproducible deployments
- Document tag selection rationale in notes.md

**Quick Reference**:
```bash
# List available tags
skopeo list-tags docker://quay.io/mcp-servers/server-name

# Get digest for specific tag
skopeo inspect docker://quay.io/mcp-servers/server-name:TAG | jq -r '.Digest'

# Pull with tag and digest
podman pull quay.io/mcp-servers/server-name:TAG@sha256:DIGEST
```

### Architecture Tracking
See [ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md) for architecture support documentation.

**Key Points**:
- **Document all supported architectures**: amd64, arm64, s390x, ppc64le
- **Track multi-arch support**: Note if manifest list is available
- **Add architecture tags**: Use `arch:amd64`, `arch:arm64`, etc. in metadata.yaml
- **Consider customer needs**: Different segments require different architectures

**Supported Architectures**:
- `linux/amd64` - Intel/AMD 64-bit (most common)
- `linux/arm64` - ARM 64-bit (AWS Graviton, edge computing)
- `linux/s390x` - IBM Z mainframe (zOS compatibility)
- `linux/ppc64le` - IBM Power (high-performance computing)

**Quick Reference**:
```bash
# Check image architecture
podman inspect IMAGE | jq -r '.[0].Architecture'

# Check for multi-arch manifest
podman manifest inspect IMAGE 2>/dev/null
```

## Working with MCP Servers

### Using Skills for MCP Server Research and Deployment

This project uses Claude Code skills to standardize the research and deployment process. See [SKILLS.md](SKILLS.md) for complete skill documentation.

**Available Skills**:
1. **`validating-mcp-transports`** - **USE THIS FIRST** - Validate transport mode (stdio/HTTP/SSE) to determine OpenShift suitability
2. **`discovering-mcp-images`** - Discover container image tags and SHA256 digests
3. **`tracking-mcp-architectures`** - Identify supported CPU architectures
4. **`researching-mcp-servers`** - Complete Phase 1 research workflow (orchestrates skills 1-3)
5. **`deploying-mcp-openshift`** - Create OpenShift deployment manifests (only for HTTP/SSE servers)

### Recommended Workflow for New MCP Server

**Option 1: Use the orchestrator skill** (recommended for most servers):
```
Use skill: researching-mcp-servers
Provide: Server name from mcp_servers_catalog.json
```

This will automatically:
- Create server directory
- Discover container image with SHA digest
- Track architecture support
- Validate transport modes
- Create all documentation files
- Populate metadata.yaml
- **Stop with clear decision** if stdio-only (mark as "Deferred")
- Continue to deployment phase if HTTP/SSE supported

**Option 2: Use individual skills** (for complex cases or troubleshooting):

1. **Critical first step** - Validate transport mode:
   ```
   Use skill: validating-mcp-transports
   ```
   - ✅ HTTP/SSE → Proceed with deployment
   - ❌ stdio-only → Mark "Deferred", skip manifests

2. Discover container image:
   ```
   Use skill: discovering-mcp-images
   ```

3. Track architecture support:
   ```
   Use skill: tracking-mcp-architectures
   ```

4. Create deployment manifests (only if HTTP/SSE):
   ```
   Use skill: deploying-mcp-openshift
   ```

### Manual Process Reference

For cases where skills cannot be used, the detailed manual process is documented in:
- [IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md) - Container image tag discovery
- [ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md) - Architecture support tracking
- [TRANSPORT_VALIDATION.md](TRANSPORT_VALIDATION.md) - Transport mode validation

### Key Considerations for Each Server

**Security**:
- Never hardcode credentials - use Secrets and ConfigMaps
- Document required secrets in metadata.yaml under requiredEnvironmentVariables
- Note security indicators (SAST, verified source, secure endpoints)
- Identify tool access types (read_only vs read_write vs execute)

**Deployment**:
- Document resource requirements (minimal, recommended, high)
- Specify health check endpoints (or use TCP probes if none available)
- Note deployment mode (local container vs remote service)
- List supported transports (stdio, sse, http)
- **Document architecture support** - see [ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md)
- **Use node affinity** in deployment.yaml if single-arch only
- **Include NetworkPolicy** for security hardening

**Documentation**:
- Provide complete information, never abbreviate or summarize
- Include full code examples, not placeholders
- Specify exact command structures and API interfaces
- Document all tools with parameters and access types

## Important Notes

**Target Audience**: This repository explores MCP servers for:
- Official Red Hat MCP servers (GA and strategically aligned)
- Strategic partner MCP servers (validated with Ecosystem team)
- IBM MCP servers (if formally provided and approved)

**Quality Standards**:
- All servers must be containerized following Red Hat standards
- Security scanning and compliance required
- Version tracking and signing
- Published to trusted registry (Quay preferred)
- Support tier clearly identified (Official, Partner, Community)

**Disconnected Environments**: Document any external dependencies for mirroring in disconnected OpenShift clusters.

**Version Alignment**: Note MCP spec version and Gateway version compatibility.

**Image References**: Always use full image URI with tag and SHA256 digest for reproducible deployments:
```yaml
image: quay.io/mcp-servers/server:tag@sha256:digest
```

## Research Process Improvements

Based on findings from the first server (Alibaba Cloud OPS), critical process improvements have been identified and converted into Claude Code skills:

### Skills-Based Process (Recommended)

**Phase 1: Core Validation Skills** (implemented in [.claude/skills/](.claude/skills/)):
1. **`validating-mcp-transports`** - **CRITICAL** - Prevents wasted effort on stdio-only servers
2. **`discovering-mcp-images`** - Ensures reproducible deployments with SHA digests
3. **`tracking-mcp-architectures`** - Documents platform compatibility

**Phase 2: Orchestration Skill**:
4. **`researching-mcp-servers`** - Combines Phase 1 skills into complete research workflow

**Phase 3: Deployment Skill**:
5. **`deploying-mcp-openshift`** - Creates production-ready OpenShift manifests (HTTP/SSE only)

See [SKILLS.md](SKILLS.md) for complete skill documentation and usage examples.

### Process Reference Documentation

For manual execution or understanding the underlying process:

1. **Container Image Discovery** ([IMAGE_DISCOVERY.md](IMAGE_DISCOVERY.md)):
   - Don't assume `:latest` tag exists
   - Use `skopeo list-tags` to discover available tags
   - Document tag selection rationale
   - Always use SHA256 digests

2. **Architecture Tracking** ([ARCHITECTURE_TRACKING.md](ARCHITECTURE_TRACKING.md)):
   - Document all supported architectures
   - Track multi-arch manifest availability
   - Add architecture tags to metadata
   - Include node affinity in deployments for single-arch images

3. **Transport Mode Validation** ([TRANSPORT_VALIDATION.md](TRANSPORT_VALIDATION.md)) - **CRITICAL**:
   - **MUST validate transport mode** during research phase, NOT deployment phase
   - stdio-only servers **cannot** be deployed to OpenShift as network services
   - HTTP/SSE servers are suitable for remote deployment
   - Check documentation, source code, and test locally to confirm
   - Mark stdio-only servers as "Deferred" or "Local-Only"

4. **Health Checks**:
   - Many MCP servers don't expose HTTP health endpoints
   - Use TCP socket probes on exposed ports (if network-based)
   - Document in notes.md if health endpoints are missing
   - stdio-only servers don't need health checks

5. **Security**:
   - Always create secret-template.yaml (never commit actual credentials)
   - Include NetworkPolicy for network isolation (HTTP/SSE servers only)
   - stdio-only servers cannot have NetworkPolicy (no network ports)
   - Document required vs optional environment variables
   - Note tool access types (read_only, read_write, execute)

## Development Standards

This project follows the global development standards:

**Preferred Languages**: GoLang (highest priority), Python

**Git Workflow**:
- Branch pattern: `{type}/{story-id}-{brief-description}`
- Types: feature/, fix/, docs/, test/, refactor/, chore/, spike/
- Conventional commits with DCO sign-off required
- All commits signed: `git commit -s`

**Documentation Standards**:
- NEVER abbreviate documentation
- Provide complete, detailed information
- Include full examples, not placeholders
- All files end with newline

**File Management**:
- Always confirm current directory before file operations
- All files MUST end with newline
- Check and fix missing trailing newlines