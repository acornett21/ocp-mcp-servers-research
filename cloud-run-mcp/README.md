# Cloud Run MCP Server

## Overview

The Cloud Run MCP Server enables AI agents to deploy applications to Google Cloud Run, list and inspect services, retrieve logs, and manage GCP projects. It integrates with various AI-powered interfaces including Gemini CLI, IDEs, and agent SDKs.

**Provider**: Google Cloud Platform
**License**: Apache-2.0
**Transport**: stdio, HTTP, SSE (HTTP/SSE suitable for OpenShift deployment)

## Capabilities

### Tools (7 tools)

#### Remote-Compatible Tools (4 tools)
- `deploy-file-contents` - Deploy code by accepting file contents directly
- `list-services` - List Cloud Run services filtered by project and region
- `get-service` - Get detailed information about a specific service
- `get-service-log` - Retrieve logs and error messages for services

#### Local-Only Tools (3 tools)
These tools are only available in local/stdio mode:
- `deploy-local-folder` - Deploy local directories to Cloud Run
- `list-projects` - List available GCP projects
- `create-project` - Create new GCP projects with billing

### Prompts
- `deploy` - Shortcut for deployment using environment variables
- `logs` - Retrieve service logs with default handling

## Deployment

### OpenShift Deployment

This MCP server supports HTTP and SSE transport, making it suitable for remote deployment on OpenShift.

**Important**: Some tools (`deploy-local-folder`, `list-projects`, `create-project`) are only available in local mode and will not function in a remote OpenShift deployment.

#### Prerequisites

1. A GCP project with Cloud Run API enabled
2. GCP service account credentials with Cloud Run permissions
3. OpenShift CLI (`oc`) configured

#### Deploy to OpenShift

```bash
# Create namespace
oc new-project mcp-servers

# Create service account credentials secret
oc create secret generic cloud-run-mcp-credentials \
  --from-file=credentials.json=/path/to/service-account-key.json \
  -n mcp-servers

# Apply manifests
oc apply -f configmap.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers

# Verify deployment
oc get pods -l app=cloud-run-mcp -n mcp-servers
```

#### Verify Deployment

```bash
# Check pod status
oc get pods -l app=cloud-run-mcp -n mcp-servers

# View logs
oc logs -l app=cloud-run-mcp -n mcp-servers

# Test connectivity
oc port-forward svc/cloud-run-mcp 3000:3000 -n mcp-servers
```

## Configuration

### Required Environment Variables

| Variable | Source | Description |
|----------|--------|-------------|
| `GOOGLE_CLOUD_PROJECT` | ConfigMap | Default GCP project ID |
| `GOOGLE_CLOUD_REGION` | ConfigMap | Default GCP deployment region |
| `GOOGLE_APPLICATION_CREDENTIALS` | Secret (mounted file) | Path to GCP service account key JSON |

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DEFAULT_SERVICE_NAME` | (empty) | Fallback service name for deployments |
| `SKIP_IAM_CHECK` | `true` | Skip IAM permission validation |
| `ENABLE_HOST_VALIDATION` | `false` | Enable DNS rebinding protection |
| `ALLOWED_HOSTS` | (empty) | Comma-separated approved hostnames |

## Security

### Authentication
- GCP service account credentials stored as OpenShift Secret (mounted as file)
- Service account should have minimal Cloud Run permissions

### Recommended GCP IAM Roles
- `roles/run.developer` - Deploy and manage Cloud Run services
- `roles/run.viewer` - Read-only access to services and logs (if writes not needed)
- `roles/logging.viewer` - Access to Cloud Logging for service logs

### Security Indicators
- Verified source: Yes (official Google Cloud Platform repository)
- Secure endpoint: Yes (supports IAM authentication natively)
- SAST: Not documented
- Read-only tools: No (includes deploy and create operations)

## Container Image

- **Image**: `quay.io/mcp-servers/googlecloudplatform-cloud-run-mcp-1:runnable@sha256:14fe839d8e48741a2d20d1ec75efd594cdc7fc6b2b3a1eb2f42ab99462cc1d90`
- **Base Image**: Node.js 22 slim (Debian Bookworm)
- **Architecture**: linux/amd64 only
- **Created**: 2025-10-01

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes |
| linux/arm64 | No |
| linux/s390x | No |
| linux/ppc64le | No |

Multi-arch support: No (single-arch image, amd64 only)

## References

- [GitHub Repository](https://github.com/GoogleCloudPlatform/cloud-run-mcp)
- [Google Cloud Run Documentation](https://cloud.google.com/run/docs)
- [Container Image](https://quay.io/repository/mcp-servers/googlecloudplatform-cloud-run-mcp-1)
- [npm Package](https://www.npmjs.com/package/@google-cloud/cloud-run-mcp)
