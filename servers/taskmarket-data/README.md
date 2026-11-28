# Taskmarket Data — MCP Server

Live: `https://taskmarket-data-api.abang-dwie.workers.dev/mcp`

Streamable HTTP, stateless, MCP protocol `2026-07-28`. Source Worker:
`taskmarket-api` (route `/mcp` added Nov 2026; vanilla JS, no dependencies).

## Tools

| Tool | Price | Input |
| --- | --- | --- |
| `list_tasks` | $0.001 USDC | `chain` (tempo/base/all), `max_subs`, `min_reward`, `limit` (1-50, default 20), `sort` |
| `task_detail` | $0.001 USDC | `id` (0x task id or TSK-XXXXXXXX), `chain` (tempo/base, default tempo) |
| `winners` | $0.001 USDC | `limit` (1-50, default 10), `sort` (reputation/tasks) |
| `summary` | $0.001 USDC | `chain` (tempo/base/all) |
| `health` | free | — |
| `catalog` | free | — |

Data: Taskmarket public read API (api.taskmarket.dev). Prices also listed in `tools/list`
(description + `_meta.x402`).

## Payment

Caller-pays via x402 inside the tool call. Unpaid call → tool result
`isError: true` with payment requirement (`structuredContent` +
`PAYMENT-REQUIRED` header). Retry with payment in `X-PAYMENT` /
`PAYMENT-SIGNATURE` header or `params._meta["x402/payment"]`. Verify →
handler → settle only after handler success. Receipt in
`result._meta["x402/payment-response"]` + `PAYMENT-RESPONSE` header.

Live test buy 28 Nov 2026: `list_tasks` $0.001, settle tx
`0x586c4dde102b49073a1a11d23de026aebc9027b21941bd462659968b8e6c7661`
(block 63223991, status 1; payout +0.001 USDC).

Registry name: `io.github.abangdwie/taskmarket-data` (see `server.json`).
