# Deployment Guide - Alibaba Cloud OPS MCP Server

## Prerequisites

### 1. OpenShift Cluster Access
- OpenShift 4.14+ or OpenShift AI-compatible version
- `oc` CLI tool installed and configured
- Cluster admin or project admin permissions

### 2. Alibaba Cloud Account
- Active Alibaba Cloud account
- Access Key ID and Access Key Secret
- Appropriate RAM permissions for services you want to manage

### 3. Required Permissions
The AccessKey should have permissions for:
- **ECS**: FullAccess or read/write permissions
- **VPC**: Read permissions minimum
- **RDS**: Read/write permissions if managing databases
- **OSS**: Read/write permissions if managing storage
- **CloudMonitor**: Read permissions for metrics

**Security Best Practice**: Use RAM policies to grant least-privilege access

---

## Quick Start

### Step 1: Create Namespace

```bash
oc new-project mcp-servers
```

Or use existing namespace:
```bash
oc project mcp-servers
```

### Step 2: Create Secret with Credentials

**Option A: From command line** (recommended):
```bash
oc create secret generic alibaba-cloud-credentials \
  --from-literal=access-key-id=YOUR_ACCESS_KEY_ID \
  --from-literal=access-key-secret=YOUR_ACCESS_KEY_SECRET \
  -n mcp-servers
```

**Option B: From template file**:
```bash
# Copy template
cp secret-template.yaml alibaba-cloud-credentials-secret.yaml

# Edit and replace YOUR_* placeholders
vi alibaba-cloud-credentials-secret.yaml

# Apply
oc apply -f alibaba-cloud-credentials-secret.yaml

# Delete file (don't commit credentials!)
rm alibaba-cloud-credentials-secret.yaml
```

### Step 3: Apply Manifests

```bash
# Deploy the MCP server
oc apply -f deployment.yaml

# Create service
oc apply -f service.yaml

# (Optional) Apply network policy
oc apply -f networkpolicy.yaml

# (Optional) Apply config map
oc apply -f configmap.yaml
```

### Step 4: Verify Deployment

```bash
# Check pod status
oc get pods -n mcp-servers

# Expected output:
# NAME                                              READY   STATUS    RESTARTS   AGE
# alibaba-cloud-ops-mcp-server-xxxxxxxxxx-xxxxx     1/1     Running   0          30s

# Check logs
oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp --tail=50

# Check service
oc get svc -n mcp-servers alibaba-cloud-ops-mcp-server
```

---

## Detailed Configuration

### Environment Variables

The deployment uses the following environment variables:

**Required** (from Secret):
- `ALIBABA_CLOUD_ACCESS_KEY_ID`: Your Alibaba Cloud Access Key ID
- `ALIBABA_CLOUD_ACCESS_KEY_SECRET`: Your Alibaba Cloud Access Key Secret

**Optional** (from Deployment):
- `ALIBABA_CLOUD_REGION`: Default region (default: `cn-hangzhou`)
- `PYTHONUNBUFFERED`: Python output buffering (set to `1`)
- `PYTHONIOENCODING`: Python I/O encoding (set to `UTF-8`)

### Resource Configuration

**Default Resources**:
```yaml
requests:
  cpu: 250m
  memory: 256Mi
limits:
  cpu: 500m
  memory: 512Mi
```

**Adjust for different workloads**:

*Light usage* (query-only operations):
```yaml
requests:
  cpu: 100m
  memory: 128Mi
limits:
  cpu: 250m
  memory: 256Mi
```

*Heavy usage* (frequent API calls, large responses):
```yaml
requests:
  cpu: 500m
  memory: 512Mi
limits:
  cpu: 1000m
  memory: 1Gi
```

### Health Probes

**Liveness Probe** (TCP socket on port 8080):
- Initial delay: 30 seconds
- Period: 10 seconds
- Timeout: 5 seconds
- Failure threshold: 3

**Readiness Probe** (TCP socket on port 8080):
- Initial delay: 10 seconds
- Period: 5 seconds
- Timeout: 3 seconds
- Failure threshold: 3

**Note**: The MCP server doesn't expose HTTP health endpoints, so we use TCP socket probes.

---

## Architecture-Specific Deployment

This container **only supports linux/amd64** architecture.

### Node Affinity

The deployment includes node affinity to ensure pods are scheduled on amd64 nodes:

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

### For Multi-Architecture Clusters

If your OpenShift cluster has mixed architectures (amd64, arm64, s390x), the node affinity ensures pods only run on compatible amd64 nodes.

**Verify node architectures**:
```bash
oc get nodes -o wide
```

---

## Network Configuration

### Transport Mode

The deployment uses `--transport sse` to enable SSE transport on port 8080. The container also supports `--transport streamable-http` as an alternative.

### Service Ports

The service exposes one port:
- **8080**: SSE transport endpoint (`/sse`)

### Access from Other Namespaces

To access the MCP server from a different namespace:

```bash
# From within the cluster
http://alibaba-cloud-ops-mcp-server.mcp-servers.svc.cluster.local:8080
```

### External Access (Optional)

**Not recommended for production** due to security concerns (exposes API credentials).

If you need external access, create a Route with TLS:

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: alibaba-cloud-ops-mcp-server
  namespace: mcp-servers
spec:
  to:
    kind: Service
    name: alibaba-cloud-ops-mcp-server
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
```

Apply:
```bash
oc apply -f route.yaml
oc get route -n mcp-servers
```

---

## Security Hardening

### 1. Use Read-Only Filesystem (Advanced)

For maximum security, configure read-only root filesystem:

```yaml
securityContext:
  readOnlyRootFilesystem: true

volumeMounts:
- name: tmp
  mountPath: /tmp
- name: app-tmp
  mountPath: /app/tmp
- name: python-cache
  mountPath: /opt/app-root/src/.cache

volumes:
- name: tmp
  emptyDir: {}
- name: app-tmp
  emptyDir: {}
- name: python-cache
  emptyDir: {}
```

### 2. Restrict Network Access

Apply the NetworkPolicy to limit traffic:

```bash
oc apply -f networkpolicy.yaml
```

This restricts:
- **Ingress**: Only from mcp-servers namespace and OpenShift AI namespace
- **Egress**: Only DNS and HTTPS (ports 443, 80)

### 3. Rotate Credentials Regularly

Best practice: Rotate Alibaba Cloud Access Keys every 90 days.

```bash
# Create new secret with rotated credentials
oc create secret generic alibaba-cloud-credentials-new \
  --from-literal=access-key-id=NEW_ACCESS_KEY_ID \
  --from-literal=access-key-secret=NEW_ACCESS_KEY_SECRET \
  -n mcp-servers

# Update deployment to use new secret
oc set env deployment/alibaba-cloud-ops-mcp-server \
  --from=secret/alibaba-cloud-credentials-new \
  -n mcp-servers

# Verify rollout
oc rollout status deployment/alibaba-cloud-ops-mcp-server -n mcp-servers

# Delete old secret
oc delete secret alibaba-cloud-credentials -n mcp-servers
```

---

## Troubleshooting

### Pod Fails to Start

**Check pod events**:
```bash
oc describe pod -n mcp-servers -l app=alibaba-cloud-ops-mcp
```

**Common issues**:
- Secret not found: Create the `alibaba-cloud-credentials` secret
- Image pull error: Verify image URL and registry access
- Architecture mismatch: Ensure amd64 nodes are available

### Authentication Errors

**Check credentials**:
```bash
# Verify secret exists
oc get secret alibaba-cloud-credentials -n mcp-servers

# Check secret content (base64 encoded)
oc get secret alibaba-cloud-credentials -n mcp-servers -o yaml
```

**Test credentials manually**:
```bash
# Using aliyun CLI (if available)
aliyun ecs DescribeRegions --AccessKeyId YOUR_KEY --AccessKeySecret YOUR_SECRET
```

### Connection Timeout

**Test service connectivity**:
```bash
# Port forward to local machine
oc port-forward -n mcp-servers svc/alibaba-cloud-ops-mcp-server 8080:8080

# In another terminal, test connection
curl http://localhost:8080/
```

**Check network policy**:
```bash
# Verify network policy is not blocking traffic
oc get networkpolicy -n mcp-servers
```

### High Memory Usage

**Check current usage**:
```bash
oc adm top pod -n mcp-servers -l app=alibaba-cloud-ops-mcp
```

**Increase limits if needed**:
```bash
oc set resources deployment/alibaba-cloud-ops-mcp-server \
  --limits=cpu=1000m,memory=1Gi \
  --requests=cpu=500m,memory=512Mi \
  -n mcp-servers
```

---

## Monitoring and Logging

### View Logs

**Real-time logs**:
```bash
oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp --follow
```

**Last 100 lines**:
```bash
oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp --tail=100
```

**Logs from previous pod** (if pod crashed):
```bash
oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp --previous
```

### Resource Monitoring

**Pod metrics**:
```bash
oc adm top pod -n mcp-servers -l app=alibaba-cloud-ops-mcp
```

**Node metrics**:
```bash
oc adm top nodes
```

### OpenShift Console

View deployment in OpenShift web console:
1. Navigate to **Workloads** → **Deployments**
2. Select project: `mcp-servers`
3. Click: `alibaba-cloud-ops-mcp-server`
4. View **Pods**, **Metrics**, **Events**, **Logs**

---

## Scaling

### Manual Scaling

**Scale up**:
```bash
oc scale deployment/alibaba-cloud-ops-mcp-server --replicas=3 -n mcp-servers
```

**Scale down**:
```bash
oc scale deployment/alibaba-cloud-ops-mcp-server --replicas=1 -n mcp-servers
```

### Horizontal Pod Autoscaler (HPA)

**Create HPA** (requires metrics server):
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: alibaba-cloud-ops-mcp-server
  namespace: mcp-servers
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: alibaba-cloud-ops-mcp-server
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

---

## Cleanup

### Remove Deployment

```bash
# Delete all resources
oc delete deployment alibaba-cloud-ops-mcp-server -n mcp-servers
oc delete service alibaba-cloud-ops-mcp-server -n mcp-servers
oc delete configmap alibaba-cloud-ops-mcp-config -n mcp-servers
oc delete networkpolicy alibaba-cloud-ops-mcp-server -n mcp-servers

# Delete secret (caution: contains credentials)
oc delete secret alibaba-cloud-credentials -n mcp-servers

# Delete namespace (if no other resources)
oc delete project mcp-servers
```

### Quick Cleanup Script

```bash
#!/bin/bash
# cleanup.sh

NS="mcp-servers"

echo "Deleting Alibaba Cloud OPS MCP Server resources..."
oc delete deployment alibaba-cloud-ops-mcp-server -n $NS
oc delete service alibaba-cloud-ops-mcp-server -n $NS
oc delete configmap alibaba-cloud-ops-mcp-config -n $NS --ignore-not-found
oc delete networkpolicy alibaba-cloud-ops-mcp-server -n $NS --ignore-not-found

read -p "Delete secret with credentials? (y/N): " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    oc delete secret alibaba-cloud-credentials -n $NS
    echo "Secret deleted"
fi

echo "Cleanup complete"
```

---

## Next Steps

1. **Test MCP Client Connection**: Connect your MCP client (e.g., OpenShift AI agent) to the service endpoint
2. **Execute Safe Operations**: Start with read-only operations like `DescribeRegions` or `ListBuckets`
3. **Monitor Resource Usage**: Track CPU and memory to optimize resource limits
4. **Review Security**: Ensure NetworkPolicy is in place and credentials are secure
5. **Plan for Production**: Consider HA, backup strategies, and disaster recovery

---

**Document Version**: 2.0
**Last Updated**: 2026-02-27
**Status**: Validated on OpenShift (SSE transport, pod Running 1/1)
