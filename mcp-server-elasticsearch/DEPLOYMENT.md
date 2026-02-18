# Elasticsearch MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Elasticsearch MCP Server to OpenShift with HTTP transport.

> **Deprecation Notice**: This server is deprecated by Elastic. It is superseded by the Elastic Agent Builder's MCP endpoint available in Elastic 9.2.0+. Only critical security updates will be provided.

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

- **Elasticsearch**: Running Elasticsearch cluster (8.x or 9.x) accessible from OpenShift
- **Network Connectivity**: OpenShift pods must reach the Elasticsearch endpoint
- **Credentials**: Valid API key or username/password with read access

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users, here's the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Update configmap with your Elasticsearch URL
vi configmap.yaml
# Edit: es-url

# 3. Create secret with Elasticsearch credentials (API key method)
oc create secret generic mcp-server-elasticsearch-credentials \
  --from-literal=es-api-key=YOUR_ELASTICSEARCH_API_KEY \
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

### Step 2: Configure Elasticsearch Connection

Edit `configmap.yaml` to match your Elasticsearch environment:

```bash
vi configmap.yaml
```

Update the following values:

```yaml
data:
  es-url: "https://your-elasticsearch.example.com:9200"  # Your Elasticsearch URL
  es-ssl-skip-verify: "false"                              # Keep false for production
```

Apply the ConfigMap:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Verify:

```bash
oc get configmap mcp-server-elasticsearch-config -n mcp-servers -o yaml
```

### Step 3: Create Elasticsearch Credentials Secret

**IMPORTANT**: Never commit actual credentials to git. Use one of these methods:

#### Method 1: API Key Authentication (Recommended)

```bash
oc create secret generic mcp-server-elasticsearch-credentials \
  --from-literal=es-api-key=YOUR_ELASTICSEARCH_API_KEY \
  -n mcp-servers
```

#### Method 2: Username/Password Authentication

```bash
oc create secret generic mcp-server-elasticsearch-credentials \
  --from-literal=es-username=YOUR_ELASTICSEARCH_USERNAME \
  --from-literal=es-password=YOUR_ELASTICSEARCH_PASSWORD \
  -n mcp-servers
```

#### Method 3: Create Secret from Template File

```bash
# Copy template
cp secret-template.yaml mcp-server-elasticsearch-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi mcp-server-elasticsearch-credentials-secret.yaml

# Apply
oc apply -f mcp-server-elasticsearch-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm mcp-server-elasticsearch-credentials-secret.yaml
```

Verify secret creation:

```bash
oc get secret mcp-server-elasticsearch-credentials -n mcp-servers

# View secret keys (not values)
oc describe secret mcp-server-elasticsearch-credentials -n mcp-servers
```

### Step 4: Deploy the MCP Server

Deploy the Deployment resource:

```bash
oc apply -f deployment.yaml -n mcp-servers
```

This will:
- Create a Deployment with 1 replica
- Enable HTTP transport via `http` command argument on port 8080
- Set up security contexts (non-root, drop capabilities)
- Configure HTTP health probes at `/ping`
- Set resource requests and limits
- Apply node affinity for amd64 architecture

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

Expected output:
```
NAME                                        READY   STATUS    RESTARTS   AGE
mcp-server-elasticsearch-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 5: Create Service

Create the Service to expose the MCP server:

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify service creation:

```bash
oc get service mcp-server-elasticsearch -n mcp-servers
```

Expected output:
```
NAME                       TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
mcp-server-elasticsearch   ClusterIP   172.30.x.x     <none>        8080/TCP   30s
```

### Step 6: Apply NetworkPolicy

Apply network isolation rules:

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS (with proper `namespaceSelector: {}` fix)
- Allows egress to Elasticsearch (ports 443, 9200, 9243)
- Denies all other traffic

Verify:

```bash
oc get networkpolicy mcp-server-elasticsearch -n mcp-servers
```

---

## Configuration

### Environment Variables

The deployment uses environment variables from Secret and ConfigMap:

**From Secret** (sensitive - choose one authentication method):
- `ES_API_KEY` - Elasticsearch API key (option 1, recommended)
- `ES_USERNAME` - Elasticsearch username (option 2)
- `ES_PASSWORD` - Elasticsearch password (option 2)

**From ConfigMap** (non-sensitive):
- `ES_URL` - Elasticsearch cluster endpoint URL
- `ES_SSL_SKIP_VERIFY` - Disable SSL verification (default: false)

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

**Adjust based on workload**:

For **development/testing** (minimal):
```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "250m"
    memory: "256Mi"
```

For **heavy query workloads** (high):
```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

### Health Probes

The deployment uses HTTP probes at the `/ping` endpoint:

**Liveness Probe**:
- HTTP GET `/ping` on port 8080 every 10 seconds
- Initial delay: 30 seconds
- Failure threshold: 3

**Readiness Probe**:
- HTTP GET `/ping` on port 8080 every 5 seconds
- Initial delay: 10 seconds
- Failure threshold: 3

**Startup Probe**:
- HTTP GET `/ping` on port 8080 every 5 seconds
- Allows up to 60 seconds for startup (12 attempts x 5s)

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

Check available node architectures in your cluster:

```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

Ensure at least one node shows `amd64`.

---

## Network Configuration

### Service Access

The Service exposes port 8080 internally within the cluster:

```bash
# Get service cluster IP
oc get service mcp-server-elasticsearch -n mcp-servers -o jsonpath='{.spec.clusterIP}'

# Access from within cluster
# MCP endpoint
curl http://mcp-server-elasticsearch.mcp-servers.svc.cluster.local:8080/mcp

# Health check
curl http://mcp-server-elasticsearch.mcp-servers.svc.cluster.local:8080/ping
```

### External Access (Optional)

To expose outside the cluster, create a Route:

```bash
oc expose service mcp-server-elasticsearch -n mcp-servers
```

Get the route URL:

```bash
oc get route mcp-server-elasticsearch -n mcp-servers
```

**Security Warning**: Only expose externally if absolutely necessary and with proper authentication.

---

## Security Hardening

### Pod Security Context

The deployment follows OpenShift security best practices:

- **Non-root user**: `runAsNonRoot: true`
- **Drop all capabilities**: `capabilities.drop: [ALL]`
- **Seccomp profile**: `RuntimeDefault`
- **No privilege escalation**: `allowPrivilegeEscalation: false`

### Credentials Management

**Best Practices**:

1. **Rotate credentials regularly**:
   ```bash
   # Update secret with new API key
   oc create secret generic mcp-server-elasticsearch-credentials \
     --from-literal=es-api-key=NEW_API_KEY \
     --dry-run=client -o yaml | oc replace -f -

   # Restart deployment to pick up new credentials
   oc rollout restart deployment mcp-server-elasticsearch -n mcp-servers
   ```

2. **Use least-privilege Elasticsearch API key**:
   - Grant only read permissions (indices:data/read/*)
   - Limit to specific indices if possible
   - No write, delete, or admin permissions

3. **Never commit credentials to git**:
   - Only commit `secret-template.yaml` with placeholders
   - Use external secret management (Vault, Sealed Secrets, etc.)

### Elasticsearch API Key with Minimal Permissions

Create a read-only API key in Elasticsearch:

```json
POST /_security/api_key
{
  "name": "mcp-server-readonly",
  "role_descriptors": {
    "mcp_reader": {
      "cluster": ["monitor"],
      "index": [
        {
          "names": ["*"],
          "privileges": ["read", "view_index_metadata"]
        }
      ]
    }
  }
}
```

---

## Verification

### Check Deployment Status

```bash
# Check deployment
oc get deployment mcp-server-elasticsearch -n mcp-servers

# Check pod status
oc get pods -l app=mcp-server-elasticsearch -n mcp-servers

# Check pod details
oc describe pod -l app=mcp-server-elasticsearch -n mcp-servers
```

### Check Logs

```bash
# View logs
oc logs -l app=mcp-server-elasticsearch -n mcp-servers

# Follow logs
oc logs -l app=mcp-server-elasticsearch -n mcp-servers -f

# Previous logs (if pod restarted)
oc logs -l app=mcp-server-elasticsearch -n mcp-servers --previous
```

### Test Connectivity

From within the cluster:

```bash
# Create test pod
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh

# Test health endpoint
curl -v http://mcp-server-elasticsearch:8080/ping

# Test MCP endpoint
curl -v http://mcp-server-elasticsearch:8080/mcp

# Exit test pod
exit
```

---

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending` or `ContainerCreating`

**Check**:
```bash
oc describe pod -l app=mcp-server-elasticsearch -n mcp-servers
```

**Common Causes**:

1. **No amd64 nodes available**:
   ```bash
   oc get nodes -l kubernetes.io/arch=amd64
   ```
   Solution: Ensure cluster has amd64 nodes

2. **Missing secret**:
   ```bash
   oc get secret mcp-server-elasticsearch-credentials -n mcp-servers
   ```
   Solution: Create the secret (Step 3)

3. **Image pull error**:
   Check image URI is correct and registry is accessible

### Pod Crashing

**Symptom**: Pod shows `CrashLoopBackOff`

**Check logs**:
```bash
oc logs -l app=mcp-server-elasticsearch -n mcp-servers --previous
```

**Common Causes**:

1. **Invalid Elasticsearch credentials**:
   - Verify ES_API_KEY or ES_USERNAME/ES_PASSWORD in secret
   - Test credentials against Elasticsearch manually

2. **Elasticsearch connection failed**:
   - Verify ES_URL in configmap points to accessible cluster
   - Check network connectivity from pod to Elasticsearch
   - Verify NetworkPolicy allows egress to Elasticsearch

3. **SSL/TLS certificate errors**:
   - If using self-signed certificates, set ES_SSL_SKIP_VERIFY=true (dev only)
   - For production, configure proper CA certificates

### Health Probe Failures

**Symptom**: Pod restarts repeatedly due to probe failures

**Check**:
```bash
oc describe pod -l app=mcp-server-elasticsearch -n mcp-servers | grep -A 5 "Liveness\|Readiness"
```

**Solution**:
- Increase `initialDelaySeconds` if server needs more startup time
- Verify the `/ping` endpoint responds on port 8080

### DNS Resolution Fails

**Symptom**: Pod cannot resolve hostnames (e.g., Elasticsearch URL)

**Check**:
```bash
oc exec -it deployment/mcp-server-elasticsearch -n mcp-servers -- nslookup google.com
```

**Solution**:
- Verify NetworkPolicy has `namespaceSelector: {}` for DNS egress
- Check OpenShift DNS service is running:
  ```bash
  oc get pods -n openshift-dns
  ```

---

## Monitoring and Logging

### Pod Logs

**View real-time logs**:
```bash
oc logs -f deployment/mcp-server-elasticsearch -n mcp-servers
```

**Search logs**:
```bash
oc logs deployment/mcp-server-elasticsearch -n mcp-servers | grep ERROR
```

### Resource Usage

**CPU and Memory**:
```bash
oc adm top pod -l app=mcp-server-elasticsearch -n mcp-servers
```

**Events**:
```bash
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

---

## Scaling

### Horizontal Scaling

Increase replicas for higher availability:

```bash
# Scale to 3 replicas
oc scale deployment mcp-server-elasticsearch --replicas=3 -n mcp-servers

# Verify
oc get pods -l app=mcp-server-elasticsearch -n mcp-servers
```

### Autoscaling

Create HorizontalPodAutoscaler:

```bash
oc autoscale deployment mcp-server-elasticsearch \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

### Remove Deployment

**Remove all resources**:
```bash
oc delete deployment mcp-server-elasticsearch -n mcp-servers
oc delete service mcp-server-elasticsearch -n mcp-servers
oc delete configmap mcp-server-elasticsearch-config -n mcp-servers
oc delete secret mcp-server-elasticsearch-credentials -n mcp-servers
oc delete networkpolicy mcp-server-elasticsearch -n mcp-servers
```

### Remove Namespace

**WARNING**: This deletes ALL resources in the namespace

```bash
oc delete project mcp-servers
```

---

## Additional Resources

- [Elasticsearch MCP Server Repository](https://github.com/elastic/mcp-server-elasticsearch)
- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Elasticsearch API Keys](https://www.elastic.co/guide/en/elasticsearch/reference/current/security-api-create-api-key.html)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
