# AWS API MCP Server

**Provider**: Amazon Web Services (AWS)
**Status**: ⚠️ **stdio-only - Not suitable for OpenShift remote deployment**
**Container Image**: `quay.io/mcp-servers/awslabs/aws-api-mcp-server:10-01-2025@sha256:de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3`

---

## ⚠️ Transport Mode Limitation

**This MCP server uses stdio transport only and cannot be deployed as a network service in OpenShift.**

### Why This Matters

- **stdio transport** communicates via standard input/output streams, not network sockets
- **OpenShift/Kubernetes** services require network endpoints (HTTP/SSE) for pod-to-pod communication
- **MCP Gateway** expects HTTP or SSE endpoints to connect to remote MCP servers
- **Current Status**: stdio-only (as of image build 2025-10-01)
- **Future Roadmap**: AWS team is working on HTTP transport support

### Official Statement

From AWS Labs MCP documentation:
> "The MCP servers in this repository are designed to support stdio only."

**SSE Removal**: SSE transport was removed from all MCP servers on May 26th, 2025.
**HTTP Support**: Planned but not yet available.

---

## Overview

The AWS API MCP Server enables AI assistants to interact with AWS services and resources through AWS CLI commands. It provides a standardized Model Context Protocol interface for AWS operations.

### Key Capabilities

- Execute AWS CLI commands through MCP tools
- Interact with AWS services (EC2, S3, Lambda, RDS, etc.)
- Query AWS resource information
- Manage AWS infrastructure through AI assistants

### Use Cases

- AI-assisted cloud infrastructure management
- Automated AWS resource queries
- Natural language AWS operations
- Infrastructure-as-code assistance

---

## Deployment Options

### ✅ Supported: Local Execution

The AWS API MCP Server can be used locally via stdio transport:

#### Option 1: uvx (Recommended)

```bash
uvx awslabs.aws-api-mcp-server
```

#### Option 2: MCP Client Integration

Configure in your MCP client (Claude Desktop, VS Code, etc.):

```json
{
  "mcpServers": {
    "aws-api": {
      "command": "uvx",
      "args": ["awslabs.aws-api-mcp-server"]
    }
  }
}
```

#### Option 3: Container (stdio mode)

```bash
podman run -i \
  -e AWS_ACCESS_KEY_ID="${AWS_ACCESS_KEY_ID}" \
  -e AWS_SECRET_ACCESS_KEY="${AWS_SECRET_ACCESS_KEY}" \
  -e AWS_DEFAULT_REGION="${AWS_DEFAULT_REGION}" \
  quay.io/mcp-servers/awslabs/aws-api-mcp-server:10-01-2025@sha256:de2b895d6f7ef28512a4a3dcb63aa760cf20ee7dd49ab4346f167632a0fe4ac3
```

### ❌ Not Supported: OpenShift Remote Deployment

**Cannot deploy as a Kubernetes/OpenShift Service** due to stdio-only transport.

**Blocked Until**: HTTP or SSE transport support is implemented upstream.

---

## Configuration

### Required Environment Variables

The following AWS credentials are required:

```bash
AWS_ACCESS_KEY_ID=<your-access-key-id>
AWS_SECRET_ACCESS_KEY=<your-secret-access-key>
AWS_DEFAULT_REGION=<aws-region>  # e.g., us-east-1
```

### Optional Environment Variables

```bash
AWS_SESSION_TOKEN=<session-token>        # For temporary credentials
AWS_PROFILE=<profile-name>               # Use named AWS CLI profile
AWS_CONFIG_FILE=<path-to-config>         # Custom AWS config file location
AWS_SHARED_CREDENTIALS_FILE=<path>       # Custom credentials file location
```

### AWS CLI Configuration

The server uses the AWS CLI under the hood. Ensure AWS CLI is configured:

```bash
aws configure
```

Or set environment variables as shown above.

---

## Security

### Credentials Management

**⚠️ CRITICAL**: Never hardcode AWS credentials in code or configuration files.

**Best Practices**:
1. Use AWS IAM roles when running in AWS (EC2, ECS, Lambda)
2. Use environment variables for local development
3. Use AWS profiles for multiple account management
4. Rotate credentials regularly
5. Use least-privilege IAM policies

### IAM Permissions

The server requires IAM permissions for the AWS services it will interact with. Create a least-privilege IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "s3:ListBucket",
        "s3:GetObject",
        "lambda:ListFunctions",
        "rds:Describe*"
      ],
      "Resource": "*"
    }
  ]
}
```

**Adjust permissions** based on your specific use case.

### Tool Access Types

Most tools exposed by this server are `execute` access type:
- **execute**: Runs AWS CLI commands, may have side effects (create/delete resources)
- Some tools may be `read_only`: Query operations only (Describe*, List*, Get*)

**⚠️ WARNING**: AI agents can execute AWS commands. Use restrictive IAM policies.

---

## Architecture Support

**Supported Architectures**: linux/amd64 only
**Multi-arch**: No
**Base Image**: Red Hat UBI 8 with Python 3.12

### Compatibility

- ✅ x86_64 OpenShift clusters
- ❌ ARM-based deployments (AWS Graviton, edge)
- ❌ IBM Z mainframe (s390x)
- ❌ IBM Power (ppc64le)

**Note**: Architecture compatibility is only relevant if/when HTTP transport becomes available.

---

## Future Roadmap

### Planned Enhancements

According to AWS Labs documentation:

1. **HTTP Transport Support** (in development)
   - Will enable OpenShift/Kubernetes deployment
   - Streamable HTTP transport following MCP specification
   - Timeline: TBD

2. **Enhanced AWS Service Coverage**
   - Additional AWS services and operations
   - Improved error handling
   - Better AWS CLI integration

### Monitor for Updates

- **GitHub Repository**: https://github.com/awslabs/mcp
- **Issue Tracker**: https://github.com/awslabs/mcp/issues
- **Feature Requests**: Consider filing an enhancement request for HTTP transport

---

## Troubleshooting

### Common Issues

**1. No log output when running container**
- **Expected**: stdio servers don't produce startup logs
- **Solution**: This is normal behavior - server is waiting for stdin input

**2. Container exposes port 8080 but nothing listening**
- **Expected**: Port is exposed but not used (stdio-only)
- **Solution**: Use stdio transport, not network connections

**3. Cannot deploy to OpenShift**
- **Expected**: stdio transport is not network-compatible
- **Solution**: Wait for HTTP transport support or use local execution

**4. AWS credentials errors**
- **Check**: Environment variables are set correctly
- **Check**: IAM permissions are sufficient
- **Check**: AWS CLI is configured (`aws sts get-caller-identity`)

---

## References

- [Official Documentation](https://github.com/awslabs/mcp)
- [Container Image](https://quay.io/mcp-servers/awslabs/aws-api-mcp-server)
- [Research Notes](./notes.md)
- [All References](./references.md)
- [Transport Validation Process](../TRANSPORT_VALIDATION.md)

---

## Related Servers

- [Alibaba Cloud OPS MCP Server](../alibaba-cloud-ops-mcp-server/) - Also stdio-only

---

**Research Date**: 2026-02-18
**Container Image Built**: 2025-10-01
**Deployment Status**: ❌ Deferred (stdio-only limitation)
**Last Updated**: 2026-02-18
