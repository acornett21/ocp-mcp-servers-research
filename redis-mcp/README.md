# Redis MCP Server

## Overview

The Redis MCP Server enables AI agents and LLM clients to read, write, and query data in Redis with natural language commands. It supports all major Redis data types including strings, hashes, lists, sets, sorted sets, pub/sub, streams, JSON documents, and vector search capabilities.

**Provider**: Redis Ltd.
**License**: MIT
**Transport**: stdio only (NOT suitable for OpenShift deployment; streamable-http planned for future)

## DEPLOYMENT LIMITATION

This MCP server **only supports stdio transport** and cannot be deployed as a remote network service on OpenShift. The upstream documentation states: "Support to the streamable-http transport will be added in the future."

**Recommendation**: Monitor the [upstream repository](https://github.com/redis/mcp-redis) for streamable-http transport support.

## CATALOG IMAGE ERROR

The Red Hat MCP catalog incorrectly lists `quay.io/mcp-servers/uns-mcp` as the container image for Redis MCP. This image is actually for the Unstructured API MCP server. The correct image should be at `quay.io/mcp-servers/redis-mcp` (unverified due to Quay.io outage during research) or `mcp/redis` on Docker Hub.

## Capabilities

### Tools (~20 tools)

- **String operations** - Set/get with expiration for caching
- **Hash operations** - Field-value pairs, vector embedding storage
- **List operations** - Append/pop for queues and feeds
- **Set operations** - Add/remove/list for unique values
- **Sorted set operations** - Score-based ordering for leaderboards
- **Pub/Sub** - Message publishing for real-time notifications
- **Streams** - Add/read with consumer groups for event sourcing
- **JSON** - Store/retrieve JSON documents with path access
- **Documentation search** - Natural language Redis docs queries
- **Vector search** - Index management and similarity search
- **Server management** - Database info and statistics

## Local Usage

### Via pip/uvx

```bash
pip install redis-mcp-server
# or
uvx --from redis-mcp-server@latest redis-mcp-server
```

### Via Docker

```bash
docker run mcp/redis
```

## Configuration

### Required Environment Variables

| Variable | Description |
|----------|-------------|
| `REDIS_HOST` | Redis server hostname |
| `REDIS_PORT` | Redis server port |

### Optional Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `REDIS_DB` | `0` | Redis database number |
| `REDIS_USERNAME` | (empty) | Redis username |
| `REDIS_PWD` | (empty) | Redis password |
| `REDIS_SSL` | `false` | Enable SSL/TLS |
| `REDIS_CLUSTER_MODE` | `false` | Enable Cluster mode |

### Azure EntraID Authentication

| Variable | Description |
|----------|-------------|
| `REDIS_ENTRAID_AUTH_FLOW` | Auth flow type |
| `REDIS_ENTRAID_CLIENT_ID` | Service principal client ID |
| `REDIS_ENTRAID_CLIENT_SECRET` | Service principal secret |
| `REDIS_ENTRAID_TENANT_ID` | Azure tenant ID |

## References

- [GitHub Repository](https://github.com/redis/mcp-redis)
- [Redis MCP Documentation](https://redis.io/docs/latest/integrate/redis-mcp/)
- [PyPI Package](https://pypi.org/project/redis-mcp-server/)
- [Docker Hub Image](https://hub.docker.com/r/mcp/redis)
