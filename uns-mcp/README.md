# Unstructured API MCP Server

## Overview

The Unstructured API MCP Server enables AI assistants to set up and interact with unstructured data processing workflows on the Unstructured platform. It manages source connectors, destination connectors, processing workflows, and includes web crawling capabilities via Firecrawl integration.

**Provider**: Unstructured.io
**License**: Unknown (not specified in repository)
**Language**: Python 3.12+
**Base Image**: UBI8 Python 3.12

## Capabilities

### Tools (20 total)

#### Source Management (5)

| Tool | Access Type | Description |
|------|------------|-------------|
| `list_sources` | read_only | List all source connectors |
| `get_source` | read_only | Get details of a specific source |
| `create_source` | read_write | Create a source (S3, Azure, Google Drive, OneDrive, Salesforce, SharePoint) |
| `update_source` | read_write | Update an existing source |
| `delete_source` | read_write | Delete a source connector |

#### Destination Management (5)

| Tool | Access Type | Description |
|------|------------|-------------|
| `list_destinations` | read_only | List all destination connectors |
| `get_destination` | read_only | Get details of a specific destination |
| `create_destination` | read_write | Create a destination (S3, Weaviate, Pinecone, AstraDB, MongoDB, Neo4j, Databricks) |
| `update_destination` | read_write | Update an existing destination |
| `delete_destination` | read_write | Delete a destination connector |

#### Workflow Operations (6)

| Tool | Access Type | Description |
|------|------------|-------------|
| `list_workflows` | read_only | List all workflows |
| `create_workflow` | read_write | Create a data processing workflow |
| `run_workflow` | execute | Run a workflow |
| `update_workflow` | read_write | Update an existing workflow |
| `delete_workflow` | read_write | Delete a workflow |
| `list_workflows_with_finished_jobs` | read_only | List workflows with completed jobs |

#### Firecrawl Integration (4)

| Tool | Access Type | Description |
|------|------------|-------------|
| `invoke_firecrawl_crawlhtml` | execute | Crawl web pages and extract HTML |
| `invoke_firecrawl_llmtxt` | execute | Generate LLM-optimized text from web content |
| `check_firecrawl_job_status` | read_only | Check Firecrawl job status |
| `cancel_firecrawl_job` | execute | Cancel a running Firecrawl job |

### Transport Modes

| Transport | Port | Endpoint | Status |
|-----------|------|----------|--------|
| stdio | N/A | N/A | Default |
| SSE | 8080 | `/sse` | Supported (Recommended for OpenShift) |

## Deployment

This server supports SSE transport, making it suitable for OpenShift deployment.

### Container Image

```
quay.io/mcp-servers/uns-mcp:10-01-2025@sha256:693b96b2ef13c078951052bbf40d84f99de21df9faa28ddfe3e44420cd8fd414
```

### Prerequisites

- Unstructured API key (`UNSTRUCTURED_API_KEY`)
- Optional: Credentials for specific source/destination connectors
- Optional: Firecrawl API key for web crawling features

### OpenShift Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for the complete deployment guide.

#### Quick Start

```bash
# Create namespace
oc new-project mcp-servers

# Create secret with Unstructured API key
oc create secret generic uns-mcp-credentials \
  --from-literal=unstructured-api-key=YOUR_UNSTRUCTURED_API_KEY \
  -n mcp-servers

# Deploy all resources
oc apply -f configmap.yaml -n mcp-servers
oc apply -f deployment.yaml -n mcp-servers
oc apply -f service.yaml -n mcp-servers
oc apply -f networkpolicy.yaml -n mcp-servers

# Verify
oc get pods -n mcp-servers -w
```

## Configuration

### Required Environment Variables

| Variable | Type | Description |
|----------|------|-------------|
| `UNSTRUCTURED_API_KEY` | Secret | Unstructured platform API key |

### Optional Environment Variables (Connector Credentials)

| Variable | Type | Description |
|----------|------|-------------|
| `AWS_KEY` | Secret | AWS access key for S3 |
| `AWS_SECRET` | Secret | AWS secret key for S3 |
| `WEAVIATE_CLOUD_API_KEY` | Secret | Weaviate API key |
| `ASTRA_DB_APPLICATION_TOKEN` | Secret | AstraDB token |
| `MONGO_DB_CONNECTION_STRING` | Secret | MongoDB connection string |
| `NEO4J_PASSWORD` | Secret | Neo4j password |
| `DATABRICKS_CLIENT_ID` | Secret | Databricks client ID |
| `DATABRICKS_CLIENT_SECRET` | Secret | Databricks client secret |
| `FIRECRAWL_API_KEY` | Secret | Firecrawl API key |
| `LOG_LEVEL` | Config | Debug output level |

## Security

- **API Key Authentication**: UNSTRUCTURED_API_KEY required for all operations
- **Connector Credentials**: Each connector type requires its own authentication
- **No Read-Only Mode**: Server manages workflows and connectors (CRUD operations)
- **Credential Management**: All secrets stored in Kubernetes Secrets

## Architecture Support

| Architecture | Supported |
|-------------|-----------|
| linux/amd64 | Yes (confirmed) |

## References

See [references.md](references.md) for all resource links.

## Research Notes

See [notes.md](notes.md) for detailed research findings.
