# MCP Server Deployment Research and Testing Plan

## Project Overview

This plan outlines the research and testing phases for exploring and deploying Model Context Protocol (MCP) servers to OpenShift clusters. Each MCP server will be thoroughly researched, documented, containerized (if needed), and tested for OpenShift compatibility.

**Source List**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers

---

## MCP Servers to Research and Deploy

All 25 MCP servers are from strategic Red Hat partners as listed in the official Red Hat catalog. Complete details available in [mcp_servers_catalog.json](mcp_servers_catalog.json).

### Red Hat Partner MCP Servers

1. **Alibaba Cloud OPS MCP Server**
   - **ID**: `alibaba-cloud-ops-mcp-server`
   - **Provider**: Alibaba
   - **Repository**: https://github.com/aliyun/alibaba-cloud-ops-mcp-server
   - **Container**: http://quay.io/mcp-servers/alibaba-cloud-ops-mcp-server
   - **Description**: Manage the lifecycle of your Alibaba Cloud resources with CloudOps Orchestration Service and Alibaba Cloud OpenAPI

2. **AWS API MCP Server**
   - **ID**: `aws-api-mcp-server`
   - **Provider**: AWS
   - **Container**: https://quay.io/mcp-servers/awslabs/aws-api-mcp-server
   - **Documentation**: https://awslabs.github.io/mcp/servers/aws-api-mcp-server/
   - **Description**: Enable AI assistants to interact with AWS services and resources through AWS CLI commands

3. **Cloudera Iceberg MCP Server**
   - **ID**: `iceberg-mcp-server`
   - **Provider**: Cloudera
   - **Repository**: https://github.com/cloudera/iceberg-mcp-server
   - **Container**: http://quay.io/mcp-servers/iceberg-mcp-server
   - **Description**: Enable AI on the open data lakehouse

4. **Confluent Kafka MCP Server**
   - **ID**: `mcp-confluent`
   - **Provider**: Confluent
   - **Repository**: https://github.com/confluentinc/mcp-confluent
   - **Container**: http://quay.io/mcp-servers//mcp-confluent
   - **Description**: Interact with Confluent Kafka and Confluent Cloud REST APIs

5. **Couchbase MCP Server**
   - **ID**: `mcp-server-couchbase`
   - **Provider**: Couchbase
   - **Repository**: https://github.com/Couchbase-Ecosystem/mcp-server-couchbase
   - **Container**: http://quay.io/mcp-servers//mcp-server-couchbase
   - **Description**: Allow LLMs to directly interact with Couchbase clusters

6. **CrowdStrike Falcon MCP**
   - **ID**: `falcon-mcp`
   - **Provider**: CrowdStrike
   - **Repository**: https://github.com/CrowdStrike/falcon-mcp
   - **Container**: Not available
   - **Description**: Connect AI agents with the CrowdStrike Falcon platform and power intelligent security analysis in your agentic workflows

7. **CyberArk SCA MCP Server**
   - **ID**: `cyberark-sca-mcp-server`
   - **Provider**: CyberArk
   - **Documentation**: https://docs.cyberark.com/sca/latest/en/content/automation/sca-mcp-server.htm
   - **Container**: Not available
   - **Description**: Enable secure, dynamic access control for cloud resources in developer and AI-driven workflows

8. **Dynatrace MCP Server**
   - **ID**: `dynatrace-mcp`
   - **Provider**: Dynatrace
   - **Documentation**: https://www.dynatrace.com/hub/detail/dynatrace-mcp-server/
   - **Container**: http://quay.io/mcp-servers//dynatrace-mcp
   - **Description**: AI Assistants can interact with the Dynatrace observability platform, bringing real-time observability data directly into your development workflow

9. **Elasticsearch MCP Server**
   - **ID**: `mcp-server-elasticsearch`
   - **Provider**: Elastic
   - **Repository**: https://github.com/elastic/mcp-server-elasticsearch
   - **Container**: http://quay.io/mcp-servers/mcp-server-elasticsearch
   - **Description**: Connect agents to your Elasticsearch data and interact with your Elasticsearch indices through natural language conversations

10. **Postgres MCP Pro**
    - **ID**: `edb-postgres-mcp`
    - **Provider**: EnterpriseDB
    - **Repository**: https://github.com/EnterpriseDB/postgres-mcp
    - **Container**: http://quay.io/mcp-servers/edb-postgres-mcp
    - **Description**: Allow AI models to provide intelligent assistance to manage and optimize PostgreSQL databases

11. **GitLab MCP Server**
    - **ID**: `gitlab-mcp-server`
    - **Provider**: GitLab
    - **Documentation**: https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server/
    - **Container**: Not available
    - **Description**: Enable AI tools to securely access GitLab project data, manage issues, and perform repository operations via OAuth 2.0

12. **Cloud Run MCP Server**
    - **ID**: `cloud-run-mcp`
    - **Provider**: Google
    - **Repository**: https://github.com/GoogleCloudPlatform/cloud-run-mcp
    - **Container**: http://quay.io/mcp-servers/googlecloudplatform-cloud-run-mcp-1
    - **Description**: Deploy code to Google Cloud Run

13. **Terraform MCP Server**
    - **ID**: `terraform-mcp-server`
    - **Provider**: HashiCorp
    - **Documentation**: https://developer.hashicorp.com/terraform/docs/tools/mcp-server
    - **Container**: http://quay.io/mcp-servers/terraform-mcp-server
    - **Description**: Gain real-time access to current Terraform provider documentation, modules, and policies from the Terraform registry

14. **JFrog MCP Server**
    - **ID**: `jfrog-mcp-jfrog`
    - **Provider**: JFrog
    - **Documentation**: https://jfrog.com/help/r/jfrog-integrations-documentation/jfrog-mcp-server
    - **Container**: http://quay.io/mcp-servers/jfrog-mcp-jfrog
    - **Description**: Enable repository management, build tracking, release lifecycle management, and more

15. **MCP MariaDB Server**
    - **ID**: `mariadb-mcp`
    - **Provider**: MariaDB
    - **Repository**: https://github.com/mariadb/mcp
    - **Container**: http://quay.io/mcp-servers/mariadb-mcp
    - **Description**: A standard interface for managing and querying MariaDB databases

16. **Azure MCP Server**
    - **ID**: `azure-mcp-server`
    - **Provider**: Microsoft
    - **Documentation**: https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/
    - **Container**: http://quay.io/mcp-servers/azure-mcp-server
    - **Description**: Get access to key Azure services and tools like Azure Storage, Cosmos DB, the Azure CLI, and more

17. **Azure DevOps MCP Server**
    - **ID**: `azure-devops-mcp`
    - **Provider**: Microsoft
    - **Documentation**: https://learn.microsoft.com/en-us/azure/devops/mcp-server/mcp-server-overview
    - **Container**: http://quay.io/mcp-servers/azure-devops-mcp
    - **Description**: Interact with Azure DevOps services like repositories, work items, builds, releases, test plans, and code search

18. **MongoDB MCP Server**
    - **ID**: `mongodb-mcp-server`
    - **Provider**: MongoDB
    - **Documentation**: https://www.mongodb.com/docs/mcp-server/get-started/
    - **Container**: http://quay.io/mcp-servers/mongodb-mcp-server
    - **Description**: Interact with MongoDB databases and MongoDB Atlas

19. **MuleSoft MCP Server**
    - **ID**: `mulesoft-mcp-server`
    - **Provider**: MuleSoft
    - **Documentation**: https://docs.mulesoft.com/mulesoft-mcp-server/
    - **Container**: http://quay.io/mcp-servers/mulesoft-mcp-server
    - **Description**: Facilitate interaction between large language models (LLMs) and the Mulesoft Anypoint Platform

20. **Prisma AIRS MCP Server**
    - **ID**: `prisma-airs-mcp`
    - **Provider**: Palo Alto Networks
    - **Documentation**: https://docs.paloaltonetworks.com/ai-runtime-security/activation-and-onboarding/prisma-airs-mcp-server-for-centralized-ai-agent-security
    - **Container**: http://quay.io/mcp-servers/prisma-airs-mcp
    - **Description**: Real-time AI threat protection for MCP clients, built with the Prisma AIRS AI Runtime API Intercept

21. **Redis MCP**
    - **ID**: `redis-mcp`
    - **Provider**: Redis
    - **Documentation**: https://redis.io/docs/latest/integrate/redis-mcp/
    - **Container**: http://quay.io/mcp-servers/uns-mcp
    - **Description**: Enable AI-driven workflows to interact with structured and unstructured data in Redis

22. **Unstructured API MCP Server**
    - **ID**: `uns-mcp`
    - **Provider**: Unstructured
    - **Repository**: https://github.com/Unstructured-IO/UNS-MCP
    - **Container**: http://quay.io/mcp-servers/uns-mcp
    - **Description**: Set up and interact with your unstructured data processing workflows in the Unstructured platform

23. **YugabyteDB MCP Server**
    - **ID**: `yugabytedb-mcp-server`
    - **Provider**: Yugabyte
    - **Repository**: https://github.com/yugabyte/yugabytedb-mcp-server
    - **Container**: http://quay.io/mcp-servers/yugabytedb-mcp-server
    - **Description**: LLMs can interact directly with your YugabyteDB database
    - 
24. **Oracle OCI Cloud MCP Server** ✅
    - **ID**: `oci-cloud-mcp-server`
    - **Provider**: Oracle
    - **Repository**: https://github.com/oracle/mcp/tree/main/src/oci-cloud-mcp-server
    - **Container**: https://quay.io/mcp-servers/oracle/oci-cloud-mcp-server:2026-03-17@sha256:8995e6ce6bb0fc98dbe28fdbeac007ef7280345de96dd297e0311b4e252e0284
    - **Description**: This server provides tools to interact with Oracle Cloud Infrastructure (OCI) services using the official OCI Python SDK directly (no OCI CLI subprocess calls).
25. **PG Airman MCP** ✅
    - **ID**: `pg-airman-mcp`
    - **Provider**: EnterpriseDB
    - **Repository**: https://github.com/EnterpriseDB/pg-airman-mcp
    - **Container**: docker.io/enterprisedb/pg-airman-mcp:1.0.0@sha256:7369df0b52c020bde202c739f913e4fae879c700488aece97b04fff5675d3442
    - **Transport**: SSE, HTTP (OpenShift-ready)
    - **Description**: Open-source MCP server supporting AI agents throughout the complete PostgreSQL database development lifecycle—database health analysis, index tuning, query optimization, schema intelligence, and safe SQL execution with OAuth 2.0 authentication support.

---

## Research Phase

### Phase 1: Discovery and Documentation (Per Server)

**Objective**: Gather comprehensive information about each MCP server

#### Tasks:

1. **Repository Analysis**
   - [ ] Clone or access the source repository
   - [ ] Review README and documentation
   - [ ] Identify the programming language and runtime requirements
   - [ ] Review license and support model
   - [ ] Note version information and release cadence

2. **Tool Discovery**
   - [ ] Enumerate all tools exposed by the MCP server
   - [ ] Document each tool's name, description, and purpose
   - [ ] Classify tool access types (read_only, read_write, execute)
   - [ ] Document tool parameters (name, type, required/optional)

3. **Container Analysis**
   - [ ] Verify container image availability and location
   - [ ] Pull and inspect container image (use specific tag/SHA, not latest)
   - [ ] Document base image (preferably Red Hat UBI)
   - [ ] **Document supported architectures** (amd64, arm64, s390x, ppc64le, etc.)
   - [ ] Note if multi-architecture support is available
   - [ ] Identify entrypoint, command, and default arguments
   - [ ] Note exposed ports and protocols

4. **Configuration Requirements**
   - [ ] Identify required environment variables
   - [ ] Identify optional environment variables with defaults
   - [ ] Document secrets management requirements (API keys, tokens, credentials)
   - [ ] Note configuration files or ConfigMap requirements
   - [ ] Identify persistent storage needs

5. **Runtime Requirements**
   - [ ] Document transport types supported (stdio, SSE, HTTP)
   - [ ] Identify network requirements and external dependencies
   - [ ] Note filesystem requirements (read-only vs writable)
   - [ ] Document resource requirements (CPU, memory, GPU if applicable)
   - [ ] Identify health check endpoints (liveness, readiness)

6. **Security Analysis**
   - [ ] Review security scanning status (SAST)
   - [ ] Verify source authenticity
   - [ ] Document secure endpoint requirements (TLS/HTTPS)
   - [ ] Identify whether all tools are read-only or include write operations
   - [ ] Note any privileged access requirements

#### Acceptance Criteria (Research Phase):

- [ ] Complete `README.md` in server directory with:
  - Server overview and purpose
  - Provider information
  - Version and license details
  - Links to all relevant resources

- [ ] Complete `metadata.yaml` following McpServer schema with:
  - All required fields populated (id, name, toolCount)
  - Complete tools array with all exposed tools
  - RuntimeMetadata section with deployment guidance
  - SecurityIndicators section completed
  - Artifacts array with container image URIs

- [ ] Complete `references.md` with:
  - Repository URL
  - Documentation URLs
  - Container registry URLs
  - Related projects or dependencies
  - Community resources (Slack, Discord, mailing lists)

- [ ] Complete `notes.md` with:
  - Research findings and observations
  - Known issues or limitations
  - Questions requiring clarification
  - Decisions made during research

---

## Testing Phase

### Phase 2: Local Container Testing

**Objective**: Verify the container image runs correctly in isolation

#### Tasks:

1. **Container Pull and Inspection**
   - [ ] Pull container image from registry
   - [ ] Inspect image metadata and layers
   - [ ] Verify base image (Red Hat UBI preferred)
   - [ ] Check for security vulnerabilities (if scanning available)

2. **Local Container Execution**
   - [ ] Run container with default configuration
   - [ ] Verify server starts without errors
   - [ ] Test with minimal required environment variables
   - [ ] Test with full configuration options
   - [ ] Validate log output and error messages

3. **Tool Validation**
   - [ ] Verify all documented tools are available
   - [ ] Test each tool with sample inputs (safe/read-only operations only)
   - [ ] Validate tool responses and error handling
   - [ ] Document any tools that require external service access

#### Acceptance Criteria (Local Testing):

- [ ] Container successfully pulls from registry
- [ ] Container starts without errors with minimal configuration
- [ ] Server responds to health checks (if applicable)
- [ ] All documented tools are enumerable
- [ ] Basic tool functionality verified (read-only operations)
- [ ] Local testing notes documented in `notes.md`

---

### Phase 3: OpenShift Deployment Testing

**Objective**: Deploy and validate MCP server on OpenShift cluster

#### Tasks:

1. **Manifest Creation**
   - [ ] Create `deployment.yaml` with:
     - Deployment resource definition
     - Container image reference
     - Environment variable configuration (from ConfigMaps/Secrets)
     - Resource requests and limits (based on runtimeMetadata.recommendedResources)
     - Health probes (liveness and readiness)
     - Volume mounts (if required)

   - [ ] Create `service.yaml` with:
     - Service resource definition
     - Port mappings (using non-conflicting ports)
     - Service type (ClusterIP, NodePort, or LoadBalancer)
     - Selector labels matching Deployment

2. **Secrets and ConfigMaps**
   - [ ] Create Secret for sensitive configuration
     - API keys, tokens, credentials
     - External service authentication
   - [ ] Create ConfigMap for non-sensitive configuration
     - Application settings
     - Feature flags
     - Optional parameters

3. **OpenShift Deployment**
   - [ ] Create project/namespace for testing
   - [ ] Apply ConfigMap and Secret resources
   - [ ] Apply Deployment resource
   - [ ] Apply Service resource
   - [ ] Verify pod status and readiness

4. **Deployment Validation**
   - [ ] Verify pod is running and ready
   - [ ] Check pod logs for errors or warnings
   - [ ] Verify health probes are passing
   - [ ] Test service connectivity within cluster
   - [ ] Validate resource consumption matches expectations

5. **Functional Testing**
   - [ ] Connect to MCP server via service endpoint
   - [ ] Enumerate available tools
   - [ ] Execute safe read-only tool operations
   - [ ] Verify tool responses are correct
   - [ ] Test error handling and edge cases
   - [ ] Validate security boundaries (ensure no unauthorized access)

6. **Integration Testing**
   - [ ] Test MCP server with AI client (if available)
   - [ ] Verify tool invocation from AI agent
   - [ ] Validate end-to-end workflows
   - [ ] Test concurrent requests (if applicable)
   - [ ] Monitor resource usage under load

7. **Documentation Updates**
   - [ ] Document deployment process and any issues encountered
   - [ ] Update `deployment.yaml` with final configuration
   - [ ] Update `service.yaml` with final configuration
   - [ ] Update `README.md` with deployment instructions
   - [ ] Update `notes.md` with testing observations

#### Acceptance Criteria (OpenShift Deployment):

- [ ] Deployment successfully creates pod(s) in OpenShift cluster
- [ ] Pod status is `Running` with all containers ready
- [ ] Health probes (liveness and readiness) are passing
- [ ] Service is created and accessible within cluster
- [ ] MCP server responds to requests via service endpoint
- [ ] All documented tools are available and functional
- [ ] Resource consumption is within recommended limits
- [ ] No security vulnerabilities or misconfigurations detected
- [ ] Complete deployment manifests checked into repository
- [ ] Deployment documentation complete in `README.md`

---

## Final Deliverables (Per Server)

### Directory Structure:
```
<server-name>/
├── README.md                 # Complete deployment and usage documentation
├── metadata.yaml             # Complete McpServer schema YAML
├── deployment.yaml           # Tested OpenShift Deployment manifest
├── service.yaml             # Tested OpenShift Service manifest
├── configmap.yaml           # ConfigMap for non-sensitive configuration (if needed)
├── secret-template.yaml     # Template for Secret (values redacted)
├── references.md            # All relevant links and references
└── notes.md                 # Research findings and testing observations
```

### Quality Gates:

**Research Phase Complete When**:
- All server information documented in `metadata.yaml`
- All tools enumerated with complete specifications
- Security indicators assessed
- Runtime requirements fully documented
- References and notes complete

**Testing Phase Complete When**:
- Container tested locally and validated
- Deployment tested on OpenShift cluster
- All tools functionally verified
- Health and resource monitoring confirmed
- Documentation updated with deployment guide

**Server Complete When**:
- All acceptance criteria met for research and testing phases
- All deliverables present in server directory
- Deployment manifests tested and validated on OpenShift
- Documentation reviewed for completeness and accuracy
- Server marked as "Validated" in tracking spreadsheet

---

## Project Tracking

### Progress Tracking

Create a tracking spreadsheet or markdown table to monitor progress:

| Server Name | Research Phase | Local Testing | OpenShift Deployment | Status | Architectures | Notes |
|-------------|----------------|---------------|----------------------|--------|---------------|-------|
| Alibaba Cloud OPS | Complete | N/A | Tested | Validated | amd64 | SSE/streamable-http supported via --transport flag. 38 tools. Port 8080. Deployment validated on OpenShift (pod Running 1/1, SSE endpoint 200 OK). |
| AWS API | Complete | N/A | Failed | Deferred | amd64 | stdio-only transport - not suitable for remote deployment. HTTP support planned but not yet available. |
| Cloudera Iceberg | Complete | Pending | Tested | Validated | amd64 | HTTP/SSE supported. Manifests validated on OpenShift. Ready for production with Impala. Fixed: cache volume, startup probe. |
| Confluent Kafka | Complete | Pending | Pending | Validated | amd64 | HTTP/SSE supported. 46 tools. Manifests created. Requires Confluent Cloud. API key auth for HTTP/SSE. UBI9/Node.js 20 base. |
| Couchbase | Complete | Pending | Pending | Validated | amd64 | HTTP/SSE supported. 23 tools. Manifests created. Default port 8000. Read-only mode default. |
| CrowdStrike Falcon | Not Started | Not Started | Not Started | Deferred | N/A | No container image |
| CyberArk SCA | Not Started | Not Started | Not Started | Deferred | N/A | No container image |
| Dynatrace | Complete | Pending | Pending | Ready | amd64 | HTTP supported via --http flag. 14 tools. Image verified: `10-01-2025@sha256:f72c1d...`. Previous Quay errors were rate limiting. |
| Elasticsearch | Complete | N/A | Pending | Ready | amd64 | HTTP transport supported (port 8080, /mcp endpoint, /ping health). Deprecated by Elastic - superseded by Agent Builder MCP (9.2.0+). 5 read-only tools. Quay image has registry issues (500 on config blob). |
| Postgres MCP Pro | Complete | N/A | Pending | Ready | amd64 | HTTP/SSE supported (streamable-http on port 8000/mcp). 10 tools. Manifests created and dry-run validated. EnterpriseDB partner. MIT license. UBI9 base. |
| GitLab | Not Started | Not Started | Not Started | Deferred | N/A | No container image |
| Cloud Run | Complete | Pending | Pending | Validated | amd64 | HTTP/SSE supported. 7 tools (4 remote, 3 local-only). Port 3000. Node.js 22 base (not UBI). GCP credentials required. |
| Terraform | Complete | N/A | Pending | Ready | amd64 | HTTP transport supported (streamable-http, port 8080, /health endpoint). 46 tools in 3 toolsets (registry, registry-private, terraform). Beta software. Go binary. MPL-2.0. Default toolset is read-only, no auth. |
| JFrog | Complete | Pending | Pending | Ready | amd64 | SSE supported (port 8080, /health endpoint). 22 tools in 6 categories. Image verified: `runnable@sha256:f46eb6...`. Apache-2.0. Experimental/community. Official hosted alternative available. |
| MariaDB | Complete | N/A | Pending | Ready | amd64 | HTTP/SSE supported (port 9001/mcp). 11 tools (6 SQL + 5 vector search). Manifests created and dry-run validated. Large image (~8GB+). MIT license. UBI9 base. |
| Azure | Complete | Pending | Pending | Ready | amd64, arm64 | HTTP transport supported (latest versions). 50+ tools for 30+ Azure services. MCR image recommended (ASP.NET Alpine, multi-arch). Quay image (UBI9, Oct 2025) may lack HTTP transport. Entra ID auth. |
| Azure DevOps | Complete | N/A | N/A | Deferred | amd64 | stdio-only transport - not suitable for remote deployment. ~30 tools in domain groups. UBI9 Node.js 22 base. Local security model. |
| MongoDB | Complete | N/A | Pending | Ready | amd64 | HTTP supported (port 9002). 39 tools (13 Atlas + 4 Atlas Local + 22 DB). Manifests created and dry-run validated. Apache-2.0 license. UBI9 base. Node.js. |
| MuleSoft | Complete | N/A | N/A | Deferred | amd64 | stdio-only transport - not suitable for remote deployment. ~15 tools. Proprietary (Salesforce). UBI9 Node.js 20 base. Anypoint Platform subscription required. |
| Prisma AIRS | Complete | Pending | Pending | Ready | amd64 | HTTP supported (port 8000). Security relay/proxy - scans MCP traffic for threats. 1 native tool (pan_inline_scan). Polyform Internal Use License (not OSS). Requires Prisma AIRS subscription. Image verified: `10-06-2025@sha256:97bf03...`. |
| Redis | Complete | N/A | N/A | Deferred | amd64 | stdio-only transport (streamable-http planned). ~20 tools. MIT license. Catalog has WRONG image (lists uns-mcp). Quay.io 502 during research. |
| Unstructured API | Complete | Pending | Pending | Ready | amd64 | SSE supported (port 8080/sse). 20 tools (sources, destinations, workflows, Firecrawl). API proxy pattern. UBI8 Python 3.12. Image verified: `10-01-2025@sha256:693b96...`. Manifests created. |
| YugabyteDB | Complete | Pending | Pending | Ready | amd64 | HTTP supported (streamable-http, port 8000/mcp). 2 read-only tools. Stateless mode for k8s. UBI9 base. Apache-2.0. Image verified: `10-2-2025@sha256:c0eb11...`. |

**Status Values**:
- `Pending`: Not started
- `In Progress`: Currently being worked on
- `Blocked`: Waiting for external dependency or information
- `Testing`: In testing phase
- `Validated`: All phases complete and validated
- `Deferred`: Postponed - no container image available, not containerizing 3rd party code
- `Failed`: Unable to deploy or validate (document reason in Notes)

---

## Risk Management

### Known Risks:

1. **Container Image Availability**
   - Some servers may not have pre-built containers
   - Mitigation: Document build process for containerization

2. **External Service Dependencies**
   - Many servers require external service credentials (AWS, Alibaba Cloud, etc.)
   - Mitigation: Use safe mode or mocking for testing; document real requirements

3. **OpenShift Compatibility**
   - Some containers may require privileged access or specific capabilities
   - Mitigation: Document security contexts and required permissions

4. **Version Drift**
   - Container versions may not match latest source code
   - Mitigation: Document version alignment and testing with specific versions

5. **Incomplete Documentation**
   - Some servers may have limited or outdated documentation
   - Mitigation: Source code analysis and community engagement

6. **Disconnected Environment Support**
   - External image registries may not be accessible in disconnected clusters
   - Mitigation: Document image mirroring requirements

---

## OpenShift Cluster Requirements

**Prerequisites for Testing**:
- Active OpenShift cluster with cluster-admin or equivalent permissions
- Ability to create projects/namespaces
- Ability to create Deployments, Services, ConfigMaps, and Secrets
- Access to image registries (quay.io, GitHub Container Registry, etc.)
- Network connectivity to external services (for full functional testing)

**Recommended Test Environment**:
- OpenShift 4.14+ or OpenShift AI compatible version
- Dedicated project/namespace for MCP server testing
- Resource quotas sufficient for multiple concurrent deployments
- Network policies allowing egress to external services (if needed)

---

## Research Approaches

### Option 1: Agent Teams (Recommended - 5x Faster)

Use Claude Code Agent Teams to research servers in parallel:

**Setup**: See [TEAM_QUICK_START.md](TEAM_QUICK_START.md)

**Advantages**:
- 5x speed improvement (2 hours vs 10 hours)
- Parallel independent research
- Each teammate uses researching-mcp-servers skill
- Automatic deployment testing with deploying-mcp-openshift skill
- No file conflicts (isolated server directories)

**Process**:
1. Enable teams in settings.json ✅ (DONE)
2. Spawn 5 teammates with coordination prompt
3. Teammates self-claim tasks from shared list
4. Lead synthesizes findings and updates plan.md
5. Clean up team when complete

**Status**: Ready to launch (see [TEAM_SETUP.md](TEAM_SETUP.md) for full details)

### Option 2: Serial Research (Traditional)

Research one server at a time using skills:
1. Run `researching-mcp-servers` skill per server
2. Run `deploying-mcp-openshift` skill if HTTP/SSE
3. Update plan.md manually after each

**Timeline**: ~30 minutes per server × 17 servers = ~8.5 hours

## Next Steps

1. **Launch Agent Team**: Use prompt from [TEAM_QUICK_START.md](TEAM_QUICK_START.md) to start parallel research

2. **Monitor Progress**: Check teammate status and task completion

3. **Review Results**: After team completes, review all server documentation

4. **Establish Review Process**: Define review criteria for:
   - Documentation completeness
   - Security compliance
   - OpenShift best practices
   - Metadata schema validation

---

## Success Metrics

**Project Success Defined As**:
- All 23 MCP servers researched and documented
- At least 80% of servers successfully deployed to OpenShift (minimum 18 servers)
- Complete metadata.yaml for each server following McpServer schema
- Validated deployment manifests for each successfully deployed server
- Comprehensive documentation enabling others to replicate deployments
- Security assessment completed for each server
- Recommendations provided for production deployment considerations
- Containerization strategy documented for servers without existing container images (CrowdStrike, CyberArk, GitLab)

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Owner**: Chris Hambridge
**Status**: Planning Phase
