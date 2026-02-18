# Research Notes - Alibaba Cloud OPS MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete
**Researcher**: Chris Hambridge

---

## Overview

The Alibaba Cloud OPS MCP Server provides comprehensive integration with Alibaba Cloud APIs, enabling AI assistants to manage cloud infrastructure resources. The server supports a wide range of cloud services including compute (ECS), networking (VPC), databases (RDS), object storage (OSS), and monitoring.

---

## Key Findings

### Container Image Analysis

✅ **Container Available**: Yes, published to quay.io
✅ **Red Hat UBI Base**: Built on Red Hat Universal Base Image 8 with Python 3.12
✅ **Non-Root User**: Runs as user 'app' (security best practice)
✅ **Multi-Port Support**: Exposes ports 8000 and 8080

**Image Details:**
- Tag: `09-30-2025`
- SHA: `sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44`
- Created: 2025-09-30T22:35:54Z
- Architecture: linux/amd64
- Working Directory: /app
- Entrypoint: `python -m alibaba_cloud_ops_mcp_server`

### Tool Categories

**Total Tools**: 38 tools across multiple categories

1. **ECS Management (14 tools)**:
   - Instance lifecycle: Start, Stop, Reboot, Run, Delete
   - Instance operations: RunCommand, ResetPassword, ReplaceSystemDisk
   - Query operations: DescribeInstances, DescribeImages, DescribeSecurityGroups
   - Resource discovery: DescribeRegions, DescribeZones, DescribeAvailableResource

2. **VPC Management (2 tools)**:
   - DescribeVpcs, DescribeVSwitches

3. **RDS Management (4 tools)**:
   - Database operations: StartDBInstances, StopDBInstances, RestartDBInstances
   - Query: DescribeDBInstances

4. **OSS Management (4 tools)**:
   - Bucket operations: ListBuckets, PutBucket, DeleteBucket
   - Object operations: ListObjects

5. **Cloud Monitor (9 tools)**:
   - CPU metrics: GetCpuUsageData, GetCpuLoadavgData, GetCpuloadavg5mData, GetCpuloadavg15mData
   - Memory metrics: GetMemUsedData, GetMemUsageData
   - Disk metrics: GetDiskUsageData, GetDiskTotalData, GetDiskUsedData

6. **Application Deployment (3 tools)**:
   - OOS_CodeDeploy, OOS_GetDeployStatus, OOS_GetLastDeploymentInfo

7. **Local Operations (3 tools)**:
   - LOCAL_ListDirectory, LOCAL_RunShellScript, LOCAL_AnalyzeDeployStack

### Security Considerations

⚠️ **Write Operations**: Server includes tools with read_write and execute access types
⚠️ **Local Execution**: Includes LOCAL_RunShellScript which executes arbitrary shell commands
⚠️ **Credential Requirements**: Requires Alibaba Cloud Access Key ID and Secret

**Security Indicators**:
- `verifiedSource`: true (official Alibaba Cloud repository)
- `secureEndpoint`: false (requires TLS configuration for production)
- `sast`: false (no evidence of static analysis in CI/CD)
- `readOnlyTools`: false (includes write and execute operations)

### Authentication Requirements

**Required Secrets**:
1. `ALIBABA_CLOUD_ACCESS_KEY_ID`: Alibaba Cloud Access Key ID
2. `ALIBABA_CLOUD_ACCESS_KEY_SECRET`: Alibaba Cloud Access Key Secret

**Recommended Approach for OpenShift**:
- Store credentials in OpenShift Secrets
- Mount secrets as environment variables
- Use Alibaba Cloud RAM for least-privilege access control
- Implement secret rotation policies

### Deployment Modes

1. **stdio Transport** (via uvx):
   - Local execution using `uvx alibaba-cloud-ops-mcp-server@latest`
   - Suitable for desktop MCP clients (Cursor, Cline, etc.)
   - Requires `uv` package manager installation

2. **HTTP Transport** (containerized):
   - Container exposes ports 8000 and 8080
   - Suitable for remote MCP clients
   - OpenShift Service can expose via ClusterIP or Route

### Resource Requirements

Based on Python runtime and Alibaba Cloud SDK overhead:

- **Minimal**: 100m CPU, 128Mi memory (startup/idle)
- **Recommended**: 250m CPU, 256Mi memory (typical workload)
- **High**: 500m CPU, 512Mi memory (heavy API usage)

**Note**: Resource usage will scale with:
- Frequency of API calls
- Number of concurrent operations
- Size of API responses (e.g., large instance lists)

---

## Questions and Concerns

### Container Image Registry Issue (RESOLVED)

❌ **Initial Issue**: Container image not available at `quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:latest`
✅ **Resolution**: Image uses date-based tag `09-30-2025` instead of `latest`
📝 **Action**: Document use of SHA digest for reproducible deployments

### Health Check Endpoints

❓ **Question**: Does the server expose health check endpoints (liveness/readiness)?
📝 **Finding**: No documented health endpoints in README or image labels
⚠️ **Impact**: OpenShift deployment will need custom health checks or TCP socket checks on port 8080

**Recommendation**:
- Use TCP socket probe on port 8080 for liveness
- Use HTTP GET probe on port 8080 with startup delay for readiness
- Consider contributing health endpoint to upstream project

### Local Operations Tools

⚠️ **Concern**: Tools like `LOCAL_RunShellScript` and `LOCAL_ListDirectory` operate on the container's local filesystem
❓ **Question**: What is the intended use case for local operations in a containerized deployment?

**Possible Use Cases**:
- Analyzing deployment artifacts within the container
- Running post-deployment validation scripts
- Temporary file operations for cloud API interactions

**Security Implications**:
- Container should run as non-root (✅ already configured)
- Filesystem should be mostly read-only except for /tmp
- Consider security context constraints (SCC) in OpenShift
- May require elevated SCC for LOCAL_RunShellScript

### Transport Type Documentation

❓ **Question**: What transport types are officially supported?
📝 **Finding**: README shows stdio via uvx; container exposes HTTP ports
📝 **Assumption**: Both stdio and HTTP transports are supported

**Follow-up**:
- Test both transport modes
- Document HTTP transport protocol (SSE vs plain HTTP)
- Verify MCP protocol compliance for HTTP mode

---

## Testing Strategy

### Phase 1: Local Container Testing

1. ✅ Pull and inspect container image
2. ⏭️ Run container with minimal configuration
3. ⏭️ Test with mock/invalid credentials (verify error handling)
4. ⏭️ Test with valid credentials (read-only operations only)
5. ⏭️ Verify exposed ports are accessible
6. ⏭️ Test tool enumeration via MCP protocol

### Phase 2: OpenShift Deployment Testing

1. ⏭️ Create Secret with Alibaba Cloud credentials (test account)
2. ⏭️ Create Deployment manifest with resource limits
3. ⏭️ Create Service for internal access
4. ⏭️ Deploy to OpenShift cluster
5. ⏭️ Verify pod starts and remains healthy
6. ⏭️ Test MCP client connection via Service endpoint
7. ⏭️ Execute safe read-only operations (DescribeRegions, ListBuckets)
8. ⏭️ Monitor resource consumption
9. ⏭️ Test security context restrictions

### Phase 3: Integration Testing

1. ⏭️ Connect MCP client (e.g., OpenShift AI agent)
2. ⏭️ Test end-to-end workflow (query resources, analyze, report)
3. ⏭️ Verify credential security (no leakage in logs)
4. ⏭️ Test concurrent requests
5. ⏭️ Validate error handling for API failures

---

## Recommendations for OpenShift Deployment

### Security Hardening

1. **Use OpenShift Secrets for credentials**:
   ```yaml
   env:
     - name: ALIBABA_CLOUD_ACCESS_KEY_ID
       valueFrom:
         secretKeyRef:
           name: alibaba-cloud-credentials
           key: access-key-id
     - name: ALIBABA_CLOUD_ACCESS_KEY_SECRET
       valueFrom:
         secretKeyRef:
           name: alibaba-cloud-credentials
           key: access-key-secret
   ```

2. **Apply restricted Security Context**:
   ```yaml
   securityContext:
     runAsNonRoot: true
     runAsUser: 1000
     allowPrivilegeEscalation: false
     capabilities:
       drop: ["ALL"]
     seccompProfile:
       type: RuntimeDefault
   ```

3. **Use read-only root filesystem** (except /tmp):
   ```yaml
   securityContext:
     readOnlyRootFilesystem: true
   volumeMounts:
     - name: tmp
       mountPath: /tmp
   volumes:
     - name: tmp
       emptyDir: {}
   ```

### Resource Management

1. **Set resource requests and limits**:
   ```yaml
   resources:
     requests:
       cpu: 250m
       memory: 256Mi
     limits:
       cpu: 500m
       memory: 512Mi
   ```

2. **Configure health probes**:
   ```yaml
   livenessProbe:
     tcpSocket:
       port: 8080
     initialDelaySeconds: 30
     periodSeconds: 10
   readinessProbe:
     tcpSocket:
       port: 8080
     initialDelaySeconds: 10
     periodSeconds: 5
   ```

### Network Configuration

1. **Use ClusterIP Service for internal access**
2. **Create Route/Ingress only if external access required**
3. **Consider TLS termination at Route level**
4. **Implement NetworkPolicies to restrict access**

---

## Known Issues and Limitations

1. **No latest tag**: Image uses date-based tagging (09-30-2025)
   - **Impact**: Need to track specific tags for updates
   - **Mitigation**: Use SHA digest for reproducible deployments

2. **No health endpoints**: Server doesn't expose /health or /ready endpoints
   - **Impact**: Must use TCP socket probes
   - **Mitigation**: Document TCP probe configuration

3. **Platform architecture**: Image built for linux/amd64 only
   - **Impact**: Warning on ARM-based systems
   - **Mitigation**: Use amd64 OpenShift nodes or request multi-arch image

4. **Local operations tools**: Unclear use case for containerized deployment
   - **Impact**: Security considerations for LOCAL_RunShellScript
   - **Mitigation**: Document intended use, apply strict SCC

---

## OpenShift Deployment Test Results (2026-02-18)

### ❌ CRITICAL FINDING: Transport Mode Incompatibility

**Issue**: The Alibaba Cloud OPS MCP Server **only supports stdio transport**, NOT HTTP or SSE transport.

**Evidence**:
```
[02/18/26 17:50:38] INFO     Starting MCP server                  server.py:1159
                             'alibaba-cloud-ops-mcp-server' with
                             transport 'stdio'
```

**Impact**:
- ❌ **Cannot be deployed as a remote network service** in OpenShift
- ❌ Ports 8080/8000 are exposed by base image but **not used by MCP server**
- ❌ No HTTP server listening - TCP probes fail
- ❌ Container crashes in stdio mode (expects command-line input, not network requests)

**Root Cause**:
- Server designed for local execution via `uvx` command
- Intended for desktop IDE integrations (Cursor, Cline, etc.)
- No documented HTTP/SSE transport mode configuration options

**Deployment Test Timeline**:
1. ✅ Created namespace `mcp-servers`
2. ✅ Created Secret with placeholder credentials
3. ✅ Applied ConfigMap
4. ✅ Applied Deployment manifest
5. ✅ Applied Service manifest
6. ✅ Applied NetworkPolicy manifest
7. ❌ Pod started but crashed in CrashLoopBackOff
8. 🔍 Investigation revealed stdio-only transport mode

**NetworkPolicy Security Finding**:
- ⚠️ Initial NetworkPolicy blocked DNS resolution (namespace selector mismatch)
- ✅ Fixed by allowing DNS to any namespace: `namespaceSelector: {}`
- ❌ **However**, NetworkPolicy became irrelevant because server doesn't listen on network ports
- **Security Implication**: Cannot apply network isolation policies to stdio-mode servers

**Conclusion**:
This MCP server is **NOT suitable for OpenShift deployment as a remote service**. It requires:
- Either: Local execution on developer workstations via uvx
- Or: Upstream contribution to add HTTP/SSE transport support

**Recommendation**: Mark as "Local-Only / stdio transport" and defer OpenShift deployment until HTTP/SSE support is added upstream or alternative image is found.

---

## Known Issues and Limitations (Updated)

1. **No latest tag**: Image uses date-based tagging (09-30-2025)
   - **Impact**: Need to track specific tags for updates
   - **Mitigation**: Use SHA digest for reproducible deployments

2. **No health endpoints**: Server doesn't expose /health or /ready endpoints
   - **Impact**: Must use TCP socket probes
   - **Mitigation**: Document TCP probe configuration
   - **Update**: Irrelevant for stdio-only transport

3. **Platform architecture**: Image built for linux/amd64 only
   - **Impact**: Warning on ARM-based systems
   - **Mitigation**: Use amd64 OpenShift nodes or request multi-arch image

4. **Local operations tools**: Unclear use case for containerized deployment
   - **Impact**: Security considerations for LOCAL_RunShellScript
   - **Mitigation**: Document intended use, apply strict SCC

5. **❌ stdio-only transport** (NEW - DEPLOYMENT BLOCKER):
   - **Impact**: Cannot deploy as remote network service in OpenShift
   - **Mitigation**: Use local execution via uvx OR request HTTP/SSE support from upstream
   - **Workaround**: None available for remote deployment

---

## Next Steps

1. ✅ Complete metadata.yaml documentation
2. ✅ Create README.md with deployment instructions
3. ✅ Create deployment.yaml manifest
4. ✅ Create service.yaml manifest
5. ✅ Create secret-template.yaml for credentials
6. ❌ ~~Begin local container testing phase~~ - Not applicable (stdio only)
7. ✅ Deploy to OpenShift test cluster - **FAILED: stdio transport incompatibility**
8. ❌ ~~Validate functionality with test Alibaba Cloud account~~ - Cannot test without network transport
9. ⏭️ **NEW**: Update README to document stdio-only limitation
10. ⏭️ **NEW**: Update plan.md to reflect deployment blocker
11. ⏭️ **NEW**: Add transport validation step to research process
12. ⏭️ **NEW**: Consider filing upstream issue to request HTTP/SSE transport support

---

## Additional Research Needed

- [x] ~~Verify HTTP transport protocol (SSE vs HTTP)~~ - **NOT SUPPORTED**: stdio only
- [ ] Test with actual Alibaba Cloud credentials (read-only account) - **BLOCKED**: requires network transport
- [ ] Determine if health endpoints can be added upstream - **LOW PRIORITY**: stdio doesn't need health checks
- [ ] Investigate multi-architecture build support
- [ ] Clarify intended use case for LOCAL_* tools in containerized deployments
- [ ] Review Alibaba Cloud IAM best practices for MCP server credentials
- [ ] **NEW**: Research if MCP servers can be configured for HTTP/SSE at runtime
- [ ] **NEW**: Check if other MCP servers in catalog have same limitation

---

**Document Version**: 1.1
**Last Updated**: 2026-02-18
**Deployment Status**: ❌ BLOCKED - stdio transport only, not suitable for OpenShift remote deployment
