# References - Cloudera Iceberg MCP Server

## Official Resources

### Documentation
- **Primary Repository**: https://github.com/cloudera/iceberg-mcp-server
- **Cloudera Website**: https://www.cloudera.com/
- **Red Hat Catalog Entry**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers

### Container Image
- **Registry**: Quay.io
- **Repository**: quay.io/mcp-servers/iceberg-mcp-server
- **Available Tags**: `10-01-2025`, `10-2-2025`
- **Selected Tag**: `10-2-2025`
- **Digest**: sha256:f7253cd2801a3c17c6cd3d0114d456d15142d0efb1139beb9c793e5fd393e055
- **Full URI**: `quay.io/mcp-servers/iceberg-mcp-server:10-2-2025@sha256:f7253cd2801a3c17c6cd3d0114d456d15142d0efb1139beb9c793e5fd393e055`
- **Base Image**: registry.redhat.io/ubi8/python-312

### Provider Information
- **Provider**: Cloudera, Inc.
- **Website**: https://www.cloudera.com/
- **GitHub Organization**: https://github.com/cloudera
- **Support**: https://github.com/cloudera/iceberg-mcp-server/issues

## Red Hat Catalog

- **Catalog Source**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers
- **Server ID**: iceberg-mcp-server
- **Listed Name**: Cloudera Iceberg MCP Server
- **Catalog Entry**: Server #3 of 23 strategic partner MCP servers

## Protocol & Specifications

### Model Context Protocol (MCP)
- **Protocol Specification**: https://modelcontextprotocol.org/
- **GitHub**: https://github.com/modelcontextprotocol
- **Transport Standards**: stdio, HTTP, SSE

### MCP Transport Support
- **stdio**: Default mode for local integrations
- **HTTP**: Network deployments (port 8080)
- **SSE**: Server-Sent Events (port 3000)
- **Configuration**: Via `MCP_TRANSPORT` environment variable

## Related Projects

### Apache Iceberg
- **Website**: https://iceberg.apache.org/
- **Documentation**: https://iceberg.apache.org/docs/latest/
- **GitHub**: https://github.com/apache/iceberg
- **Description**: Open table format for huge analytic datasets

### Apache Impala
- **Website**: https://impala.apache.org/
- **Documentation**: https://impala.apache.org/docs/build/html/
- **GitHub**: https://github.com/apache/impala
- **Description**: Native analytic database for Apache Hadoop

### Cloudera Data Platform
- **Product Page**: https://www.cloudera.com/products/cloudera-data-platform.html
- **Documentation**: https://docs.cloudera.com/
- **Iceberg on CDP**: https://docs.cloudera.com/cdp/latest/iceberg/

## MCP Clients (Compatible)

### HTTP/SSE Transport Compatible
- **MCP Gateway**: Network-based MCP Gateway for OpenShift
- **Web-based MCP Clients**: Any client supporting HTTP/SSE transports

### stdio Transport Compatible
- **Claude Desktop**: Official Anthropic MCP client
- **VS Code Extension**: MCP integration for Visual Studio Code
- **Claude Code**: CLI tool with MCP support

## Community Resources

### Issue Tracking
- **GitHub Issues**: https://github.com/cloudera/iceberg-mcp-server/issues
- **Feature Requests**: File via GitHub Issues

### Cloudera Community
- **Community Forums**: https://community.cloudera.com/
- **Documentation**: https://docs.cloudera.com/

### Apache Community
- **Iceberg Slack**: https://apache-iceberg.slack.com/
- **Impala Mailing List**: https://impala.apache.org/community.html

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
- [Deploying MCP OpenShift Skill](../.claude/skills/deploying-mcp-openshift/SKILL.md)

### Related Server Research
- [Alibaba Cloud OPS MCP Server](../alibaba-cloud-ops-mcp-server/) - stdio-only (Deferred)
- [AWS API MCP Server](../aws-api-mcp-server/) - stdio-only (Deferred)
- **This is the first HTTP/SSE-capable server researched!**

## Technical References

### Container Tools
- **Podman Documentation**: https://docs.podman.io/
- **Skopeo Documentation**: https://github.com/containers/skopeo
- **Red Hat UBI**: https://developers.redhat.com/products/rhel/ubi

### OpenShift Resources
- **OpenShift Documentation**: https://docs.openshift.com/
- **Kubernetes Service**: https://kubernetes.io/docs/concepts/services-networking/service/
- **NetworkPolicy Guide**: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- **ConfigMaps**: https://kubernetes.io/docs/concepts/configuration/configmap/
- **Secrets**: https://kubernetes.io/docs/concepts/configuration/secret/

### Python Ecosystem
- **uv (Package Manager)**: https://github.com/astral-sh/uv
- **Python 3.12**: https://docs.python.org/3.12/
- **Red Hat UBI Python**: https://catalog.redhat.com/software/containers/ubi8/python-312/

## Data Lakehouse References

### Iceberg Table Format
- **Iceberg Spec**: https://iceberg.apache.org/spec/
- **Iceberg API**: https://iceberg.apache.org/docs/latest/api/
- **Iceberg Performance**: https://iceberg.apache.org/docs/latest/performance/

### Impala Query Engine
- **SQL Reference**: https://impala.apache.org/docs/build/html/topics/impala_langref.html
- **Performance Tuning**: https://impala.apache.org/docs/build/html/topics/impala_performance.html
- **Security**: https://impala.apache.org/docs/build/html/topics/impala_security.html

### Data Lakehouse Architecture
- **Lakehouse Whitepaper**: https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf
- **Iceberg Netflix Blog**: https://netflixtechblog.com/introducing-iceberg-tables-91a0c22f1d2f

## Security Resources

### Impala Security
- **Authentication**: https://impala.apache.org/docs/build/html/topics/impala_authentication.html
- **Authorization**: https://impala.apache.org/docs/build/html/topics/impala_authorization.html
- **Auditing**: https://impala.apache.org/docs/build/html/topics/impala_auditing.html

### Kubernetes Security
- **Pod Security Standards**: https://kubernetes.io/docs/concepts/security/pod-security-standards/
- **Network Policies**: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- **Secrets Management**: https://kubernetes.io/docs/concepts/configuration/secret/#best-practices

## Additional Notes

- **HTTP Transport**: First server in our research with HTTP/SSE support
- **External Dependency**: Requires Apache Impala coordinator
- **Read-Only Mode**: Server enforces read-only SQL queries for safety
- **Deployment Ready**: All prerequisites met for OpenShift deployment

---

**Last Updated**: 2026-02-18
**Research Status**: Complete (HTTP/SSE transport confirmed)
**Deployment Status**: Ready for manifest creation
