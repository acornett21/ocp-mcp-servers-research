# Azure DevOps MCP Server

## Overview

The Azure DevOps MCP Server provides AI assistants with secure access to Azure DevOps data including work items, pull requests, builds, test plans, pipelines, repositories, wiki pages, and security alerts. It runs locally within your secure environment, ensuring project data never leaves your network.

**Provider**: Microsoft
**License**: MIT
**Transport**: stdio only (NOT suitable for OpenShift deployment)

## DEPLOYMENT LIMITATION

This MCP server **only supports stdio transport** and is designed exclusively for local execution. It cannot be deployed as a remote network service on OpenShift.

**Recommendation**: Use local execution via `npx @azure-devops/mcp <organization>` or request upstream HTTP/SSE transport support.

## Capabilities

### Tool Domains (approximately 30 tools)

Tools are organized into domain groups, loadable via the `-d` flag:

- **core** - Organizations, projects, teams
- **work** / **work-items** - Work items, sprints, backlogs, WIQL queries
- **pull-requests** - Pull request management and review
- **repositories** - Repository listing and management
- **pipelines** - CI/CD pipeline and build management
- **search** - Code search across repositories
- **test-plans** - Test plans, test cases, and results
- **wiki** - Wiki page access
- **advanced-security** - Security alerts and analysis

### Common Use Cases

- Daily standup preparation (sprint work items, blockers)
- Sprint planning support (backlog analysis, capacity planning)
- Code review context (PR details with linked work items)
- Pipeline monitoring (build status, test results)
- Project health assessment (velocity, risk analysis)

## Local Usage

### Via npx

```bash
npx -y @azure-devops/mcp <organization-name>
```

### With Domain Filtering

```bash
# Load only work items and pull requests domains
npx -y @azure-devops/mcp <organization-name> -d work-items -d pull-requests
```

### VS Code Configuration

```json
{
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "@azure-devops/mcp", "<organization-name>"]
}
```

## Configuration

### Required

| Variable | Description |
|----------|-------------|
| Organization name | Azure DevOps organization (passed as CLI argument) |

### Optional

| Variable | Description |
|----------|-------------|
| `AZURE_DEVOPS_PAT` | Personal Access Token for authentication |
| `-d <domain>` | Domain filter flag (can be repeated) |

## Security

- **Local execution**: No data leaves your environment
- **No external API calls**: Server communicates only with Azure DevOps APIs
- **User control**: Full control over data access
- **PAT authentication**: Uses Personal Access Tokens

## Container Image

- **Image**: `quay.io/mcp-servers/azure-devops-mcp:10-01-2025@sha256:1a3adf443310802ddca529719c75002208ad23b0050bfc3f0cfe86dd33e9e94c`
- **Base Image**: Red Hat UBI9 Node.js 22 minimal
- **Architecture**: linux/amd64 only
- **Created**: 2025-10-01
- **Status**: stdio-only, not deployable as remote service

## References

- [GitHub Repository](https://github.com/microsoft/azure-devops-mcp)
- [Microsoft Documentation](https://learn.microsoft.com/en-us/azure/devops/mcp-server/mcp-server-overview)
- [npm Package](https://www.npmjs.com/package/@azure-devops/mcp)
- [Container Image](https://quay.io/repository/mcp-servers/azure-devops-mcp)
- [Troubleshooting Guide](https://github.com/microsoft/azure-devops-mcp/blob/main/docs/TROUBLESHOOTING.md)
