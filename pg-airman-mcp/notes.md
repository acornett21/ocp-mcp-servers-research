# Research Notes - PG Airman MCP

## Research Date

2026-03-20

## Container Image Discovery

**Image Location**: docker.io/enterprisedb/pg-airman-mcp

**Available Tags**:
- 0.4.0
- 0.5.0
- 1.0.0
- latest

**Selected Tag**: 1.0.0 (latest stable version)

**SHA256 Digest**: sha256:7369df0b52c020bde202c739f913e4fae879c700488aece97b04fff5675d3442

**Rationale**: Chose version 1.0.0 as it represents the latest stable release. This ensures production-ready functionality while avoiding potential instability of the `latest` tag.

## Architecture Support

**Multi-arch Support**: ✅ Yes

**Supported Architectures**:
- linux/amd64 (digest: sha256:ba1dea0c6f06ff0573a926af74a699b55c7cbb3959e6f79ec1f8b73c1eed88f4)
- linux/arm64 (digest: sha256:6998b3c4adfaef32703ac09313dd9071aa17dcbed9e5119ca59c9d0b94e9b786)

**Attestation Manifests**: Image includes attestation manifests for both architectures, indicating good supply chain security practices.

**OpenShift Compatibility**: Multi-arch support enables deployment to various OpenShift node types without modification.

## Transport Mode Validation

**Transport Modes Supported**:
- ✅ stdio (default, for local/desktop use)
- ✅ SSE (Server-Sent Events)
- ✅ Streamable HTTP

**Default Port**: 8000

**Deployment Suitability**: ✅ **Suitable for OpenShift deployment**

The server supports both SSE and streamable HTTP transports, making it ideal for remote deployment to OpenShift clusters as a network service.

**Transport Configuration**:
- SSE: `--transport=sse` (endpoint: `/sse`)
- HTTP: `--transport=streamable-http` (endpoint: `/mcp`)
- stdio: Default when no transport specified

## Tools Analysis

**Total Tools**: 10

**Access Type Breakdown**:
- **Read-only**: 7 tools (list_schemas, list_objects, get_object_details, explain_query, get_top_queries, analyze_workload_indexes, analyze_query_indexes, analyze_db_health)
- **Read-write**: 2 tools (execute_sql, add_comment_to_object)
- **Execute**: 1 tool (execute_sql in unrestricted mode)

**Key Features**:
1. **Database Health Monitoring**: Comprehensive health checks covering buffer cache, connections, indexes, vacuum status, sequences, and replication
2. **Index Optimization**: Industrial-strength algorithms for index recommendation based on workload or specific queries
3. **Query Analysis**: EXPLAIN plan analysis with hypothetical index simulation
4. **Schema Intelligence**: Context-aware database object introspection
5. **Safe Execution**: Configurable access modes (unrestricted vs restricted)

## Configuration Requirements

### Required Environment Variables
- `AIRMAN_MCP_DATABASE_URL`: PostgreSQL connection string (format: postgresql://user:password@host:port/database)

### Optional Environment Variables (Security)
- `AIRMAN_MCP_AUTH_ENABLED`: Enable OAuth 2.0 authentication
- `AIRMAN_MCP_AUTH_SERVER_URL`: OAuth token introspection endpoint
- `AIRMAN_MCP_AUTH_REQUIRED_SCOPES`: OAuth scopes (default: mcp:postgres:access)
- `AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_ID`: OAuth client ID
- `AIRMAN_MCP_AUTH_INTROSPECTION_CLIENT_SECRET`: OAuth client secret

### Optional Environment Variables (Deployment)
- `AIRMAN_MCP_DNS_REBINDING_PROTECTION`: Enable for reverse proxy deployments
- `AIRMAN_MCP_ALLOWED_HOSTS`: Allowed Host header values
- `AIRMAN_MCP_ALLOWED_ORIGINS`: Allowed Origin header values
- `ALLOW_COMMENT_IN_RESTRICTED`: Allow COMMENT ON in restricted mode (default: true)

## Deployment Modes

**Unrestricted Mode** (development):
- Full read/write database access
- No execution time limits
- Use `--access-mode=unrestricted`

**Restricted Mode** (production, default):
- Read-only query enforcement
- Execution time constraints
- Metadata writes allowed (COMMENT ON) if enabled
- Use `--access-mode=restricted`

## Security Considerations

1. **OAuth 2.0 Support**: RFC 7662 token introspection for authentication
2. **Scope-based Authorization**: Control access with OAuth scopes
3. **DNS Rebinding Protection**: Configurable for reverse proxy deployments
4. **Access Mode Control**: Restrict write operations in production
5. **Connection String Security**: Must store in OpenShift Secrets

## Health Checks

**No dedicated HTTP health endpoints**

Recommendation: Use TCP socket probes on port 8000 for liveness and readiness checks.

Alternative: The `analyze_db_health` tool could be used for deep health monitoring, but requires MCP client integration.

## Database Dependencies

**Required Extensions**: None (core functionality works without extensions)

**Optional Extensions** (recommended):
- `pg_stat_statements`: Required for query performance analysis and workload-based index recommendations
- `hypopg`: Required for hypothetical index simulation

**Database Permissions**:
- Unrestricted mode: Read/write access to target database
- Restricted mode: Read-only access sufficient (except for COMMENT ON if enabled)

## Open Questions

1. **Performance**: What is the memory footprint when analyzing large workloads (thousands of queries)?
2. **Index Algorithm Details**: What specific algorithm is used for index recommendation? Genetic algorithm? Cost-based search?
3. **Concurrent Connections**: How many concurrent MCP clients can connect to a single server instance?
4. **Health Endpoint**: Would EnterpriseDB consider adding a dedicated `/health` endpoint for Kubernetes-native deployments?

## Decisions Made

1. **Image Tag**: Selected 1.0.0 over `latest` for version pinning and reproducibility
2. **Default Transport**: Recommend SSE for OpenShift deployments (simpler than streamable HTTP)
3. **Access Mode**: Recommend restricted mode as default for production safety
4. **Health Probes**: Use TCP socket probes instead of HTTP due to lack of dedicated health endpoint
5. **OAuth**: Document as optional but recommended for production deployments
6. **Database Extensions**: Document as optional but strongly recommended for full feature set

## Next Steps

1. ✅ Create metadata.yaml with complete McpServer schema
2. ✅ Create README.md with deployment instructions
3. ✅ Create references.md with all links
4. ✅ Create notes.md (this file)
5. ⏳ Create OpenShift deployment manifests (deployment.yaml, service.yaml, secret-template.yaml, networkpolicy.yaml)
6. ⏳ Create DEPLOYMENT.md with detailed deployment guide
7. ⏳ Update plan.md with research findings
8. ⏳ Update mcp_servers_catalog.json with new entry
