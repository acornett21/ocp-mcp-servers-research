# Cloud Run MCP Server - OpenShift Deployment Guide

## Prerequisites

1. An OpenShift cluster (4.14+) with cluster-admin or namespace-admin access
2. A GCP project with Cloud Run API enabled
3. A GCP service account with appropriate IAM roles
4. OpenShift CLI (`oc`) configured and authenticated

## GCP Service Account Setup

Create a service account with minimal permissions:

```bash
# Create service account
gcloud iam service-accounts create cloud-run-mcp \
  --display-name="Cloud Run MCP Server"

# Grant Cloud Run Developer role (for deploy operations)
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:cloud-run-mcp@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/run.developer"

# Grant Cloud Logging Viewer role (for log retrieval)
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:cloud-run-mcp@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/logging.viewer"

# Create and download key
gcloud iam service-accounts keys create service-account-key.json \
  --iam-account=cloud-run-mcp@YOUR_PROJECT_ID.iam.gserviceaccount.com
```

For read-only access, use `roles/run.viewer` instead of `roles/run.developer`.

## Deployment Steps

### 1. Create Namespace

```bash
oc new-project mcp-servers
# Or if namespace already exists:
oc project mcp-servers
```

### 2. Create Credentials Secret

```bash
oc create secret generic cloud-run-mcp-credentials \
  --from-file=credentials.json=service-account-key.json \
  -n mcp-servers

# Delete the local key file after creating the secret
rm service-account-key.json
```

### 3. Apply Configuration

```bash
oc apply -f configmap.yaml -n mcp-servers
```

Edit `configmap.yaml` first to set:
- `google-cloud-project`: Your GCP project ID
- `google-cloud-region`: Your preferred region (e.g., `us-central1`)

### 4. Apply Network Policy

```bash
oc apply -f networkpolicy.yaml -n mcp-servers
```

### 5. Deploy the Server

```bash
oc apply -f deployment.yaml -n mcp-servers
```

### 6. Create Service

```bash
oc apply -f service.yaml -n mcp-servers
```

### 7. Verify Deployment

```bash
# Check pod status
oc get pods -l app=cloud-run-mcp -n mcp-servers

# View logs
oc logs -l app=cloud-run-mcp -n mcp-servers -f

# Check service
oc get svc cloud-run-mcp -n mcp-servers
```

### 8. Test Connectivity

```bash
# Port forward for local testing
oc port-forward svc/cloud-run-mcp 3000:3000 -n mcp-servers

# Test SSE endpoint (in another terminal)
curl http://localhost:3000/sse
```

## Troubleshooting

### Common Issues

1. **CrashLoopBackOff**: Verify the container starts in HTTP/SSE mode (check logs)
2. **Authentication failure**: Verify GCP credentials secret is mounted correctly
3. **API errors**: Ensure Cloud Run API is enabled in GCP project
4. **Network timeout**: Check NetworkPolicy allows egress to port 443 (Google APIs)

### Checking Credentials

```bash
# Verify secret exists
oc get secret cloud-run-mcp-credentials -n mcp-servers

# Check mounted credentials in pod
oc exec -it deploy/cloud-run-mcp -n mcp-servers -- ls -la /etc/gcp/
```

## Important Notes

### Local-Only Tools

The following tools are NOT available in remote/OpenShift deployment:
- `deploy-local-folder` - Requires local filesystem access
- `list-projects` - Requires local gcloud authentication
- `create-project` - Requires local gcloud authentication

Only 4 of 7 tools are functional in remote mode:
- `deploy-file-contents`
- `list-services`
- `get-service`
- `get-service-log`

### Security Considerations

1. **Service account key rotation**: Implement a process for rotating GCP service account keys
2. **Least privilege**: Use `roles/run.viewer` if write operations are not needed
3. **NetworkPolicy**: Only allows egress to port 443 (Google APIs)
4. **Secret management**: Consider using external secret operators for GCP credentials
