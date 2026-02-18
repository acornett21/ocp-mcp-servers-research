# Postgres MCP Pro - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Postgres MCP Pro (PG Airman) server to OpenShift with streamable HTTP transport.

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

- **PostgreSQL Database**: PostgreSQL 15-18 instance accessible from OpenShift cluster
- **Required Extensions**:
  - `pg_stat_statements` - for query performance analysis
  - `hypopg` - for hypothetical index simulation
- **Network Connectivity**: OpenShift pods must reach PostgreSQL instance
- **Credentials**: Valid PostgreSQL connection URI with appropriate permissions

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

---

## Quick Start

For experienced users, here is the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with PostgreSQL connection URI
oc create secret generic edb-postgres-mcp-credentials \
  --from-literal=database-uri='postgresql://user:password@host:5432/dbname' \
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

### Step 2: Create PostgreSQL Credentials Secret

**IMPORTANT**: Never commit actual credentials to git. Use one of these methods:

#### Method 1: Create Secret via oc command (Recommended)

```bash
oc create secret generic edb-postgres-mcp-credentials \
  --from-literal=database-uri='postgresql://user:password@host:5432/dbname' \
  -n mcp-servers
```

#### Method 2: Create Secret from template file

```bash
# Copy template
cp secret-template.yaml edb-postgres-mcp-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi edb-postgres-mcp-credentials-secret.yaml

# Apply
oc apply -f edb-postgres-mcp-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm edb-postgres-mcp-credentials-secret.yaml
```

Verify secret creation:

```bash
oc get secret edb-postgres-mcp-credentials -n mcp-servers

# View secret keys (not values)
oc describe secret edb-postgres-mcp-credentials -n mcp-servers
```

### Step 3: Apply ConfigMap

Apply the configuration:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Verify:

```bash
oc get configmap edb-postgres-mcp-config -n mcp-servers -o yaml
```

### Step 4: Deploy the MCP Server

Deploy the Deployment resource:

```bash
oc apply -f deployment.yaml -n mcp-servers
```

This will:
- Create a Deployment with 1 replica
- Configure streamable-http transport on port 8000 at `/mcp`
- Set restricted access mode (read-only queries)
- Set up security contexts (non-root, drop capabilities)
- Configure health probes (TCP socket on port 8000)
- Set resource requests and limits
- Apply node affinity for amd64 architecture

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

Expected output:
```
NAME                                READY   STATUS    RESTARTS   AGE
edb-postgres-mcp-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### Step 5: Create Service

Create the Service to expose the MCP server:

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify service creation:

```bash
oc get service edb-postgres-mcp -n mcp-servers
```

Expected output:
```
NAME               TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
edb-postgres-mcp   ClusterIP   172.30.x.x     <none>        8000/TCP   30s
```

### Step 6: Apply NetworkPolicy

Apply network isolation rules:

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

This NetworkPolicy:
- Allows ingress from same namespace and OpenShift AI
- Allows egress to DNS (with proper `namespaceSelector: {}` fix)
- Allows egress to PostgreSQL (port 5432)
- Allows egress to HTTPS (port 443, for optional OpenAI API)
- Denies all other traffic

Verify:

```bash
oc get networkpolicy edb-postgres-mcp -n mcp-servers
```

---

## Configuration

### Environment Variables

The deployment uses environment variables from Secret and ConfigMap:

**From Secret** (sensitive):
- `DATABASE_URI` - PostgreSQL connection string (e.g., `postgresql://user:pass@host:5432/dbname`)

**From ConfigMap** (non-sensitive):
- `ALLOW_COMMENT_IN_RESTRICTED` - Controls COMMENT ON in restricted mode (default: `true`)

**Command-Line Arguments** (set in deployment.yaml):
- `--transport=streamable-http` - HTTP transport on port 8000
- `--access-mode=restricted` - Read-only queries for production safety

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
    cpu: "250m"
    memory: "512Mi"
```

For **heavy index analysis workloads** (high):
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
- Checks port 8000 every 10 seconds
- Initial delay: 30 seconds
- Failure threshold: 3

**Readiness Probe**:
- Checks port 8000 every 5 seconds
- Initial delay: 10 seconds
- Failure threshold: 3

**Startup Probe**:
- Allows up to 300 seconds for initialization (30 attempts * 10s)
- Checks every 10 seconds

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

The Service exposes port 8000 internally within the cluster:

```bash
# Get service cluster IP
oc get service edb-postgres-mcp -n mcp-servers -o jsonpath='{.spec.clusterIP}'

# Access MCP endpoint from within cluster
# Streamable HTTP endpoint:
curl http://edb-postgres-mcp.mcp-servers.svc.cluster.local:8000/mcp
```

### External Access (Optional)

To expose outside the cluster, create a Route:

```bash
oc expose service edb-postgres-mcp -n mcp-servers
```

Get the route URL:

```bash
oc get route edb-postgres-mcp -n mcp-servers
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

### Access Mode

Use `--access-mode=restricted` (default in deployment) for production:
- Read-only transactions enforced
- Execution time limits applied
- SQL parsing via pglast rejects COMMIT/ROLLBACK
- Only COMMENT ON allowed (if `ALLOW_COMMENT_IN_RESTRICTED=true`)

### Credentials Management

**Best Practices**:

1. **Rotate credentials regularly**:
   ```bash
   # Update secret
   oc create secret generic edb-postgres-mcp-credentials \
     --from-literal=database-uri='postgresql://new_user:new_pass@host:5432/dbname' \
     --dry-run=client -o yaml | oc replace -f -

   # Restart deployment to pick up new credentials
   oc rollout restart deployment edb-postgres-mcp -n mcp-servers
   ```

2. **Use least-privilege PostgreSQL user**:
   ```sql
   -- Create read-only role
   CREATE ROLE mcp_reader LOGIN PASSWORD 'secure_password';
   GRANT CONNECT ON DATABASE your_db TO mcp_reader;
   GRANT USAGE ON SCHEMA public TO mcp_reader;
   GRANT SELECT ON ALL TABLES IN SCHEMA public TO mcp_reader;
   ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO mcp_reader;

   -- Grant access to pg_stat_statements
   GRANT pg_read_all_stats TO mcp_reader;

   -- Grant hypopg usage
   GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA public TO mcp_reader;
   ```

3. **Never commit credentials to git**:
   - Only commit `secret-template.yaml` with placeholders
   - Use external secret management (Vault, Sealed Secrets, etc.)

### PostgreSQL Extension Setup

Ensure required extensions are enabled on the target database:

```sql
-- Enable pg_stat_statements (requires postgresql.conf change and restart)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Enable hypopg
CREATE EXTENSION IF NOT EXISTS hypopg;
```

---

## Verification

### Check Deployment Status

```bash
# Check deployment
oc get deployment edb-postgres-mcp -n mcp-servers

# Check pod status
oc get pods -l app=edb-postgres-mcp -n mcp-servers

# Check pod details
oc describe pod -l app=edb-postgres-mcp -n mcp-servers
```

### Check Logs

```bash
# View logs
oc logs -l app=edb-postgres-mcp -n mcp-servers

# Follow logs
oc logs -l app=edb-postgres-mcp -n mcp-servers -f

# Previous logs (if pod restarted)
oc logs -l app=edb-postgres-mcp -n mcp-servers --previous
```

### Test Connectivity

From within the cluster:

```bash
# Create test pod
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh

# Test MCP server HTTP endpoint
curl -v http://edb-postgres-mcp:8000/mcp

# Test SSE endpoint (if using SSE transport instead)
# curl -v http://edb-postgres-mcp:8000/sse

# Exit test pod
exit
```

### Test PostgreSQL Connection

Verify the MCP server can reach PostgreSQL:

```bash
# Exec into pod
oc exec -it deployment/edb-postgres-mcp -n mcp-servers -- sh

# Check environment variables (URI will be masked)
env | grep DATABASE

# Exit
exit
```

---

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending` or `ContainerCreating`

**Check**:
```bash
oc describe pod -l app=edb-postgres-mcp -n mcp-servers
```

**Common Causes**:

1. **No amd64 nodes available**:
   ```bash
   oc get nodes -l kubernetes.io/arch=amd64
   ```
   Solution: Ensure cluster has amd64 nodes

2. **Missing secret**:
   ```bash
   oc get secret edb-postgres-mcp-credentials -n mcp-servers
   ```
   Solution: Create the secret (Step 2)

3. **Missing configmap**:
   ```bash
   oc get configmap edb-postgres-mcp-config -n mcp-servers
   ```
   Solution: Apply configmap.yaml (Step 3)

4. **Image pull error**:
   Check image URI is correct and registry is accessible

### Pod Crashing

**Symptom**: Pod shows `CrashLoopBackOff`

**Check logs**:
```bash
oc logs -l app=edb-postgres-mcp -n mcp-servers --previous
```

**Common Causes**:

1. **Invalid DATABASE_URI**:
   - Verify connection string format: `postgresql://user:pass@host:port/dbname`
   - Test connection from a different pod

2. **PostgreSQL connection failed**:
   - Verify host and port in DATABASE_URI
   - Check network connectivity from pod to PostgreSQL
   - Verify NetworkPolicy allows egress to PostgreSQL port

3. **Missing PostgreSQL extensions**:
   - Some tools require `pg_stat_statements` and `hypopg`
   - Server may fail to start if extensions are not available

### Connection Refused

**Symptom**: Cannot connect to MCP server service

**Check**:
```bash
# Service exists
oc get service edb-postgres-mcp -n mcp-servers

# Pod is running
oc get pods -l app=edb-postgres-mcp -n mcp-servers

# Check logs for transport startup
oc logs -l app=edb-postgres-mcp -n mcp-servers | grep -i "listening\|started\|transport"
```

### DNS Resolution Fails

**Symptom**: Pod cannot resolve hostnames

**Check**:
```bash
oc exec -it deployment/edb-postgres-mcp -n mcp-servers -- nslookup google.com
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
oc logs -f deployment/edb-postgres-mcp -n mcp-servers
```

**Search logs**:
```bash
oc logs deployment/edb-postgres-mcp -n mcp-servers | grep ERROR
```

### Resource Usage

**CPU and Memory**:
```bash
oc adm top pod -l app=edb-postgres-mcp -n mcp-servers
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
oc scale deployment edb-postgres-mcp --replicas=3 -n mcp-servers

# Verify
oc get pods -l app=edb-postgres-mcp -n mcp-servers
```

### Autoscaling

Create HorizontalPodAutoscaler:

```bash
oc autoscale deployment edb-postgres-mcp \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

### Remove Deployment

**Remove all resources**:
```bash
oc delete deployment edb-postgres-mcp -n mcp-servers
oc delete service edb-postgres-mcp -n mcp-servers
oc delete configmap edb-postgres-mcp-config -n mcp-servers
oc delete secret edb-postgres-mcp-credentials -n mcp-servers
oc delete networkpolicy edb-postgres-mcp -n mcp-servers
```

### Remove Namespace

**WARNING**: This deletes ALL resources in the namespace

```bash
oc delete project mcp-servers
```

---

## Additional Resources

- [Postgres MCP Pro Repository](https://github.com/EnterpriseDB/postgres-mcp)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [pg_stat_statements Documentation](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [HypoPG Documentation](https://hypopg.readthedocs.io/)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
