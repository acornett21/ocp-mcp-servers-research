# Research Notes - Azure MCP Server (azure-mcp-server)

## Container Image Discovery

- **Quay.io Registry**: quay.io/mcp-servers/azure-mcp-server
- **Available Quay tags**: `10-01-2025`, `runnable` (both identical - same digest)
- **Quay digest**: `sha256:aef2ded8aab4701489b1029360bb38225364ca8c3443b7fad94c0325adbb9a55`
- **Quay base image**: `registry.redhat.io/ubi9/ubi:latest`
- **Quay build date**: 2025-10-01T17:14:26Z
- **Quay issues**: Config blob returns HTTP 500 on `skopeo inspect` (same as other Quay MCP server images)

- **MCR Registry**: mcr.microsoft.com/azure-sdk/azure-mcp
- **MCR tag**: `latest`
- **MCR amd64 digest**: `sha256:68e7e76aceb67de63daf7b57f60fce5cceeecf5029b2f6c871cf8211554d32ba`
- **MCR base image**: `mcr.microsoft.com/dotnet/aspnet:10.0-alpine`
- **MCR build date**: 2026-02-13T02:42:18Z
- **MCR multi-arch**: Yes (amd64 + arm64)
- **MCR source**: Built from `microsoft/mcp` repo, branch `main`, commit `526b8fa`

## Architecture Support

- **Quay image**: linux/amd64 only (single OCI manifest, no manifest list)
- **MCR image**: linux/amd64, linux/arm64 (manifest list with 2 entries)
- **Multi-arch**: MCR only

## Transport Mode Validation

### Evidence for HTTP Transport Support

1. **Microsoft docs (tools page)**: Lists `Transport` as a server start parameter with description "Transport mechanism to use for Azure MCP Server"
2. **Source code (Program.cs)**: Explicitly references "http-transport-specific implementations" vs "stdio-transport-specific implementations", with comment that HTTP implementations "must be registered within ServiceStartCommand.ExecuteAsync()"
3. **Tool annotations**: `local_required` annotation exists, documented as "the tool is only available when the Azure MCP server runs in Local (STDIO) mode" - implying a non-local (HTTP) mode exists
4. **ASP.NET Core**: MCR image uses ASP.NET Core 10 runtime, which provides HTTP hosting capability
5. **Project file**: References `Microsoft.AspNetCore.App` FrameworkReference

### Uncertainties

1. **Port**: HTTP transport port is not explicitly documented anywhere
2. **Quay image**: October 2025 build may predate HTTP transport implementation
3. **Command flags**: Exact `--transport http` flag syntax not documented in README
4. **Local-only tools**: Some tools will not work in HTTP mode (marked with `local_required`)

### Decision

**HTTP transport IS supported** in the latest Azure MCP Server versions. However:
- The Quay.io image (Oct 2025) may not have this capability
- The MCR image (Feb 2026) is recommended for HTTP transport
- Port configuration needs runtime discovery

## Deployment Suitability

**CONDITIONALLY SUITABLE for OpenShift deployment**

Rationale:
- HTTP transport confirmed in source code and documentation
- MCR image has ASP.NET Core base (HTTP capable) but is NOT UBI-based
- Quay image has UBI base but may lack HTTP transport (older build)
- Some tools are local-only (won't work in HTTP mode)
- Authentication via Azure Entra ID (Service Principal or Managed Identity)

### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| Use MCR image | Latest version, HTTP transport, multi-arch | Not UBI-based, Alpine base |
| Use Quay image | UBI-based, Red Hat compliant | Old (Oct 2025), HTTP may not work |
| Rebuild from source | Full control, can use UBI base | Complex, maintenance burden |

## Key Findings

1. **Massive tool set**: 50+ tools covering 30+ Azure services
2. **Server modes**: namespace, consolidated, all, single - flexible tool exposure
3. **Security**: Entra ID auth, RBAC, elicitation for sensitive ops, read-only mode
4. **Tool annotations**: Rich metadata (destructive, idempotent, secret, local_required)
5. **.NET 10 runtime**: ASP.NET Core AOT compiled
6. **Package availability**: npm, PyPI, NuGet, Docker
7. **Active development**: Latest MCR image is from Feb 13, 2026

## Open Questions

1. What is the HTTP transport port? Need to check `azmcp server start --help` or runtime logs
2. Does the Quay.io image (Oct 2025) support `--transport http`?
3. Is there a plan to provide a UBI-based image with HTTP transport support?
4. What is the exact command to enable HTTP transport? (`--transport http`? `--transport sse`?)
5. Which specific tools are marked `local_required`?

## Decisions Made

- **Image recommendation**: MCR image for HTTP transport despite not being UBI-based
- **Transport**: HTTP transport confirmed available (source code evidence)
- **Deployment approach**: Create manifests targeting MCR image with HTTP transport
- **Status**: Marked as "conditionally compatible" due to image base trade-off
- **Tool count**: Approximate 50+ (exact count varies with server mode and version)

---

**Research Date**: 2026-02-18
**Researcher**: Claude Code (researching-mcp-servers skill)
