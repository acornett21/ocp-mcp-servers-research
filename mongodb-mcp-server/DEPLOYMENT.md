# MongoDB MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the MongoDB MCP Server to OpenShift with HTTP transport.

---

## Prerequisites

### Required Access

- **OpenShift Cluster**: OpenShift 4.12+
- **Cluster Permissions**: cluster-admin or namespace-admin role
- **CLI Tools**: `oc` (OpenShift CLI)

### Required Services

- **MongoDB Database**: Running MongoDB instance or Atlas cluster
- **Connection String**: Valid MongoDB URI (e.g., `mongodb+srv://user:pass@cluster.mongodb.net/db`)
- **Optional**: MongoDB Atlas Service Account for cluster management tools

### Architecture Requirements

- **Node Architecture**: amd64 (x86_64) nodes required

---

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers

# 2. Create secret with MongoDB connection string
oc create secret generic mongodb-mcp-server-credentials \
  --from-literal=connection-string='mongodb+srv://user:pass@cluster.mongodb.net/db' \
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

```bash
oc new-project mcp-servers
```

### Step 2: Create MongoDB Credentials Secret

```bash
oc create secret generic mongodb-mcp-server-credentials \
  --from-literal=connection-string='mongodb+srv://user:pass@cluster.mongodb.net/db' \
  -n mcp-servers
```

For Atlas management tools, include API credentials:

```bash
oc create secret generic mongodb-mcp-server-credentials \
  --from-literal=connection-string='mongodb+srv://user:pass@cluster.mongodb.net/db' \
  --from-literal=atlas-api-client-id='YOUR_CLIENT_ID' \
  --from-literal=atlas-api-client-secret='YOUR_CLIENT_SECRET' \
  -n mcp-servers
```

### Step 3: Apply ConfigMap

```bash
oc apply -f configmap.yaml -n mcp-servers
```

### Step 4: Deploy the MCP Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

The deployment configures:
- HTTP transport on port 9002
- Read-only mode enabled
- Security contexts (non-root, drop capabilities)
- TCP socket health probes
- Node affinity for amd64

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

**From Secret**:
- `MDB_MCP_CONNECTION_STRING` - MongoDB connection URI

**Command-Line Arguments** (in deployment.yaml):
- `--transport http` - HTTP transport mode
- `--httpHost 0.0.0.0` - Listen on all interfaces
- `--httpPort 9002` - Listen port (avoids common port 3000)
- `--readOnly` - Read-only mode for production

### Resources

Default (recommended tier):
```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

### Enabling Atlas Management Tools

To use Atlas tools (cluster management, user creation, etc.):

1. Uncomment Atlas env vars in `deployment.yaml`
2. Add credentials to secret:
   ```bash
   oc create secret generic mongodb-mcp-server-credentials \
     --from-literal=connection-string='...' \
     --from-literal=atlas-api-client-id='...' \
     --from-literal=atlas-api-client-secret='...' \
     --dry-run=client -o yaml | oc replace -f -
   ```
3. Restart deployment:
   ```bash
   oc rollout restart deployment mongodb-mcp-server -n mcp-servers
   ```

---

## Verification

```bash
# Check deployment
oc get deployment mongodb-mcp-server -n mcp-servers
oc get pods -l app=mongodb-mcp-server -n mcp-servers

# Check logs
oc logs -l app=mongodb-mcp-server -n mcp-servers

# Test connectivity from within cluster
oc run test-pod --image=curlimages/curl:latest -n mcp-servers --rm -it -- sh
# Inside pod:
curl -v http://mongodb-mcp-server:9002/
exit
```

---

## Troubleshooting

### Pod Not Starting

```bash
oc describe pod -l app=mongodb-mcp-server -n mcp-servers
```

Common causes:
1. No amd64 nodes available
2. Missing secret or configmap
3. Image pull error

### Pod Crashing

```bash
oc logs -l app=mongodb-mcp-server -n mcp-servers --previous
```

Common causes:
1. Invalid MongoDB connection string
2. MongoDB host unreachable (check NetworkPolicy egress)
3. Authentication failure

### DNS Resolution Fails

Verify NetworkPolicy has `namespaceSelector: {}` for DNS egress. MongoDB Atlas uses SRV records which require working DNS.

---

## Security

- **Read-only mode** enabled by default (`--readOnly`)
- **Non-root** container security
- **NetworkPolicy** isolates traffic
- Use **least-privilege MongoDB user** with read-only permissions
- Store connection strings in **Kubernetes Secrets**

---

## Cleanup

```bash
oc delete deployment mongodb-mcp-server -n mcp-servers
oc delete service mongodb-mcp-server -n mcp-servers
oc delete configmap mongodb-mcp-server-config -n mcp-servers
oc delete secret mongodb-mcp-server-credentials -n mcp-servers
oc delete networkpolicy mongodb-mcp-server -n mcp-servers
```

---

**Deployment Guide Version**: 1.0
**Last Updated**: 2026-02-18
**Tested On**: OpenShift 4.14+
