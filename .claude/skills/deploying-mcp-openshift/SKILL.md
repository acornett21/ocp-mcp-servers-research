---
name: deploying-mcp-openshift
description: Create production-ready OpenShift deployment manifests for MCP servers with HTTP/SSE transport support. Use when transport validation confirms network-based transport and deployment is approved.
---

# Deploying MCP Servers to OpenShift

Create production-ready OpenShift deployment manifests with security best practices.

## When to use this skill

- After research phase complete
- Transport validation confirms HTTP or SSE support
- Ready to create deployment artifacts
- **NEVER** use for stdio-only servers

## Prerequisites

**REQUIRED**:
- ✅ HTTP or SSE transport validated (via `validating-mcp-transports`)
- ✅ Research phase complete (metadata.yaml exists)
- ✅ Architecture support documented
- ✅ Configuration requirements identified

**BLOCKING CONDITIONS**:
- ❌ **DO NOT USE** for stdio-only servers
- ❌ **DO NOT PROCEED** if transport validation skipped

## Deployment workflow

Copy this checklist:

```
OpenShift Deployment Manifests and Testing:
- [ ] Step 1: Verify HTTP/SSE transport (prerequisite check)
- [ ] Step 2: Create deployment.yaml with security context
- [ ] Step 3: Add node affinity for architecture
- [ ] Step 4: Configure health probes (TCP or HTTP)
- [ ] Step 5: Create service.yaml with ports
- [ ] Step 6: Create secret-template.yaml (DO NOT commit credentials)
- [ ] Step 7: Create configmap.yaml for non-sensitive config
- [ ] Step 8: Create networkpolicy.yaml with DNS fix
- [ ] Step 9: Create DEPLOYMENT.md with step-by-step guide
- [ ] Step 10: Update README.md with deployment instructions
- [ ] Step 11: Dry-run validation of all manifests
- [ ] Step 12: Deploy to OpenShift cluster
- [ ] Step 13: Verify pod starts and stays running
- [ ] Step 14: Test connectivity and health probes
- [ ] Step 15: Fix any issues and update manifests
- [ ] Step 16: Document findings and mark as Validated
```

## Template references

Use existing manifests as templates:
- [iceberg-mcp-server/deployment.yaml](../../iceberg-mcp-server/deployment.yaml)
- [iceberg-mcp-server/service.yaml](../../iceberg-mcp-server/service.yaml)
- [iceberg-mcp-server/secret-template.yaml](../../iceberg-mcp-server/secret-template.yaml)
- [iceberg-mcp-server/configmap.yaml](../../iceberg-mcp-server/configmap.yaml)
- [iceberg-mcp-server/networkpolicy.yaml](../../iceberg-mcp-server/networkpolicy.yaml)
- [iceberg-mcp-server/DEPLOYMENT.md](../../iceberg-mcp-server/DEPLOYMENT.md)

## Workflow steps

**Step 1: Verify HTTP/SSE transport**

Check `metadata.yaml`:
```yaml
transports:
  - type: http    # or sse
```

If only `stdio` present → **STOP** - This skill cannot be used.

**Step 2: Create deployment.yaml**

Key elements:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <server-name>
  namespace: mcp-servers
spec:
  replicas: 1
  selector:
    matchLabels:
      app: <server-name>
  template:
    spec:
      # Security context - REQUIRED
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault

      containers:
      - name: <server-name>
        image: <FULL_IMAGE_URI_WITH_DIGEST>

        # Container security - REQUIRED
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: false  # Change to true if possible

        # Ports from metadata.yaml
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP

        # Environment variables from Secrets
        env:
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: <server-name>-credentials
              key: api-key

        # Environment variables from ConfigMap
        envFrom:
        - configMapRef:
            name: <server-name>-config

        # Resources from metadata.yaml recommendedResources
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
```

**Step 3: Add node affinity**

**If single architecture** (e.g., amd64 only):
```yaml
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values:
                - amd64  # Use actual architecture from metadata.yaml
```

**If multi-arch**:
- Skip node affinity - Kubernetes auto-selects

**Step 4: Configure health probes**

**If HTTP health endpoint available**:
```yaml
        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10

        readinessProbe:
          httpGet:
            path: /ready
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
```

**If NO health endpoint** (most MCP servers):
```yaml
        livenessProbe:
          tcpSocket:
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10

        readinessProbe:
          tcpSocket:
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
```

**Step 5: Create service.yaml**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: <server-name>
  namespace: mcp-servers
  labels:
    app: <server-name>
spec:
  type: ClusterIP
  selector:
    app: <server-name>
  ports:
  - name: http
    port: 8080
    targetPort: http
    protocol: TCP
```

**Step 6: Create secret-template.yaml**

**CRITICAL**: This is a TEMPLATE - never commit actual credentials.

```yaml
# IMPORTANT: This is a TEMPLATE file. Do NOT commit actual credentials to git.
#
# To create the actual secret:
# 1. Copy this file: cp secret-template.yaml <server-name>-credentials-secret.yaml
# 2. Replace YOUR_* placeholders with actual values
# 3. Apply: oc apply -f <server-name>-credentials-secret.yaml
# 4. Delete the file with credentials: rm <server-name>-credentials-secret.yaml

apiVersion: v1
kind: Secret
metadata:
  name: <server-name>-credentials
  namespace: mcp-servers
type: Opaque
stringData:
  # Replace with actual credentials
  api-key: "YOUR_API_KEY"
  api-secret: "YOUR_API_SECRET"
```

**Step 7: Create configmap.yaml**

For non-sensitive configuration:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: <server-name>-config
  namespace: mcp-servers
data:
  # Non-sensitive configuration only
  region: "us-east-1"
  log_level: "INFO"
  timeout: "30"
```

**Step 8: Create networkpolicy.yaml**

**CRITICAL**: DNS egress must use `namespaceSelector: {}` (empty = all namespaces)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: <server-name>
  namespace: mcp-servers
spec:
  podSelector:
    matchLabels:
      app: <server-name>

  policyTypes:
  - Ingress
  - Egress

  ingress:
  # Allow from same namespace
  - from:
    - namespaceSelector:
        matchLabels:
          name: mcp-servers
    ports:
    - protocol: TCP
      port: 8080

  # Allow from OpenShift AI namespace
  - from:
    - namespaceSelector:
        matchLabels:
          opendatahub.io/dashboard: "true"
    ports:
    - protocol: TCP
      port: 8080

  egress:
  # Allow DNS resolution - CRITICAL: empty namespaceSelector
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53

  # Allow HTTPS to external APIs
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 443

  # Allow HTTP (if needed)
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 80
```

**Step 9: Create DEPLOYMENT.md**

Use [iceberg-mcp-server/DEPLOYMENT.md](../../iceberg-mcp-server/DEPLOYMENT.md) as template.

Include:
- Prerequisites (OpenShift access, credentials)
- Quick start (namespace, secret, apply manifests)
- Detailed configuration (env vars, resources, health probes)
- Architecture-specific deployment (node affinity)
- Network configuration (service ports, access)
- Security hardening (NetworkPolicy, credential rotation)
- Troubleshooting (common issues and solutions)
- Monitoring and logging
- Scaling
- Cleanup

**Step 10: Update README.md**

Add deployment section:
```markdown
## Deployment to OpenShift

This MCP server supports HTTP/SSE transport and can be deployed to OpenShift.

See [DEPLOYMENT.md](DEPLOYMENT.md) for complete deployment guide.

### Quick Start

```bash
# Create namespace
oc new-project mcp-servers

# Create secret
oc create secret generic <server-name>-credentials \
  --from-literal=api-key=YOUR_API_KEY \
  -n mcp-servers

# Deploy
oc apply -f deployment.yaml
oc apply -f service.yaml
oc apply -f configmap.yaml
oc apply -f networkpolicy.yaml
```
```

## Security checklist

Before finalizing manifests, verify:

```
Security Review:
- [ ] Non-root user configured (runAsNonRoot: true)
- [ ] Read-only root filesystem (where possible)
- [ ] All capabilities dropped (drop: ALL)
- [ ] Seccomp profile set (RuntimeDefault)
- [ ] NetworkPolicy: DNS egress uses namespaceSelector: {}
- [ ] Secrets for credentials (never hardcoded)
- [ ] ConfigMap for non-sensitive config only
- [ ] No actual credentials in secret-template.yaml
- [ ] Secret template has clear warning header
- [ ] Resource limits defined
- [ ] Health probes configured
```

## Output files

All manifests created:
- ✅ `deployment.yaml` - Deployment with security context and node affinity
- ✅ `service.yaml` - ClusterIP Service with ports
- ✅ `secret-template.yaml` - Credentials template (NOT actual secrets)
- ✅ `configmap.yaml` - Non-sensitive configuration
- ✅ `networkpolicy.yaml` - Network isolation with DNS fix
- ✅ `DEPLOYMENT.md` - Complete deployment guide
- ✅ `README.md` - Updated with deployment instructions

## Common mistakes

❌ **Using this skill for stdio-only servers**
   Transport validation must confirm HTTP/SSE first

❌ **Hardcoding credentials in deployment.yaml**
   Always use Secrets and secret-template.yaml

❌ **Wrong DNS egress in NetworkPolicy**
   Must use `namespaceSelector: {}` not `matchLabels: name: openshift-dns`

❌ **Missing node affinity for single-arch**
   If only amd64 supported, must include node affinity

❌ **Committing actual credentials**
   Only commit secret-template.yaml, never actual secrets

❌ **Not testing health probes**
   Verify port is actually listening before using TCP probes

## Validation

After creating manifests:

1. **Syntax check**:
   ```bash
   oc apply --dry-run=client -f deployment.yaml
   oc apply --dry-run=client -f service.yaml
   oc apply --dry-run=client -f networkpolicy.yaml
   ```

2. **Security scan** (if available):
   ```bash
   kubesec scan deployment.yaml
   ```

3. **Manual review**:
   - Check all TODOs replaced
   - Verify image URI has digest
   - Confirm no hardcoded credentials
   - Review NetworkPolicy rules

**Step 11: Dry-run validation**

Validate manifest syntax before deploying:

```bash
# Change to server directory
cd <server-name>

# Dry-run validation
oc apply --dry-run=client -f deployment.yaml
oc apply --dry-run=client -f service.yaml
oc apply --dry-run=client -f configmap.yaml
oc apply --dry-run=client -f networkpolicy.yaml
```

Fix any syntax errors before proceeding.

**Step 12: Deploy to OpenShift cluster**

```bash
# Check cluster access
oc whoami
oc cluster-info

# Create or switch to namespace
oc new-project mcp-servers || oc project mcp-servers

# Deploy ConfigMap
oc apply -f configmap.yaml -n mcp-servers

# Create Secret (with test credentials)
oc create secret generic <server-name>-credentials \
  --from-literal=key1=test_value \
  --from-literal=key2=test_value \
  -n mcp-servers \
  --dry-run=client -o yaml | oc apply -f -

# Deploy remaining resources
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers
```

**Step 13: Verify pod starts and stays running**

```bash
# Watch pod creation
oc get pods -n mcp-servers -w

# Expected: Pod reaches Running state with 1/1 containers ready
# Wait at least 2-3 minutes for startup probes

# If pod doesn't start, check:
oc describe pod -l app=<server-name> -n mcp-servers
oc logs -l app=<server-name> -n mcp-servers
```

**Common issues and fixes**:

1. **ImagePullBackOff**: Image URI incorrect or inaccessible
   - Fix: Verify image URI in deployment.yaml

2. **CrashLoopBackOff**: Container starting but crashing
   - Check logs: `oc logs -l app=<server-name> -n mcp-servers --previous`
   - Common causes: Missing env vars, invalid config, connection failures

3. **Pending**: Cannot schedule pod
   - Check: `oc describe pod -l app=<server-name> -n mcp-servers`
   - Common causes: No nodes matching affinity, resource constraints

**Step 14: Test connectivity and health probes**

```bash
# Check service
oc get service <server-name> -n mcp-servers

# Test port connectivity from within cluster
oc run test-pod --image=curlimages/curl:latest --rm -it -n mcp-servers -- sh
# Inside pod:
nc -zv <server-name> 8080
# Or:
curl -v http://<server-name>:8080
# Exit
exit

# Check health probe status
oc describe pod -l app=<server-name> -n mcp-servers | grep -A 5 "Liveness\|Readiness"

# Verify probes are passing
# Look for "Liveness probe succeeded" and "Readiness probe succeeded" in events
```

**Step 15: Fix any issues and update manifests**

If issues found:

1. **Update manifests** with fixes
2. **Apply changes**:
   ```bash
   oc apply -f deployment.yaml -n mcp-servers
   # Or force restart:
   oc rollout restart deployment <server-name> -n mcp-servers
   ```
3. **Verify fixes**:
   ```bash
   oc get pods -n mcp-servers -w
   oc logs -f -l app=<server-name> -n mcp-servers
   ```
4. **Iterate** until pod runs successfully

**Step 16: Document findings and mark as Validated**

```bash
# Get final pod status
oc get pods -l app=<server-name> -n mcp-servers

# Capture logs snippet (last 50 lines)
oc logs -l app=<server-name> -n mcp-servers --tail=50 > deployment-test-logs.txt
```

Update documentation:
1. **notes.md**: Add "Deployment Testing" section with findings
2. **DEPLOYMENT.md**: Add any discovered issues to troubleshooting
3. **plan.md**: Update status to "Validated" and OpenShift Deployment to "Complete"

**Validation criteria**:
- ✅ Pod in `Running` state with 1/1 containers ready
- ✅ Liveness and readiness probes passing
- ✅ Service accessible from within cluster
- ✅ No crash loops or restarts
- ✅ Logs show server started successfully
- ✅ Health probe endpoints responding (if applicable)

## Next steps

After successful deployment and validation:

1. **Functional testing** (if possible):
   - Test MCP tool invocation
   - Verify external service connectivity
   - Test end-to-end workflows

2. **Performance testing** (optional):
   - Monitor resource usage
   - Test under load
   - Adjust resource requests/limits

3. **Documentation**:
   - Update notes.md with test results
   - Document any configuration tweaks needed
   - Add troubleshooting entries for issues encountered

4. **Cleanup** (if testing only):
   ```bash
   oc delete deployment <server-name> -n mcp-servers
   oc delete service <server-name> -n mcp-servers
   oc delete configmap <server-name>-config -n mcp-servers
   oc delete secret <server-name>-credentials -n mcp-servers
   oc delete networkpolicy <server-name> -n mcp-servers
   ```

## Reference

- [iceberg-mcp-server/](../../iceberg-mcp-server/) - Complete example
- [TRANSPORT_VALIDATION.md](../../TRANSPORT_VALIDATION.md) - Prerequisites
- OpenShift documentation for Deployment, Service, NetworkPolicy
