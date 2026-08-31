# uqr.ai MCP

Hosted [Model Context Protocol](https://modelcontextprotocol.io/) server for [uqr.ai](https://uqr.ai). Create dynamic QR codes and short links, change where they point, and read scan or click counts.

Works with **any MCP client** — Cursor, Claude, ChatGPT, or your own agent. The server is not Cursor-specific.

## Connect

```json
{
  "mcpServers": {
    "uqr.ai": {
      "url": "https://uqr.ai/mcp"
    }
  }
}
```

Endpoint: [`https://uqr.ai/mcp`](https://uqr.ai/mcp) (streamable HTTP).

A **Pro or Business** plan is required. Free and Lite receive `403` (`api_plan_required`).

## Auth

OAuth 2.1 with Dynamic Client Registration and PKCE. The client registers itself and opens the consent page at `https://uqr.ai/oauth/authorize`. No API key to paste.

On the consent screen, pick **Read** and/or **Write**. Write is off by default.

| Scope | Tools |
| --- | --- |
| `mcp:read` | `analytics` |
| `mcp:write` | `create`, `repoint` |

## Tools

| Tool | Scope | What it does |
| --- | --- | --- |
| `create` | write | Create a dynamic URL QR (default) or a short link (`kind=link`). Returns `id`, `short_id`, `short_url`. |
| `repoint` | write | Change the destination of an existing QR or short link you own, by UUID or `short_id`. |
| `analytics` | read | Read scan (QR) or click (short link) counts for a code or link you own. |

No delete, list, catalog, Slack, CSV, or white-label tools.

## Product facts

- Codes never expire, including after a downgrade.
- Unlimited scans on every plan.
- No ads on scans. Redirects stay clean.

## Cursor catalog (optional)

This repo also has a `.cursor-plugin/` manifest so it can be submitted to the Cursor Marketplace (logo + connector row). That listing is one catalog. The MCP URL above is the product.

## Docs

- MCP: https://uqr.ai/mcp
- Product: https://uqr.ai
- Blog: https://uqr.ai/blog/short-links-for-ai-agents
