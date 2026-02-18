# YugabyteDB MCP Server - OpenShift Deployment Guide

## Prerequisites

1. **OpenShift cluster** with cluster-admin or namespace-admin access
2. **YugabyteDB database** accessible from the cluster (local or managed)
3. **YugabyteDB credentials**: Database user with read access
4. **Container image**: From Quay.io or built from source
5. **oc CLI** configured and authenticated to your cluster

## Container Image

The Quay.io image (`quay.io/mcp-servers/yugabytedb-mcp-server`) was experiencing 504 Gateway Timeout errors during initial research. If the image is unavailable, build from source:

### Building from Source

```bash
# Clone the upstream repository
git clone https://github.com/yugabyte/yugabytedb-mcp-server.git
cd yugabytedb-mcp-server

# Build the container image
podman build -t quay.io/your-org/yugabytedb-mcp-server:latest .

# Push to your registry
podman push quay.io/your-org/yugabytedb-mcp-server:latest

# Get the digest
podman inspect quay.io/your-org/yugabytedb-mcp-server:latest | jq -r '.[0].Digest'
```

Update `deployment.yaml` with your image URI:
```yaml
image: quay.io/your-org/yugabytedb-mcp-server:latest@sha256:YOUR_DIGEST
```

## Quick Start

```bash
# 1. Create namespace
oc new-project mcp-servers || oc project mcp-servers

# 2. Create secret with YugabyteDB connection string
oc create secret generic yugabytedb-mcp-server-credentials \
  --from-literal=yugabytedb-url="dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=YOUR_PASSWORD" \
  -n mcp-servers

# 3. Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# 4. Verify deployment
oc get pods -l app=yugabytedb-mcp-server -n mcp-servers
oc logs -l app=yugabytedb-mcp-server -n mcp-servers
```

## Configuration

### YugabyteDB Connection String

The connection string uses libpq format. YugabyteDB uses port **5433** by default (not 5432):

```
dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=your_password
```

For load balancing:
```
dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=your_password load_balance=true
```

For TLS connections:
```
dbname=yugabyte host=db.example.com port=5433 user=yugabyte password=your_password sslmode=verify-full
```

### Transport Modes

The deployment uses **stateless HTTP mode** by default (recommended for Kubernetes):

- `YB_MCP_TRANSPORT=http` -- Enables HTTP transport on port 8000
- `YB_MCP_STATELESS_HTTP=true` -- Eliminates session state management

The MCP endpoint is available at `/mcp`.

### TLS Certificate Configuration

For YugabyteDB Aeon (managed service) with TLS:

**Option 1: AWS Secrets Manager**
```bash
oc create secret generic yugabytedb-mcp-server-credentials \
  --from-literal=yugabytedb-url="..." \
  --from-literal=yb-aws-ssl-root-cert-secret-arn="arn:aws:secretsmanager:..." \
  -n mcp-servers
```

**Option 2: Certificate file mounted as volume**
Mount the TLS root certificate and set `YB_SSL_ROOT_CERT_PATH` in the ConfigMap.

## Resource Configuration

| Setting | Requests | Limits |
|---------|----------|--------|
| CPU | 250m | 500m |
| Memory | 256Mi | 512Mi |

## Health Probes

TCP socket probes on port 8000 (no dedicated health endpoint documented):

- **Startup probe**: 5s initial delay, 5s period, 12 failures allowed (60s total)
- **Liveness probe**: 30s initial delay, 10s period
- **Readiness probe**: 10s initial delay, 5s period

## Network Configuration

### Service

ClusterIP service on port 8000:

```bash
# Verify service
oc get svc yugabytedb-mcp-server -n mcp-servers

# Test connectivity
oc run test-pod --image=curlimages/curl:latest --rm -it -n mcp-servers -- \
  curl -v http://yugabytedb-mcp-server:8000/mcp
```

### NetworkPolicy

- **Ingress**: Only from mcp-servers, OpenShift AI, and MCP Gateway namespaces on port 8000
- **Egress**: DNS (UDP/TCP 53), YugabyteDB YSQL (TCP 5433), HTTPS (TCP 443)

## Troubleshooting

### Pod not starting

```bash
oc describe pod -l app=yugabytedb-mcp-server -n mcp-servers
oc logs -l app=yugabytedb-mcp-server -n mcp-servers
oc logs -l app=yugabytedb-mcp-server -n mcp-servers --previous
```

### Common Issues

1. **ImagePullBackOff**: Quay image may be unavailable. Build from source.
2. **CrashLoopBackOff - Connection refused**: Verify YugabyteDB is accessible from the cluster. Check NetworkPolicy egress allows port 5433.
3. **Authentication failed**: Verify credentials in the secret match your YugabyteDB user.
4. **Permission denied on startup**: Upstream Dockerfile runs as root. OpenShift SCC restricts this. If the Python app cannot run as non-root, add `USER 1001` to your custom Dockerfile.
5. **TLS handshake failure**: Configure TLS root certificate via environment variables or volume mount.

## Monitoring

```bash
# Stream logs
oc logs -f -l app=yugabytedb-mcp-server -n mcp-servers

# Check resource usage
oc adm top pod -l app=yugabytedb-mcp-server -n mcp-servers
```

## Cleanup

```bash
oc delete deployment yugabytedb-mcp-server -n mcp-servers
oc delete service yugabytedb-mcp-server -n mcp-servers
oc delete configmap yugabytedb-mcp-server-config -n mcp-servers
oc delete secret yugabytedb-mcp-server-credentials -n mcp-servers
oc delete networkpolicy yugabytedb-mcp-server -n mcp-servers
```
