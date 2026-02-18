# Agent Team Setup for MCP Server Research

This document contains the team spawn prompt and task list for parallel MCP server research.

## Team Configuration

**Team Size**: 5 teammates (optimal for 20 remaining servers)
**Display Mode**: Use `claude --teammate-mode auto` (or omit for default)
**Lead Role**: Coordination only (use delegate mode)

## Team Spawn Prompt

Copy and paste this prompt to start the team:

```
Create an agent team with 5 teammates to research and deploy the remaining MCP servers from the catalog. Each teammate should work independently on separate servers.

Team Structure:
- 5 teammates, each named "Researcher-{N}" where N is 1-5
- Each teammate uses Sonnet model for thorough research
- Lead operates in delegate mode (coordination only, no implementation)

Teammate Responsibilities:
1. Claim one server at a time from the shared task list
2. Run the researching-mcp-servers skill with the server ID
3. If HTTP/SSE transport confirmed, run deploying-mcp-openshift skill with testing
4. If stdio-only, mark server as "Deferred" in plan.md
5. Document all findings in server directory
6. Report completion and key findings to lead
7. Claim next available task

Shared Task List (in priority order):
1. Confluent Kafka (#4: mcp-confluent)
2. Couchbase (#5: mcp-server-couchbase)
3. Dynatrace (#8: dynatrace-mcp)
4. Elasticsearch (#9: mcp-server-elasticsearch)
5. Postgres MCP Pro (#10: edb-postgres-mcp)
6. Cloud Run (#12: cloud-run-mcp)
7. Terraform (#13: terraform-mcp-server)
8. JFrog (#14: jfrog-mcp-jfrog)
9. MariaDB (#15: mariadb-mcp)
10. Azure (#16: azure-mcp-server)
11. Azure DevOps (#17: azure-devops-mcp)
12. MongoDB (#18: mongodb-mcp-server)
13. MuleSoft (#19: mulesoft-mcp-server)
14. Prisma AIRS (#20: prisma-airs-mcp)
15. Redis (#21: redis-mcp)
16. Unstructured API (#22: uns-mcp)
17. YugabyteDB (#23: yugabytedb-mcp-server)

Note: Servers #6 (CrowdStrike), #7 (CyberArk), and #11 (GitLab) have no container images - skip these.

Coordination Rules:
- Lead synthesizes findings from all teammates
- Lead updates plan.md tracking table after each completion
- Lead monitors for blockers and redistributes work if needed
- Teammates communicate findings directly with each other
- No file conflicts (each server has own directory)

Success Criteria:
- All 17 servers researched and documented
- HTTP/SSE servers deployed and tested on OpenShift
- stdio-only servers marked as "Deferred" with clear rationale
- plan.md fully updated with status and findings
```

## Expected Workflow

### Phase 1: Team Startup (5 minutes)
1. Lead spawns 5 teammates
2. Teammates load project context (CLAUDE.md, skills, catalog)
3. Lead assigns initial tasks (or teammates self-claim)

### Phase 2: Parallel Research (60-90 minutes)
- Round 1: 5 servers researched simultaneously
- Round 2: Next 5 servers
- Round 3: Next 5 servers
- Round 4: Final 2 servers

### Phase 3: Synthesis and Cleanup (10 minutes)
1. Lead synthesizes all findings
2. Lead updates master tracking in plan.md
3. Lead runs team cleanup
4. Final report to user

## Monitoring Commands

**Check teammate status** (in-process mode):
- Press `Shift+Up` / `Shift+Down` to cycle through teammates
- Press `Enter` to view a teammate's session
- Press `Escape` to return to lead

**View task list**:
- Press `Ctrl+T` to toggle task list view

**Message a teammate**:
- Select teammate with `Shift+Up/Down`
- Type your message
- Send with `Enter`

## Task Claiming Protocol

Tasks have dependencies and states:
- **Pending**: Available to claim
- **In Progress**: Teammate is working on it
- **Completed**: Research and deployment done

Teammates self-claim next available task after completing current work.

## Troubleshooting

**If a teammate gets stuck**:
```
Lead: Message to stuck teammate - "What's blocking you? Report status."
Lead: If truly blocked, shutdown that teammate and spawn replacement
```

**If task completion lags**:
```
Lead: "Check all tasks marked in-progress. Are they actually done?"
Lead: Update task status manually if needed
```

**If lead starts implementing instead of delegating**:
```
User: Press Shift+Tab to cycle into delegate mode
User: "Wait for your teammates to complete their tasks"
```

## Cost Estimate

**Per Server**:
- Research: ~15k tokens
- Deployment (if HTTP/SSE): ~10k tokens
- Average: ~20k tokens/server

**Total for 17 servers with 5 teammates**:
- ~340k tokens total
- Split across 5 parallel contexts
- Multiple rounds to stay under 200k budget per round
- Estimated: 2-3 hours for complete research

## Success Metrics

After team completes:
- ✅ All 17 containerized servers researched
- ✅ HTTP/SSE servers have deployment manifests
- ✅ HTTP/SSE servers tested on OpenShift cluster
- ✅ stdio-only servers marked "Deferred"
- ✅ plan.md tracking table 100% complete
- ✅ All findings documented in server directories

## Post-Team Summary

Lead should provide:
1. Count of HTTP/SSE deployable servers
2. Count of stdio-only deferred servers
3. List of servers with deployment issues
4. Recommendations for next steps
