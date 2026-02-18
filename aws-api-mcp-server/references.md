# References - AWS API MCP Server

## Official Resources

### Documentation
- **Primary Documentation**: https://github.com/awslabs/mcp
- **Original Catalog URL** (404): https://awslabs.github.io/mcp/servers/aws-api-mcp-server/
- **AWS Labs MCP Repository**: https://github.com/awslabs/mcp

### Container Image
- **Registry**: Quay.io
- **Repository**: quay.io/mcp-servers/awslabs/aws-api-mcp-server
- **Tag**: 10-01-2025
- **Digest**: sha256:de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3
- **Full URI**: `quay.io/mcp-servers/awslabs/aws-api-mcp-server:10-01-2025@sha256:de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3`
- **Base Image**: registry.redhat.io/ubi8/python-312:latest

### Provider Information
- **Provider**: Amazon Web Services (AWS)
- **Organization**: AWS Labs
- **Website**: https://aws.amazon.com/

## Red Hat Catalog

- **Catalog Source**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers
- **Server ID**: aws-api-mcp-server
- **Listed Name**: AWS API MCP Server
- **Catalog Entry**: Server #2 of 23 strategic partner MCP servers

## Protocol & Specifications

### Model Context Protocol (MCP)
- **Protocol Specification**: https://modelcontextprotocol.org/
- **GitHub**: https://github.com/modelcontextprotocol
- **Transport Standards**: stdio, HTTP (streamable), SSE (deprecated)

### Transport Mode Changes
- **SSE Deprecation Date**: May 26th, 2025
- **Current Support**: stdio only
- **Future Roadmap**: HTTP (streamable) transport planned

## Related Projects

### MCP Clients (stdio-compatible)
- **Claude Desktop**: Official Anthropic MCP client
- **VS Code Extension**: MCP integration for Visual Studio Code
- **Kiro**: MCP-compatible AI client
- **Cursor**: AI code editor with MCP support
- **Windsurf**: MCP-enabled development environment
- **Claude Code**: CLI tool with MCP support

### AWS Integration
- **AWS CLI**: Required for server functionality
- **AWS SDK for Python (boto3)**: Underlying AWS integration
- **AWS Lambda**: Serverless deployment option mentioned in docs

## Community Resources

### Issue Tracking
- **GitHub Issues**: https://github.com/awslabs/mcp/issues
- **Feature Requests**: Consider filing HTTP transport enhancement request

### Community Discussions
- **MCP Discord**: Community discussions about protocol and implementations
- **AWS Forums**: AWS-specific questions and support

## Internal Documentation

### Project Documentation
- [Project Plan](../plan.md) - Overall project tracking
- [MCP Server Catalog](../mcp_servers_catalog.json) - Complete server list
- [Transport Validation Process](../TRANSPORT_VALIDATION.md) - Transport mode verification
- [Architecture Tracking Process](../ARCHITECTURE_TRACKING.MD) - Platform compatibility tracking
- [Image Discovery Process](../IMAGE_DISCOVERY.md) - Container image research workflow

### Skills Documentation
- [Researching MCP Servers Skill](../.claude/skills/researching-mcp-servers/SKILL.md)
- [Discovering MCP Images Skill](../.claude/skills/discovering-mcp-images/SKILL.md)
- [Tracking MCP Architectures Skill](../.claude/skills/tracking-mcp-architectures/SKILL.md)
- [Validating MCP Transports Skill](../.claude/skills/validating-mcp-transports/SKILL.md)

### Related Server Research
- [Alibaba Cloud OPS MCP Server](../alibaba-cloud-ops-mcp-server/) - Also stdio-only, same limitation

## Troubleshooting Resources

### Container Tools
- **Podman Documentation**: https://docs.podman.io/
- **Skopeo Documentation**: https://github.com/containers/skopeo
- **Red Hat UBI**: https://developers.redhat.com/products/rhel/ubi

### OpenShift Resources
- **OpenShift Documentation**: https://docs.openshift.com/
- **Kubernetes Service Mesh**: For future HTTP-based deployment
- **NetworkPolicy Guide**: For network isolation (when HTTP available)

## Additional Notes

- **Documentation URL Issue**: The catalog lists https://awslabs.github.io/mcp/servers/aws-api-mcp-server/ but it returns 404. Primary documentation is at https://github.com/awslabs/mcp
- **Future Monitoring**: Check AWS Labs MCP repository for HTTP transport implementation announcements
- **Catalog Update**: Red Hat catalog may need update when HTTP transport becomes available

---

**Last Updated**: 2026-02-18
**Research Status**: Complete (stdio-only limitation confirmed)
