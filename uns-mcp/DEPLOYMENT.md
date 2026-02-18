# Unstructured API MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Unstructured API MCP Server to OpenShift with SSE transport.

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

- **Unstructured API**: Active Unstructured.io account with API key
- **Network Connectivity**: OpenShift pods must reach Unstructured API (api.unstructured.io)

### Optional Services (for specific connectors)

- **AWS S3**: AWS access key and secret for S3 source/destination connectors
- **Weaviate**: API key for Weaviate vector store destination
- **AstraDB**: Application token for AstraDB destination
- **MongoDB**: Connection string for MongoDB destination
- **Neo4j**: Password for Neo4j graph destination
- **Databricks**: Client ID and secret for Databricks destination
- **Firecrawl**: API key for web crawling features

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users, here's the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with Unstructured API key
oc create secret generic uns-mcp-credentials \
  --from-literal=unstructured-api-key=YOUR_UNSTRUCTURED_API_KEY \
  -n mcp-servers

# 3. Deploy all resources
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 4. Verify deployment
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

### Step 2: Create Unstructured API Credentials Secret

**IMPORTANT**: Never commit actual credentials to git. Use one of these methods:

#### Method 1: Create Secret via oc command (Recommended)

Minimal (only required credential):

```bash
oc create secret generic uns-mcp-credentials \
  --from-literal=unstructured-api-key=YOUR_UNSTRUCTURED_API_KEY \
  -n mcp-servers
```

With optional connector credentials:

```bash
oc create secret generic uns-mcp-credentials \
  --from-literal=unstructured-api-key=YOUR_UNSTRUCTURED_API_KEY \
  --from-literal=aws-key=YOUR_AWS_ACCESS_KEY \
  --from-literal=aws-secret=YOUR_AWS_SECRET_KEY \
  --from-literal=firecrawl-api-key=YOUR_FIRECRAWL_API_KEY \
  -n mcp-servers
```

#### Method 2: Create Secret from template file

```bash
# Copy template
cp secret-template.yaml uns-mcp-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi uns-mcp-credentials-secret.yaml

# Apply
oc apply -f uns-mcp-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm uns-mcp-credentials-secret.yaml
```

Verify secret creation:

```bash
oc get secret uns-mcp-credentials -n mcp-servers

# View secret keys (not values)
oc describe secret uns-mcp-credentials -n mcp-servers
```

### Step 3: Apply ConfigMap

The ConfigMap contains optional non-sensitive configuration:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Verify:

```bash
oc get configmap uns-mcp-config -n mcp-servers -o yaml
```

### Step 4: Deploy the MCP Server

Deploy the Deployment resource:

```bash
oc apply -f deployment.yaml -n mcp-servers
```

This will:
- Create a Deployment with 1 replica
- Configure SSE transport on port 8080
- Set up security contexts (non-root, drop capabilities)
- Configure health probes (TCP socket)
- Set resource requests and limits
- Apply node affinity for amd64 architecture

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

Expected output:
```
NAME                       READY   STATUS    RESTARTS   AGE
uns-mcp-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 5: Create Service

Create the Service to expose the MCP server:

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify service creation:

```bash
oc get service uns-mcp -n mcp-servers
```

Expected output:
```
NAME      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
uns-mcp   ClusterIP   172.30.x.x     <none>        8080/TCP   30s
```

### Step 6: Apply NetworkPolicy

Apply network isolation rules:

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS (with proper `namespaceSelector: {}` fix)
- Allows egress to external APIs via HTTPS (port 443)
- Denies all other traffic

Verify:

```bash
oc get networkpolicy uns-mcp -n mcp-servers
```

---

## Configuration

### Environment Variables

The deployment uses environment variables from Secret and ConfigMap:

**From Secret** (sensitive - required):
- `UNSTRUCTURED_API_KEY` - Unstructured platform API key

**From Secret** (sensitive - optional connectors):
- `AWS_KEY` - AWS access key for S3
- `AWS_SECRET` - AWS secret key for S3
- `WEAVIATE_CLOUD_API_KEY` - Weaviate API key
- `ASTRA_DB_APPLICATION_TOKEN` - AstraDB token
- `MONGO_DB_CONNECTION_STRING` - MongoDB connection string
- `NEO4J_PASSWORD` - Neo4j password
- `DATABRICKS_CLIENT_ID` - Databricks client ID
- `DATABRICKS_CLIENT_SECRET` - Databricks client secret
- `FIRECRAWL_API_KEY` - Firecrawl API key

**From ConfigMap** (non-sensitive - optional):
- `ASTRA_DB_API_ENDPOINT` - AstraDB API endpoint URL
- `LOG_LEVEL` - Logging level (DEBUG, INFO, WARNING, ERROR)
- `CONFIRM_TOOL_USE` - Require approval before tool execution
- `DEBUG_API_REQUESTS` - Log API parameters for debugging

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

**Adjust based on workload**:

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

For **heavy workflow workloads** (high):
```yaml
resources:
  requests:
    cpu: "1000m"
    memory: "1Gi"
  limits:
    cpu: "2000m"
    memory: "2Gi"
```

### Health Probes

The deployment uses TCP socket probes (no HTTP health endpoint available):

**Liveness Probe**:
- Checks port 8080 every 10 seconds
- Initial delay: 30 seconds
- Failure threshold: 3

**Readiness Probe**:
- Checks port 8080 every 5 seconds
- Initial delay: 10 seconds
- Failure threshold: 3

**Startup Probe**:
- Allows 300 seconds for initialization
- Checks every 10 seconds, up to 30 attempts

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
oc get service uns-mcp -n mcp-servers -o jsonpath='{.spec.clusterIP}'

# Access SSE endpoint from within cluster
curl http://uns-mcp.mcp-servers.svc.cluster.local:8080/sse
```

### External Access (Optional)

To expose outside the cluster, create a Route:

```bash
oc expose service uns-mcp -n mcp-servers
```

Get the route URL:

```bash
oc get route uns-mcp -n mcp-servers
```

**Security Warning**: Only expose externally if absolutely necessary and with proper authentication.

### NetworkPolicy Configuration

**Critical DNS Fix**: The NetworkPolicy uses `namespaceSelector: {}` (empty) for DNS egress. This is **required** for Kubernetes DNS to work.

**External API Egress**: The NetworkPolicy allows HTTPS (port 443) to reach external APIs:
- Unstructured API (api.unstructured.io)
- Firecrawl API
- Cloud provider APIs (AWS, Azure, Google)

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
   # Update secret
   oc create secret generic uns-mcp-credentials \
     --from-literal=unstructured-api-key=NEW_API_KEY \
     --dry-run=client -o yaml | oc replace -f -

   # Restart deployment to pick up new credentials
   oc rollout restart deployment uns-mcp -n mcp-servers
   ```

2. **Use minimal credentials**:
   - Only include credentials for the connectors you actually use
   - Do not populate all optional connector credentials if not needed

3. **Never commit credentials to git**:
   - Only commit `secret-template.yaml` with placeholders
   - Use external secret management (Vault, Sealed Secrets, etc.)

### Network Isolation

The NetworkPolicy provides defense-in-depth:

- **Ingress**: Only from authorized namespaces
- **Egress**: Only to DNS and HTTPS external APIs
- **Default Deny**: All other traffic blocked

---

## Verification

### Check Deployment Status

```bash
# Check deployment
oc get deployment uns-mcp -n mcp-servers

# Check pod status
oc get pods -l app=uns-mcp -n mcp-servers

# Check pod details
oc describe pod -l app=uns-mcp -n mcp-servers
```

### Check Logs

```bash
# View logs
oc logs -l app=uns-mcp -n mcp-servers

# Follow logs
oc logs -l app=uns-mcp -n mcp-servers -f

# Previous logs (if pod restarted)
oc logs -l app=uns-mcp -n mcp-servers --previous
```

### Test Connectivity

From within the cluster:

```bash
# Create test pod
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh

# Test MCP server port
curl -v telnet://uns-mcp:8080

# Test SSE endpoint
curl -v http://uns-mcp:8080/sse

# Exit test pod
exit
```

---

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending` or `ContainerCreating`

**Check**:
```bash
oc describe pod -l app=uns-mcp -n mcp-servers
```

**Common Causes**:

1. **No amd64 nodes available**:
   ```bash
   oc get nodes -l kubernetes.io/arch=amd64
   ```
   Solution: Ensure cluster has amd64 nodes

2. **Missing secret**:
   ```bash
   oc get secret uns-mcp-credentials -n mcp-servers
   ```
   Solution: Create the secret (Step 2)

3. **Image pull error**:
   Check image URI is correct and Quay.io is accessible

### Pod Crashing

**Symptom**: Pod shows `CrashLoopBackOff`

**Check logs**:
```bash
oc logs -l app=uns-mcp -n mcp-servers --previous
```

**Common Causes**:

1. **Invalid API key**:
   - Verify UNSTRUCTURED_API_KEY in secret
   - Test API key against Unstructured API manually

2. **Missing required environment variable**:
   - Ensure UNSTRUCTURED_API_KEY is set
   - Check secret key names match deployment.yaml references

### Connection Refused

**Symptom**: Cannot connect to MCP server service

**Check**:
```bash
# Service exists
oc get service uns-mcp -n mcp-servers

# Pod is running
oc get pods -l app=uns-mcp -n mcp-servers

# Check pod logs for port binding
oc logs -l app=uns-mcp -n mcp-servers | grep -i "listen\|port\|start"
```

### DNS Resolution Fails

**Symptom**: Pod cannot resolve hostnames (e.g., api.unstructured.io)

**Check**:
```bash
oc exec -it deployment/uns-mcp -n mcp-servers -- nslookup api.unstructured.io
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
oc logs -f deployment/uns-mcp -n mcp-servers
```

**Search logs**:
```bash
oc logs deployment/uns-mcp -n mcp-servers | grep ERROR
```

### Resource Usage

**CPU and Memory**:
```bash
oc adm top pod -l app=uns-mcp -n mcp-servers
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
oc scale deployment uns-mcp --replicas=3 -n mcp-servers

# Verify
oc get pods -l app=uns-mcp -n mcp-servers
```

### Autoscaling

Create HorizontalPodAutoscaler:

```bash
oc autoscale deployment uns-mcp \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

### Remove Deployment

**Remove all resources**:
```bash
oc delete deployment uns-mcp -n mcp-servers
oc delete service uns-mcp -n mcp-servers
oc delete configmap uns-mcp-config -n mcp-servers
oc delete secret uns-mcp-credentials -n mcp-servers
oc delete networkpolicy uns-mcp -n mcp-servers
```

### Remove Namespace

**WARNING**: This deletes ALL resources in the namespace

```bash
oc delete project mcp-servers
```

---

## Additional Resources

- [Unstructured API MCP Server Repository](https://github.com/Unstructured-IO/UNS-MCP)
- [Unstructured.io Documentation](https://docs.unstructured.io/)
- [Firecrawl Documentation](https://docs.firecrawl.dev/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.12+
