# Email Validation — MCP Server

Live: `https://email-validation-api.abang-dwie.workers.dev/mcp`

Streamable HTTP, stateless, MCP protocol `2026-07-28`. Source Worker:
`email-validation-api` (route `/mcp` built in from day one; vanilla JS, no dependencies).

## Tools

| Tool | Price | Input |
| --- | --- | --- |
| `email_validate` | $0.001 USDC | `email` (required) |
| `health` | free | — |
| `catalog` | free | — |

Validation is real, computed + public DNS (no resold data): syntax parser,
MX record via public DNS-over-HTTPS (dns.google / cloudflare-dns.com),
disposable-domain detection (CC0 list, 10,455 domains), role-based
(info@, support@, …), free-provider detection, typo suggestion
(gmail.con → gmail.com), and a 0–100 score. `valid` is true only when
syntax is OK, MX records exist, and the domain is not disposable.
No SMTP probe — mailbox existence is not guaranteed. Prices also listed
in `tools/list` (description + `_meta.x402`).

## Payment

Caller-pays via x402 inside the tool call. Unpaid call → tool result
`isError: true` with payment requirement (`structuredContent` +
`PAYMENT-REQUIRED` header). Retry with payment in `X-PAYMENT` /
`PAYMENT-SIGNATURE` header or `params._meta["x402/payment"]`. Verify →
handler (pre-fetch DoH) → settle only after handler success. Receipt in
`result._meta["x402/payment-response"]` + `PAYMENT-RESPONSE` header.
