# FactsForAI MCP server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.factsforai%2Ffacts--for--ai-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=factsforai)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-diegomontoya21-factsforai-mcp-7dbbbdf2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-diegomontoya21-factsforai-mcp-7dbbbdf2)

A free, hosted, remote [Model Context Protocol](https://modelcontextprotocol.io) server that tells you whether a **local business website is ready for AI assistants and agents** (ChatGPT, Claude, Gemini, Perplexity, agentic browsers), and generates the fixes.

- **Endpoint:** `https://factsforai.com/mcp` (streamable HTTP, stateless, no API key)
- **Rate limit:** 60 calls per hour per IP
- **Registry name:** `com.factsforai/facts-for-ai` (official MCP Registry)
- **Website:** https://factsforai.com/developers
- **Cost:** free. It makes no LLM calls.

This repo holds the listing metadata and client setup. The server runs as a hosted service at factsforai.com, so there is nothing to install.

## Tools

| Tool | What it does |
|---|---|
| `agent_readiness_check` | Scores a business website 0–100 for AI readiness: robots.txt rules per AI crawler (GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, Google-Extended…), schema.org LocalBusiness data, machine-readable opening hours, sitemap, booking path, JavaScript dependence, llms.txt. Returns pass/warn/fail checks and the facts it found. |
| `generate_local_business_jsonld` | Crawls the business's own site and returns ready-to-paste LocalBusiness JSON-LD (openingHoursSpecification, ReserveAction), an `llms.txt` draft and AI-crawler robots.txt rules. |
| `jsonld_from_details` | Builds LocalBusiness JSON-LD from details you already have (name, address, hours, phone, booking URL), without crawling. |

Example prompts:
- "Check if https://example-bakery.com is ready for AI agents."
- "Generate LocalBusiness JSON-LD for Forn Sant Pere, Barcelona, open Tu–Su 07:30–14:00."

## Install

### Claude Desktop / Claude (custom connector)
Settings → Connectors → *Add custom connector* → URL `https://factsforai.com/mcp`.
Or in `claude_desktop_config.json` using the `mcp-remote` bridge:
```json
{
  "mcpServers": {
    "factsforai": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://factsforai.com/mcp"]
    }
  }
}
```

### Claude Code
```bash
claude mcp add --transport http factsforai https://factsforai.com/mcp
```

### Cursor
`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{ "mcpServers": { "factsforai": { "url": "https://factsforai.com/mcp" } } }
```

### Windsurf
`~/.codeium/windsurf/mcp_config.json`:
```json
{ "mcpServers": { "factsforai": { "serverUrl": "https://factsforai.com/mcp" } } }
```

### Cline (VS Code)
MCP Servers → Remote Servers → add, or `cline_mcp_settings.json`:
```json
{ "mcpServers": { "factsforai": { "url": "https://factsforai.com/mcp", "type": "streamableHttp", "disabled": false } } }
```

### VS Code (Copilot agent mode)
`.vscode/mcp.json`:
```json
{ "servers": { "factsforai": { "type": "http", "url": "https://factsforai.com/mcp" } } }
```

### Any client
Streamable HTTP transport, URL `https://factsforai.com/mcp`, no authentication.

## Quick test without a client
```bash
curl -s https://factsforai.com/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Crawler behaviour
The checker identifies itself as `FactsForAIBot` and respects robots.txt.

## Going further
The free MCP covers the technical side (can AI read your site?). The full service at https://factsforai.com asks ChatGPT, Claude, Gemini and Perplexity what they say about your business, flags wrong hours, prices and addresses, and gives you the fixes (free report; Fix Pack €79; Monitor €29/month; Autopilot €149/month).

Contact: hello@factsforai.com · Built in Barcelona.
