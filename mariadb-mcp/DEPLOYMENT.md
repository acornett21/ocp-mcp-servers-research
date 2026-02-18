# MCP MariaDB Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the MCP MariaDB Server to OpenShift with HTTP transport.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Deployment](#detailed-deployment)
- [Configuration](#configuration)
- [Architecture-Specific Deployment](#architecture-specific-deployment)
- [Network Configuration](#network-configuration)
- [Security Hardening](#security-hardening)
- [Vector Search Setup](#vector-search-setup)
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

- **MariaDB Database**: Running MariaDB instance accessible from OpenShift cluster
- **Network Connectivity**: OpenShift pods must reach MariaDB instance
- **Credentials**: Valid MariaDB username and password

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required
- **Note**: This image does not support ARM, s390x, or ppc64le architectures

### Image Size Warning

The container image is approximately **8GB+ compressed** due to bundled Hugging Face model layers. Initial pull will take significant time. The deployment uses `imagePullPolicy: IfNotPresent` to avoid repeated pulls.

---

## Quick Start

For experienced users, here is the minimal deployment:

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with MariaDB credentials
oc create secret generic mariadb-mcp-credentials \
  --from-literal=db-user=YOUR_MARIADB_USERNAME \
  --from-literal=db-password=YOUR_MARIADB_PASSWORD \
  -n mcp-servers

# 3. Update configmap with your MariaDB host
vi configmap.yaml
# Edit: db-host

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

Or if the namespace already exists:

```bash
oc project mcp-servers
```

### Step 2: Create MariaDB Credentials Secret

**IMPORTANT**: Never commit actual credentials to git.

#### Method 1: Create Secret via oc command (Recommended)

```bash
oc create secret generic mariadb-mcp-credentials \
  --from-literal=db-user=YOUR_MARIADB_USERNAME \
  --from-literal=db-password=YOUR_MARIADB_PASSWORD \
  -n mcp-servers
```

#### Method 2: Create Secret from template file

```bash
# Copy template
cp secret-template.yaml mariadb-mcp-credentials-secret.yaml

# Edit and replace placeholders
vi mariadb-mcp-credentials-secret.yaml

# Apply
oc apply -f mariadb-mcp-credentials-secret.yaml -n mcp-servers

# Delete file with credentials
rm mariadb-mcp-credentials-secret.yaml
```

Verify:

```bash
oc get secret mariadb-mcp-credentials -n mcp-servers
oc describe secret mariadb-mcp-credentials -n mcp-servers
```

### Step 3: Configure MariaDB Connection

Edit `configmap.yaml` to match your MariaDB environment:

```bash
vi configmap.yaml
```

Update the following values:

```yaml
data:
  db-host: "your-mariadb-host.example.com"  # Your MariaDB hostname
  db-port: "3306"                            # Your MariaDB port
  mcp-read-only: "true"                      # Keep as 'true' for production
```

Apply the ConfigMap:

```bash
oc apply -f configmap.yaml -n mcp-servers
```

### Step 4: Deploy the MCP Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

Watch the pod creation:

```bash
oc get pods -n mcp-servers -w
```

**Note**: First deployment may take longer due to the large image size (~8GB+).

### Step 5: Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

Verify:

```bash
oc get service mariadb-mcp -n mcp-servers
```

Expected output:
```
NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
mariadb-mcp   ClusterIP   172.30.x.x     <none>        9001/TCP   30s
```

### Step 6: Apply NetworkPolicy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

---

## Configuration

### Environment Variables

**From Secret** (sensitive):
- `DB_USER` - MariaDB username
- `DB_PASSWORD` - MariaDB password

**From ConfigMap** (non-sensitive):
- `DB_HOST` - MariaDB server hostname
- `DB_PORT` - MariaDB port (default: 3306)
- `MCP_READ_ONLY` - Read-only mode (default: true)
- `MCP_MAX_POOL_SIZE` - Connection pool size (default: 10)

**Command-Line Arguments** (set in deployment.yaml):
- `--transport http` - HTTP transport mode
- `--host 0.0.0.0` - Listen on all interfaces
- `--port 9001` - Listen on port 9001
- `--path /mcp` - HTTP endpoint path

### Resource Allocation

Default resources (recommended tier):

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "1000m"
    memory: "2Gi"
```

For **development/testing** (minimal):
```yaml
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "1Gi"
```

---

## Architecture-Specific Deployment

This container image **only supports amd64 architecture**.

The deployment includes node affinity:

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

Verify node architecture:

```bash
oc get nodes -o custom-columns=NAME:.metadata.name,ARCH:.status.nodeInfo.architecture
```

---

## Network Configuration

### Service Access

```bash
# Access MCP endpoint from within cluster
curl http://mariadb-mcp.mcp-servers.svc.cluster.local:9001/mcp
```

### External Access (Optional)

```bash
oc expose service mariadb-mcp -n mcp-servers
oc get route mariadb-mcp -n mcp-servers
```

**Security Warning**: Only expose externally if absolutely necessary.

---

## Security Hardening

### Pod Security

- **Non-root user**: `runAsNonRoot: true`
- **Drop all capabilities**: `capabilities.drop: [ALL]`
- **Seccomp profile**: `RuntimeDefault`
- **No privilege escalation**: `allowPrivilegeEscalation: false`

### Database Access

Use `MCP_READ_ONLY=true` (default) to restrict to SELECT, SHOW, DESCRIBE queries.

Create a least-privilege MariaDB user:

```sql
CREATE USER 'mcp_reader'@'%' IDENTIFIED BY 'secure_password';
GRANT SELECT ON *.* TO 'mcp_reader'@'%';
FLUSH PRIVILEGES;
```

### Credentials Rotation

```bash
# Update secret
oc create secret generic mariadb-mcp-credentials \
  --from-literal=db-user=NEW_USERNAME \
  --from-literal=db-password=NEW_PASSWORD \
  --dry-run=client -o yaml | oc replace -f -

# Restart deployment
oc rollout restart deployment mariadb-mcp -n mcp-servers
```

---

## Vector Search Setup

To enable vector/embedding-based semantic search tools:

### Step 1: Choose Embedding Provider

Add to ConfigMap:

```yaml
data:
  embedding-provider: "openai"  # or "gemini" or "huggingface"
```

### Step 2: Add API Key to Secret

For OpenAI:
```bash
oc create secret generic mariadb-mcp-credentials \
  --from-literal=db-user=YOUR_USER \
  --from-literal=db-password=YOUR_PASSWORD \
  --from-literal=openai-api-key=YOUR_OPENAI_KEY \
  --dry-run=client -o yaml | oc replace -f -
```

### Step 3: Update Deployment

Add the embedding environment variables to `deployment.yaml`:

```yaml
- name: EMBEDDING_PROVIDER
  valueFrom:
    configMapKeyRef:
      name: mariadb-mcp-config
      key: embedding-provider
- name: OPENAI_API_KEY
  valueFrom:
    secretKeyRef:
      name: mariadb-mcp-credentials
      key: openai-api-key
```

### Step 4: MariaDB Vector Support

Ensure MariaDB 11.7+ is installed with VECTOR type support.

---

## Verification

### Check Deployment Status

```bash
oc get deployment mariadb-mcp -n mcp-servers
oc get pods -l app=mariadb-mcp -n mcp-servers
oc describe pod -l app=mariadb-mcp -n mcp-servers
```

### Check Logs

```bash
oc logs -l app=mariadb-mcp -n mcp-servers
oc logs -l app=mariadb-mcp -n mcp-servers -f
```

### Test Connectivity

```bash
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh
# Inside pod:
curl -v http://mariadb-mcp:9001/mcp
exit
```

---

## Troubleshooting

### Pod Not Starting

**Common Causes**:

1. **No amd64 nodes**: `oc get nodes -l kubernetes.io/arch=amd64`
2. **Missing secret**: `oc get secret mariadb-mcp-credentials -n mcp-servers`
3. **Missing configmap**: `oc get configmap mariadb-mcp-config -n mcp-servers`
4. **Image pull timeout**: Large image (~8GB+) may take a long time. Check events: `oc describe pod -l app=mariadb-mcp -n mcp-servers`

### Pod Crashing

**Check logs**: `oc logs -l app=mariadb-mcp -n mcp-servers --previous`

**Common Causes**:
1. Invalid MariaDB credentials
2. MariaDB host unreachable
3. NetworkPolicy blocking egress to MariaDB port

### DNS Resolution Fails

Verify NetworkPolicy has `namespaceSelector: {}` for DNS egress:
```bash
oc describe networkpolicy mariadb-mcp -n mcp-servers
```

---

## Monitoring and Logging

```bash
# Real-time logs
oc logs -f deployment/mariadb-mcp -n mcp-servers

# Resource usage
oc adm top pod -l app=mariadb-mcp -n mcp-servers

# Events
oc get events -n mcp-servers --sort-by='.lastTimestamp'
```

---

## Scaling

```bash
# Scale to 3 replicas
oc scale deployment mariadb-mcp --replicas=3 -n mcp-servers

# Autoscale
oc autoscale deployment mariadb-mcp \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

---

## Cleanup

```bash
oc delete deployment mariadb-mcp -n mcp-servers
oc delete service mariadb-mcp -n mcp-servers
oc delete configmap mariadb-mcp-config -n mcp-servers
oc delete secret mariadb-mcp-credentials -n mcp-servers
oc delete networkpolicy mariadb-mcp -n mcp-servers
```

---

## Additional Resources

- [MariaDB MCP Repository](https://github.com/mariadb/mcp)
- [MariaDB Documentation](https://mariadb.com/kb/)
- [MariaDB Vector Overview](https://mariadb.com/kb/en/vector-overview/)
- [OpenShift Documentation](https://docs.openshift.com/)

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
