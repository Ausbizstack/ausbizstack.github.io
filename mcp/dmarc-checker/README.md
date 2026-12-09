# AusBizStack DMARC Checker

Bulk DMARC, SPF and DKIM email-security checker with copy-paste DNS fixes, via Apify.

Endpoint (official hosted Apify MCP server, preloaded with this Actor):

```text
https://mcp.apify.com/?tools=ausbizstack/dmarc-checker
```

## Tools
- [`ausbizstack--dmarc-checker`](https://apify.com/ausbizstack/dmarc-checker)

Plus Apify's run helpers: `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, `abort-actor-run`.

## Connect
- **Cursor:** copy `cursor.mcp.json` into `.cursor/mcp.json`.
- **Claude Code:** `claude mcp add --transport http ausbizstack-dmarc-checker "https://mcp.apify.com/?tools=ausbizstack/dmarc-checker"`

Sign in to Apify with OAuth when the client asks, or send `Authorization: Bearer <your Apify token>`. Without auth the endpoint answers HTTP 401.

## Pricing
US$0.015 per domain on the free plan (lower on paid Apify plans); failed domains are free. Bills to your own Apify account; Apify's free plan includes monthly platform credit.

Disclosure: the server is Apify's official hosted MCP server (mcp.apify.com); this folder is a preset that loads one AusBizStack Actor as a tool. Listing submitted by AusBizStack, the Actor's developer.
