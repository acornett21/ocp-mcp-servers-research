# Research Notes - Oracle OCI Cloud MCP Server

## Container Image Discovery

**Image Location**: quay.io/mcp-servers/oracle/oci-cloud-mcp-server
**Available Tags**: 2026-03-17
**Selected Tag**: 2026-03-17
**SHA256 Digest**: sha256:8995e6ce6bb0fc98dbe28fdbeac007ef7280345de96dd297e0311b4e252e0284
**Selection Rationale**: Date-based tag (2026-03-17) is the only available tag. This provides good build traceability.
**Discovered**: 2026-03-17

**Full Image URI**:
```
quay.io/mcp-servers/oracle/oci-cloud-mcp-server:2026-03-17@sha256:8995e6ce6bb0fc98dbe28fdbeac007ef7280345de96dd297e0311b4e252e0284
```

**Image Accessibility**: ✅ Verified - Image pulled successfully

## Architecture Support

**Supported Architectures**: linux/amd64
**Multi-arch Support**: No
**Architecture Tags**: arch:amd64

**Customer Impact**:
- ✅ Compatible with standard x86_64 OpenShift clusters
- ❌ Not compatible with ARM-based deployments (AWS Graviton, edge computing, telco)
- ❌ Not compatible with IBM Z mainframe (s390x) - impacts financial services
- ❌ Not compatible with IBM Power (ppc64le) - impacts HPC workloads

**Deployment Implications**:
- Node affinity required in deployment.yaml to ensure amd64 nodes
- Limited to x86_64 OpenShift clusters only

## Transport Mode Validation

**Tested**: 2026-03-17
**Result**: HTTP transport supported ✅
**Transport Types**: stdio (default), HTTP streaming

**Evidence**:
```
[03/17/26 18:07:41] INFO     Starting MCP server                  server.py:2582
                             'oracle.oci-cloud-mcp-server' with
                             transport 'http' on
                             http://0.0.0.0:8080/mcp
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
```

**Configuration**:
- HTTP mode enabled via environment variables:
  - `ORACLE_MCP_HOST=0.0.0.0` (or specific IP)
  - `ORACLE_MCP_PORT=8080` (or desired port)
- Default mode: stdio (when env vars not set)
- HTTP server: FastMCP 2.14.2 with Uvicorn
- Endpoint: `/mcp` (e.g., http://service:8080/mcp)

**Deployment Suitability**: ✅ Suitable for OpenShift remote deployment

**Decision**: Proceed with creating OpenShift deployment manifests

## Open Questions
- What OCI services are accessible through this server?
- What are the required environment variables?
- Could upstream add multi-arch support in future releases?

## Decisions Made

- Using date-based tag for deployment as it provides build traceability

## Deployment Manifests

**Created**: 2026-03-17
**Status**: ✅ Complete - Ready for OpenShift deployment

**Manifests Created**:
- ✅ `deployment.yaml` - Deployment with security context, node affinity (amd64), TCP health probes
- ✅ `service.yaml` - ClusterIP Service on port 8080
- ✅ `secret-template.yaml` - Credentials template for OCI config and API key
- ✅ `configmap.yaml` - Optional configuration (OCI_CONFIG_PROFILE, etc.)
- ✅ `networkpolicy.yaml` - Network isolation with DNS egress fix
- ✅ `DEPLOYMENT.md` - Comprehensive deployment guide with troubleshooting
- ✅ `README.md` - Updated with deployment quick start

**Dry-run Validation**: ✅ All manifests pass `oc apply --dry-run=client`

**Security Features**:
- Non-root user (runAsNonRoot: true)
- Seccomp profile (RuntimeDefault)
- All capabilities dropped (drop: ALL)
- Secrets for OCI credentials
- NetworkPolicy with proper DNS egress (namespaceSelector: {})
- Node affinity for amd64 architecture

**Next Steps for Full Validation**:
- [ ] Deploy to actual OpenShift cluster
- [ ] Verify pod starts and stays running
- [ ] Test OCI API connectivity
- [ ] Functional testing of MCP tools
- [ ] Document any deployment issues found

## Completed Research

- [x] Container image discovery - quay.io/mcp-servers/oracle/oci-cloud-mcp-server:2026-03-17
- [x] Architecture tracking - amd64 only
- [x] Transport validation - HTTP supported ✅
- [x] Server capabilities research - 2 tools (invoke_oci_api, list_client_operations)
- [x] Configuration requirements - OCI config, API key, optional security token
- [x] metadata.yaml creation - Complete McpServer schema
- [x] README.md creation - Full documentation
- [x] references.md creation - All links and resources
- [x] Deployment manifests - All 6 files created and validated
- [x] DEPLOYMENT.md - Complete deployment guide
