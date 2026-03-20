# PG Airman MCP

## Overview

PG Airman MCP is an open-source Model Context Protocol server designed to support AI agents throughout the complete PostgreSQL database development lifecycle—from initial coding through testing, deployment, and production tuning and maintenance.

**Provider**: EnterpriseDB
**Repository**: https://github.com/EnterpriseDB/pg-airman-mcp
**Container Image**: `docker.io/enterprisedb/pg-airman-mcp:1.0.0@sha256:7369df0b52c020bde202c739f913e4fae879c700488aece97b04fff5675d3442`
**Architectures**: linux/amd64, linux/arm64 (multi-arch)
**Transport Modes**: stdio, SSE, streamable HTTP

## Capabilities

PG Airman MCP provides comprehensive PostgreSQL database management capabilities:

### Database Health Analysis
- **Buffer cache hit rates**: Monitor database caching efficiency
- **Connection utilization**: Track active connections and connection pool health
- **Index health**: Identify bloated, unused, or missing indexes
- **Vacuum status**: Monitor table bloat and autovacuum effectiveness
- **Sequence limits**: Alert on sequences approaching maximum values
- **Replication lag**: Monitor PostgreSQL replication health
- **Constraint validation**: Ensure data integrity constraints are active

### Index Tuning
- **Industrial-strength algorithms**: Explore thousands of potential index configurations
- **Hypothetical index testing**: Simulate index impact without creating them
- **Workload analysis**: Identify resource-intensive queries automatically
- **Query-specific recommendations**: Analyze up to 10 queries for optimal indexing

### Query Optimization
- **EXPLAIN plan validation**: Understand query execution paths
- **Cost model exposure**: Access PostgreSQL query planner cost estimates
- **Hypothetical index simulation**: Test index impact on query performance

### Schema Intelligence
- **Context-aware SQL generation**: Generate SQL based on detailed schema understanding
- **Object introspection**: List schemas, objects, and detailed table metadata
- **Metadata management**: Add comments to database objects

### Safe SQL Execution
- **Configurable access control**: Unrestricted mode for development, restricted mode for production
- **Read-only mode**: Enforce read-only queries in production environments
- **Execution time constraints**: Prevent runaway queries in restricted mode

### Security
- **OAuth 2.0 authentication**: RFC 7662 token introspection
- **Bearer token validation**: Secure all MCP tools with access tokens
- **Scope-based authorization**: Control access with OAuth scopes
- **DNS rebinding protection**: Secure reverse proxy deployments

## Tools

PG Airman MCP exposes 10 MCP tools:

| Tool | Access Type | Description |
|------|-------------|-------------|
| `list_schemas` | read_only | Lists all database schemas |
| `list_objects` | read_only | Lists database objects within a schema |
| `get_object_details` | read_only | Provides detailed object information |
| `execute_sql` | read_write | Executes SQL statements (read-only in restricted mode) |
| `explain_query` | read_only | Gets query execution plan with optional hypothetical indexes |
| `get_top_queries` | read_only | Reports slowest queries from pg_stat_statements |
| `analyze_workload_indexes` | read_only | Recommends indexes based on workload analysis |
| `analyze_query_indexes` | read_only | Recommends indexes for specific queries |
| `analyze_db_health` | read_only | Performs comprehensive health checks |
| `add_comment_to_object` | read_write | Adds comments to database objects |

## Deployment to OpenShift

PG Airman MCP supports **SSE and streamable HTTP** transports, making it suitable for remote deployment to OpenShift clusters.

### Prerequisites

1. PostgreSQL database accessible from OpenShift cluster
2. Database connection credentials (stored in Secret)
3. Optional: OAuth 2.0 server for authentication
4. Optional: PostgreSQL extensions `pg_stat_statements` and `hypopg` for advanced features

### Quick Start

1. Create Secret with database credentials:
```bash
oc create secret generic pg-airman-mcp-secret \
  --from-literal=AIRMAN_MCP_DATABASE_URL="postgresql://user:password@host:5432/database"
```

2. Apply deployment manifests:
```bash
oc apply -f deployment.yaml
oc apply -f service.yaml
```

3. Access via SSE endpoint:
```
http://pg-airman-mcp-service.namespace.svc.cluster.local:8000/sse
```

### Configuration

#### Required Environment Variables

| Variable | Description | Source |
|----------|-------------|--------|
| `AIRMAN_MCP_DATABASE_URL` | PostgreSQL connection string | Secret |

#### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `AIRMAN_MCP_AUTH_ENABLED` | Enable OAuth 2.0 authentication | `false` |
| `AIRMAN_MCP_AUTH_SERVER_URL` | OAuth authorization server endpoint | - |
| `AIRMAN_MCP_AUTH_REQUIRED_SCOPES` | Required OAuth scopes | `mcp:postgres:access` |
| `AIRMAN_MCP_DNS_REBINDING_PROTECTION` | Enable DNS rebinding protection | `false` |
| `AIRMAN_MCP_ALLOWED_HOSTS` | Allowed Host header values | - |
| `AIRMAN_MCP_ALLOWED_ORIGINS` | Allowed Origin header values | - |
| `ALLOW_COMMENT_IN_RESTRICTED` | Allow COMMENT ON in restricted mode | `true` |

### Access Modes

**Unrestricted Mode** (development):
- Full read/write access
- No execution time constraints
- Use `--access-mode=unrestricted`

**Restricted Mode** (production):
- Read-only queries enforced
- Execution time constraints
- COMMENT ON allowed if `ALLOW_COMMENT_IN_RESTRICTED=true`
- Use `--access-mode=restricted` (default)

### Transport Modes

#### SSE Transport (Server-Sent Events)
```yaml
args:
  - "--transport=sse"
  - "--access-mode=restricted"
```
Client configuration: `{"type": "sse", "url": "http://service:8000/sse"}`

#### Streamable HTTP Transport
```yaml
args:
  - "--transport=streamable-http"
  - "--access-mode=restricted"
```
Client configuration: `{"url": "http://service:8000/mcp"}`

### Resource Requirements

**Minimal** (development):
- CPU: 100m
- Memory: 256Mi

**Recommended** (production):
- CPU: 250m
- Memory: 512Mi

**High** (large databases):
- CPU: 500m
- Memory: 1Gi

### Health Checks

PG Airman MCP does not expose dedicated HTTP health endpoints. Use TCP socket probes:

```yaml
livenessProbe:
  tcpSocket:
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 30

readinessProbe:
  tcpSocket:
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
```

### Security Considerations

1. **Database Credentials**: Always store in Secrets, never in ConfigMaps or environment variables directly
2. **Network Policies**: Restrict ingress to authorized clients only
3. **OAuth Authentication**: Enable for production deployments with `AIRMAN_MCP_AUTH_ENABLED=true`
4. **Access Mode**: Use restricted mode in production to enforce read-only queries
5. **DNS Rebinding Protection**: Enable for reverse proxy deployments with `AIRMAN_MCP_DNS_REBINDING_PROTECTION=true`

### Database Requirements

**Required PostgreSQL Extensions**:
- None (core functionality works without extensions)

**Optional PostgreSQL Extensions** (recommended):
- `pg_stat_statements`: Required for `get_top_queries` and workload analysis
- `hypopg`: Required for hypothetical index simulation in `explain_query`

Install extensions:
```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS hypopg;
```

## Architecture Support

This container image is **multi-arch** and supports:
- **linux/amd64** (Intel/AMD 64-bit)
- **linux/arm64** (ARM 64-bit, AWS Graviton)

No node affinity constraints are needed—OpenShift will automatically schedule the pod on compatible nodes.

## References

- [GitHub Repository](https://github.com/EnterpriseDB/pg-airman-mcp)
- [EnterpriseDB](https://www.enterprisedb.com)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## License

Apache License 2.0
