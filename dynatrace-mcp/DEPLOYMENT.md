# Dynatrace MCP Server - OpenShift Deployment Guide

## Prerequisites

1. **OpenShift cluster** with cluster-admin or namespace-admin access
2. **Dynatrace environment** (SaaS or Managed) with API access
3. **Dynatrace credentials**: Either a Platform Token or OAuth Client ID/Secret
4. **Container image**: Built from source (see "Building the Container Image" below)
5. **oc CLI** configured and authenticated to your cluster

## Important: Container Image

The Quay.io image (`quay.io/mcp-servers/dynatrace-mcp`) is currently broken (HTTP 500 errors on blob fetch). You must build the image from source before deploying.

### Building the Container Image

```bash
# Clone the upstream repository
git clone https://github.com/dynatrace-oss/dynatrace-mcp.git
cd dynatrace-mcp

# Build the container image
podman build -t quay.io/your-org/dynatrace-mcp:1.4.0 .

# Push to your registry
podman push quay.io/your-org/dynatrace-mcp:1.4.0

# Get the digest for reproducible deployments
podman inspect quay.io/your-org/dynatrace-mcp:1.4.0 | jq -r '.[0].Digest'
```

After building, update `deployment.yaml` with your image URI:
```yaml
image: quay.io/your-org/dynatrace-mcp:1.4.0@sha256:YOUR_DIGEST
```

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers || oc project mcp-servers

# 2. Create secret (Platform Token method)
oc create secret generic dynatrace-mcp-credentials \
  --from-literal=dt-platform-token=YOUR_TOKEN \
  -n mcp-servers

# 3. Update configmap.yaml with your Dynatrace environment URL
#    Edit configmap.yaml: set dt-environment to your URL

# 4. Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 5. Verify deployment
oc get pods -l app=dynatrace-mcp -n mcp-servers
oc logs -l app=dynatrace-mcp -n mcp-servers
```

## Detailed Configuration

### Authentication Methods

Choose one of the following authentication methods:

**Method 1: Platform Token (Simpler)**

```bash
oc create secret generic dynatrace-mcp-credentials \
  --from-literal=dt-platform-token=dt0c01.XXXXXXXX.YYYYYYYY \
  -n mcp-servers
```

Required token scopes:
- `app-engine:apps:run`
- `storage:buckets:read`, `storage:logs:read`, `storage:metrics:read`
- `storage:spans:read`, `storage:events:read`, `storage:entities:read`
- `automation:workflows:read`, `automation:workflows:write`
- `document:documents:read`, `document:documents:write`
- `davis-copilot:nl2dql:execute`, `davis-copilot:dql2nl:execute`
- `email:emails:send`
- `ownership:ownership-entities:read`

**Method 2: OAuth Client Credentials (Recommended for Production)**

```bash
oc create secret generic dynatrace-mcp-credentials \
  --from-literal=oauth-client-id=dt0s02.XXXXXXXX \
  --from-literal=oauth-client-secret=dt0s02.XXXXXXXX.YYYYYYYY \
  -n mcp-servers
```

### Dynatrace Environment URL

Edit `configmap.yaml` and set the `dt-environment` value:

```yaml
dt-environment: "https://abc12345.apps.dynatrace.com"
```

For Dynatrace Managed:
```yaml
dt-environment: "https://your-domain.com/e/environment-id"
```

### Query Budget

DQL queries consume Dynatrace Grail resources (billed by GB scanned). Configure the budget in `configmap.yaml`:

```yaml
dt-grail-query-budget-gb: "1000"  # Default: 1000 GB per session
```

An 80% warning threshold is enforced automatically.

### Proxy Configuration

If your OpenShift cluster requires a proxy for external HTTPS access:

```yaml
# In configmap.yaml, uncomment and configure:
https-proxy: "http://proxy.example.com:8080"
http-proxy: "http://proxy.example.com:8080"
no-proxy: "localhost,127.0.0.1,.cluster.local,.svc"
```

## Resource Configuration

The deployment uses the recommended resource tier:

| Setting | Requests | Limits |
|---------|----------|--------|
| CPU | 250m | 500m |
| Memory | 256Mi | 512Mi |

For high-traffic deployments:
```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"
```

## Health Probes

The deployment uses TCP socket probes on port 8585 since the Dynatrace MCP server does not expose dedicated HTTP health endpoints:

- **Startup probe**: 5s initial delay, 5s period, 12 failures allowed (60s total)
- **Liveness probe**: 30s initial delay, 10s period
- **Readiness probe**: 10s initial delay, 5s period

## Architecture

The deployment includes a node affinity constraint for `amd64` architecture. If deploying on a multi-arch cluster with arm64 nodes, ensure amd64 nodes are available or build an arm64-compatible image.

## Network Configuration

### Service

The server is exposed as a ClusterIP service on port 8585:

```bash
# Verify service
oc get svc dynatrace-mcp -n mcp-servers

# Test connectivity from within the cluster
oc run test-pod --image=curlimages/curl:latest --rm -it -n mcp-servers -- \
  curl -v http://dynatrace-mcp:8585/
```

### NetworkPolicy

The NetworkPolicy restricts:
- **Ingress**: Only from mcp-servers namespace, OpenShift AI namespace, and MCP Gateway namespace
- **Egress**: DNS (UDP/TCP 53) and HTTPS (TCP 443) to Dynatrace platform

Adjust namespace selectors based on your OpenShift AI installation:
```bash
# Check your OpenShift AI namespace labels
oc get namespace <openshift-ai-namespace> --show-labels
```

## Troubleshooting

### Pod not starting

```bash
# Check pod status and events
oc describe pod -l app=dynatrace-mcp -n mcp-servers

# Check logs
oc logs -l app=dynatrace-mcp -n mcp-servers

# Check previous container logs (if CrashLoopBackOff)
oc logs -l app=dynatrace-mcp -n mcp-servers --previous
```

### Common Issues

1. **ImagePullBackOff**: The Quay.io image is broken. Build from source (see above).

2. **CrashLoopBackOff - Missing DT_ENVIRONMENT**: Ensure `configmap.yaml` has the correct Dynatrace URL.

3. **Authentication errors**: Verify credentials in the secret:
   ```bash
   oc get secret dynatrace-mcp-credentials -n mcp-servers -o yaml
   ```

4. **DNS resolution failures**: Verify NetworkPolicy allows DNS egress:
   ```bash
   oc get networkpolicy dynatrace-mcp -n mcp-servers -o yaml
   ```

5. **Cannot reach Dynatrace API**: Ensure HTTPS egress (port 443) is allowed and proxy is configured if needed.

6. **Grail query budget exceeded**: Increase `dt-grail-query-budget-gb` in ConfigMap or investigate expensive queries.

## Monitoring and Logging

```bash
# Stream logs
oc logs -f -l app=dynatrace-mcp -n mcp-servers

# Check resource usage
oc adm top pod -l app=dynatrace-mcp -n mcp-servers

# Check events
oc get events -n mcp-servers --sort-by='.lastTimestamp' | grep dynatrace
```

## Scaling

The MCP server is stateless and can be scaled horizontally:

```bash
# Scale to multiple replicas
oc scale deployment dynatrace-mcp --replicas=3 -n mcp-servers
```

Note: Each replica maintains its own Grail query budget session.

## Cleanup

```bash
oc delete deployment dynatrace-mcp -n mcp-servers
oc delete service dynatrace-mcp -n mcp-servers
oc delete configmap dynatrace-mcp-config -n mcp-servers
oc delete secret dynatrace-mcp-credentials -n mcp-servers
oc delete networkpolicy dynatrace-mcp -n mcp-servers
```
