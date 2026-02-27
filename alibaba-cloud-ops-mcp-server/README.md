# Alibaba Cloud OPS MCP Server

## Overview

The Alibaba Cloud OPS MCP Server is a Model Context Protocol (MCP) server that provides seamless integration with Alibaba Cloud APIs, enabling AI assistants to operate and manage resources on Alibaba Cloud infrastructure.

**Provider**: Alibaba Cloud (Aliyun)
**Version**: 0.9.1
**License**: Apache-2.0
**Repository**: [github.com/aliyun/alibaba-cloud-ops-mcp-server](https://github.com/aliyun/alibaba-cloud-ops-mcp-server)

---

## Supported Services

- **ECS (Elastic Compute Service)**: Instance lifecycle management, command execution
- **VPC (Virtual Private Cloud)**: Network configuration and management
- **RDS (Relational Database Service)**: Database instance operations
- **OSS (Object Storage Service)**: Bucket and object management
- **Cloud Monitor**: Resource monitoring and metrics collection
- **OOS (Operation Orchestration Service)**: Application deployment automation

---

## Container Information

**Container Registry**: quay.io/mcp-servers/alibaba-cloud-ops-mcp-server

**Recommended Image**:
```
quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
```

**Base Image**: Red Hat Universal Base Image 8 (UBI8) with Python 3.12

**Architecture**: linux/amd64

**Image Details**:
- Created: 2025-09-30
- Python Version: 3.12
- User: app (non-root)
- Exposed Ports: 8000/tcp, 8080/tcp

---

## Capabilities

### 38 Tools Across Multiple Categories

#### ECS Management (14 tools)
- Instance operations: Start, Stop, Reboot, Run, Delete
- Command execution: RunCommand
- Configuration: ResetPassword, ReplaceSystemDisk
- Discovery: DescribeInstances, DescribeRegions, DescribeZones, DescribeImages, DescribeSecurityGroups, DescribeAvailableResource

#### VPC Management (2 tools)
- DescribeVpcs, DescribeVSwitches

#### RDS Management (4 tools)
- StartDBInstances, StopDBInstances, RestartDBInstances, DescribeDBInstances

#### OSS Management (4 tools)
- ListBuckets, PutBucket, DeleteBucket, ListObjects

#### Cloud Monitor (9 tools)
- CPU: GetCpuUsageData, GetCpuLoadavgData, GetCpuloadavg5mData, GetCpuloadavg15mData
- Memory: GetMemUsedData, GetMemUsageData
- Disk: GetDiskUsageData, GetDiskTotalData, GetDiskUsedData

#### Application Deployment (3 tools)
- OOS_CodeDeploy, OOS_GetDeployStatus, OOS_GetLastDeploymentInfo

#### Local Operations (3 tools)
- LOCAL_ListDirectory, LOCAL_RunShellScript, LOCAL_AnalyzeDeployStack

---

## Prerequisites

### Alibaba Cloud Account Requirements

1. **Access Keys**: Create an AccessKey pair in Alibaba Cloud RAM (Resource Access Management)
   - Access Key ID
   - Access Key Secret

2. **Permissions**: The AccessKey should have appropriate permissions for the services you plan to manage:
   - ECS: Read/Write permissions for instance management
   - VPC: Read permissions for network discovery
   - RDS: Read/Write permissions for database operations
   - OSS: Read/Write permissions for bucket management
   - CloudMonitor: Read permissions for metrics

**Security Best Practice**: Use RAM roles with least-privilege policies

---

## Deployment to OpenShift

### Step 1: Create Secret for Alibaba Cloud Credentials

Create a file `alibaba-cloud-credentials-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: alibaba-cloud-credentials
  namespace: mcp-servers
type: Opaque
stringData:
  access-key-id: "YOUR_ACCESS_KEY_ID"
  access-key-secret: "YOUR_ACCESS_KEY_SECRET"
```

Apply the secret:
```bash
oc create namespace mcp-servers
oc apply -f alibaba-cloud-credentials-secret.yaml
```

### Step 2: Create Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: alibaba-cloud-ops-mcp-server
  namespace: mcp-servers
  labels:
    app: alibaba-cloud-ops-mcp
    mcp-server: "true"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: alibaba-cloud-ops-mcp
  template:
    metadata:
      labels:
        app: alibaba-cloud-ops-mcp
    spec:
      containers:
      - name: mcp-server
        image: quay.io/mcp-servers/alibaba-cloud-ops-mcp-server:09-30-2025@sha256:a4c21de6961e78d378a01ac3b89d7355b39c024edbbefac5b4b4a9d1961e5b44
        args:
        - "--transport"
        - "sse"
        - "--host"
        - "0.0.0.0"
        - "--port"
        - "8080"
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
        - name: ALIBABA_CLOUD_REGION
          value: "cn-hangzhou"
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
        - containerPort: 8000
          name: alt-http
          protocol: TCP
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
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
        securityContext:
          runAsNonRoot: true
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          seccompProfile:
            type: RuntimeDefault
```

Apply the deployment:
```bash
oc apply -f deployment.yaml
```

### Step 3: Create Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: alibaba-cloud-ops-mcp-server
  namespace: mcp-servers
  labels:
    app: alibaba-cloud-ops-mcp
spec:
  type: ClusterIP
  selector:
    app: alibaba-cloud-ops-mcp
  ports:
  - name: http
    port: 8080
    targetPort: 8080
    protocol: TCP
```

Apply the service:
```bash
oc apply -f service.yaml
```

### Step 4: Verify Deployment

Check pod status:
```bash
oc get pods -n mcp-servers
oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp
```

Test service connectivity:
```bash
oc get svc -n mcp-servers
```

---

## Configuration Options

### Environment Variables

**Required**:
- `ALIBABA_CLOUD_ACCESS_KEY_ID`: Alibaba Cloud Access Key ID
- `ALIBABA_CLOUD_ACCESS_KEY_SECRET`: Alibaba Cloud Access Key Secret

**Optional**:
- `ALIBABA_CLOUD_REGION`: Default region for operations (default: cn-hangzhou)

### Transport Modes

The server supports three transport modes via the `--transport` CLI flag:

| Transport | Flag | Use Case |
|-----------|------|----------|
| stdio | `--transport stdio` | Local IDE use (default) |
| SSE | `--transport sse` | OpenShift/remote deployment (recommended) |
| streamable-http | `--transport streamable-http` | Modern MCP clients |

For OpenShift, use SSE or streamable-http with `--host 0.0.0.0` and `--port 8080`.

### Resource Requirements

**Minimal**:
- CPU: 100m
- Memory: 128Mi

**Recommended** (typical workload):
- CPU: 250m
- Memory: 256Mi

**High** (heavy API usage):
- CPU: 500m
- Memory: 512Mi

---

## Security Considerations

### Credential Management

1. **Never hardcode credentials** in deployment manifests
2. **Use OpenShift Secrets** to store Access Key ID and Secret
3. **Implement secret rotation** policies
4. **Use RAM roles** with least-privilege access

### Container Security

1. **Non-root user**: Container runs as user 'app'
2. **Read-only filesystem**: Recommended for production
3. **Drop all capabilities**: Security context drops ALL Linux capabilities
4. **Seccomp profile**: Uses RuntimeDefault seccomp profile

### Network Security

1. **ClusterIP Service**: Limits access to within the cluster
2. **NetworkPolicies**: Implement to restrict ingress/egress
3. **TLS/HTTPS**: Consider TLS termination for external access

### Access Control Types

The server exposes tools with varying access levels:
- **read_only**: Query operations (DescribeInstances, ListBuckets, etc.)
- **read_write**: Resource modification (StartInstances, DeleteBucket, etc.)
- **execute**: Command execution (RunCommand, LOCAL_RunShellScript)

⚠️ **Production Recommendation**: Consider limiting access to read-only operations for initial deployments

---

## Troubleshooting

### Pod Fails to Start

1. Check logs: `oc logs -n mcp-servers -l app=alibaba-cloud-ops-mcp`
2. Verify secret exists: `oc get secret alibaba-cloud-credentials -n mcp-servers`
3. Check credentials are valid in Alibaba Cloud console

### Connection Timeout

1. Verify service is running: `oc get svc -n mcp-servers`
2. Check pod is ready: `oc get pods -n mcp-servers`
3. Test TCP connectivity: `oc port-forward -n mcp-servers svc/alibaba-cloud-ops-mcp-server 8080:8080`

### Permission Denied Errors

1. Verify AccessKey has required permissions in Alibaba Cloud RAM
2. Check if operations require elevated privileges
3. Review Alibaba Cloud audit logs for denied API calls

---

## Monitoring and Observability

### Metrics to Monitor

- Pod CPU and memory usage
- Alibaba Cloud API call rates
- Error rates in pod logs
- Response times for API operations

### Logging

Container logs include:
- MCP protocol messages
- Alibaba Cloud API calls and responses
- Error messages and stack traces

**Note**: Logs may contain sensitive information. Implement log filtering for production.

---

## Limitations and Known Issues

1. **Architecture**: Only linux/amd64 supported
2. **No health endpoints**: Uses TCP socket probes instead of HTTP /health
3. **No latest tag**: Must use date-based tags or SHA digests
4. **Local operations**: LOCAL_RunShellScript requires careful security consideration
5. **Transport default**: Defaults to stdio - must explicitly set `--transport sse` for OpenShift

---

## Support and Resources

- **GitHub Issues**: [github.com/aliyun/alibaba-cloud-ops-mcp-server/issues](https://github.com/aliyun/alibaba-cloud-ops-mcp-server/issues)
- **Alibaba Cloud Documentation**: [www.alibabacloud.com/help](https://www.alibabacloud.com/help)
- **MCP Protocol**: [modelcontextprotocol.io](https://modelcontextprotocol.io)
- **Red Hat OpenShift AI**: [www.redhat.com/en/products/ai/openshift-ai](https://www.redhat.com/en/products/ai/openshift-ai)

---

## License

Apache-2.0 License - See [LICENSE](https://github.com/aliyun/alibaba-cloud-ops-mcp-server/blob/main/LICENSE) for details

---

**Last Updated**: 2026-02-27
**Document Version**: 2.0
