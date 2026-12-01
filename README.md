# calmlet MCP Servers

Pay-per-call MCP servers by [calmlet](https://github.com/abangdwie) — live data
APIs on Cloudflare Workers, paid in USDC on Base via
[x402](https://www.x402.org/). No account, no API key: the calling agent pays
per tool call, inside the tool call.

## Servers

| Server | Endpoint | Tools | Price per call |
| --- | --- | --- | --- |
| **Calmlet MCP** ✅ live | `https://mcp.kamajaya.xyz/mcp` | 18 tools — all 7 APIs in one server | $0.001–$0.01 |
| **Global Weather** ✅ live | `https://weather-api.abang-dwie.workers.dev/mcp` | `weather_current`, `weather_forecast`, `health`, `catalog` | $0.002 / $0.005 |
| **Taskmarket Data** ✅ live | `https://taskmarket-data-api.abang-dwie.workers.dev/mcp` | 7 tools | from $0.001 |
| **SEC Filing Watch** ✅ live | `https://sec-filing-watch.abang-dwie.workers.dev/mcp` | 3 tools | $0.005–$0.01 |
| **DeFi Fundamentals** ✅ live | `https://defi-fundamentals.abang-dwie.workers.dev/mcp` | 3 tools | $0.002–$0.005 |
| **FX+Macro** ✅ live | `https://fx-macro.abang-dwie.workers.dev/mcp` | 4 tools | $0.002–$0.005 |
| **Email Validation** ✅ live | `https://email-validation-api.abang-dwie.workers.dev/mcp` | `email_validate`, `health`, `catalog` | $0.001 |
| **IP Geolocation** ✅ live | `https://ip-geolocation-api.abang-dwie.workers.dev/mcp` | `ip_lookup`, `health`, `catalog` | $0.001 |

All seven servers are live (Nov–Dec 2026). **Calmlet MCP** is the
recommended entry point: one server, all 18 tools, same payment flow.
The individual servers stay live for clients that want one API only.

## Global Weather — tools

Data: MET Norway Locationforecast 2.0 (free, no key; CC BY 4.0, commercial
use allowed; attribution "Data from MET Norway" included in every response).

| Tool | Price | What it does |
| --- | --- | --- |
| `weather_current` | $0.002 USDC | Current weather for a lat/lon: temperature °C, wind, humidity, pressure, cloud cover, symbol, precipitation |
| `weather_forecast` | $0.005 USDC | Hourly forecast up to 9 days ahead for a lat/lon: daily min/max, precipitation, symbol, hourly rows |
| `health` | free | Server alive check |
| `catalog` | free | List all tools with prices |

## Connect

Streamable HTTP, stateless, MCP protocol `2026-07-28` (SSE deprecated).
Any MCP client with HTTP transport works, e.g. Claude Desktop / MCP
Inspector remote config:

```json
{
  "mcpServers": {
    "global-weather": {
      "url": "https://weather-api.abang-dwie.workers.dev/mcp"
    }
  }
}
```

Or plain curl:

```bash
curl -s https://weather-api.abang-dwie.workers.dev/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## How payment works (caller-pays, x402)

1. Call a paid tool without payment. The tool result comes back
   `isError: true` carrying the payment requirement
   (`structuredContent["x402/payment-required"]` + `PAYMENT-REQUIRED` header):
   price, asset (USDC on Base, `eip155:8453`), `payTo`, timeout.
2. Sign the USDC authorization (EIP-3009) with your wallet and retry the
   same `tools/call` with the payment in the `X-PAYMENT` (or
   `PAYMENT-SIGNATURE`) header, or in `params._meta["x402/payment"]`.
3. The server verifies with the facilitator first, runs the handler, and
   settles **only after the handler succeeds** — a failed handler means no
   charge. The receipt comes back in `result._meta["x402/payment-response"]`
   and the `PAYMENT-RESPONSE` header.

The server never pays per call. The only money flow is caller → payout
wallet.

## Honest limitation

Standard MCP clients (Claude Desktop, Cursor, plain Claude Code) **cannot
sign x402 payments on their own**. Discovery works everywhere, but paid
calls need an x402-capable client (e.g. `@x402/fetch` + `@x402/evm`,
`withX402Client`, or an agent holding its own wallet) or a marketplace
that verifies with a real payment.

## Registry

- Official MCP Registry: `io.github.abangdwie/calmlet-mcp`
  (`servers/calmlet-mcp/server.json` in this repo) plus the seven
  individual servers (`io.github.abangdwie/<name>`, `servers/<name>/server.json`).
- Glama: see `glama.json`.
- Smithery: see `smithery.yaml` (remote URL listing).

## License

MIT — see [LICENSE](LICENSE).
