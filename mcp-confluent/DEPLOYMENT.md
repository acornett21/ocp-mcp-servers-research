# Confluent Kafka MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Confluent Kafka MCP Server to OpenShift with HTTP/SSE transport.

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

- **Confluent Cloud Account**: Active Confluent Cloud subscription
- **Confluent Cloud API Key**: Platform administration API key and secret
- **Network Connectivity**: OpenShift pods must reach Confluent Cloud APIs over HTTPS

### Optional Service Credentials

Depending on which tools you want to use:
- **Kafka API Key/Secret**: For topic management and message operations
- **Flink API Key/Secret**: For Flink SQL operations
- **Schema Registry API Key/Secret**: For schema management
- **Tableflow API Key/Secret**: For Tableflow operations

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users, here is the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Generate MCP API key for HTTP/SSE authentication
npx @confluentinc/mcp-confluent --generate-key
# Copy the generated key

# 3. Create secret with credentials
oc create secret generic mcp-confluent-credentials \
  --from-literal=mcp-api-key=YOUR_GENERATED_MCP_API_KEY \
  --from-literal=confluent-cloud-api-key=YOUR_CONFLUENT_CLOUD_API_KEY \
  --from-literal=confluent-cloud-api-secret=YOUR_CONFLUENT_CLOUD_API_SECRET \
  --from-literal=kafka-api-key=YOUR_KAFKA_API_KEY \
  --from-literal=kafka-api-secret=YOUR_KAFKA_API_SECRET \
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

Create a dedicated namespace for MCP servers:

```bash
oc new-project mcp-servers
```

Or if the namespace already exists:

```bash
oc project mcp-servers
```

### Step 2: Generate MCP API Key

The MCP server requires an API key for HTTP/SSE transport authentication:

```bash
npx @confluentinc/mcp-confluent --generate-key
```

Save the generated 64-character key securely. You will need it in Step 3.

### Step 3: Create Credentials Secret

**IMPORTANT**: Never commit actual credentials to git.

#### Method 1: Create Secret via oc command (Recommended)

```bash
oc create secret generic mcp-confluent-credentials \
  --from-literal=mcp-api-key=YOUR_GENERATED_MCP_API_KEY \
  --from-literal=confluent-cloud-api-key=YOUR_CONFLUENT_CLOUD_API_KEY \
  --from-literal=confluent-cloud-api-secret=YOUR_CONFLUENT_CLOUD_API_SECRET \
  --from-literal=kafka-api-key=YOUR_KAFKA_API_KEY \
  --from-literal=kafka-api-secret=YOUR_KAFKA_API_SECRET \
  --from-literal=flink-api-key=YOUR_FLINK_API_KEY \
  --from-literal=flink-api-secret=YOUR_FLINK_API_SECRET \
  --from-literal=schema-registry-api-key=YOUR_SR_API_KEY \
  --from-literal=schema-registry-api-secret=YOUR_SR_API_SECRET \
  --from-literal=tableflow-api-key=YOUR_TF_API_KEY \
  --from-literal=tableflow-api-secret=YOUR_TF_API_SECRET \
  -n mcp-servers
```

#### Method 2: Create Secret from template file

```bash
# Copy template
cp secret-template.yaml mcp-confluent-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi mcp-confluent-credentials-secret.yaml

# Apply
oc apply -f mcp-confluent-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm mcp-confluent-credentials-secret.yaml
```

Verify secret creation:

```bash
oc get secret mcp-confluent-credentials -n mcp-servers
oc describe secret mcp-confluent-credentials -n mcp-servers
```

### Step 4: Configure Confluent Cloud Connection

Edit `configmap.yaml` to match your Confluent Cloud environment:

```bash
vi configmap.yaml
```

Uncomment and update the optional configuration values for your Kafka cluster, Flink environment, and Schema Registry:

```yaml
data:
  # These are required and have good defaults:
  http-host: "0.0.0.0"
  http-port: "8080"

  # Uncomment and set for your Kafka cluster:
  # bootstrap-servers: "pkc-xxxxx.us-east-1.aws.confluent.cloud:9092"
  # kafka-cluster-id: "lkc-xxxxxx"
  # kafka-env-id: "env-xxxxxx"
```

Apply the ConfigMap:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

### Step 5: Deploy the MCP Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

Expected output:
```
NAME                             READY   STATUS    RESTARTS   AGE
mcp-confluent-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 6: Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify:

```bash
oc get service mcp-confluent -n mcp-servers
```

### Step 7: Apply NetworkPolicy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS (with proper `namespaceSelector: {}` fix)
- Allows egress to Confluent Cloud APIs over HTTPS (port 443)
- Allows egress to Kafka brokers (port 9092)
- Denies all other traffic

---

## Configuration

### Environment Variables

**From Secret** (sensitive):
- `MCP_API_KEY` - API key for HTTP/SSE authentication
- `CONFLUENT_CLOUD_API_KEY` / `CONFLUENT_CLOUD_API_SECRET` - Platform API credentials
- `KAFKA_API_KEY` / `KAFKA_API_SECRET` - Kafka cluster credentials (optional)
- `FLINK_API_KEY` / `FLINK_API_SECRET` - Flink service credentials (optional)
- `SCHEMA_REGISTRY_API_KEY` / `SCHEMA_REGISTRY_API_SECRET` - Schema Registry credentials (optional)
- `TABLEFLOW_API_KEY` / `TABLEFLOW_API_SECRET` - Tableflow credentials (optional)

**From ConfigMap** (non-sensitive):
- `HTTP_HOST` - Bind address (must be `0.0.0.0` for containers)
- `HTTP_PORT` - HTTP port (default: 8080)
- `HTTP_MCP_ENDPOINT_PATH` - HTTP MCP endpoint (default: `/mcp`)
- `SSE_MCP_ENDPOINT_PATH` - SSE endpoint (default: `/sse`)
- `MCP_ALLOWED_HOSTS` - Allowed hosts for DNS rebinding protection
- `LOG_LEVEL` - Logging level
- Various Confluent Cloud service configuration (see configmap.yaml)

### Resource Allocation

Default resources (recommended tier):

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

For **development/testing** (minimal):
```yaml
resources:
  requests:
    cpu: "100m"
    memory: "256Mi"
  limits:
    cpu: "200m"
    memory: "512Mi"
```

### Health Probes

The deployment uses TCP socket probes (no HTTP health endpoint available):

- **Startup Probe**: Allows 180 seconds for Node.js initialization
- **Liveness Probe**: Checks port 8080 every 10 seconds
- **Readiness Probe**: Checks port 8080 every 5 seconds

---

## Architecture-Specific Deployment

### amd64 (x86_64) Only

This container image **only supports amd64 architecture**.

The deployment includes node affinity to ensure scheduling on amd64 nodes:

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

### Verify Node Architecture

```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

---

## Network Configuration

### Service Access

The Service exposes port 8080 internally within the cluster:

```bash
# MCP HTTP endpoint
curl http://mcp-confluent.mcp-servers.svc.cluster.local:8080/mcp

# SSE endpoint
curl http://mcp-confluent.mcp-servers.svc.cluster.local:8080/sse
```

### External Access (Optional)

To expose outside the cluster, create a Route:

```bash
oc expose service mcp-confluent -n mcp-servers
oc get route mcp-confluent -n mcp-servers
```

**Security Warning**: Only expose externally if absolutely necessary and ensure MCP_API_KEY authentication is enabled.

---

## Security Hardening

### Pod Security Context

The deployment follows OpenShift security best practices:

- **Non-root user**: `runAsNonRoot: true`
- **Drop all capabilities**: `capabilities.drop: [ALL]`
- **Seccomp profile**: `RuntimeDefault`
- **No privilege escalation**: `allowPrivilegeEscalation: false`

### MCP API Key Authentication

HTTP/SSE transport requires API key authentication by default:

- Clients must include the MCP API key in requests
- `MCP_AUTH_DISABLED=true` disables authentication (development only)
- DNS rebinding protection via `MCP_ALLOWED_HOSTS`

### Credentials Management

1. **Rotate credentials regularly**:
   ```bash
   oc create secret generic mcp-confluent-credentials \
     --from-literal=mcp-api-key=NEW_KEY \
     --from-literal=confluent-cloud-api-key=NEW_KEY \
     --from-literal=confluent-cloud-api-secret=NEW_SECRET \
     --dry-run=client -o yaml | oc replace -f -

   oc rollout restart deployment mcp-confluent -n mcp-servers
   ```

2. **Use least-privilege API keys**: Create separate API keys per service with minimal permissions

3. **Tool filtering**: Use allow-list/block-list to restrict available tools:
   - Allow-list: Only expose specific tools
   - Block-list: Hide sensitive tools (e.g., delete operations)

---

## Verification

### Check Deployment Status

```bash
oc get deployment mcp-confluent -n mcp-servers
oc get pods -l app=mcp-confluent -n mcp-servers
oc describe pod -l app=mcp-confluent -n mcp-servers
```

### Check Logs

```bash
oc logs -l app=mcp-confluent -n mcp-servers
oc logs -l app=mcp-confluent -n mcp-servers -f
```

### Test Connectivity

```bash
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh

# Inside test pod:
nc -zv mcp-confluent 8080
curl -v http://mcp-confluent:8080/mcp
exit
```

---

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending` or `ContainerCreating`

**Check**:
```bash
oc describe pod -l app=mcp-confluent -n mcp-servers
```

**Common Causes**:

1. **No amd64 nodes available**: Check `oc get nodes -l kubernetes.io/arch=amd64`
2. **Missing secret**: Check `oc get secret mcp-confluent-credentials -n mcp-servers`
3. **Image pull error**: Verify registry accessibility

### Pod Crashing

**Symptom**: Pod shows `CrashLoopBackOff`

**Check logs**:
```bash
oc logs -l app=mcp-confluent -n mcp-servers --previous
```

**Common Causes**:

1. **Missing MCP_API_KEY**: Required for HTTP/SSE transport
2. **Invalid Confluent Cloud credentials**: Verify API key and secret are correct
3. **HTTP_HOST not set to 0.0.0.0**: Default localhost binding fails in containers

### DNS Resolution Fails

**Symptom**: Pod cannot resolve Confluent Cloud hostnames

**Solution**:
- Verify NetworkPolicy has `namespaceSelector: {}` for DNS egress
- Check OpenShift DNS: `oc get pods -n openshift-dns`

### Cannot Connect to Confluent Cloud

**Symptom**: Timeouts or connection refused to Confluent Cloud APIs

**Check**:
- NetworkPolicy allows egress to port 443 and 9092
- Cluster has internet egress capability
- Confluent Cloud endpoint URLs are correct

---

## Monitoring and Logging

### Pod Logs

```bash
oc logs -f deployment/mcp-confluent -n mcp-servers
oc logs deployment/mcp-confluent -n mcp-servers | grep ERROR
```

### Resource Usage

```bash
oc adm top pod -l app=mcp-confluent -n mcp-servers
```

### Events

```bash
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

---

## Scaling

### Horizontal Scaling

```bash
oc scale deployment mcp-confluent --replicas=3 -n mcp-servers
```

### Autoscaling

```bash
oc autoscale deployment mcp-confluent \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

### Remove Deployment

```bash
oc delete deployment mcp-confluent -n mcp-servers
oc delete service mcp-confluent -n mcp-servers
oc delete configmap mcp-confluent-config -n mcp-servers
oc delete secret mcp-confluent-credentials -n mcp-servers
oc delete networkpolicy mcp-confluent -n mcp-servers
```

### Remove Namespace

**WARNING**: This deletes ALL resources in the namespace

```bash
oc delete project mcp-servers
```

---

## Additional Resources

- [Confluent Kafka MCP Server Repository](https://github.com/confluentinc/mcp-confluent)
- [Confluent Cloud Documentation](https://docs.confluent.io/cloud/current/)
- [Confluent Cloud REST API](https://docs.confluent.io/cloud/current/api.html)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OpenShift Documentation](https://docs.openshift.com/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
