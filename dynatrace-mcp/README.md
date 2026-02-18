# Dynatrace MCP Server

## Overview

The Dynatrace MCP Server enables AI assistants to interact with the Dynatrace observability platform via the Model Context Protocol (MCP). It brings real-time observability data -- logs, events, spans, metrics, problems, and security findings -- directly into development workflows and AI tools.

- **Provider**: Dynatrace
- **License**: MIT (open source, community-supported)
- **Version**: 1.4.0 (latest stable, released 2025-02-16)
- **Repository**: https://github.com/dynatrace-oss/dynatrace-mcp
- **Transport**: stdio (default), HTTP (for remote/OpenShift deployment)
- **npm Package**: `@dynatrace-oss/dynatrace-mcp-server`

## Deployment Suitability

**SUITABLE for OpenShift deployment** -- The server supports HTTP transport mode via the `--http` flag, enabling remote network-based access.

> **Note**: The Quay.io container image (`quay.io/mcp-servers/dynatrace-mcp`) is currently broken (HTTP 500 errors on blob fetch for both available tags). Deployment requires building from source or using a Node.js base image with the npm package.

## Capabilities

### Data Query & Analysis (Read-Only)
| Tool | Description |
|------|-------------|
| `execute_dql` | Query Dynatrace using DQL or natural language; retrieves logs, events, spans, metrics |
| `list_documents` | Retrieve Notebooks, Dashboards, and Launchpads |
| `read_document` | Access a specific Dynatrace document |
| `list_problems` | Identify service issues from monitored infrastructure |
| `get_problem_details` | Deep-dive into specific problems |
| `list_security_problems` | Track vulnerabilities and security events |
| `get_security_problem_details` | Analyze specific security findings |
| `get_entity_details` | Retrieve info about monitored services, hosts, apps |
| `get_entity_ownership` | Identify responsible teams/owners |

### Write & Execute Operations
| Tool | Description |
|------|-------------|
| `create_document` | Generate new documents in Dynatrace |
| `send_slack_message` | Notify teams via Slack integration |
| `send_email` | Distribute alerts and notifications |
| `send_event` | Transmit custom event data to Dynatrace |
| `setup_notification_workflow` | Configure AutomationEngine workflows |

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `DT_ENVIRONMENT` | config | Dynatrace Platform URL (e.g., `https://abc12345.apps.dynatrace.com`) |

### Authentication (choose one method)

| Variable | Type | Description |
|----------|------|-------------|
| `DT_PLATFORM_TOKEN` | secret | Dynatrace Platform API token |
| `OAUTH_CLIENT_ID` | secret | OAuth client ID (use with OAUTH_CLIENT_SECRET) |
| `OAUTH_CLIENT_SECRET` | secret | OAuth client secret (use with OAUTH_CLIENT_ID) |

### Optional Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `DT_SSO_URL` | config | Override SSO endpoint |
| `DT_GRAIL_QUERY_BUDGET_GB` | config | Session query budget in GB (default: 1000) |
| `SLACK_CONNECTION_ID` | secret | Slack integration identifier |
| `HTTPS_PROXY` | config | Corporate HTTPS proxy URL |
| `HTTP_PROXY` | config | Corporate HTTP proxy URL |
| `NO_PROXY` | config | Hosts to exclude from proxy |

### Required Dynatrace API Scopes

- `app-engine:apps:run`
- `storage:buckets:read`, `storage:logs:read`, `storage:metrics:read`, `storage:spans:read`, `storage:events:read`, `storage:entities:read`
- `automation:workflows:read`, `automation:workflows:write`
- `document:documents:read`, `document:documents:write`
- `davis-copilot:nl2dql:execute`, `davis-copilot:dql2nl:execute`
- `email:emails:send`
- `ownership:ownership-entities:read`

## Deployment

### OpenShift Deployment (HTTP Transport)

The server runs in HTTP mode with these command arguments:

```
node dist/index.js --http --port 8585 --host 0.0.0.0
```

Since the Quay.io image is currently broken, build from the upstream Dockerfile:

```bash
# Clone the repository
git clone https://github.com/dynatrace-oss/dynatrace-mcp.git
cd dynatrace-mcp

# Build the container image
podman build -t quay.io/your-org/dynatrace-mcp:1.4.0 .

# Push to your registry
podman push quay.io/your-org/dynatrace-mcp:1.4.0
```

Then apply the OpenShift manifests:

```bash
# Create namespace
oc new-project mcp-servers

# Create secrets (fill in your values)
oc apply -f secret-template.yaml

# Create configmap
oc apply -f configmap.yaml

# Create deployment and service
oc apply -f deployment.yaml
oc apply -f service.yaml

# Create network policy
oc apply -f networkpolicy.yaml
```

### Local Development (stdio)

```bash
npx -y @dynatrace-oss/dynatrace-mcp-server@latest
```

With environment:

```bash
DT_ENVIRONMENT=https://your-env.apps.dynatrace.com \
DT_PLATFORM_TOKEN=your-token \
npx -y @dynatrace-oss/dynatrace-mcp-server@latest
```

## Security

- Authentication required via platform token or OAuth credentials
- API scopes control access to specific Dynatrace features
- DQL query budget prevents unexpected Grail consumption costs
- Runs as non-root `node` user in container
- No privileged access required
- NetworkPolicy recommended to restrict ingress/egress

## Cost Considerations

DQL queries incur Dynatrace Grail consumption charges based on GB scanned. The `DT_GRAIL_QUERY_BUDGET_GB` environment variable (default: 1000 GB) sets a session budget with an 80% warning threshold.

## Architecture Support

- `linux/amd64` (confirmed from Quay manifest and upstream Dockerfile)
- `linux/arm64` (supported via npm package / Node.js runtime)
- Multi-arch manifest: No (single architecture in Quay image)

## Known Issues

1. **Quay.io image broken**: Both tags (`10-01-2025`, `10-2-2025`) return HTTP 500 errors when pulling or inspecting config blobs. Workaround: build from source Dockerfile.
2. **Community-supported**: This is not officially supported by Dynatrace. Issues go through GitHub.
3. **Grail costs**: DQL queries consume Grail resources which may have billing implications.

## References

- [Dynatrace Hub Page](https://www.dynatrace.com/hub/detail/dynatrace-mcp-server/)
- [GitHub Repository](https://github.com/dynatrace-oss/dynatrace-mcp)
- [Releases](https://github.com/dynatrace-oss/dynatrace-mcp/releases)
- [npm Package](https://www.npmjs.com/package/@dynatrace-oss/dynatrace-mcp-server)
- [Quay.io Image](https://quay.io/repository/mcp-servers/dynatrace-mcp) (currently broken)
