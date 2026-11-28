# Global Weather — MCP Server (pilot)

Live: `https://weather-api.abang-dwie.workers.dev/mcp`

Streamable HTTP, stateless, MCP protocol `2026-07-28`. Source Worker:
`weather-api` (route `/mcp` added Nov 2026; vanilla JS, no dependencies).

## Tools

| Tool | Price | Input |
| --- | --- | --- |
| `weather_current` | $0.002 USDC | `lat` (-90..90), `lon` (-180..180) |
| `weather_forecast` | $0.005 USDC | `lat`, `lon`, `days` (1..9, default 3) |
| `health` | free | — |
| `catalog` | free | — |

Data: MET Norway Locationforecast 2.0. Prices also listed in `tools/list`
(description + `_meta.x402`).

## Payment

Caller-pays via x402 inside the tool call. Unpaid call → tool result
`isError: true` with payment requirement (`structuredContent` +
`PAYMENT-REQUIRED` header). Retry with payment in `X-PAYMENT` /
`PAYMENT-SIGNATURE` header or `params._meta["x402/payment"]`. Verify →
handler → settle only after handler success. Receipt in
`result._meta["x402/payment-response"]` + `PAYMENT-RESPONSE` header.

Registry name: `io.github.abangdwie/global-weather` (see root `server.json`).
