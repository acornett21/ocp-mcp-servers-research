# Postgres MCP Pro (PG Airman)

## Overview

Postgres MCP Pro (also known as PG Airman MCP) is a PostgreSQL-focused Model Context Protocol server developed by EnterpriseDB. It enables AI agents to perform database schema inspection, query execution, performance analysis, index tuning, and comprehensive health checks for PostgreSQL databases.

The server is forked from Crystal DBA's postgres-mcp project and includes industrial-strength index tuning based on the "Anytime Algorithm" from Microsoft SQL Server research.

**Provider**: EnterpriseDB
**License**: MIT
**Language**: Python 3.12+
**Base Image**: Red Hat UBI 9 (Python 3.12)

## Capabilities

### Tools (10 total)

| Tool | Access Type | Description |
|------|------------|-------------|
| `list_schemas` | read_only | Lists all database schemas available in the PostgreSQL instance |
| `list_objects` | read_only | Lists database objects (tables, views, sequences, extensions) within a specified schema |
| `get_object_details` | read_only | Provides information about a specific database object including columns, constraints, and indexes |
| `execute_sql` | read_write | Executes SQL statements (read-only in restricted mode with execution time limits) |
| `explain_query` | read_only | Gets the execution plan for a SQL query |
| `get_top_queries` | read_only | Reports the slowest SQL queries using pg_stat_statements data |
| `analyze_workload_indexes` | read_only | Analyzes database workload and recommends optimal indexes |
| `analyze_query_indexes` | read_only | Analyzes specific SQL queries (up to 10) and recommends optimal indexes |
| `analyze_db_health` | read_only | Comprehensive health checks: buffer cache, connections, constraints, indexes, sequences, vacuum |
| `add_comment_to_object` | read_write | Adds a comment to a table, view, or column |

### Transport Modes

| Transport | Port | Endpoint | Status |
|-----------|------|----------|--------|
| stdio | N/A | N/A | Default |
| SSE | 8000 | `/sse` | Supported |
| Streamable HTTP | 8000 | `/mcp` | Supported (Recommended for OpenShift) |

### Access Modes

- **Restricted** (recommended for production): Read-only queries with execution time limits. SQL parsing via pglast library rejects COMMIT/ROLLBACK statements.
- **Unrestricted** (development only): Full read/write capabilities.

## Deployment

This server supports HTTP and SSE transports, making it suitable for OpenShift deployment.

### Container Image

```
quay.io/mcp-servers/edb-postgres-mcp:10-03-2025@sha256:91f44f82f68b0329bc10ae17182db8536292748760b80c9d8a20b4c64a6b010c
```

- **Architecture**: linux/amd64 only
- **Base Image**: registry.access.redhat.com/ubi9/python-312

### Prerequisites

- PostgreSQL 15-18 database instance
- Required PostgreSQL extensions:
  - `pg_stat_statements` - for query performance analysis
  - `hypopg` - for hypothetical index simulation

### Quick Start (Docker)

```bash
docker run -p 8000:8000 \
  -e DATABASE_URI=postgresql://user:pass@host:5432/dbname \
  quay.io/mcp-servers/edb-postgres-mcp:10-03-2025@sha256:91f44f82f68b0329bc10ae17182db8536292748760b80c9d8a20b4c64a6b010c \
  --transport=streamable-http --access-mode=restricted
```

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for complete OpenShift deployment instructions.

**Summary of manifests**:
- `deployment.yaml` - Deployment with streamable-http transport on port 8000
- `service.yaml` - ClusterIP Service exposing port 8000
- `secret-template.yaml` - Template for DATABASE_URI secret
- `configmap.yaml` - Optional configuration settings
- `networkpolicy.yaml` - Network isolation policy

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `DATABASE_URI` | Secret | PostgreSQL connection string (e.g., `postgresql://user:pass@host:5432/dbname`) |

### Optional Environment Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `ALLOW_COMMENT_IN_RESTRICTED` | Config | `true` | Controls whether COMMENT ON statements are allowed in restricted mode |
| `OPENAI_API_KEY` | Secret | N/A | Required only for experimental LLM-based index tuning features |

### Command-Line Arguments

| Argument | Values | Description |
|----------|--------|-------------|
| `--transport` | `stdio`, `sse`, `streamable-http` | Transport protocol mode |
| `--access-mode` | `restricted`, `unrestricted` | Database access mode |

## Security

- **Credential Management**: DATABASE_URI contains credentials and must be stored in a Kubernetes Secret
- **Access Control**: Use `--access-mode=restricted` in production to enforce read-only query execution
- **SQL Injection Protection**: SQL parsing via pglast library validates queries in restricted mode
- **Network Isolation**: NetworkPolicy restricts traffic to authorized clients only
- **Base Image**: Built on Red Hat UBI 9 for enterprise compliance

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes |
| linux/arm64 | No |
| linux/s390x | No |
| linux/ppc64le | No |

Multi-arch manifest: Not available. Node affinity should be used in deployment to ensure scheduling on amd64 nodes.

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
