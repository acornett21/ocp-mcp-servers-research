# Couchbase MCP Server - OpenShift Deployment Guide

## Prerequisites

1. An OpenShift cluster (4.14+) with cluster-admin or namespace-admin access
2. A running Couchbase cluster accessible from the OpenShift cluster
3. Couchbase credentials with appropriate RBAC permissions
4. OpenShift CLI (`oc`) configured and authenticated

## Deployment Steps

### 1. Create Namespace

```bash
oc new-project mcp-servers
# Or if namespace already exists:
oc project mcp-servers
```

### 2. Create Credentials Secret

```bash
oc create secret generic mcp-server-couchbase-credentials \
  --from-literal=cb-connection-string='couchbases://your-couchbase-host' \
  --from-literal=cb-username='your-username' \
  --from-literal=cb-password='your-password' \
  -n mcp-servers
```

Or use the template:

```bash
cp secret-template.yaml mcp-server-couchbase-credentials-secret.yaml
# Edit with actual values
oc apply -f mcp-server-couchbase-credentials-secret.yaml -n mcp-servers
rm mcp-server-couchbase-credentials-secret.yaml
```

### 3. Apply Configuration

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Review `configmap.yaml` and adjust:
- `cb-mcp-transport`: Set to `http` (default) or `sse`
- `cb-mcp-host`: Must be `0.0.0.0` for OpenShift
- `cb-mcp-port`: Default `8000`
- `cb-mcp-read-only-mode`: Set to `true` for production safety

### 4. Apply Network Policy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

Review and adjust Couchbase ports in the egress rules based on your cluster configuration.

### 5. Deploy the Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

### 6. Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

### 7. Verify Deployment

```bash
# Check pod status
oc get pods -l app=mcp-server-couchbase -n mcp-servers

# View logs
oc logs -l app=mcp-server-couchbase -n mcp-servers -f

# Check service
oc get svc mcp-server-couchbase -n mcp-servers
```

### 8. Test Connectivity

```bash
# Port forward for local testing
oc port-forward svc/mcp-server-couchbase 8000:8000 -n mcp-servers

# Test with curl (in another terminal)
curl http://localhost:8000/
```

## Troubleshooting

### Pod Not Starting

```bash
# Check pod events
oc describe pod -l app=mcp-server-couchbase -n mcp-servers

# Check logs
oc logs -l app=mcp-server-couchbase -n mcp-servers --previous
```

### Common Issues

1. **CrashLoopBackOff**: Check if `CB_MCP_TRANSPORT` is set to `http` or `sse` (not `stdio`)
2. **Connection refused**: Verify `CB_MCP_HOST` is set to `0.0.0.0` in ConfigMap
3. **Authentication failure**: Verify credentials in Secret match Couchbase cluster
4. **Network timeout to Couchbase**: Check NetworkPolicy egress rules include correct Couchbase ports
5. **DNS resolution failure**: Ensure DNS egress rule uses empty `namespaceSelector: {}`

### Checking NetworkPolicy

```bash
# Verify NetworkPolicy is applied
oc get networkpolicy mcp-server-couchbase -n mcp-servers -o yaml

# Test DNS from pod
oc exec -it deploy/mcp-server-couchbase -n mcp-servers -- nslookup your-couchbase-host
```

## Resource Tuning

Adjust resource requests/limits in `deployment.yaml` based on workload:

| Profile | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|------------|-----------|----------------|--------------|
| Minimal | 100m | 250m | 128Mi | 256Mi |
| Recommended | 250m | 500m | 256Mi | 512Mi |
| High | 500m | 1000m | 512Mi | 1Gi |

## Security Considerations

1. **Read-only mode**: Keep `CB_MCP_READ_ONLY_MODE=true` unless write operations are explicitly needed
2. **RBAC**: Use a dedicated Couchbase user with minimal permissions for the MCP server
3. **NetworkPolicy**: Restrict egress to only the required Couchbase ports and hosts
4. **Secret rotation**: Implement a process for rotating Couchbase credentials
5. **mTLS**: Consider using mTLS authentication for enhanced security (mount certificates as volumes)
