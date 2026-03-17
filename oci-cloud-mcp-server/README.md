# Oracle OCI Cloud MCP Server

## Overview

The Oracle OCI Cloud MCP Server provides tools to interact with Oracle Cloud Infrastructure (OCI) services using the official OCI Python SDK directly. This server enables AI assistants and automation workflows to manage OCI resources programmatically without subprocess calls to the OCI CLI.

**Provider**: Oracle
**License**: Universal Permissive License v1.0
**Repository**: https://github.com/oracle/mcp/tree/main/src/oci-cloud-mcp-server

## Capabilities

### Tools

This server exposes **2 tools** for OCI interaction:

#### 1. invoke_oci_api

Execute OCI Python SDK operations programmatically with automatic pagination support.

**Access Type**: `execute` (can create, modify, and delete resources)

**Parameters**:
- `client_fqn` (string, required): Fully-qualified client class name
  - Example: `oci.core.ComputeClient`, `oci.identity.IdentityClient`
- `operation` (string, required): SDK method name in snake_case
  - Example: `list_instances`, `launch_instance`, `terminate_instance`
- `params` (object, required): JSON object with keyword arguments matching SDK method signatures
  - Complex parameters ending with `_details`, `_config`, etc. are auto-converted to OCI model objects

**Features**:
- Automatic pagination for list operations (returns all results)
- Intelligent parameter coercion to OCI model objects
- Support for all OCI services accessible via Python SDK

**Example Usage**:
```json
{
  "client_fqn": "oci.core.ComputeClient",
  "operation": "list_instances",
  "params": {
    "compartment_id": "ocid1.compartment.oc1...",
    "lifecycle_state": "RUNNING"
  }
}
```

#### 2. list_client_operations

Discover available operations for OCI client classes.

**Access Type**: `read_only`

**Parameters**:
- `client_fqn` (string, required): Fully-qualified client class name to inspect

**Example Usage**:
```json
{
  "client_fqn": "oci.core.VirtualNetworkClient"
}
```

### Supported OCI Services

The server supports all OCI services accessible via the Python SDK, including but not limited to:

- **Core Services**: Compute, Block Volume, VirtualNetwork, Object Storage
- **Identity & Access**: Identity, IAM Policy
- **Database**: Database, MySQL, NoSQL
- **Networking**: Load Balancer, DNS, VPN
- **Container Services**: Container Engine (OKE)
- **Developer Services**: Functions, API Gateway
- **Management**: Monitoring, Logging, Events
- **And many more**: Any service with an OCI Python SDK client

## Deployment

### OpenShift Deployment

This server **supports HTTP transport** and is suitable for remote deployment to OpenShift clusters.

**Deployment Mode**: `remote`
**Transport**: HTTP streaming via FastMCP 2.14.2 with Uvicorn
**Default Port**: 8080
**Endpoint Path**: `/mcp`

📖 **Complete Deployment Guide**: See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed instructions, troubleshooting, and security hardening.

#### Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with OCI credentials
oc create secret generic oci-cloud-mcp-server-credentials \
  --from-file=oci-config=$HOME/.oci/config \
  --from-file=oci-api-key=$HOME/.oci/oci_api_key.pem \
  -n mcp-servers

# 3. Deploy the server
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 4. Verify deployment
oc get pods -n mcp-servers -l app=oci-cloud-mcp-server
oc logs -n mcp-servers -l app=oci-cloud-mcp-server

# 5. Test connectivity
oc port-forward -n mcp-servers svc/oci-cloud-mcp-server 8080:8080
curl http://localhost:8080/mcp
```

#### Deployment Files

- `deployment.yaml` - Deployment with security context and node affinity
- `service.yaml` - Service exposing port 8080
- `secret-template.yaml` - Template for OCI credentials (DO NOT commit actual secrets)
- `configmap.yaml` - Optional non-sensitive configuration
- `networkpolicy.yaml` - Network isolation policy
- `DEPLOYMENT.md` - Complete deployment guide with troubleshooting

### Local Execution (stdio mode)

For development or testing, the server can run locally with stdio transport:

```bash
# Install and run with uvx
uvx oracle.oci-cloud-mcp-server

# Or run with HTTP mode locally
ORACLE_MCP_HOST=127.0.0.1 ORACLE_MCP_PORT=8080 uvx oracle.oci-cloud-mcp-server
```

## Configuration

### Required Environment Variables

These variables **must** be set for the server to function in OpenShift:

| Variable | Description | Secret |
|----------|-------------|--------|
| `OCI_CONFIG_FILE_CONTENT` | Base64-encoded OCI config file (~/.oci/config) | Yes |
| `OCI_KEY_FILE_CONTENT` | Base64-encoded OCI API private key | Yes |
| `ORACLE_MCP_HOST` | HTTP server hostname (use `0.0.0.0` for all interfaces) | No |
| `ORACLE_MCP_PORT` | HTTP server port (typically `8080`) | No |

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OCI_CONFIG_PROFILE` | `DEFAULT` | OCI configuration profile name |
| `OCI_SECURITY_TOKEN_FILE_CONTENT` | - | Base64-encoded security token (uses token signer if provided) |

### Authentication Methods

The server supports two authentication methods:

1. **API Key Signer** (default):
   - Requires: `OCI_CONFIG_FILE_CONTENT` and `OCI_KEY_FILE_CONTENT`
   - Best for: Long-lived service accounts

2. **Security Token Signer** (preferred when available):
   - Requires: All above + `OCI_SECURITY_TOKEN_FILE_CONTENT`
   - Best for: Temporary access, enhanced security

The server automatically prefers Security Token Signer when the token file is available.

### Resource Requirements

| Profile | CPU | Memory | Use Case |
|---------|-----|--------|----------|
| **Minimal** | 100m | 128Mi | Development, light usage |
| **Recommended** | 250m | 256Mi | Production, moderate usage |
| **High** | 500m | 512Mi | Heavy automation, multiple concurrent operations |

### Health Checks

The server exposes health endpoints for Kubernetes probes:

**Liveness Probe**:
- Path: `/mcp`
- Port: 8080
- Initial Delay: 10s
- Period: 30s

**Readiness Probe**:
- Path: `/mcp`
- Port: 8080
- Initial Delay: 5s
- Period: 10s

## Security

### IAM Permissions

The server executes all operations with the permissions of the configured OCI profile. **Implement least-privilege IAM policies**:

**Example - Read-Only Policy**:
```
Allow group mcp-readonly to inspect all-resources in tenancy
Allow group mcp-readonly to read all-resources in tenancy
```

**Example - Limited Admin Policy**:
```
Allow group mcp-compute-admin to manage instance-family in compartment MyCompartment
Allow group mcp-compute-admin to use virtual-network-family in compartment MyCompartment
```

### Credential Storage

**In OpenShift**:
- ✅ Store credentials in Kubernetes Secrets
- ✅ Use base64 encoding for file contents
- ❌ Never commit actual credentials to Git
- ✅ Rotate API keys regularly
- ✅ Use Security Token Signer for temporary access

### Network Security

The NetworkPolicy in this directory restricts:
- Ingress: Only from Gateway MCP clients on port 8080
- Egress: Only to OCI API endpoints (HTTPS/443) and DNS

### Tool Access Types

| Tool | Access Type | Risk |
|------|-------------|------|
| `invoke_oci_api` | `execute` | **High** - Can create, modify, delete resources |
| `list_client_operations` | `read_only` | Low - Discovery only |

**Mitigation**:
- Implement IAM policies to restrict what the server can do
- Monitor all API calls via OCI Audit logs
- Review automation workflows before deployment

### Best Practices

1. **Least Privilege**: Grant only necessary OCI permissions
2. **Secure Credentials**: Use Secrets, never environment variables in deployment YAML
3. **Network Isolation**: Deploy NetworkPolicy for egress filtering
4. **Audit Logging**: Enable OCI Audit to track all API calls
5. **Data Residency**: Ensure compliance with data location requirements
6. **Rotation**: Regularly rotate API keys and security tokens
7. **Monitoring**: Alert on unusual API usage patterns

## Architecture Support

**Supported Architectures**: `linux/amd64` only
**Multi-arch Support**: No

**Customer Impact**:
- ✅ Compatible with standard x86_64 OpenShift clusters
- ❌ Not compatible with ARM-based deployments (AWS Graviton, edge)
- ❌ Not compatible with IBM Z mainframe (s390x)
- ❌ Not compatible with IBM Power (ppc64le)

**Deployment Consideration**: The deployment manifest includes node affinity to ensure scheduling on amd64 nodes.

## Transport Modes

### stdio (Default)

Standard input/output mode for local execution:
```bash
uvx oracle.oci-cloud-mcp-server
```

**Use Cases**:
- Local development
- CLI integration
- Desktop AI assistants

### HTTP Streaming

Network-based transport for remote deployment:
```bash
ORACLE_MCP_HOST=0.0.0.0 ORACLE_MCP_PORT=8080 uvx oracle.oci-cloud-mcp-server
```

**Use Cases**:
- OpenShift deployment
- Multi-user access
- Enterprise integration

**Endpoint**: `http://<service>:8080/mcp`

## Troubleshooting

### Server Won't Start

**Check logs**:
```bash
oc logs -l app=oci-cloud-mcp-server --tail=50
```

**Common Issues**:
1. Missing OCI credentials → Verify Secret is mounted correctly
2. Invalid API key → Check fingerprint matches in OCI console
3. Wrong tenancy OCID → Verify in ~/.oci/config

### Authentication Errors

**Symptoms**: "NotAuthenticated" or "InvalidKeyId" errors

**Solutions**:
1. Verify API key fingerprint in OCI console
2. Check user OCID is correct
3. Ensure private key matches public key uploaded to OCI
4. Verify tenancy OCID

### Permission Denied

**Symptoms**: "NotAuthorized" or "Forbidden" errors

**Solutions**:
1. Check IAM policies for the authenticated user
2. Verify compartment OCID is accessible
3. Ensure operation is allowed by policy
4. Review OCI Audit logs for detailed error

### Network Connectivity

**Symptoms**: Timeout errors, cannot reach OCI API

**Solutions**:
1. Verify NetworkPolicy allows egress to OCI endpoints
2. Check firewall rules allow HTTPS/443 outbound
3. Confirm DNS resolution works
4. Test with `oc exec` and curl to `https://identity.us-phoenix-1.oraclecloud.com`

## Examples

### List Running Instances

```json
{
  "tool": "invoke_oci_api",
  "arguments": {
    "client_fqn": "oci.core.ComputeClient",
    "operation": "list_instances",
    "params": {
      "compartment_id": "ocid1.compartment.oc1...",
      "lifecycle_state": "RUNNING"
    }
  }
}
```

### Launch Compute Instance

```json
{
  "tool": "invoke_oci_api",
  "arguments": {
    "client_fqn": "oci.core.ComputeClient",
    "operation": "launch_instance",
    "params": {
      "launch_instance_details": {
        "compartment_id": "ocid1.compartment.oc1...",
        "availability_domain": "AD-1",
        "shape": "VM.Standard.E4.Flex",
        "display_name": "my-instance",
        "subnet_id": "ocid1.subnet.oc1..."
      }
    }
  }
}
```

### List Available Operations

```json
{
  "tool": "list_client_operations",
  "arguments": {
    "client_fqn": "oci.database.DatabaseClient"
  }
}
```

## References

- **Repository**: https://github.com/oracle/mcp/tree/main/src/oci-cloud-mcp-server
- **OCI Python SDK**: https://docs.oracle.com/en-us/iaas/tools/python/latest/
- **Container Image**: quay.io/mcp-servers/oracle/oci-cloud-mcp-server
- **OCI Documentation**: https://docs.oracle.com/en-us/iaas/

## License

Universal Permissive License v1.0

Copyright (c) 2026 Oracle and/or its affiliates
