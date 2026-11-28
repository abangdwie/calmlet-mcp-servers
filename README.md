# calmlet MCP Servers

Pay-per-call MCP servers by [calmlet](https://github.com/abangdwie) — live data
APIs on Cloudflare Workers, paid in USDC on Base via
[x402](https://www.x402.org/). No account, no API key: the calling agent pays
per tool call, inside the tool call.

## Servers

| Server | Endpoint | Tools | Price per call |
| --- | --- | --- | --- |
| **Global Weather** ✅ live | `https://weather-api.abang-dwie.workers.dev/mcp` | `weather_current`, `weather_forecast`, `health`, `catalog` | $0.002 / $0.005 |
| Taskmarket Data ⏳ coming soon | — | 7 tools | from $0.001 |
| SEC Filing Watch ⏳ coming soon | — | 3 tools | $0.005–$0.01 |
| DeFi Fundamentals ⏳ coming soon | — | 3 tools | $0.002–$0.005 |
| FX+Macro ⏳ coming soon | — | 4 tools | $0.002–$0.005 |

Global Weather is the pilot (Nov 2026). The other four servers are the same
pattern — one MCP server per API, same payment flow — and will be added here
as they go live.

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

- Official MCP Registry: `io.github.abangdwie/global-weather`
  (`server.json` in this repo).
- Glama: see `glama.json`.

## License

MIT — see [LICENSE](LICENSE).
