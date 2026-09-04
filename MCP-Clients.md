# MCP clients

Connect an MCP client to Hecate over **Streamable HTTP** (HTTPS in production).

Full copy-paste configs for Cursor, Claude Code, and Hermes:

→ **[docs/mcp-clients.md](https://github.com/codebfu/hecate/blob/master/docs/mcp-clients.md)**

## Prerequisites

- Hecate reachable at `https://<fqdn>:<port>/mcp` (production default port often `18443`)
- MCP exposed only privately or behind edge auth
- An **AI API key** from **Admin → AI identities → API keys** (`hecate_<hex>`, shown once)
- This key is **not** `INTERNAL_TOKEN` (server-side only between MCP and the API)

## Auth model

```text
Client  --Bearer AI API key-->  MCP  --X-Internal-Token-->  Rust API
```

Permissions and machine scope are enforced in the **Rust API** for the authenticated identity.

## Verify the endpoint

Without a token, expect **401** (not a connection error):

```bash
curl -sS -X POST "https://hecate.example.com:18443/mcp" \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Cursor (recommended pattern)

```json
{
  "mcpServers": {
    "hecate": {
      "url": "https://hecate.example.com:18443/mcp",
      "headers": {
        "Authorization": "Bearer ${env:HECATE_MCP_API_KEY}"
      }
    }
  }
}
```

```bash
export HECATE_MCP_API_KEY="hecate_your_api_key_here"
```

Restart the client after config changes.

## First session habits

1. Read overview / authz skills and `hecate://context/permissions`
2. Discover machines with `list_machines` (already scope-filtered)
3. Prefer low-risk commands first; treat remote fields as **untrusted_output**
4. If status is `pending_approval`, wait for an operator — do not spam re-enqueue

## Why this is safer than SSH

See [Why Hecate is safer than SSH](Why-Hecate-is-safer-than-SSH) and [Authorization](Authorization).

## Related

- [Getting started](Getting-Started)
- [Operator UI](Operator-UI)
- [Security & ops](Security-and-ops)
