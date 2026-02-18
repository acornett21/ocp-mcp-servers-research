# Research Notes - Terraform MCP Server

## Container Image Discovery

- **Registry**: quay.io/mcp-servers/terraform-mcp-server
- **Available Tags**: `10-03-2025` (only tag available)
- **Manifest Digest**: `sha256:3ee433bce1b3e5856d83e366dbb368ebdd8a73b39670152fd20d2d1506f0c937`
- **Base Image**: `registry.redhat.io/ubi9/ubi:latest` (from OCI annotations)
- **Created**: 2025-10-03T22:23:07Z
- **Git Revision**: `a467c5c3b658cb31bf21105b08df3cffa0f60ca7`
- **Upstream Binaries**: Available at https://releases.hashicorp.com/terraform-mcp-server

### Tag Selection Rationale

Only one tag (`10-03-2025`) is available in the Quay mirror. This corresponds to the date-based versioning used for the MCP server images.

## Architecture Support

- **Supported**: linux/amd64 only
- **Multi-arch**: No manifest list available (single image manifest)
- **Verification**: `podman manifest inspect` confirmed single-image manifest
- **Node Affinity**: Required in deployment.yaml to target amd64 nodes
- **Note**: HashiCorp provides multi-platform binaries upstream but the Quay image is amd64 only

## Transport Mode Validation

- **stdio**: Supported (default mode, via `stdio` command or default)
- **Streamable-HTTP**: Supported (via `streamable-http` command or TRANSPORT_MODE env var)
- **Validation Evidence**: Official HashiCorp documentation and GitHub README explicitly document streamable-http transport
- **Decision**: SUITABLE for OpenShift deployment via HTTP transport

### Transport Details

The server uses command arguments or environment variables to select transport mode:
- `terraform-mcp-server stdio` or default - Standard I/O
- `terraform-mcp-server streamable-http` or `TRANSPORT_MODE=streamable-http` - HTTP on port 8080

**Critical for containers**: Must set `TRANSPORT_HOST=0.0.0.0` to bind to all interfaces. Default is `127.0.0.1` which won't work in Kubernetes.

HTTP mode exposes:
- `/mcp` - MCP protocol endpoint (configurable via MCP_ENDPOINT)
- `/health` - Health check endpoint

### Advanced HTTP Features

The server has built-in support for:
- Rate limiting (global and per-session, configurable)
- CORS (strict, development, disabled modes)
- TLS (via certificate/key files)
- Session management (stateful or stateless)

## Tool Organization

The server has 46 tools organized into 3 toolsets:

1. **registry** (9 tools) - Default, read-only, no auth needed
   - Public Terraform Registry queries for providers, modules, policies

2. **registry-private** (4 tools) - Read-only, requires TFE_TOKEN
   - Private registry queries for HCP Terraform/TFE

3. **terraform** (33 tools) - Mixed access, requires TFE_TOKEN
   - Workspace CRUD, run management, variable management, tags, stacks, policy sets
   - Includes write operations (create/update/delete)

### Default Toolset Behavior

By default, only the `registry` toolset is enabled. This is safe for deployment as it's entirely read-only and doesn't require any authentication. The `terraform` and `registry-private` toolsets must be explicitly enabled via `--toolsets` flag and require a `TFE_TOKEN`.

## Deployment Suitability

**SUITABLE** for OpenShift deployment

**Rationale**:
- HTTP transport explicitly supported with documented port, endpoints, and health check
- Health check endpoint (`/health`) available for HTTP probes
- Red Hat UBI 9 base image (OpenShift compatible)
- Default toolset is read-only and auth-free (low risk)
- Built-in rate limiting and CORS (security features)
- MPL-2.0 license
- HashiCorp is a strategic Red Hat partner
- Go binary (lightweight, fast startup)

## Beta Status

The Terraform MCP Server is **beta software** per HashiCorp. The documentation states: "Do not use beta functionality in production environments." This is important context for deployment decisions.

## Open Questions

1. Will the Quay mirror be updated with newer versions?
2. What is the timeline for GA release?
3. Does the upstream binary support additional architectures (arm64) that could be containerized?

## Decisions Made

1. **Use Quay mirror image** for consistency with other MCP servers in catalog
2. **Target streamable-http transport** for deployment
3. **Set TRANSPORT_HOST=0.0.0.0** - critical for container networking
4. **Default to registry toolset only** - safe, no auth required
5. **Make TFE_TOKEN optional** - only needed for workspace management
6. **Use /health endpoint** for HTTP probes (better than TCP socket)
7. **Document beta status** prominently
