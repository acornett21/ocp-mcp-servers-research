# Oracle OCI Cloud MCP Server - OpenShift Deployment Guide

This guide provides step-by-step instructions for deploying the Oracle OCI Cloud MCP Server to an OpenShift cluster.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Configuration](#detailed-configuration)
- [Architecture-Specific Deployment](#architecture-specific-deployment)
- [Network Configuration](#network-configuration)
- [Security Hardening](#security-hardening)
- [Troubleshooting](#troubleshooting)
- [Monitoring and Logging](#monitoring-and-logging)
- [Scaling](#scaling)
- [Cleanup](#cleanup)

## Prerequisites

### 1. OpenShift Cluster Access

- OpenShift 4.12 or later
- `oc` CLI installed and configured
- Cluster admin or namespace admin permissions

Verify access:
```bash
oc whoami
oc cluster-info
```

### 2. OCI Account and Credentials

You need an Oracle Cloud Infrastructure account with:

**Required**:
- OCI user OCID
- OCI tenancy OCID
- API signing key pair (public key uploaded to OCI, private key available)
- API key fingerprint

**Optional** (for enhanced security):
- Security token (for token-based authentication)

#### Generating OCI API Keys

If you don't have OCI API keys yet:

```bash
# Create .oci directory
mkdir -p ~/.oci

# Generate private key
openssl genrsa -out ~/.oci/oci_api_key.pem 2048

# Set proper permissions
chmod 600 ~/.oci/oci_api_key.pem

# Generate public key
openssl rsa -pubout -in ~/.oci/oci_api_key.pem -out ~/.oci/oci_api_key_public.pem
```

Then upload the public key to OCI Console:
1. Go to https://cloud.oracle.com/
2. Navigate to: User Settings → API Keys → Add API Key
3. Upload `~/.oci/oci_api_key_public.pem`
4. Note the fingerprint displayed

#### Creating OCI Config File

Create `~/.oci/config`:

```ini
[DEFAULT]
user=ocid1.user.oc1..aaaaaaaa...
fingerprint=aa:bb:cc:dd:ee:ff:11:22:33:44:55:66:77:88:99:00
tenancy=ocid1.tenancy.oc1..aaaaaaaa...
region=us-phoenix-1
key_file=~/.oci/oci_api_key.pem
```

Replace with your actual values from the OCI Console.

### 3. Network Access

The MCP server requires outbound HTTPS access to OCI API endpoints:
- `*.oraclecloud.com` (regional API endpoints)
- DNS resolution for service discovery

Verify network access from OpenShift cluster:
```bash
# Test from a pod
oc run test-oci --image=curlimages/curl:latest --rm -it --restart=Never -- \
  curl -v https://identity.us-phoenix-1.oraclecloud.com
```

### 4. Architecture Requirements

This MCP server supports **amd64 (x86_64) only**. Ensure your OpenShift cluster has amd64 nodes:

```bash
oc get nodes -o wide
# Check ARCHITECTURE column for amd64
```

## Quick Start

### Step 1: Create Namespace

```bash
oc new-project mcp-servers
```

Or use existing namespace:
```bash
oc project mcp-servers
```

### Step 2: Create Secret with OCI Credentials

**Option A: From files** (recommended):

```bash
oc create secret generic oci-cloud-mcp-server-credentials \
  --from-file=oci-config=$HOME/.oci/config \
  --from-file=oci-api-key=$HOME/.oci/oci_api_key.pem \
  -n mcp-servers
```

**Option B: From YAML template**:

1. Copy template:
   ```bash
   cp secret-template.yaml oci-cloud-mcp-server-credentials-secret.yaml
   ```

2. Base64 encode your files:
   ```bash
   cat ~/.oci/config | base64 -w 0 > oci-config-b64.txt
   cat ~/.oci/oci_api_key.pem | base64 -w 0 > oci-key-b64.txt
   ```

3. Edit `oci-cloud-mcp-server-credentials-secret.yaml` and replace placeholders

4. Apply:
   ```bash
   oc apply -f oci-cloud-mcp-server-credentials-secret.yaml -n mcp-servers
   ```

5. **Securely delete** the file:
   ```bash
   shred -u oci-cloud-mcp-server-credentials-secret.yaml oci-*-b64.txt
   ```

### Step 3: Deploy MCP Server

```bash
# Deploy ConfigMap (optional configuration)
oc apply -f configmap.yaml -n mcp-servers

# Deploy the server
oc apply -f deployment.yaml -n mcp-servers

# Create service
oc apply -f service.yaml -n mcp-servers

# Apply network policy
oc apply -f networkpolicy.yaml -n mcp-servers
```

### Step 4: Verify Deployment

```bash
# Check pod status
oc get pods -n mcp-servers -l app=oci-cloud-mcp-server

# Expected output:
# NAME                                    READY   STATUS    RESTARTS   AGE
# oci-cloud-mcp-server-xxxxxxxxxx-xxxxx   1/1     Running   0          2m

# Check logs
oc logs -n mcp-servers -l app=oci-cloud-mcp-server

# Expected log output:
# Starting MCP server 'oracle.oci-cloud-mcp-server' with transport 'http' on http://0.0.0.0:8080/mcp
# Uvicorn running on http://0.0.0.0:8080
```

### Step 5: Test Connectivity

```bash
# Port forward to test locally
oc port-forward -n mcp-servers svc/oci-cloud-mcp-server 8080:8080

# In another terminal, test the endpoint
curl http://localhost:8080/mcp
```

## Detailed Configuration

### Environment Variables

#### Required (from Secret)

| Variable | Description | Source |
|----------|-------------|--------|
| `OCI_CONFIG_FILE_CONTENT` | Base64-encoded OCI config file | Secret key: `oci-config` |
| `OCI_KEY_FILE_CONTENT` | Base64-encoded OCI API private key | Secret key: `oci-api-key` |
| `ORACLE_MCP_HOST` | HTTP server bind address | Hardcoded: `0.0.0.0` |
| `ORACLE_MCP_PORT` | HTTP server port | Hardcoded: `8080` |

#### Optional (from ConfigMap or Secret)

| Variable | Default | Description |
|----------|---------|-------------|
| `OCI_CONFIG_PROFILE` | `DEFAULT` | OCI config profile name |
| `OCI_SECURITY_TOKEN_FILE_CONTENT` | - | Base64-encoded security token (preferred auth method) |

### Resource Configuration

The deployment uses recommended resources:

```yaml
resources:
  requests:
    cpu: "250m"      # Baseline for moderate usage
    memory: "256Mi"
  limits:
    cpu: "500m"      # Maximum for heavy operations
    memory: "512Mi"
```

**Adjust for your workload**:

| Profile | CPU Request | Memory Request | Use Case |
|---------|-------------|----------------|----------|
| Minimal | 100m | 128Mi | Development, testing |
| Recommended | 250m | 256Mi | Production, moderate load |
| High | 500m | 512Mi | Heavy automation, many operations |

To update resources:
```bash
oc set resources deployment/oci-cloud-mcp-server \
  --requests=cpu=500m,memory=512Mi \
  --limits=cpu=1000m,memory=1Gi \
  -n mcp-servers
```

### Health Probes

The deployment uses TCP socket probes (no dedicated health endpoint):

**Liveness Probe**:
- Initial delay: 30 seconds
- Period: 30 seconds
- Failure threshold: 3

**Readiness Probe**:
- Initial delay: 10 seconds
- Period: 10 seconds
- Failure threshold: 3

If startup takes longer, increase `initialDelaySeconds`:
```bash
oc edit deployment/oci-cloud-mcp-server -n mcp-servers
# Modify livenessProbe.initialDelaySeconds to 60
```

## Architecture-Specific Deployment

This MCP server is **amd64-only**. The deployment includes node affinity:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/arch
          operator: In
          values:
          - amd64
```

**Verify node compatibility**:
```bash
# List nodes by architecture
oc get nodes -L kubernetes.io/arch

# Ensure at least one amd64 node exists
oc get nodes -l kubernetes.io/arch=amd64
```

**Incompatible with**:
- ARM-based nodes (AWS Graviton, edge devices)
- IBM Z mainframe (s390x)
- IBM Power (ppc64le)

## Network Configuration

### Service Configuration

The Service exposes port 8080 as ClusterIP:

```yaml
apiVersion: v1
kind: Service
spec:
  type: ClusterIP
  ports:
  - name: http
    port: 8080
    targetPort: http
```

**Access from within cluster**:
```
http://oci-cloud-mcp-server.mcp-servers.svc.cluster.local:8080/mcp
```

### NetworkPolicy

The NetworkPolicy restricts traffic:

**Ingress** (who can access):
- Pods in `mcp-servers` namespace
- Pods in OpenShift AI namespace (`opendatahub.io/dashboard=true`)

**Egress** (where server can connect):
- DNS (port 53 UDP/TCP)
- HTTPS (port 443) - for OCI API endpoints
- HTTP (port 80) - optional

**Customize for your Gateway**:

Edit `networkpolicy.yaml` and update namespaceSelector:
```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        name: your-gateway-namespace  # Update this
```

## Security Hardening

### 1. Credential Rotation

Rotate OCI API keys regularly:

```bash
# Generate new key pair
openssl genrsa -out ~/.oci/oci_api_key_new.pem 2048
openssl rsa -pubout -in ~/.oci/oci_api_key_new.pem -out ~/.oci/oci_api_key_new_public.pem

# Upload new public key to OCI Console

# Update secret
oc create secret generic oci-cloud-mcp-server-credentials \
  --from-file=oci-config=$HOME/.oci/config \
  --from-file=oci-api-key=$HOME/.oci/oci_api_key_new.pem \
  -n mcp-servers \
  --dry-run=client -o yaml | oc apply -f -

# Restart deployment to pick up new credentials
oc rollout restart deployment/oci-cloud-mcp-server -n mcp-servers

# After verification, delete old key from OCI Console
```

### 2. Security Token Authentication

For enhanced security, use Security Token Signer:

```bash
# Obtain security token from OCI Console or CLI
# Tokens typically expire after 1 hour

# Add to secret
oc create secret generic oci-cloud-mcp-server-credentials \
  --from-file=oci-config=$HOME/.oci/config \
  --from-file=oci-api-key=$HOME/.oci/oci_api_key.pem \
  --from-file=oci-security-token=$HOME/.oci/security_token \
  -n mcp-servers \
  --dry-run=client -o yaml | oc apply -f -
```

The server automatically prefers token signer when available.

### 3. IAM Least Privilege

Create OCI IAM policies to restrict what the server can do:

**Read-only policy example**:
```
Allow group mcp-readonly to inspect all-resources in tenancy
Allow group mcp-readonly to read all-resources in tenancy
```

**Compartment-scoped policy example**:
```
Allow group mcp-users to manage instance-family in compartment MyCompartment
Allow group mcp-users to use virtual-network-family in compartment MyCompartment
```

Apply policies in OCI Console: Identity → Policies → Create Policy

### 4. Audit Logging

Enable OCI Audit to track all API calls:

1. Go to OCI Console → Observability → Logging → Audit
2. Enable audit logging for your tenancy
3. Monitor logs for unusual activity

### 5. NetworkPolicy Hardening

For stricter egress control, replace `namespaceSelector: {}` with specific CIDR ranges:

```yaml
egress:
- to:
  - ipBlock:
      cidr: 140.238.0.0/16  # Example OCI public IP range
  ports:
  - protocol: TCP
    port: 443
```

Consult OCI documentation for current IP ranges: https://docs.oracle.com/en-us/iaas/tools/public_ip_ranges.json

## Troubleshooting

### Pod Not Starting

**Symptom**: Pod stuck in `Pending`, `ContainerCreating`, or `ImagePullBackOff`

**Solutions**:

1. **Check events**:
   ```bash
   oc describe pod -n mcp-servers -l app=oci-cloud-mcp-server
   ```

2. **ImagePullBackOff**:
   - Verify image URI in deployment.yaml
   - Check registry accessibility: `oc run test --image=quay.io/mcp-servers/oracle/oci-cloud-mcp-server:2026-03-17 --rm -it`

3. **No nodes available**:
   - Verify amd64 nodes exist: `oc get nodes -l kubernetes.io/arch=amd64`
   - Check resource availability: `oc describe nodes`

### Pod Crashing (CrashLoopBackOff)

**Symptom**: Pod starts but repeatedly crashes

**Solutions**:

1. **Check logs**:
   ```bash
   oc logs -n mcp-servers -l app=oci-cloud-mcp-server --previous
   ```

2. **Common causes**:

   **Missing OCI config**:
   ```
   Error: OCI_CONFIG_FILE_CONTENT not set
   ```
   Solution: Verify Secret is created and mounted

   **Invalid API key**:
   ```
   NotAuthenticated: Invalid API key or signature
   ```
   Solution: Check fingerprint, ensure private key matches uploaded public key

   **Wrong tenancy**:
   ```
   NotFound: Tenancy not found
   ```
   Solution: Verify tenancy OCID in config file

3. **Test OCI credentials locally**:
   ```bash
   # Install OCI CLI
   pip install oci-cli

   # Test authentication
   oci iam region list --config-file ~/.oci/config
   ```

### Authentication Failures

**Symptom**: Server starts but API calls fail with auth errors

**Solutions**:

1. **Verify fingerprint**:
   ```bash
   # Generate fingerprint from your private key
   openssl rsa -pubout -outform DER -in ~/.oci/oci_api_key.pem | openssl md5 -c

   # Compare with fingerprint in OCI Console (User Settings → API Keys)
   ```

2. **Check user permissions**:
   - Verify user has necessary IAM policies
   - Test with OCI CLI: `oci compute instance list --compartment-id <OCID>`

3. **Inspect Secret**:
   ```bash
   oc get secret oci-cloud-mcp-server-credentials -n mcp-servers -o yaml
   # Verify oci-config and oci-api-key keys exist
   ```

### Network Connectivity Issues

**Symptom**: Cannot reach OCI API endpoints

**Solutions**:

1. **Test DNS resolution**:
   ```bash
   oc exec -n mcp-servers deployment/oci-cloud-mcp-server -- \
     nslookup identity.us-phoenix-1.oraclecloud.com
   ```

2. **Test HTTPS connectivity**:
   ```bash
   oc exec -n mcp-servers deployment/oci-cloud-mcp-server -- \
     curl -v https://identity.us-phoenix-1.oraclecloud.com
   ```

3. **Check NetworkPolicy**:
   ```bash
   oc get networkpolicy -n mcp-servers
   oc describe networkpolicy oci-cloud-mcp-server -n mcp-servers
   ```

4. **Verify egress rules** allow DNS (53) and HTTPS (443)

### Health Probe Failures

**Symptom**: Pod restarting due to liveness probe failures

**Solutions**:

1. **Check probe status**:
   ```bash
   oc describe pod -n mcp-servers -l app=oci-cloud-mcp-server | grep -A 10 Liveness
   ```

2. **Increase initial delay** if startup is slow:
   ```bash
   oc edit deployment/oci-cloud-mcp-server -n mcp-servers
   # Change livenessProbe.initialDelaySeconds from 30 to 60
   ```

3. **Test port manually**:
   ```bash
   oc exec -n mcp-servers deployment/oci-cloud-mcp-server -- \
     nc -zv localhost 8080
   ```

## Monitoring and Logging

### View Logs

**Real-time logs**:
```bash
oc logs -f -n mcp-servers -l app=oci-cloud-mcp-server
```

**Historical logs**:
```bash
oc logs -n mcp-servers -l app=oci-cloud-mcp-server --tail=100
```

**Previous container logs** (after crash):
```bash
oc logs -n mcp-servers -l app=oci-cloud-mcp-server --previous
```

### Monitor Pod Status

```bash
# Watch pod status
oc get pods -n mcp-servers -w

# Check resource usage
oc adm top pods -n mcp-servers -l app=oci-cloud-mcp-server

# View events
oc get events -n mcp-servers --field-selector involvedObject.name=oci-cloud-mcp-server
```

### OpenShift Console

Navigate to: Workloads → Deployments → oci-cloud-mcp-server

View:
- Pod status and logs
- Resource usage graphs
- Events and alerts

## Scaling

### Manual Scaling

Scale replicas for higher availability:

```bash
# Scale to 3 replicas
oc scale deployment/oci-cloud-mcp-server --replicas=3 -n mcp-servers

# Verify
oc get pods -n mcp-servers -l app=oci-cloud-mcp-server
```

**Considerations**:
- Multiple replicas share same OCI credentials
- Service load-balances across replicas
- OCI rate limits apply per account, not per replica

### Auto-scaling (Optional)

Create Horizontal Pod Autoscaler:

```bash
oc autoscale deployment/oci-cloud-mcp-server \
  --min=1 --max=5 \
  --cpu-percent=70 \
  -n mcp-servers
```

## Cleanup

### Remove Deployment

```bash
# Delete all resources
oc delete deployment oci-cloud-mcp-server -n mcp-servers
oc delete service oci-cloud-mcp-server -n mcp-servers
oc delete configmap oci-cloud-mcp-server-config -n mcp-servers
oc delete networkpolicy oci-cloud-mcp-server -n mcp-servers

# Delete secret (if no longer needed)
oc delete secret oci-cloud-mcp-server-credentials -n mcp-servers
```

### Remove Namespace

```bash
# Delete entire namespace (WARNING: removes all resources)
oc delete project mcp-servers
```

## Additional Resources

- **OCI Python SDK**: https://docs.oracle.com/en-us/iaas/tools/python/latest/
- **OCI API Documentation**: https://docs.oracle.com/en-us/iaas/api/
- **OCI Authentication**: https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm
- **OpenShift Documentation**: https://docs.openshift.com/
- **Server README**: [README.md](README.md)

## Support

For issues specific to this MCP server:
- **Repository**: https://github.com/oracle/mcp/tree/main/src/oci-cloud-mcp-server
- **Issues**: https://github.com/oracle/mcp/issues

For OpenShift issues:
- **Red Hat Support**: https://access.redhat.com/support
