# ocp-mcp-servers-research

Research, documentation, and OpenShift deployment artifacts for [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) servers from the [Red Hat MCP Server Catalog](https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers).

## Purpose

This repository evaluates each MCP server in the Red Hat catalog for OpenShift deployment suitability. For each server, the research covers:

- **Transport validation** -- whether the server supports HTTP/SSE (required for OpenShift) or stdio-only (local use only)
- **Container image inspection** -- tag discovery, SHA256 digest pinning, architecture support
- **OpenShift deployment testing** -- manifests applied and validated on a live cluster
- **Security assessment** -- credential requirements, read-only modes, license review

## MCP Server Status

### Red Hat Partner MCP Servers (23 evaluated)

| Server | Provider | Transport | Tools | OCP Deploy | Arch | Status | Notes | Docs |
|--------|----------|-----------|------:|:----------:|------|--------|-------|:----:|
| [Alibaba Cloud OPS](alibaba-cloud-ops-mcp-server/) | Alibaba | SSE/HTTP | 38 | Yes | amd64 | Validated | `--transport sse`; tested on OpenShift | [Deploy](alibaba-cloud-ops-mcp-server/DEPLOYMENT.md) |
| [AWS API](aws-api-mcp-server/) | AWS | stdio | - | No | amd64 | Deferred | stdio-only, HTTP planned | [README](aws-api-mcp-server/README.md) |
| [Cloudera Iceberg](iceberg-mcp-server/) | Cloudera | HTTP/SSE | 8 | Yes | amd64 | Validated | Tested on OpenShift | [Deploy](iceberg-mcp-server/DEPLOYMENT.md) |
| [Confluent Kafka](mcp-confluent/) | Confluent | SSE | 46 | Yes | amd64 | Validated | Requires Confluent Cloud; dual-transport bug (SSE-only workaround) | [Deploy](mcp-confluent/DEPLOYMENT.md) |
| [Couchbase](mcp-server-couchbase/) | Couchbase | HTTP/SSE | 23 | Yes | amd64 | Ready | Needs credentials; read-only default | [Deploy](mcp-server-couchbase/DEPLOYMENT.md) |
| [CrowdStrike Falcon](https://github.com/CrowdStrike/falcon-mcp) | CrowdStrike | - | - | No | N/A | Deferred | No container image available | - |
| [CyberArk SCA](https://docs.cyberark.com/sca/latest/en/content/automation/sca-mcp-server.htm) | CyberArk | - | - | No | N/A | Deferred | No container image available | - |
| [Dynatrace](dynatrace-mcp/) | Dynatrace | HTTP | 14 | Yes | amd64 | Ready | Needs credentials (DT_PLATFORM_TOKEN or OAuth) | [Deploy](dynatrace-mcp/DEPLOYMENT.md) |
| [Elasticsearch](mcp-server-elasticsearch/) | Elastic | HTTP | 5 | Yes | amd64 | Validated | **Deprecated** -- superseded by Agent Builder MCP (9.2.0+) | [Deploy](mcp-server-elasticsearch/DEPLOYMENT.md) |
| [Postgres MCP Pro](edb-postgres-mcp/) | EnterpriseDB | HTTP/SSE | 10 | Yes | amd64 | Ready | Needs DATABASE_URI; restricted/unrestricted modes | [Deploy](edb-postgres-mcp/DEPLOYMENT.md) |
| [GitLab](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server/) | GitLab | - | - | No | N/A | Deferred | No container image available | - |
| [Cloud Run](cloud-run-mcp/) | Google | HTTP/SSE | 7 | Yes | amd64 | Validated | 4 remote / 3 local-only tools; non-UBI base; needs GCP credentials | [Deploy](cloud-run-mcp/DEPLOYMENT.md) |
| [Terraform](terraform-mcp-server/) | HashiCorp | HTTP | 46 | Yes | amd64 | Ready | **Beta software**; default toolset (registry) needs no auth | [Deploy](terraform-mcp-server/DEPLOYMENT.md) |
| [JFrog](jfrog-mcp-jfrog/) | JFrog | SSE | 31 | Yes | amd64 | Validated | Hosted alternative at `<platform-url>/mcp` | [Deploy](jfrog-mcp-jfrog/DEPLOYMENT.md) |
| [MariaDB](mariadb-mcp/) | MariaDB | HTTP/SSE | 11 | Yes | amd64 | Ready | ~8GB image (bundled HuggingFace models); vector search support | [Deploy](mariadb-mcp/DEPLOYMENT.md) |
| [Azure](azure-mcp-server/) | Microsoft | HTTP | 50+ | Yes | amd64, arm64 | Ready | MCR image recommended over Quay; Entra ID auth | [Deploy](azure-mcp-server/DEPLOYMENT.md) |
| [Azure DevOps](azure-devops-mcp/) | Microsoft | stdio | ~30 | No | amd64 | Deferred | stdio-only by design (local security model) | [README](azure-devops-mcp/README.md) |
| [MongoDB](mongodb-mcp-server/) | MongoDB | HTTP | 39 | Yes | amd64 | Ready | Atlas + database tools; read-only mode available | [Deploy](mongodb-mcp-server/DEPLOYMENT.md) |
| [MuleSoft](mulesoft-mcp-server/) | MuleSoft | stdio | ~15 | No | amd64 | Deferred | stdio-only; proprietary (Anypoint Platform subscription) | [README](mulesoft-mcp-server/README.md) |
| [Prisma AIRS](prisma-airs-mcp/) | Palo Alto Networks | HTTP | 1 | Yes | amd64 | Ready | Security relay/proxy (not a data server); Polyform license (not OSS) | [Deploy](prisma-airs-mcp/DEPLOYMENT.md) |
| [Redis](redis-mcp/) | Redis | stdio | ~20 | No | amd64 | Deferred | stdio-only (HTTP planned); catalog image URI is incorrect | [README](redis-mcp/README.md) |
| [Unstructured API](uns-mcp/) | Unstructured | SSE | 20 | Blocked | amd64 | Image Issue | UV cache permission error under OpenShift restricted SCC | [Deploy](uns-mcp/DEPLOYMENT.md) |
| [YugabyteDB](yugabytedb-mcp-server/) | Yugabyte | HTTP | 2 | Yes | amd64 | Validated | Required 4 deployment fixes; runtime PyPI dependency install | [Deploy](yugabytedb-mcp-server/DEPLOYMENT.md) |

### Red Hat Official MCP Servers (not yet evaluated)

The following Red Hat MCP servers are expected to be part of the catalog but have not been evaluated in this research:

- **OpenShift MCP Server** -- Official Red Hat MCP server for OpenShift operations
- **Ansible MCP Server** -- Official Red Hat MCP server for Ansible automation

### Status Legend

| Status | Meaning |
|--------|---------|
| **Validated** | Deployed and tested on OpenShift |
| **Ready** | Manifests created, deployment needs credentials |
| **Deferred** | Not deployable (stdio-only or no container image) |
| **Image Issue** | Container image incompatible with OpenShift |

## Key Findings

- **14 of 23 servers** support HTTP/SSE and have OpenShift deployment manifests
- **7 servers deferred** -- 4 stdio-only, 3 have no container image
- **1 server blocked** by an image compatibility issue (Unstructured API -- OpenShift SCC permissions)
- **All images are amd64-only** (Azure has multi-arch via MCR but not via Quay)
- **Elasticsearch is deprecated** by Elastic in favor of Agent Builder MCP
- **Terraform is beta** -- HashiCorp states "Do not use in production environments"
- **Prisma AIRS** uses a non-OSS license (Polyform Internal Use) requiring legal review
- **Red Hat catalog error**: Redis entry incorrectly references the Unstructured API container image

## Repository Structure

```
ocp-mcp-servers-research/
├── README.md                     # This file
├── CLAUDE.md                     # Claude Code project instructions
├── plan.md                       # Research plan and tracking
├── mcp_servers_catalog.json      # Complete catalog data (23 servers)
├── SKILLS.md                     # Claude Code skill documentation
├── ARCHITECTURE_TRACKING.md      # Architecture support reference
├── IMAGE_DISCOVERY.md            # Container image discovery process
├── TRANSPORT_VALIDATION.md       # Transport mode validation process
├── .claude/skills/               # Claude Code invocable skills
│   ├── researching-mcp-servers/
│   ├── validating-mcp-transports/
│   ├── discovering-mcp-images/
│   ├── tracking-mcp-architectures/
│   └── deploying-mcp-openshift/
└── <server-name>/                # Per-server directory
    ├── README.md                 # Server overview and research
    ├── metadata.yaml             # McpServer schema YAML
    ├── deployment.yaml           # OpenShift Deployment manifest
    ├── service.yaml              # OpenShift Service manifest
    ├── configmap.yaml            # Non-sensitive configuration
    ├── secret-template.yaml      # Secret template (placeholder values)
    ├── networkpolicy.yaml        # Network isolation policy
    ├── DEPLOYMENT.md             # Deployment guide
    ├── references.md             # Links and references
    └── notes.md                  # Research findings
```

## Claude Code Skills

This project uses [Claude Code](https://claude.ai/code) skills to standardize the research and deployment workflow:

| Skill | Purpose |
|-------|---------|
| `researching-mcp-servers` | Orchestrates complete Phase 1 research for a server |
| `validating-mcp-transports` | Validates transport mode (stdio/HTTP/SSE) before deployment |
| `discovering-mcp-images` | Discovers container image tags and SHA256 digests |
| `tracking-mcp-architectures` | Identifies supported CPU architectures |
| `deploying-mcp-openshift` | Creates production-ready OpenShift deployment manifests |

See [SKILLS.md](SKILLS.md) for detailed skill documentation.

## Deployment Quick Start

For any server with a `DEPLOYMENT.md`, deploy to OpenShift with:

```bash
# Set the target namespace
oc project mcp-servers

# Apply manifests (example: MongoDB)
oc apply -f mongodb-mcp-server/configmap.yaml
oc apply -f mongodb-mcp-server/deployment.yaml
oc apply -f mongodb-mcp-server/service.yaml
oc apply -f mongodb-mcp-server/networkpolicy.yaml

# Create secret with real credentials (edit template first)
cp mongodb-mcp-server/secret-template.yaml mongodb-mcp-server/secret.yaml
# Edit secret.yaml with base64-encoded credentials
oc apply -f mongodb-mcp-server/secret.yaml
```

See each server's [DEPLOYMENT.md](mongodb-mcp-server/DEPLOYMENT.md) for server-specific instructions.
