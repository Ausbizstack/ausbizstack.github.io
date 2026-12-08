# AusBizStack MCP presets

Copy-paste MCP configs that give Claude, Cursor, VS Code or any MCP client a focused set of AusBizStack tools. Each preset points the official hosted [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) at specific AusBizStack Actors using its documented `?tools=` URL parameter.

> **Disclosure:** AusBizStack builds and sells these Actors on Apify Store ([apify.com/ausbizstack](https://apify.com/ausbizstack)). They are pay-per-event and bill to your own Apify account. The MCP server itself is run by Apify; this folder only contains client configs and registry metadata, and is not affiliated with or endorsed by Apify.

| Preset | Actors | Endpoint |
|---|---|---|
| [AusBizStack Website Audit](website-audit/) | 3 | `https://mcp.apify.com/?tools=ausbizstack/lighthouse-pagespeed-audit,ausbizstack/agent-readiness-bulk-auditor,ausbizstack/llms-txt-generator` |
| [AusBizStack B2B Enrichment](b2b-enrichment/) | 6 | `https://mcp.apify.com/?tools=ausbizstack/company-enrichment-by-domain,ausbizstack/tech-stack-detector,ausbizstack/dmarc-checker,ausbizstack/abn-lookup,ausbizstack/ats-detector,ausbizstack/shopify-app-detector` |
| [AusBizStack Actors (all 12)](all/) | 12 | `https://mcp.apify.com/?tools=ausbizstack/tech-stack-detector,ausbizstack/llms-txt-generator,ausbizstack/dmarc-checker,ausbizstack/abn-lookup,ausbizstack/shopify-app-detector,ausbizstack/ats-detector,ausbizstack/saas-pricing-scraper,ausbizstack/store-locator-scraper,ausbizstack/website-screenshot-api,ausbizstack/company-enrichment-by-domain,ausbizstack/agent-readiness-bulk-auditor,ausbizstack/lighthouse-pagespeed-audit` |

Each folder has `cursor.mcp.json`, `vscode.mcp.json`, `claude_desktop_config.json`, a README and a `server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io/).

Never commit your Apify token.
