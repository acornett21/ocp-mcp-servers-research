# Prisma AIRS MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Prisma AIRS MCP Security Relay to OpenShift with HTTP transport.

> **Important**: This is a security relay/proxy, not a standard data-access MCP server. It sits between MCP clients and downstream MCP servers, scanning all interactions for threats.

> **License**: Polyform Internal Use License 1.0.0 - review terms before deployment.

> **Image Verification**: The container image tag and digest must be verified when Quay.io is available (registry was experiencing outages during documentation).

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

- **Prisma AIRS Subscription**: Active subscription with Palo Alto Networks
- **API Key**: Generated in Strata Cloud Manager
- **AI Security Profile**: Configured in Strata Cloud Manager
- **Network Connectivity**: Pods must reach Prisma AIRS API (HTTPS)

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required

---

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with Prisma AIRS API key
oc create secret generic prisma-airs-mcp-credentials \
  --from-literal=prisma-airs-api-key=YOUR_API_KEY \
  -n mcp-servers

# 3. Update configmap with your AI profile
vi configmap.yaml
# Edit: prisma-airs-ai-profile, prisma-airs-api-endpoint (regional)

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

### Step 2: Configure Prisma AIRS Settings

Edit `configmap.yaml`:

```bash
vi configmap.yaml
```

Update:
- `prisma-airs-ai-profile`: Your AI security profile name from Strata Cloud Manager
- `prisma-airs-api-endpoint`: Regional endpoint (US, EU, IN, or SG)

```bash
oc apply -f configmap.yaml -n mcp-servers
```

### Step 3: Create Credentials Secret

```bash
oc create secret generic prisma-airs-mcp-credentials \
  --from-literal=prisma-airs-api-key=YOUR_PRISMA_AIRS_API_KEY \
  -n mcp-servers
```

### Step 4: Deploy the MCP Relay

```bash
oc apply -f deployment.yaml -n mcp-servers
```

Watch pod creation:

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
- `PRISMA_AIRS_API_KEY` - API key for threat detection

**From ConfigMap** (non-sensitive):
- `PRISMA_AIRS_AI_PROFILE` - Security profile name
- `PRISMA_AIRS_API_ENDPOINT` - Regional API endpoint
- `MCP_RELAY_TRANSPORT` - Transport mode (`http`)
- `MCP_RELAY_HOST` - Bind address (`0.0.0.0`)
- `MCP_RELAY_PORT` - HTTP port (`8000`)
- `MCP_RELAY_LOG_LEVEL` - Log level

### Resource Allocation

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

### Health Probes

TCP socket probes on port 8000 (no HTTP health endpoint documented).

---

## Architecture-Specific Deployment

### amd64 Only

Node affinity configured for amd64:

```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

---

## Network Configuration

### Service Access

```bash
# From within cluster
curl http://prisma-airs-mcp.mcp-servers.svc.cluster.local:8000
```

### Downstream MCP Server Configuration

The relay needs to be configured with downstream MCP servers to proxy. Update the relay configuration to point to other MCP servers deployed in the same namespace.

---

## Security Hardening

- **Non-root user**: `runAsNonRoot: true`
- **Drop all capabilities**: `capabilities.drop: [ALL]`
- **Seccomp profile**: `RuntimeDefault`
- **No privilege escalation**: `allowPrivilegeEscalation: false`

### Credential Rotation

```bash
oc create secret generic prisma-airs-mcp-credentials \
  --from-literal=prisma-airs-api-key=NEW_API_KEY \
  --dry-run=client -o yaml | oc replace -f -

oc rollout restart deployment prisma-airs-mcp -n mcp-servers
```

---

## Verification

```bash
# Check deployment
oc get deployment prisma-airs-mcp -n mcp-servers

# Check pods
oc get pods -l app=prisma-airs-mcp -n mcp-servers

# View logs
oc logs -l app=prisma-airs-mcp -n mcp-servers

# Test connectivity
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh
nc -zv prisma-airs-mcp 8000
exit
```

---

## Troubleshooting

### Pod Not Starting

```bash
oc describe pod -l app=prisma-airs-mcp -n mcp-servers
```

Common causes:
1. **Missing secret**: Create the Prisma AIRS credentials secret
2. **Image pull error**: Verify image URI and Quay registry access
3. **No amd64 nodes**: Check node architectures

### Pod Crashing

```bash
oc logs -l app=prisma-airs-mcp -n mcp-servers --previous
```

Common causes:
1. **Invalid API key**: Verify PRISMA_AIRS_API_KEY
2. **Invalid profile**: Verify PRISMA_AIRS_AI_PROFILE exists in Strata Cloud Manager
3. **Network issues**: Verify egress to Prisma AIRS API (port 443)

---

## Monitoring and Logging

```bash
# Real-time logs
oc logs -f deployment/prisma-airs-mcp -n mcp-servers

# Resource usage
oc adm top pod -l app=prisma-airs-mcp -n mcp-servers
```

---

## Scaling

```bash
oc scale deployment prisma-airs-mcp --replicas=3 -n mcp-servers
```

---

## Cleanup

```bash
oc delete deployment prisma-airs-mcp -n mcp-servers
oc delete service prisma-airs-mcp -n mcp-servers
oc delete configmap prisma-airs-mcp-config -n mcp-servers
oc delete secret prisma-airs-mcp-credentials -n mcp-servers
oc delete networkpolicy prisma-airs-mcp -n mcp-servers
```

---

## Additional Resources

- [Prisma AIRS MCP Relay](https://github.com/PaloAltoNetworks/pan-mcp-relay)
- [Prisma AIRS Documentation](https://docs.paloaltonetworks.com/ai-runtime-security)
- [Prisma AIRS API](https://pan.dev/airs/)
- [OpenShift Documentation](https://docs.openshift.com/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Note**: Image tag/digest verification pending (Quay.io outage during research)
