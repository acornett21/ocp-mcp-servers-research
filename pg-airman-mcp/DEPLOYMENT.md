# PG Airman MCP - OpenShift Deployment Guide

## Overview

This guide provides detailed instructions for deploying PG Airman MCP to OpenShift clusters. PG Airman MCP supports SSE and streamable HTTP transports, making it suitable for remote deployment as a network service.

## Prerequisites

### Cluster Requirements
- OpenShift 4.12 or later
- Cluster admin or namespace admin permissions
- Multi-arch node support (amd64 or arm64)

### Database Requirements
- PostgreSQL 12 or later (accessible from OpenShift cluster)
- Network connectivity from OpenShift pods to PostgreSQL
- Database user with appropriate permissions:
  - **Unrestricted mode**: Read/write access
  - **Restricted mode**: Read-only access (recommended for production)

### Optional Database Extensions
While not required, these extensions enable advanced features:
- `pg_stat_statements`: Query performance analysis and workload-based index recommendations
- `hypopg`: Hypothetical index simulation

Install extensions:
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS hypopg;
```

### External Dependencies
- PostgreSQL database server (external to OpenShift)
- Optional: OAuth 2.0 authorization server for authentication

## Deployment Steps

### Step 1: Create Namespace

```bash
oc new-project pg-airman-mcp
```

Or use an existing namespace:
```bash
oc project your-namespace
```

### Step 2: Create Secret with Database Credentials

**Option A: Using kubectl/oc CLI**
```bash
oc create secret generic pg-airman-mcp-secret \
  --from-literal=AIRMAN_MCP_DATABASE_URL="postgresql://username:password@hostname:5432/database"
```

**Option B: Using secret-template.yaml**
1. Copy the template:
   ```bash
   cp secret-template.yaml secret.yaml
   ```

2. Edit `secret.yaml` and replace placeholders:
   ```yaml
   stringData:
     AIRMAN_MCP_DATABASE_URL: "postgresql://myuser:mypassword@postgres.example.com:5432/mydb"
   ```

3. Apply the secret:
   ```bash
   oc apply -f secret.yaml
   ```

4. **IMPORTANT**: Do not commit `secret.yaml` to version control. Add to `.gitignore`:
   ```bash
   echo "secret.yaml" >> .gitignore
   ```

**Connection String Format**:
```
postgresql://username:password@hostname:port/database
```

Example:
```
postgresql://airman:SecurePass123@postgres.prod.example.com:5432/analytics
```

### Step 3: Create ConfigMap (Optional)

The ConfigMap contains non-sensitive configuration. Customize as needed:

```bash
oc apply -f configmap.yaml
```

Key settings:
- `ALLOW_COMMENT_IN_RESTRICTED`: Allow metadata writes in restricted mode (default: "true")
- `AIRMAN_MCP_AUTH_ENABLED`: Enable OAuth 2.0 authentication (default: "false")
- `AIRMAN_MCP_DNS_REBINDING_PROTECTION`: Enable for reverse proxy deployments (default: "false")

### Step 4: Deploy the Application

```bash
oc apply -f deployment.yaml
```

This creates a Deployment with:
- **Image**: `docker.io/enterprisedb/pg-airman-mcp:1.0.0@sha256:7369df0b52c020bde202c739f913e4fae879c700488aece97b04fff5675d3442`
- **Transport**: SSE (Server-Sent Events)
- **Access Mode**: Restricted (read-only, production-safe)
- **Resources**: 250m CPU, 512Mi memory (request), 500m CPU, 1Gi memory (limit)
- **Health Checks**: TCP socket probes on port 8000

### Step 5: Create Service

```bash
oc apply -f service.yaml
```

This creates a ClusterIP service exposing port 8000 with session affinity enabled (3-hour timeout).

### Step 6: Apply Network Policy (Optional but Recommended)

```bash
oc apply -f networkpolicy.yaml
```

**IMPORTANT**: Review and customize the NetworkPolicy to match your environment:
- Ingress: Currently allows all pods in the same namespace
- Egress: Allows PostgreSQL (port 5432), DNS (port 5353), and optionally OAuth (port 443)

### Step 7: Verify Deployment

Check pod status:
```bash
oc get pods -l app=pg-airman-mcp
```

Expected output:
```
NAME                              READY   STATUS    RESTARTS   AGE
pg-airman-mcp-xxxxx-yyyyy        1/1     Running   0          1m
```

View logs:
```bash
oc logs -l app=pg-airman-mcp --tail=50
```

Check service:
```bash
oc get svc pg-airman-mcp
```

Expected output:
```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
pg-airman-mcp   ClusterIP   10.x.x.x        <none>        8000/TCP   1m
```

### Step 8: Test Connectivity

Port-forward to test locally:
```bash
oc port-forward svc/pg-airman-mcp 8000:8000
```

Test SSE endpoint:
```bash
curl http://localhost:8000/sse
```

## Configuration

### Access Modes

PG Airman MCP supports two access modes configured via command-line arguments in `deployment.yaml`:

**Restricted Mode** (default, recommended for production):
```yaml
args:
  - "--transport=sse"
  - "--access-mode=restricted"
```
- Read-only queries enforced
- Execution time constraints
- Metadata writes (COMMENT ON) allowed if `ALLOW_COMMENT_IN_RESTRICTED=true`

**Unrestricted Mode** (development only):
```yaml
args:
  - "--transport=sse"
  - "--access-mode=unrestricted"
```
- Full read/write database access
- No execution time limits
- **WARNING**: Use only in development environments

### Transport Modes

**SSE (Server-Sent Events)** - Recommended:
```yaml
args:
  - "--transport=sse"
```
Client configuration:
```json
{"type": "sse", "url": "http://pg-airman-mcp:8000/sse"}
```

**Streamable HTTP**:
```yaml
args:
  - "--transport=streamable-http"
```
Client configuration:
```json
{"url": "http://pg-airman-mcp:8000/mcp"}
```

### OAuth 2.0 Authentication (Optional)

To enable OAuth authentication:

1. Update ConfigMap:
```yaml
data:
  AIRMAN_MCP_AUTH_ENABLED: "true"
  AIRMAN_MCP_AUTH_SERVER_URL: "https://oauth.example.com/introspect"
  AIRMAN_MCP_AUTH_REQUIRED_SCOPES: "mcp:postgres:access"
  AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_ID: "your-client-id"
```

2. Add client secret to Secret:
```yaml
stringData:
  AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_SECRET: "your-client-secret"
```

3. Update Deployment to reference the secret:
```yaml
env:
- name: AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_SECRET
  valueFrom:
    secretKeyRef:
      name: pg-airman-mcp-secret
      key: AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_SECRET
```

### DNS Rebinding Protection

For deployments behind reverse proxies or load balancers:

```yaml
data:
  AIRMAN_MCP_DNS_REBINDING_PROTECTION: "true"
  AIRMAN_MCP_ALLOWED_HOSTS: "pg-airman-mcp,pg-airman-mcp.namespace.svc.cluster.local"
  AIRMAN_MCP_ALLOWED_ORIGINS: "https://app.example.com"
```

## Scaling

### Horizontal Scaling

PG Airman MCP can be scaled horizontally for high availability:

```bash
oc scale deployment pg-airman-mcp --replicas=3
```

**Considerations**:
- Session affinity is enabled (3-hour timeout) to maintain client connections
- Each replica maintains independent connections to PostgreSQL
- No shared state between replicas

### Vertical Scaling

Adjust resource requests/limits in `deployment.yaml`:

**Minimal** (development):
```yaml
resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 250m
    memory: 512Mi
```

**Recommended** (production):
```yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 500m
    memory: 1Gi
```

**High** (large databases):
```yaml
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 1000m
    memory: 2Gi
```

## Monitoring

### Health Checks

PG Airman MCP does not expose dedicated HTTP health endpoints. The deployment uses TCP socket probes:

**Liveness Probe**: Checks if port 8000 is accepting connections
- Initial delay: 10 seconds
- Period: 30 seconds
- Failure threshold: 3

**Readiness Probe**: Checks if port 8000 is ready to accept traffic
- Initial delay: 5 seconds
- Period: 10 seconds
- Failure threshold: 3

### Logging

View real-time logs:
```bash
oc logs -f deployment/pg-airman-mcp
```

View logs from all replicas:
```bash
oc logs -l app=pg-airman-mcp --tail=100
```

### Metrics

PG Airman MCP does not currently expose Prometheus metrics. Consider using:
- OpenShift monitoring for pod-level metrics (CPU, memory, network)
- PostgreSQL monitoring for database-level metrics
- Custom application metrics via MCP client integration

## Troubleshooting

### Pod Not Starting

Check pod events:
```bash
oc describe pod -l app=pg-airman-mcp
```

Common issues:
- **ImagePullBackOff**: Check image name and network connectivity to Docker Hub
- **CrashLoopBackOff**: Check logs for database connection errors
- **Secret not found**: Ensure `pg-airman-mcp-secret` exists in the same namespace

### Database Connection Errors

Check database connectivity from pod:
```bash
oc exec -it deployment/pg-airman-mcp -- /bin/sh
# Inside pod:
# Test DNS resolution
nslookup postgres.example.com
# Test TCP connectivity
nc -zv postgres.example.com 5432
```

Verify Secret:
```bash
oc get secret pg-airman-mcp-secret -o jsonpath='{.data.AIRMAN_MCP_DATABASE_URL}' | base64 -d
```

Common issues:
- **Network policy blocking egress**: Review NetworkPolicy egress rules
- **Incorrect credentials**: Verify username/password in connection string
- **Firewall blocking connections**: Ensure PostgreSQL allows connections from OpenShift pod network
- **SSL/TLS required**: Add `?sslmode=require` to connection string

### SSE Connection Issues

Test SSE endpoint:
```bash
oc port-forward svc/pg-airman-mcp 8000:8000
curl -N http://localhost:8000/sse
```

Check for:
- **DNS rebinding protection**: Ensure `AIRMAN_MCP_ALLOWED_HOSTS` includes the service hostname
- **OAuth authentication**: Verify bearer token if authentication is enabled
- **Network policies**: Ensure ingress allows traffic from MCP clients

### Performance Issues

If index recommendation or workload analysis is slow:

1. **Check PostgreSQL extensions**:
   ```sql
   SELECT * FROM pg_extension WHERE extname IN ('pg_stat_statements', 'hypopg');
   ```

2. **Increase resources**:
   ```bash
   oc set resources deployment pg-airman-mcp \
     --requests=cpu=500m,memory=1Gi \
     --limits=cpu=1000m,memory=2Gi
   ```

3. **Check database load**:
   - Large `pg_stat_statements` table can slow workload analysis
   - Complex queries or large result sets increase processing time

## Security Best Practices

1. **Secrets Management**:
   - Never commit secrets to version control
   - Use OpenShift Secrets for all credentials
   - Consider using external secrets operators (e.g., External Secrets Operator)

2. **Network Policies**:
   - Restrict ingress to authorized MCP clients only
   - Limit egress to PostgreSQL and required external services
   - Review and customize the default NetworkPolicy

3. **Access Control**:
   - Use restricted mode in production
   - Enable OAuth authentication for multi-tenant environments
   - Audit database permissions for the service account

4. **Database Credentials**:
   - Use dedicated database user for PG Airman MCP
   - Grant minimal required permissions (read-only in restricted mode)
   - Rotate credentials regularly

5. **Container Security**:
   - Image includes SHA256 digest for reproducibility
   - Pod runs as non-root user
   - Security context drops all capabilities
   - seccomp profile enabled

## Upgrading

### Upgrade to New Version

1. Update image tag in `deployment.yaml`:
   ```yaml
   image: docker.io/enterprisedb/pg-airman-mcp:1.1.0@sha256:NEW_DIGEST
   ```

2. Apply the updated deployment:
   ```bash
   oc apply -f deployment.yaml
   ```

3. Monitor rollout:
   ```bash
   oc rollout status deployment/pg-airman-mcp
   ```

### Rollback

If issues occur after upgrade:
```bash
oc rollout undo deployment/pg-airman-mcp
```

View rollout history:
```bash
oc rollout history deployment/pg-airman-mcp
```

## Uninstalling

Remove all resources:
```bash
oc delete -f networkpolicy.yaml
oc delete -f service.yaml
oc delete -f deployment.yaml
oc delete -f configmap.yaml
oc delete secret pg-airman-mcp-secret
```

Or delete by label:
```bash
oc delete all,secret,configmap,networkpolicy -l app=pg-airman-mcp
```

## Advanced Configuration

### Custom Database Extensions

If your PostgreSQL database requires custom extensions:

1. Ensure extensions are installed on the database server
2. Grant necessary permissions to the PG Airman MCP database user
3. No additional configuration needed in OpenShift

### Multiple Database Support

To connect to multiple PostgreSQL databases, deploy separate instances:

```bash
# Database 1
oc create secret generic pg-airman-mcp-db1-secret \
  --from-literal=AIRMAN_MCP_DATABASE_URL="postgresql://user1:pass1@db1:5432/db1"

# Database 2
oc create secret generic pg-airman-mcp-db2-secret \
  --from-literal=AIRMAN_MCP_DATABASE_URL="postgresql://user2:pass2@db2:5432/db2"

# Deploy separate instances with different names and secrets
```

### Ingress/Route Configuration

To expose PG Airman MCP externally (not recommended for production):

```bash
oc create route edge pg-airman-mcp \
  --service=pg-airman-mcp \
  --port=8000 \
  --insecure-policy=Redirect
```

Get route URL:
```bash
oc get route pg-airman-mcp -o jsonpath='{.spec.host}'
```

**Security Warning**: Exposing MCP servers externally requires:
- OAuth authentication enabled
- Strong network security policies
- TLS/SSL encryption
- Regular security audits

## References

- [PG Airman MCP Repository](https://github.com/EnterpriseDB/pg-airman-mcp)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
