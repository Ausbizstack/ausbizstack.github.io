# AU Bill Saver by AusBizStack

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ausbizstack-ausbizstack-github-io-d305d6bd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ausbizstack-ausbizstack-github-io-d305d6bd)

Compare Australian electricity and gas plans by postcode from official AER/CDR data, via Apify.

Endpoint (official hosted Apify MCP server, preloaded with this Actor):

```text
https://mcp.apify.com/?tools=ausbizstack/australian-energy-plan-comparison
```

## Tools
- [`ausbizstack--australian-energy-plan-comparison`](https://apify.com/ausbizstack/australian-energy-plan-comparison)

Plus Apify's run helpers: `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`.

## Connect
- **Cursor:** copy `cursor.mcp.json` into `.cursor/mcp.json`.
- **Claude Code:** `claude mcp add --transport http ausbizstack-au-bill-saver "https://mcp.apify.com/?tools=ausbizstack/australian-energy-plan-comparison"`

Sign in to Apify with OAuth when the client asks, or send `Authorization: Bearer <your Apify token>`. Without auth the endpoint answers HTTP 401.

## Pricing
US$0.05 per plan lookup (one postcode, one fuel), charged only when plans are returned. Bills to your own Apify account; Apify's free plan includes monthly platform credit.

Results are estimates from official Consumer Data Right plan data, not quotes.

Disclosure: the server is Apify's official hosted MCP server (mcp.apify.com); this folder is a preset that loads one AusBizStack Actor as a tool. Listing submitted by AusBizStack, the Actor's developer.
