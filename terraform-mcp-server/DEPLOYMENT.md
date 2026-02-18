# Terraform MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Terraform MCP Server to OpenShift with Streamable-HTTP transport.

> **Beta Notice**: This is beta software per HashiCorp. Do not use in production environments.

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
- **CLI Tools**: `oc` (OpenShift CLI) or `kubectl`

### Required Services

- **Internet Access**: Pods must reach `registry.terraform.io` (HTTPS) for registry tools
- **HCP Terraform** (optional): Only needed for workspace management toolset

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users deploying with the default registry toolset (no auth required):

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Deploy all resources (no secret needed for registry-only mode)
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 3. Verify deployment
oc get pods -n mcp-servers -w
```

For workspace management (requires TFE_TOKEN):

```bash
# Create secret with HCP Terraform token
oc create secret generic terraform-mcp-server-credentials \
  --from-literal=tfe-token=YOUR_TFE_API_TOKEN \
  -n mcp-servers

# Then deploy as above
```

---

## Detailed Deployment

### Step 1: Create Namespace

```bash
oc new-project mcp-servers
```

Or if the namespace already exists:

```bash
oc project mcp-servers
```

### Step 2: Apply ConfigMap

The ConfigMap configures transport mode and optional HCP Terraform settings:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Key settings:
- `transport-mode: "streamable-http"` - Enables HTTP transport
- `transport-host: "0.0.0.0"` - Binds to all interfaces (required for containers)
- `transport-port: "8080"` - HTTP port

Verify:

```bash
oc get configmap terraform-mcp-server-config -n mcp-servers -o yaml
```

### Step 3: Create Credentials Secret (Optional)

**Only needed if using the `terraform` or `registry-private` toolsets.** The default `registry` toolset works without authentication.

```bash
oc create secret generic terraform-mcp-server-credentials \
  --from-literal=tfe-token=YOUR_TFE_API_TOKEN \
  -n mcp-servers
```

Verify:

```bash
oc get secret terraform-mcp-server-credentials -n mcp-servers
```

### Step 4: Deploy the MCP Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

This will:
- Create a Deployment with 1 replica
- Configure streamable-http transport on port 8080
- Set up security contexts (non-root, drop capabilities, read-only root filesystem)
- Configure HTTP health probes at `/health`
- Set resource requests and limits
- Apply node affinity for amd64 architecture

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

Expected output:
```
NAME                                     READY   STATUS    RESTARTS   AGE
terraform-mcp-server-xxxxxxxxxx-xxxxx    1/1     Running   0          10s
```

### Step 5: Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify:

```bash
oc get service terraform-mcp-server -n mcp-servers
```

### Step 6: Apply NetworkPolicy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS
- Allows egress to HTTPS (port 443) for Terraform Registry and HCP Terraform
- Denies all other traffic

---

## Configuration

### Environment Variables

**From ConfigMap** (non-sensitive):
- `TRANSPORT_MODE` - Transport mode (`streamable-http`)
- `TRANSPORT_HOST` - Bind address (`0.0.0.0`)
- `TRANSPORT_PORT` - HTTP port (`8080`)
- `MCP_ENDPOINT` - MCP path (`/mcp`)
- `MCP_CORS_MODE` - CORS mode (`strict`)
- `TFE_ADDRESS` - HCP Terraform URL (optional)

**From Secret** (sensitive, optional):
- `TFE_TOKEN` - HCP Terraform API token

### Toolset Selection

By default, only the `registry` toolset is enabled (9 read-only tools, no auth).

To enable additional toolsets, add command arguments to the deployment:

```yaml
# In deployment.yaml, add args:
args: ["streamable-http", "--toolsets", "registry,terraform"]
```

Available toolsets:
- `registry` (default) - Public registry queries, no auth
- `registry-private` - Private registry queries, needs TFE_TOKEN
- `terraform` - Workspace management, needs TFE_TOKEN

### Resource Allocation

Default resources (recommended tier):

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

The Go binary is lightweight. For minimal usage:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "250m"
    memory: "256Mi"
```

### Health Probes

HTTP probes at `/health`:

- **Liveness**: Every 10s, initial delay 10s
- **Readiness**: Every 5s, initial delay 5s
- **Startup**: Every 3s, up to 30s total

---

## Architecture-Specific Deployment

### amd64 (x86_64) Only

The deployment includes node affinity for amd64:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/arch
          operator: In
          values:
          - amd64
```

Verify available nodes:

```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

---

## Network Configuration

### Service Access

```bash
# Health check
curl http://terraform-mcp-server.mcp-servers.svc.cluster.local:8080/health

# MCP endpoint
curl http://terraform-mcp-server.mcp-servers.svc.cluster.local:8080/mcp
```

### External Access (Optional)

```bash
oc expose service terraform-mcp-server -n mcp-servers
oc get route terraform-mcp-server -n mcp-servers
```

**Security Warning**: Only expose externally if necessary and with proper authentication.

---

## Security Hardening

### Pod Security Context

- **Non-root user**: `runAsNonRoot: true`
- **Drop all capabilities**: `capabilities.drop: [ALL]`
- **Read-only root filesystem**: `readOnlyRootFilesystem: true`
- **Seccomp profile**: `RuntimeDefault`
- **No privilege escalation**: `allowPrivilegeEscalation: false`

### Credential Rotation

```bash
oc create secret generic terraform-mcp-server-credentials \
  --from-literal=tfe-token=NEW_TOKEN \
  --dry-run=client -o yaml | oc replace -f -

oc rollout restart deployment terraform-mcp-server -n mcp-servers
```

### Least-Privilege Token

Create a TFE token with minimal permissions:
- For registry-private: read access to private modules/providers
- For terraform: limit to specific organizations and workspaces

---

## Verification

```bash
# Check deployment
oc get deployment terraform-mcp-server -n mcp-servers

# Check pods
oc get pods -l app=terraform-mcp-server -n mcp-servers

# View logs
oc logs -l app=terraform-mcp-server -n mcp-servers

# Test from within cluster
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh
curl -v http://terraform-mcp-server:8080/health
exit
```

---

## Troubleshooting

### Pod Not Starting

```bash
oc describe pod -l app=terraform-mcp-server -n mcp-servers
```

Common causes:
1. **No amd64 nodes**: Check `oc get nodes -l kubernetes.io/arch=amd64`
2. **Image pull error**: Verify image URI and registry access

### Pod Crashing

```bash
oc logs -l app=terraform-mcp-server -n mcp-servers --previous
```

Common causes:
1. **Wrong TRANSPORT_HOST**: Must be `0.0.0.0`, not `127.0.0.1`
2. **Invalid TFE_TOKEN**: Verify token is valid (only needed for terraform toolset)
3. **Network issues**: Verify DNS works and HTTPS egress is allowed

### Cannot Reach Terraform Registry

```bash
oc exec -it deployment/terraform-mcp-server -n mcp-servers -- nslookup registry.terraform.io
```

Verify NetworkPolicy allows HTTPS egress (port 443).

---

## Monitoring and Logging

```bash
# Real-time logs
oc logs -f deployment/terraform-mcp-server -n mcp-servers

# Resource usage
oc adm top pod -l app=terraform-mcp-server -n mcp-servers

# Events
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

---

## Scaling

```bash
# Horizontal scaling
oc scale deployment terraform-mcp-server --replicas=3 -n mcp-servers

# Autoscaling
oc autoscale deployment terraform-mcp-server \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

```bash
oc delete deployment terraform-mcp-server -n mcp-servers
oc delete service terraform-mcp-server -n mcp-servers
oc delete configmap terraform-mcp-server-config -n mcp-servers
oc delete secret terraform-mcp-server-credentials -n mcp-servers
oc delete networkpolicy terraform-mcp-server -n mcp-servers
```

---

## Additional Resources

- [Terraform MCP Server Repository](https://github.com/hashicorp/terraform-mcp-server)
- [HashiCorp Documentation](https://developer.hashicorp.com/terraform/docs/tools/mcp-server)
- [Terraform Registry](https://registry.terraform.io/)
- [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs)
- [OpenShift Documentation](https://docs.openshift.com/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
