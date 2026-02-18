# Azure MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Azure MCP Server to OpenShift with HTTP transport.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Deployment](#detailed-deployment)
- [Configuration](#configuration)
- [Architecture-Specific Deployment](#architecture-specific-deployment)
- [Network Configuration](#network-configuration)
- [Security Hardening](#security-hardening)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Monitoring and Logging](#monitoring-and-logging)
- [Scaling](#scaling)
- [Cleanup](#cleanup)

---

## Prerequisites

### Required Access

- **OpenShift Cluster**: OpenShift 4.12+ or compatible Kubernetes cluster
- **Cluster Permissions**: cluster-admin or namespace-admin role
- **CLI Tools**: `oc` (OpenShift CLI) and `az` (Azure CLI)

### Required Services

- **Azure Subscription**: Active Azure subscription
- **Azure Service Principal**: Application registration with appropriate RBAC permissions
- **Network Connectivity**: OpenShift pods must reach Azure Management APIs over HTTPS

### Azure Service Principal Setup

Create a Service Principal for the MCP server:

```bash
az ad sp create-for-rbac --name "mcp-server-sp" --role Reader \
  --scopes /subscriptions/YOUR_SUBSCRIPTION_ID
```

For write operations, assign a broader role:

```bash
az ad sp create-for-rbac --name "mcp-server-sp" --role Contributor \
  --scopes /subscriptions/YOUR_SUBSCRIPTION_ID
```

Save the output values (appId, password, tenant) for the secret creation step.

### Architecture Requirements

- **MCR image**: amd64 or arm64 nodes (multi-arch)
- **Quay image**: amd64 (x86_64) nodes only

### Image Selection

| Image | Base | HTTP Transport | UBI Compliant |
|-------|------|---------------|---------------|
| MCR (recommended) | ASP.NET Alpine | Yes | No |
| Quay.io | UBI 9 | Uncertain | Yes |

---

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create Azure SP (if not already done)
az ad sp create-for-rbac --name "mcp-server-sp" --role Reader \
  --scopes /subscriptions/YOUR_SUBSCRIPTION_ID

# 3. Create secret with Azure credentials
oc create secret generic azure-mcp-server-credentials \
  --from-literal=azure-tenant-id=YOUR_TENANT_ID \
  --from-literal=azure-client-id=YOUR_CLIENT_ID \
  --from-literal=azure-client-secret=YOUR_CLIENT_SECRET \
  -n mcp-servers

# 4. Deploy all resources
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 5. Verify deployment
oc get pods -n mcp-servers -w
```

---

## Detailed Deployment

### Step 1: Create Namespace

```bash
oc new-project mcp-servers
```

### Step 2: Create Azure Credentials Secret

**IMPORTANT**: Never commit actual credentials to git.

```bash
oc create secret generic azure-mcp-server-credentials \
  --from-literal=azure-tenant-id=YOUR_TENANT_ID \
  --from-literal=azure-client-id=YOUR_CLIENT_ID \
  --from-literal=azure-client-secret=YOUR_CLIENT_SECRET \
  -n mcp-servers
```

Verify:

```bash
oc get secret azure-mcp-server-credentials -n mcp-servers
oc describe secret azure-mcp-server-credentials -n mcp-servers
```

### Step 3: Apply ConfigMap

```bash
oc apply -f configmap.yaml -n mcp-servers
```

### Step 4: Deploy the MCP Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

Watch the pod:

```bash
oc get pods -n mcp-servers -w
```

### Step 5: Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

### Step 6: Apply NetworkPolicy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

---

## Configuration

### Environment Variables

**From Secret** (sensitive):
- `AZURE_TENANT_ID` - Azure Entra ID tenant identifier
- `AZURE_CLIENT_ID` - Service Principal application ID
- `AZURE_CLIENT_SECRET` - Service Principal client secret

**From ConfigMap** (non-sensitive):
- `AZURE_SUBSCRIPTION_ID` - Default subscription (optional)
- `AZURE_MCP_COLLECT_TELEMETRY` - Telemetry toggle

### Server Modes

The server supports multiple operational modes:

- **namespace** (default): Expose tools by Azure service namespace
- **consolidated**: Group related tools together
- **all**: Expose all available tools
- **single**: Expose specific tools by name

### Read-Only Mode

For restricted environments, enable read-only mode to prevent write operations.

### Resource Allocation

| Profile | CPU | Memory |
|---------|-----|--------|
| Minimal | 100m | 256Mi |
| Recommended | 500m | 512Mi |
| High | 1000m | 1Gi |

---

## Architecture-Specific Deployment

### MCR Image (Multi-Arch)

The MCR image supports amd64 and arm64. To allow scheduling on any supported architecture, remove the node affinity block from deployment.yaml.

### Quay Image (amd64 Only)

If using the Quay image, node affinity for amd64 is required (already configured in deployment.yaml).

---

## Network Configuration

### Service Access

```bash
curl http://azure-mcp-server.mcp-servers.svc.cluster.local:8080
```

### Azure API Connectivity

The server requires HTTPS egress to Azure Management APIs:
- `management.azure.com` - Azure Resource Manager
- `login.microsoftonline.com` - Entra ID authentication
- Various Azure service endpoints (all over port 443)

---

## Security Hardening

### Pod Security

- Non-root user: `runAsNonRoot: true`
- Drop all capabilities: `capabilities.drop: [ALL]`
- Seccomp profile: `RuntimeDefault`
- No privilege escalation

### Azure RBAC

- Use least-privilege Service Principal roles
- Consider using Reader role for read-only operations
- Audit Azure activity logs for MCP server operations
- Rotate Service Principal credentials regularly

### Tool Annotations

The Azure MCP Server provides rich tool annotations:
- **destructive**: Can delete/modify resources
- **secret**: May expose sensitive data
- **local_required**: Only works in stdio mode (not available remotely)
- **read_only**: Safe, no state changes

---

## Verification

```bash
# Check deployment
oc get deployment azure-mcp-server -n mcp-servers

# Check pod
oc get pods -l app=azure-mcp-server -n mcp-servers

# Check logs
oc logs -l app=azure-mcp-server -n mcp-servers

# Test connectivity
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- \
  sh -c "nc -zv azure-mcp-server 8080"
```

---

## Troubleshooting

### Pod Not Starting

- Check node architecture: `oc get nodes -l kubernetes.io/arch=amd64`
- Check secret exists: `oc get secret azure-mcp-server-credentials -n mcp-servers`
- Check image pull: `oc describe pod -l app=azure-mcp-server -n mcp-servers`

### Authentication Failures

- Verify Service Principal credentials are correct
- Check Service Principal has not expired
- Ensure RBAC role assignments are in place
- Test credentials: `az login --service-principal -u CLIENT_ID -p SECRET --tenant TENANT_ID`

### Transport Issues

- Check logs for transport startup messages
- Verify `--transport http` flag is accepted by the server version
- If HTTP transport not available, try the MCR `latest` image (most recent)

### DNS Resolution

- Verify NetworkPolicy has `namespaceSelector: {}` for DNS
- Check DNS: `oc exec deployment/azure-mcp-server -- nslookup management.azure.com`

---

## Monitoring and Logging

```bash
# Real-time logs
oc logs -f deployment/azure-mcp-server -n mcp-servers

# Resource usage
oc adm top pod -l app=azure-mcp-server -n mcp-servers

# Events
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

---

## Scaling

```bash
# Scale replicas
oc scale deployment azure-mcp-server --replicas=3 -n mcp-servers

# Autoscale
oc autoscale deployment azure-mcp-server \
  --min=1 --max=5 --cpu-percent=70 -n mcp-servers
```

---

## Cleanup

```bash
oc delete deployment azure-mcp-server -n mcp-servers
oc delete service azure-mcp-server -n mcp-servers
oc delete configmap azure-mcp-server-config -n mcp-servers
oc delete secret azure-mcp-server-credentials -n mcp-servers
oc delete networkpolicy azure-mcp-server -n mcp-servers
```

---

## Additional Resources

- [Azure MCP Server Documentation](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
- [Azure MCP Server GitHub](https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server)
- [Azure Service Principal](https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal)
- [Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/)
- [OpenShift Documentation](https://docs.openshift.com/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
