# MuleSoft MCP Server

## Overview

The MuleSoft MCP Server bridges Large Language Models with the MuleSoft Anypoint Platform. It enables natural language interactions through AI-powered IDEs to perform platform operations including API specification development, application management, asset publication, and deployment to CloudHub 2.0 and Runtime Fabric.

**Provider**: MuleSoft (Salesforce)
**License**: Proprietary (requires Anypoint Platform subscription)
**Transport**: stdio only (NOT suitable for OpenShift deployment)

## DEPLOYMENT LIMITATION

This MCP server **only supports stdio transport** based on available documentation and is designed for local IDE execution. It cannot be deployed as a remote network service on OpenShift.

**Recommendation**: Use local execution via `npx @mulesoft/mcp-server start` or request upstream HTTP/SSE transport support.

## Capabilities

### Documented Feature Areas

- **API Specification Development** - Create and manage API specs
- **Application Creation and Configuration** - Build and configure apps
- **Agent Network Creation** - Set up agent networks
- **Asset Publication** - Publish to Anypoint Exchange
- **Deployment Management** - Deploy to CloudHub 2.0 and Runtime Fabric
- **Application Security** - Manage security settings

Note: Exact tool names and parameters are not fully documented in public documentation. A separate tool reference is available to MuleSoft customers.

## Local Usage

### Prerequisites

- Node.js 20+
- Git
- Anypoint Platform subscription
- Organization administrator access (for connected apps)
- Anypoint Extension Pack v1.10.0+ (for IDE integration)

### Via npx

```bash
npx @mulesoft/mcp-server start
```

### IDE Configuration

Supported IDEs: VS Code, Cursor, Windsurf, Claude Desktop, Zed, Cline, Trae

## Configuration

### Required Environment Variables (from Secret)

| Variable | Description |
|----------|-------------|
| `ANYPOINT_CLIENT_ID` | Connected app client ID |
| `ANYPOINT_CLIENT_SECRET` | Connected app client secret |

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ANYPOINT_REGION` | `PROD_US` | Platform region: `PROD_US`, `PROD_EU`, `PROD_CA`, `PROD_JP` |

## Security

- Connected app authentication via client credentials
- Organization-level access control
- Proprietary, closed-source software

## Container Image

- **Image**: `quay.io/mcp-servers/mulesoft-mcp-server:10-07-2025@sha256:81059f8c446ae88097d6602c0cd4dba709cb2048e1a9c9825f832eee0aebf620`
- **Base Image**: Red Hat UBI9 Node.js 20
- **Architecture**: linux/amd64 only
- **Created**: 2025-10-07
- **Status**: stdio-only, not deployable as remote service

## References

- [MuleSoft MCP Server Documentation](https://docs.mulesoft.com/mulesoft-mcp-server/)
- [Anypoint Platform](https://www.mulesoft.com/platform/enterprise-integration-platform-saas)
- [Container Image](https://quay.io/repository/mcp-servers/mulesoft-mcp-server)
