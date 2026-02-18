# Cloudera Iceberg MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Cloudera Iceberg MCP Server to OpenShift with HTTP transport.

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

- **Apache Impala**: Running Impala coordinator accessible from OpenShift cluster
- **Network Connectivity**: OpenShift pods must reach Impala coordinator
- **Credentials**: Valid Impala username and password with SELECT permissions

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users, here's the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Update configmap with your Impala connection details
vi configmap.yaml
# Edit: impala-host, impala-port, impala-database

# 3. Create secret with Impala credentials
oc create secret generic iceberg-mcp-server-credentials \
  --from-literal=impala-user=YOUR_IMPALA_USERNAME \
  --from-literal=impala-password=YOUR_IMPALA_PASSWORD \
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

### Step 2: Configure Impala Connection

Edit `configmap.yaml` to match your Impala environment:

```bash
vi configmap.yaml
```

Update the following values:

```yaml
data:
  impala-host: "your-impala-coordinator.example.com"  # Your Impala hostname
  impala-port: "21050"                                 # Your Impala port
  impala-database: "your_database_name"                # Your target database
  mcp-transport: "http"                                # Keep as 'http' for OpenShift
```

Apply the ConfigMap:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Verify:

```bash
oc get configmap iceberg-mcp-server-config -n mcp-servers -o yaml
```

### Step 3: Create Impala Credentials Secret

**IMPORTANT**: Never commit actual credentials to git. Use one of these methods:

#### Method 1: Create Secret via oc command (Recommended)

```bash
oc create secret generic iceberg-mcp-server-credentials \
  --from-literal=impala-user=YOUR_IMPALA_USERNAME \
  --from-literal=impala-password=YOUR_IMPALA_PASSWORD \
  -n mcp-servers
```

#### Method 2: Create Secret from template file

```bash
# Copy template
cp secret-template.yaml iceberg-mcp-server-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi iceberg-mcp-server-credentials-secret.yaml

# Apply
oc apply -f iceberg-mcp-server-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm iceberg-mcp-server-credentials-secret.yaml
```

Verify secret creation:

```bash
oc get secret iceberg-mcp-server-credentials -n mcp-servers

# View secret keys (not values)
oc describe secret iceberg-mcp-server-credentials -n mcp-servers
```

### Step 4: Deploy the MCP Server

Deploy the Deployment resource:

```bash
oc apply -f deployment.yaml -n mcp-servers
```

This will:
- Create a Deployment with 1 replica
- Configure HTTP transport on port 8080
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
NAME                                  READY   STATUS    RESTARTS   AGE
iceberg-mcp-server-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 5: Create Service

Create the Service to expose the MCP server:

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify service creation:

```bash
oc get service iceberg-mcp-server -n mcp-servers
```

Expected output:
```
NAME                 TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
iceberg-mcp-server   ClusterIP   172.30.x.x     <none>        8080/TCP   30s
```

### Step 6: Apply NetworkPolicy

Apply network isolation rules:

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS (with proper `namespaceSelector: {}` fix)
- Allows egress to Impala coordinator (ports 21050, 21000)
- Denies all other traffic

Verify:

```bash
oc get networkpolicy iceberg-mcp-server -n mcp-servers
```

---

## Configuration

### Environment Variables

The deployment uses environment variables from Secret and ConfigMap:

**From Secret** (sensitive):
- `IMPALA_USER` - Impala username
- `IMPALA_PASSWORD` - Impala password

**From ConfigMap** (non-sensitive):
- `IMPALA_HOST` - Impala coordinator hostname
- `IMPALA_PORT` - Impala port (typically 21050)
- `IMPALA_DATABASE` - Target database name
- `MCP_TRANSPORT` - Transport mode (`http` for OpenShift)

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

For **heavy query workloads** (high):
```yaml
resources:
  requests:
    cpu: "1000m"
    memory: "1Gi"
  limits:
    cpu: "2000m"
    memory: "2Gi"
```

To update resources:

```bash
oc edit deployment iceberg-mcp-server -n mcp-servers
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
- Allows 60 seconds for initialization
- Checks every 5 seconds, up to 12 attempts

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

### Multi-Architecture Clusters

If your cluster has mixed architectures (amd64, arm64, etc.):
- The deployment will automatically schedule only on amd64 nodes
- ARM, s390x, and ppc64le nodes will be excluded

---

## Network Configuration

### Service Access

The Service exposes port 8080 internally within the cluster:

```bash
# Get service cluster IP
oc get service iceberg-mcp-server -n mcp-servers -o jsonpath='{.spec.clusterIP}'

# Access from within cluster
curl http://iceberg-mcp-server.mcp-servers.svc.cluster.local:8080
```

### External Access (Optional)

To expose outside the cluster, create a Route:

```bash
oc expose service iceberg-mcp-server -n mcp-servers
```

Get the route URL:

```bash
oc get route iceberg-mcp-server -n mcp-servers
```

**Security Warning**: Only expose externally if absolutely necessary and with proper authentication.

### NetworkPolicy Configuration

**Critical DNS Fix**: The NetworkPolicy uses `namespaceSelector: {}` (empty) for DNS egress. This is **required** for Kubernetes DNS to work.

**Impala Egress**: Ensure the NetworkPolicy allows egress to your Impala coordinator:

```yaml
egress:
- to:
  - namespaceSelector: {}
  ports:
  - protocol: TCP
    port: 21050  # Match your Impala port
```

For **external Impala** with static IP, use `ipBlock`:

```yaml
egress:
- to:
  - ipBlock:
      cidr: 10.0.0.0/8  # Your Impala network CIDR
  ports:
  - protocol: TCP
    port: 21050
```

Edit networkpolicy.yaml and reapply if needed.

---

## Security Hardening

### Pod Security Context

The deployment follows OpenShift security best practices:

- ✅ **Non-root user**: `runAsNonRoot: true`
- ✅ **Drop all capabilities**: `capabilities.drop: [ALL]`
- ✅ **Seccomp profile**: `RuntimeDefault`
- ✅ **No privilege escalation**: `allowPrivilegeEscalation: false`

### Credentials Management

**Best Practices**:

1. **Rotate credentials regularly**:
   ```bash
   # Update secret
   oc create secret generic iceberg-mcp-server-credentials \
     --from-literal=impala-user=NEW_USERNAME \
     --from-literal=impala-password=NEW_PASSWORD \
     --dry-run=client -o yaml | oc replace -f -

   # Restart deployment to pick up new credentials
   oc rollout restart deployment iceberg-mcp-server -n mcp-servers
   ```

2. **Use least-privilege Impala user**:
   - Grant only SELECT permissions
   - No INSERT, UPDATE, DELETE, or DDL permissions
   - Limit to specific databases/tables

3. **Never commit credentials to git**:
   - Only commit `secret-template.yaml` with placeholders
   - Use external secret management (Vault, Sealed Secrets, etc.)

### Impala User Permissions

Create a read-only Impala user:

```sql
-- In Impala or Hive
CREATE ROLE mcp_reader;
GRANT SELECT ON DATABASE your_database TO ROLE mcp_reader;
GRANT ROLE mcp_reader TO USER mcp_user;
```

### Network Isolation

The NetworkPolicy provides defense-in-depth:

- **Ingress**: Only from authorized namespaces
- **Egress**: Only to DNS, Impala, and necessary services
- **Default Deny**: All other traffic blocked

---

## Verification

### Check Deployment Status

```bash
# Check deployment
oc get deployment iceberg-mcp-server -n mcp-servers

# Check pod status
oc get pods -l app=iceberg-mcp-server -n mcp-servers

# Check pod details
oc describe pod -l app=iceberg-mcp-server -n mcp-servers
```

### Check Logs

```bash
# View logs
oc logs -l app=iceberg-mcp-server -n mcp-servers

# Follow logs
oc logs -l app=iceberg-mcp-server -n mcp-servers -f

# Previous logs (if pod restarted)
oc logs -l app=iceberg-mcp-server -n mcp-servers --previous
```

### Test Connectivity

From within the cluster:

```bash
# Create test pod
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh

# Test MCP server port
curl -v telnet://iceberg-mcp-server:8080

# Exit test pod
exit
```

### Test Impala Connection

Verify the MCP server can reach Impala:

```bash
# Exec into pod
oc exec -it deployment/iceberg-mcp-server -n mcp-servers -- sh

# Test Impala connection (if tools available)
nc -zv $IMPALA_HOST $IMPALA_PORT

# Or check environment variables
env | grep IMPALA

# Exit
exit
```

---

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending` or `ContainerCreating`

**Check**:
```bash
oc describe pod -l app=iceberg-mcp-server -n mcp-servers
```

**Common Causes**:

1. **No amd64 nodes available**:
   ```bash
   oc get nodes -l kubernetes.io/arch=amd64
   ```
   Solution: Ensure cluster has amd64 nodes

2. **Missing secret**:
   ```bash
   oc get secret iceberg-mcp-server-credentials -n mcp-servers
   ```
   Solution: Create the secret (Step 3)

3. **Image pull error**:
   Check image URI is correct and registry is accessible

### Pod Crashing

**Symptom**: Pod shows `CrashLoopBackOff`

**Check logs**:
```bash
oc logs -l app=iceberg-mcp-server -n mcp-servers --previous
```

**Common Causes**:

1. **Invalid Impala credentials**:
   - Verify IMPALA_USER and IMPALA_PASSWORD in secret
   - Test credentials against Impala manually

2. **Impala connection failed**:
   - Verify IMPALA_HOST and IMPALA_PORT in configmap
   - Check network connectivity from pod to Impala
   - Verify NetworkPolicy allows egress to Impala

3. **Missing database**:
   - Verify IMPALA_DATABASE exists in Impala
   - Check user has SELECT permission on database

### Connection Refused

**Symptom**: Cannot connect to MCP server service

**Check**:
```bash
# Service exists
oc get service iceberg-mcp-server -n mcp-servers

# Pod is running
oc get pods -l app=iceberg-mcp-server -n mcp-servers

# Port is listening
oc exec -it deployment/iceberg-mcp-server -n mcp-servers -- netstat -tlnp | grep 8080
```

**Solution**:
- Ensure pod is in `Running` state
- Check logs for startup errors
- Verify MCP_TRANSPORT=http in configmap

### DNS Resolution Fails

**Symptom**: Pod cannot resolve hostnames (e.g., IMPALA_HOST)

**Check**:
```bash
oc exec -it deployment/iceberg-mcp-server -n mcp-servers -- nslookup google.com
```

**Solution**:
- Verify NetworkPolicy has `namespaceSelector: {}` for DNS egress
- Check OpenShift DNS service is running:
  ```bash
  oc get pods -n openshift-dns
  ```

### Network Policy Blocks Traffic

**Symptom**: Connections time out despite correct configuration

**Debug**:
```bash
# Check NetworkPolicy
oc describe networkpolicy iceberg-mcp-server -n mcp-servers

# Temporarily remove NetworkPolicy for testing
oc delete networkpolicy iceberg-mcp-server -n mcp-servers

# Test connection
# ...

# Reapply NetworkPolicy
oc apply -f networkpolicy.yaml -n mcp-servers
```

---

## Monitoring and Logging

### Pod Logs

**View real-time logs**:
```bash
oc logs -f deployment/iceberg-mcp-server -n mcp-servers
```

**Search logs**:
```bash
oc logs deployment/iceberg-mcp-server -n mcp-servers | grep ERROR
```

### Resource Usage

**CPU and Memory**:
```bash
oc adm top pod -l app=iceberg-mcp-server -n mcp-servers
```

**Events**:
```bash
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

### Health Check Status

```bash
# Describe pod to see probe results
oc describe pod -l app=iceberg-mcp-server -n mcp-servers | grep -A 5 Liveness
```

---

## Scaling

### Horizontal Scaling

Increase replicas for higher availability and load distribution:

```bash
# Scale to 3 replicas
oc scale deployment iceberg-mcp-server --replicas=3 -n mcp-servers

# Verify
oc get pods -l app=iceberg-mcp-server -n mcp-servers
```

### Vertical Scaling

Increase resources per pod:

```bash
# Edit deployment
oc edit deployment iceberg-mcp-server -n mcp-servers

# Update resources section
# Then save and exit
```

### Autoscaling

Create HorizontalPodAutoscaler for automatic scaling:

```bash
oc autoscale deployment iceberg-mcp-server \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

### Remove Deployment

**Remove all resources**:
```bash
oc delete deployment iceberg-mcp-server -n mcp-servers
oc delete service iceberg-mcp-server -n mcp-servers
oc delete configmap iceberg-mcp-server-config -n mcp-servers
oc delete secret iceberg-mcp-server-credentials -n mcp-servers
oc delete networkpolicy iceberg-mcp-server -n mcp-servers
```

**Or delete all at once**:
```bash
oc delete -f deployment.yaml -n mcp-servers
oc delete -f service.yaml -n mcp-servers
oc delete -f configmap.yaml -n mcp-servers
oc delete networkpolicy iceberg-mcp-server -n mcp-servers
# Note: secret should be deleted manually for safety
```

### Remove Namespace

**⚠️ WARNING**: This deletes ALL resources in the namespace

```bash
oc delete project mcp-servers
```

---

## Additional Resources

- [Cloudera Iceberg MCP Server Repository](https://github.com/cloudera/iceberg-mcp-server)
- [Apache Impala Documentation](https://impala.apache.org/docs/build/html/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
