# gstinapi-mcp

An [MCP](https://modelcontextprotocol.io) server for [gstinapi.in](https://www.gstinapi.in) — GSTIN verification, GST return/compliance history, HSN/SAC code lookup, Udyam (MSME) validation and company (CIN) checks, callable directly from Claude and other MCP clients.

This is a thin wrapper around the REST API at [gstinapi.in/docs](https://www.gstinapi.in/docs). It holds no logic of its own — every tool call is one authenticated HTTP request, and the response is returned as-is.

## Setup

1. Get a free API key at https://www.gstinapi.in/register. 75 free credits, no card required. 25 more with your first pack.
2. Add this server to your MCP client config, e.g. for Claude Desktop / Claude Code (`claude_desktop_config.json` or `.mcp.json`):

```json
{
  "mcpServers": {
    "gstinapi": {
      "command": "npx",
      "args": ["-y", "gstinapi-mcp"],
      "env": {
        "GSTINAPI_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

No install step — `npx` fetches it on first use.

## Tools

| Tool | What it does |
|---|---|
| `verify_gstin` | Live registration lookup: legal name, status, taxpayer type, address |
| `get_gstin_returns` | GSTR-1/3B filing history for a financial year |
| `get_gstin_compliance` | Filing history summarised — counts, lag, last period |
| `get_gstin_filing_preference` | Monthly vs quarterly (QRMP), quarter by quarter |
| `lookup_hsn_code` | Official description for an HSN/SAC code |
| `search_hsn_codes` | Find HSN/SAC codes from a description |
| `verify_udyam` | Validate a Udyam registration number: size class, activity, addresses (7 credits, paid accounts) |
| `search_company` | Find a company or LLP by name: CIN/LLPIN and register status (6 credits, paid accounts) |
| `verify_cin` | Verify a CIN: registered name and ROC (3 credits, no-record free, paid accounts) |
| `get_usage_stats` | Today's call count for the key (free) |

Full field-level reference: https://www.gstinapi.in/docs

More from gstinapi.in:

- [E-way bill and e-invoice API](https://www.gstinapi.in/e-way-bill-api): every call explained, with [error codes](https://www.gstinapi.in/e-way-bill-api-errors)
- [GSTR-2B and GSTR-2A API](https://www.gstinapi.in/gst-return-api): the ITC statement and the 12 GSTR-2A tables as JSON
- [GST vendor monitoring](https://www.gstinapi.in/gst-vendor-monitoring) and [bulk GSTIN verification](https://www.gstinapi.in/bulk-gstin-verification)

## Accuracy notes

- Every GSTIN lookup queries the GST network live — nothing is cached.
- No GST rate is returned from the HSN endpoints — a rate depends on more than the code alone, and the government's own master publishes no rate column.

## Billing

Pay-per-use credits on your gstinapi.in account, no separate charge for this MCP server. Pricing: https://www.gstinapi.in/pricing

## About gstinapi.in

This server exposes the lookup tools listed above. The REST API behind it covers more on the same key: GSTIN verification, PAN to GSTIN search, return filing history, vendor monitoring, bulk Excel verification, e-way bill, e-invoice, HSN/SAC lookup, GSTR-1 and GSTR-3B filing, the GSTR-2B ITC statement and purchase register reconciliation.

- Facts (who runs it, usage counts with their date, pricing, limits): https://www.gstinapi.in/facts
- Status page: https://www.gstinapi.in/status
- API documentation: https://www.gstinapi.in/docs

## License

MIT
