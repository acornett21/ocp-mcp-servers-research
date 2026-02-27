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

## OpenShift Deployment Test Results

### Initial Test (2026-02-18) - Failed (Incorrect Assessment)

**Issue**: Initial deployment used default stdio transport, causing CrashLoopBackOff.

**Root Cause of Failure**: The `--transport` CLI option was not discovered during initial research. Without explicit `--transport sse` argument, the server defaults to stdio mode which cannot work as a network service.

**Evidence from failed test**:
```
[02/18/26 17:50:38] INFO     Starting MCP server                  server.py:1159
                             'alibaba-cloud-ops-mcp-server' with
                             transport 'stdio'
```

### Re-Test (2026-02-27) - SUCCESS

**Finding**: The container **does support** `--transport` option with `stdio`, `sse`, and `streamable-http` choices. This was confirmed by:

1. **CLI help output** from the container:
```
$ alibaba-cloud-ops-mcp-server --help
Options:
  --transport [stdio|sse|streamable-http]  Transport type
  --port INTEGER                           Port number
  --host TEXT                              Host
  --services TEXT                          Comma-separated list of supported services
  --headers-credential-only BOOLEAN        Whether to use credentials only from headers
  --env [domestic|international]           Environment type
```

2. **Deployment to OpenShift** with `args: ["--transport", "sse", "--host", "0.0.0.0", "--port", "8080"]`:
```
[02/27/26 16:24:44] INFO     Starting MCP server                  server.py:1210
                             'alibaba-cloud-ops-mcp-server' with
                             transport 'sse' on
                             http://0.0.0.0:8080/sse
INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)
```

3. **Pod status**: Running 1/1, 0 restarts
4. **SSE endpoint**: `/sse` returns HTTP 200

**Key Deployment Configuration**:
```yaml
args:
- "--transport"
- "sse"
- "--host"
- "0.0.0.0"
- "--port"
- "8080"
```

**Lesson Learned**: Always check `--help` output from the container entrypoint, not just documentation and README files. The FastMCP framework provides CLI transport options that may not be documented in upstream README.

---

## Known Issues and Limitations (Updated)

1. **No latest tag**: Image uses date-based tagging (09-30-2025)
   - **Impact**: Need to track specific tags for updates
   - **Mitigation**: Use SHA digest for reproducible deployments

2. **No health endpoints**: Server doesn't expose /health or /ready endpoints
   - **Impact**: Must use TCP socket probes
   - **Mitigation**: TCP socket probe on port 8080 works (SSE mode)

3. **Platform architecture**: Image built for linux/amd64 only
   - **Impact**: Cannot run on ARM-based systems (local testing limitation)
   - **Mitigation**: Use amd64 OpenShift nodes; node affinity configured

4. **Local operations tools**: Unclear use case for containerized deployment
   - **Impact**: Security considerations for LOCAL_RunShellScript
   - **Mitigation**: Document intended use, apply strict SCC

---

## Next Steps

1. ✅ Complete metadata.yaml documentation
2. ✅ Create README.md with deployment instructions
3. ✅ Create deployment.yaml manifest (updated with --transport sse args)
4. ✅ Create service.yaml manifest
5. ✅ Create secret-template.yaml for credentials
6. ✅ Deploy to OpenShift - **SUCCESS** (2026-02-27, SSE transport)
7. ⏭️ Validate functionality with test Alibaba Cloud account (read-only operations)
8. ⏭️ Test with streamable-http transport as alternative
9. ⏭️ Test concurrent client connections

---

## Additional Research Needed

- [x] Verify HTTP transport protocol (SSE vs HTTP) - **CONFIRMED**: supports both SSE and streamable-http
- [ ] Test with actual Alibaba Cloud credentials (read-only account)
- [ ] Investigate multi-architecture build support
- [ ] Clarify intended use case for LOCAL_* tools in containerized deployments
- [ ] Review Alibaba Cloud IAM best practices for MCP server credentials
- [ ] Test streamable-http transport mode on OpenShift
- [ ] Test with --services flag to limit enabled cloud services

---

**Document Version**: 2.0
**Last Updated**: 2026-02-27
**Deployment Status**: ✅ VALIDATED - SSE transport on OpenShift (pod Running 1/1, /sse endpoint 200 OK)
