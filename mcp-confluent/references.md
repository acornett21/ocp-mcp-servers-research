# References - Confluent Kafka MCP Server (mcp-confluent)

## Official Resources

- **Repository**: https://github.com/confluentinc/mcp-confluent
- **Container Image**: https://quay.io/mcp-servers/mcp-confluent
- **Confluent Cloud**: https://www.confluent.io/
- **Confluent Cloud REST API**: https://docs.confluent.io/cloud/current/api.html

## Container Image Details

- **Registry**: quay.io/mcp-servers/mcp-confluent
- **Available Tags**: `10-01-2025`, `10-2-2025`
- **Recommended Tag**: `10-2-2025`
- **Digest**: `sha256:314b69a43629a68c5075e33b05949f6c2d21eaa0534aa8e169c98940fa86aba4`
- **Base Image**: `registry.redhat.io/ubi9/nodejs-20`
- **Architecture**: linux/amd64 (single-arch)

## npm Package

- **Package**: `@confluentinc/mcp-confluent`
- **Usage**: `npx -y @confluentinc/mcp-confluent -e /path/to/.env`

## Red Hat Catalog

- **Red Hat MCP Servers Page**: https://www.redhat.com/en/products/ai/openshift-ai/mcp-servers
- **Provider Classification**: Strategic Red Hat Partner

## Related Technologies

- **Apache Kafka**: https://kafka.apache.org/
- **Apache Flink**: https://flink.apache.org/
- **Confluent Schema Registry**: https://docs.confluent.io/platform/current/schema-registry/index.html
- **Confluent Tableflow**: https://docs.confluent.io/cloud/current/tableflow/overview.html
- **Model Context Protocol**: https://modelcontextprotocol.io/

## MCP Client Integrations

- **Claude Desktop**: Configure via `claude_desktop_config.json`
- **Goose CLI**: `goose configure` with Command-line Extension
- **Gemini CLI**: `gemini extensions install`

## Issues and Discussions

- **GitHub Issues**: https://github.com/confluentinc/mcp-confluent/issues
- **Pull Requests**: https://github.com/confluentinc/mcp-confluent/pulls

---

**Last Updated**: 2026-02-18
