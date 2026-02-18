# Quick Start: Agent Team for MCP Research

## 1. Enable Teams (DONE ✅)

Agent teams are now enabled in your settings.json.

## 2. Start the Team

In your terminal, run:

```bash
claude
```

Then paste this prompt:

```
Create an agent team with 5 teammates to research and deploy the remaining MCP servers from the catalog. Each teammate should work independently on separate servers.

Team Structure:
- 5 teammates, each named "Researcher-{N}" where N is 1-5
- Lead operates in delegate mode (coordination only)

Teammate Process:
1. Claim one server from the task list
2. Run researching-mcp-servers skill
3. If HTTP/SSE, run deploying-mcp-openshift skill
4. If stdio-only, mark as "Deferred"
5. Report findings and claim next task

Task List (17 servers):
- Confluent Kafka (mcp-confluent)
- Couchbase (mcp-server-couchbase)
- Dynatrace (dynatrace-mcp)
- Elasticsearch (mcp-server-elasticsearch)
- Postgres MCP Pro (edb-postgres-mcp)
- Cloud Run (cloud-run-mcp)
- Terraform (terraform-mcp-server)
- JFrog (jfrog-mcp-jfrog)
- MariaDB (mariadb-mcp)
- Azure (azure-mcp-server)
- Azure DevOps (azure-devops-mcp)
- MongoDB (mongodb-mcp-server)
- MuleSoft (mulesoft-mcp-server)
- Prisma AIRS (prisma-airs-mcp)
- Redis (redis-mcp)
- Unstructured API (uns-mcp)
- YugabyteDB (yugabytedb-mcp-server)

Lead Responsibilities:
- Synthesize findings from teammates
- Update plan.md after each completion
- Monitor for blockers
```

## 3. Monitor Progress

**View Teammates** (in-process mode):
- `Shift+Up/Down` - Cycle through teammates
- `Enter` - View teammate's session
- `Escape` - Return to lead

**View Tasks**:
- `Ctrl+T` - Toggle task list

**Message a Teammate**:
- Select with `Shift+Up/Down`
- Type message
- `Enter` to send

## 4. Switch to Delegate Mode

After team spawns, press `Shift+Tab` to cycle into delegate mode.

This prevents the lead from implementing tasks itself.

## 5. What to Expect

**Timeline**:
- 5 teammates × 4 rounds = ~2 hours
- 5x faster than serial approach

**Output**:
Each server gets:
- Complete research documentation
- Deployment manifests (if HTTP/SSE)
- Test results from OpenShift (if HTTP/SSE)
- Updated plan.md entry

**Cost**:
- ~20k tokens per server
- ~340k tokens total across all teammates
- Distributed across multiple rounds

## 6. When Team Finishes

```
Lead: "Clean up the team"
```

This removes shared resources and completes the session.

## 7. Review Results

Check:
- [plan.md](plan.md) - Updated tracking table
- Each server directory - Complete documentation
- OpenShift cluster - Deployed servers

## Tips

✅ **Let teammates self-claim tasks** - faster than manual assignment

✅ **Check in periodically** - ensure progress, redirect if stuck

✅ **Use delegate mode** - prevents lead from implementing

✅ **Trust the process** - teammates are independent Claude instances

❌ **Don't micromanage** - let teammates work autonomously

❌ **Don't rush cleanup** - ensure all tasks complete first

## Troubleshooting

**Teammate stuck?**
```
Message: "What's blocking you?"
If blocked: "Shutdown and I'll spawn replacement"
```

**Lead implementing instead of delegating?**
```
"Wait for teammates to complete their tasks"
Press Shift+Tab to enter delegate mode
```

**Tasks not completing?**
```
"Check all in-progress tasks - are they done?"
Update status manually if needed
```

## Full Documentation

See [TEAM_SETUP.md](TEAM_SETUP.md) for complete details.
