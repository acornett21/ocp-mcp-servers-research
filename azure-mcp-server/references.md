# References - Azure MCP Server (azure-mcp-server)

## Official Resources

- **Documentation**: https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/
- **Repository**: https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server
- **Parent Repository**: https://github.com/microsoft/mcp
- **Tools Reference**: https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/

## Container Images

- **Quay.io (Red Hat)**: https://quay.io/mcp-servers/azure-mcp-server
  - Tags: `10-01-2025`, `runnable`
  - Base: UBI 9
  - Architecture: amd64 only
- **MCR (Microsoft)**: https://mcr.microsoft.com/azure-sdk/azure-mcp
  - Tag: `latest`
  - Base: ASP.NET 10 Alpine
  - Architecture: amd64, arm64

## Package Managers

- **npm**: `@azure/mcp` - `npx -y @azure/mcp@latest server start`
- **PyPI**: `msmcp-azure` - `uvx --from msmcp-azure azmcp server start`
- **NuGet**: `Azure.Mcp` - `dotnet tool install Azure.Mcp`

## Azure Services Documentation

- **Azure Portal**: https://portal.azure.com/
- **Azure Entra ID**: https://learn.microsoft.com/en-us/entra/identity/
- **Azure RBAC**: https://learn.microsoft.com/en-us/azure/role-based-access-control/
- **Azure CLI**: https://learn.microsoft.com/en-us/cli/azure/

## Red Hat Catalog

- **Red Hat MCP Servers Page**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers
- **Provider Classification**: Strategic Red Hat Partner

## Related Projects

- **Model Context Protocol**: https://modelcontextprotocol.io/
- **Azure Developer CLI**: https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/
- **Azure MCP Server for GitHub Copilot**: https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/how-to/github-copilot-coding-agent

## Issues and Discussions

- **GitHub Issues**: https://github.com/microsoft/mcp/issues

---

**Last Updated**: 2026-02-18
