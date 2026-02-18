# JFrog MCP Server - OpenShift Deployment Guide

## Prerequisites

1. **OpenShift cluster** with cluster-admin or namespace-admin access
2. **JFrog Platform instance** (Cloud or self-hosted) with API access
3. **JFrog Access Token** with appropriate permissions
4. **Container image**: Built from source (see "Building the Container Image" below)
5. **oc CLI** configured and authenticated to your cluster

## Important: Container Image

The Quay.io image (`quay.io/mcp-servers/jfrog-mcp-jfrog`) is currently broken (HTTP 500 errors on blob fetch). You must build the image from source before deploying.

### Building the Container Image

```bash
# Clone the upstream repository
git clone https://github.com/jfrog/mcp-jfrog.git
cd mcp-jfrog

# Build the container image
podman build -t quay.io/your-org/jfrog-mcp-jfrog:latest .

# Push to your registry
podman push quay.io/your-org/jfrog-mcp-jfrog:latest

# Get the digest for reproducible deployments
podman inspect quay.io/your-org/jfrog-mcp-jfrog:latest | jq -r '.[0].Digest'
```

After building, update `deployment.yaml` with your image URI:
```yaml
image: quay.io/your-org/jfrog-mcp-jfrog:latest@sha256:YOUR_DIGEST
```

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers || oc project mcp-servers

# 2. Create secret
oc create secret generic jfrog-mcp-jfrog-credentials \
  --from-literal=jfrog-access-token=YOUR_JFROG_ACCESS_TOKEN \
  -n mcp-servers

# 3. Update configmap.yaml with your JFrog Platform URL
#    Edit configmap.yaml: set jfrog-url to your JFrog instance URL

# 4. Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 5. Verify deployment
oc get pods -l app=jfrog-mcp-jfrog -n mcp-servers
oc logs -l app=jfrog-mcp-jfrog -n mcp-servers
```

## Detailed Configuration

### JFrog Access Token

Generate an access token with appropriate permissions:

1. Navigate to: JFrog Platform > Administration > Identity and Access > Access Tokens
2. Create a token with permissions for the operations you need:
   - Repository management (create, list, modify)
   - Build tracking (read builds)
   - Xray scanning (artifact summaries)
   - Runtime monitoring (list clusters, images)
   - Project management (create, list)

```bash
oc create secret generic jfrog-mcp-jfrog-credentials \
  --from-literal=jfrog-access-token=YOUR_TOKEN \
  -n mcp-servers
```

### JFrog Platform URL

Edit `configmap.yaml` and set the `jfrog-url` value:

For JFrog Cloud:
```yaml
jfrog-url: "https://your-instance.jfrog.io"
```

For self-hosted:
```yaml
jfrog-url: "https://your-domain.com/artifactory"
```

## SSE Transport Endpoints

The server exposes these endpoints on port 8080:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sse` | GET | SSE connection endpoint for MCP clients |
| `/messages` | POST | Client-to-server message submission |
| `/health` | GET | Health check (returns server status) |
| `/connections` | GET | Active connection monitoring |

## Health Probes

The deployment uses HTTP GET probes on the `/health` endpoint:

- **Startup probe**: 5s initial delay, 5s period, 12 failures allowed (60s total)
- **Liveness probe**: 30s initial delay, 10s period
- **Readiness probe**: 10s initial delay, 5s period

## Resource Configuration

| Setting | Requests | Limits |
|---------|----------|--------|
| CPU | 250m | 500m |
| Memory | 256Mi | 512Mi |

## Network Configuration

### Service

The server is exposed as a ClusterIP service on port 8080:

```bash
# Verify service
oc get svc jfrog-mcp-jfrog -n mcp-servers

# Test connectivity
oc run test-pod --image=curlimages/curl:latest --rm -it -n mcp-servers -- \
  curl -v http://jfrog-mcp-jfrog:8080/health
```

### NetworkPolicy

- **Ingress**: Only from mcp-servers, OpenShift AI, and MCP Gateway namespaces on port 8080
- **Egress**: DNS (UDP/TCP 53) and HTTPS (TCP 443) to JFrog Platform

## Troubleshooting

### Pod not starting

```bash
oc describe pod -l app=jfrog-mcp-jfrog -n mcp-servers
oc logs -l app=jfrog-mcp-jfrog -n mcp-servers
oc logs -l app=jfrog-mcp-jfrog -n mcp-servers --previous
```

### Common Issues

1. **ImagePullBackOff**: Quay.io image broken. Build from source.
2. **CrashLoopBackOff**: Check that JFROG_URL and JFROG_ACCESS_TOKEN are set correctly.
3. **Health probe failures**: Server may need more startup time. Increase `failureThreshold` in startupProbe.
4. **Cannot reach JFrog API**: Verify NetworkPolicy allows HTTPS egress (port 443).
5. **Permission denied on startup**: The upstream Dockerfile runs as root. OpenShift SCC restricts this. The Node.js app should work as non-root, but if issues arise, add `USER 1001` to your custom Dockerfile.

## Monitoring

```bash
# Stream logs
oc logs -f -l app=jfrog-mcp-jfrog -n mcp-servers

# Check resource usage
oc adm top pod -l app=jfrog-mcp-jfrog -n mcp-servers

# Check health endpoint
oc exec -it deploy/jfrog-mcp-jfrog -n mcp-servers -- wget -qO- http://localhost:8080/health

# Check active connections
oc exec -it deploy/jfrog-mcp-jfrog -n mcp-servers -- wget -qO- http://localhost:8080/connections
```

## Alternative: Official JFrog Hosted MCP Server

JFrog offers an official, cloud-hosted MCP server that requires no self-hosting:
- URL: `https://<JFROG_PLATFORM_URL>/mcp`
- Authentication: OAuth (no API keys needed)
- No installation or upgrade required
- Requires JFrog Cloud (SaaS) subscription

## Cleanup

```bash
oc delete deployment jfrog-mcp-jfrog -n mcp-servers
oc delete service jfrog-mcp-jfrog -n mcp-servers
oc delete configmap jfrog-mcp-jfrog-config -n mcp-servers
oc delete secret jfrog-mcp-jfrog-credentials -n mcp-servers
oc delete networkpolicy jfrog-mcp-jfrog -n mcp-servers
```
