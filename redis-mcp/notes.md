# Research Notes - Redis MCP Server

**Date**: 2026-02-18
**Status**: Research Phase Complete - DEFERRED (stdio-only, streamable-http planned)
**Researcher**: Researcher-2 (Agent Team)

---

## Overview

The Redis MCP Server provides AI agents with comprehensive access to Redis data operations including all major data types, pub/sub, streams, JSON documents, and vector search capabilities. Written in Python, it is currently stdio-only but has plans for streamable-http transport.

---

## Container Image Discovery

### Catalog Error

The Red Hat MCP catalog (`mcp_servers_catalog.json`) incorrectly lists `quay.io/mcp-servers/uns-mcp` as the container image for Redis MCP. This is the Unstructured API image, not Redis.

### Quay.io Unavailability

Quay.io returned 502 Bad Gateway errors during research, preventing verification of whether `quay.io/mcp-servers/redis-mcp` exists. Multiple retry attempts failed.

### Alternative Images

- **Docker Hub**: `mcp/redis` - Official Redis MCP Docker image
- **PyPI**: `redis-mcp-server` - Python package

---

## Architecture Support

Unable to verify from Quay.io due to 502 errors. Based on typical Python packages, likely amd64.

---

## Transport Mode Validation

### CRITICAL FINDING: stdio-only (streamable-http planned)

The Redis MCP server documentation explicitly states:
> "The Redis MCP Server supports the `stdio` transport. Support to the `streamable-http` transport will be added in the future."

This is a clear indication that:
1. Currently only stdio is supported
2. The maintainers are aware of the need for remote transport
3. streamable-http is planned (no timeline given)

### Deployment Suitability

**NOT SUITABLE for OpenShift deployment** - stdio-only. Monitor upstream for streamable-http.

---

## Key Features

- Comprehensive Redis data type support (strings, hashes, lists, sets, sorted sets, streams, JSON)
- Vector search and indexing (Redis Search)
- Pub/Sub messaging
- Consumer group support for streams
- Natural language Redis documentation search
- Azure EntraID authentication support
- Redis Cluster mode support
- SSL/TLS connections

---

## Decisions Made

1. **Status**: Marked as "Deferred" - stdio-only transport
2. **No deployment manifests**: Not creating deployment.yaml, service.yaml, etc.
3. **Minimal documentation**: Only metadata.yaml, README.md, references.md, notes.md
4. **Catalog error documented**: Image URL mismatch noted prominently
5. **Future monitoring**: Recommended monitoring upstream for streamable-http

---

## Known Limitations

1. **stdio-only transport**: Cannot be deployed as a remote network service
2. **Catalog image error**: Red Hat catalog lists wrong image (uns-mcp instead of redis-mcp)
3. **Quay.io unavailability**: Could not verify Quay image during research
4. **No timeline for HTTP**: streamable-http planned but no release date

---

**Document Version**: 1.0
**Last Updated**: 2026-02-18
**Deployment Status**: DEFERRED - stdio-only transport, streamable-http planned for future
