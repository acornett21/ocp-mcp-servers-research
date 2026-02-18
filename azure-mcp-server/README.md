# Azure MCP Server (azure-mcp-server)

## Overview

The Azure MCP Server enables AI agents and MCP clients to interact with Azure resources through natural language commands. It provides tools across 30+ Azure services including Storage, Cosmos DB, Key Vault, Azure Monitor, AKS, SQL, and more.

- **Provider**: Microsoft Corporation
- **Server ID**: `azure-mcp-server`
- **Quay Image**: `quay.io/mcp-servers/azure-mcp-server:runnable@sha256:aef2ded8aab4701489b1029360bb38225364ca8c3443b7fad94c0325adbb9a55`
- **MCR Image**: `mcr.microsoft.com/azure-sdk/azure-mcp:latest` (recommended)
- **Base Image**: UBI 9 (Quay) / ASP.NET Alpine (MCR)
- **Architecture**: amd64 (Quay), amd64+arm64 (MCR)
- **Transport**: stdio (default), HTTP (available in latest versions)
- **Deployment**: Conditionally compatible with OpenShift

## Important Notes on Image Selection

Two container images are available with significant differences:

| Feature | Quay.io Image | MCR Image |
|---------|---------------|-----------|
| **Base** | Red Hat UBI 9 | ASP.NET 10 Alpine |
| **Built** | October 2025 | February 2026 |
| **Architectures** | amd64 only | amd64 + arm64 |
| **HTTP Transport** | Uncertain (may predate) | Supported |
| **UBI Compliant** | Yes | No |
| **Registry** | quay.io/mcp-servers | mcr.microsoft.com |

For OpenShift deployment with HTTP transport, the **MCR image** is recommended despite not being UBI-based. The Quay image may not have HTTP transport support.

## Capabilities

This server exposes **50+ tools** (approximate) across the following Azure service categories:

### Best Practices (2 tools)
- `get_bestpractices` - Azure Functions and SDK guidance
- `azureterraformbestpractices` - Terraform for Azure guidance

### AI and Machine Learning (3 tools)
- `foundry` - Azure AI Foundry models, deployments, endpoints
- `search` - Azure AI Search resources, indexes, queries
- `speech` - Azure AI Speech services

### Analytics (3 tools)
- `applens` - Application performance diagnostics
- `kusto` - Azure Data Explorer operations
- `eventhubs` - Event Hubs management

### Compute (3 tools)
- `appservice` - App Service management
- `functionapp` - Azure Functions listing
- `aks` - AKS cluster listing

### Containers (1 tool)
- `acr` - Container Registry listing

### Databases (5 tools)
- `cosmos` - Cosmos DB operations
- `mysql` - MySQL server management
- `postgres` - PostgreSQL server management
- `redis` - Redis resource management
- `sql` - SQL Database operations

### Developer Tools (4 tools)
- `applicationinsights` - App Insights listing
- `appconfig` - App Configuration management
- `extension` - Azure CLI commands (local_required)
- `loadtesting` - Load testing operations

### DevOps (6 tools)
- `bicepschema` - Bicep schema retrieval
- `deploy` - Resource deployment
- `grafana` - Managed Grafana listing
- `monitor` - Azure Monitor queries
- `workbooks` - Azure Workbooks management

### Identity (1 tool)
- `role` - RBAC management

### Integration (3 tools)
- `eventgrid` - Event Grid management
- `datadog` - Datadog integration
- `servicebus` - Service Bus management

### Security (2 tools)
- `confidentialledger` - Confidential Ledger management
- `keyvault` - Key Vault operations (requires user confirmation for secrets)

### Storage (4 tools)
- `storage` - Storage account management
- `fileshares` - File share management
- `storagesync` - File Sync management
- `managedlustre` - Managed Lustre management

### Management (6 tools)
- `cloudarchitect` - Cloud architecture guidance
- `policy` - Azure Policy management
- `quota` - Resource quota management
- `resourcehealth` - Resource health checks
- `group` - Resource group listing
- `subscription` - Subscription listing

### Other (4 tools)
- `marketplace` - Marketplace discovery
- `communication` - SMS and email via Communication Services
- `signalr` - SignalR management
- `virtualdesktop` - Virtual Desktop management

## Deployment

### Transport Status

HTTP transport is supported in recent versions of the Azure MCP Server. The source code references both stdio and HTTP transport implementations. Some tools have `local_required` annotation and only work in stdio mode.

### Prerequisites

- Azure subscription with appropriate RBAC permissions
- Azure Service Principal (client ID + secret) or Managed Identity
- OpenShift cluster with internet egress to Azure APIs

### Server Modes

The server supports multiple modes:
- `namespace` (default) - Expose tools by Azure service namespace
- `consolidated` - Group related tools
- `all` - Expose all tools
- `single` - Expose specific tools by name

### Security Features

- **Entra ID Authentication**: Azure RBAC-based access control
- **Elicitation**: User confirmation required for sensitive operations (Key Vault secrets)
- **Read-only Mode**: Can restrict to read-only operations
- **Tool Annotations**: Destructive, secret, and local_required markers

## Configuration

### Required Credentials (from Secret)

| Variable | Description |
|----------|-------------|
| `AZURE_TENANT_ID` | Azure Entra ID tenant identifier |
| `AZURE_CLIENT_ID` | Service Principal client ID |
| `AZURE_CLIENT_SECRET` | Service Principal client secret |

### Optional Configuration (from ConfigMap)

| Variable | Description |
|----------|-------------|
| `AZURE_SUBSCRIPTION_ID` | Default subscription ID |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | Telemetry destination |
| `AZURE_MCP_COLLECT_TELEMETRY` | Enable/disable telemetry |

## Resource Requirements

| Profile | CPU | Memory |
|---------|-----|--------|
| Minimal | 100m | 256Mi |
| Recommended | 500m | 512Mi |
| High | 1000m | 1Gi |

## Architecture Support

- **Quay.io image**: linux/amd64 only
- **MCR image**: linux/amd64, linux/arm64 (multi-arch)

## External Dependencies

- **Azure Cloud**: Required for all operations. Communicates with Azure Management APIs over HTTPS.
- **Azure Entra ID**: Required for authentication.

## Disconnected Environment Considerations

This server requires connectivity to Azure Management APIs. It is not suitable for fully disconnected environments.

## Known Limitations

1. **Quay image age**: The Quay.io image (October 2025) may not include HTTP transport support
2. **MCR image base**: The MCR image uses Alpine (not UBI) which may not meet Red Hat compliance requirements
3. **Local-only tools**: Some tools (e.g., Azure CLI extensions) only work in stdio mode
4. **Port unknown**: HTTP transport port is not explicitly documented
5. **Config blob errors**: Quay.io image config blob returns HTTP 500 on inspection

---

**Research Date**: 2026-02-18
**Status**: Conditionally ready for OpenShift deployment (HTTP transport, MCR image recommended)
