# IP Geolocation — MCP Server

Live: `https://ip-geolocation-api.abang-dwie.workers.dev/mcp`

Streamable HTTP, stateless, MCP protocol `2026-07-28`. Source Worker:
`ip-geolocation-api` (route `/mcp` built in from day one; vanilla JS, no dependencies).

## Tools

| Tool | Price | Input |
| --- | --- | --- |
| `ip_lookup` | $0.001 USDC | `ip` (required, IPv4) |
| `ip_self` | free | — |
| `health` | free | — |
| `catalog` | free | — |

## Data

DB-IP Lite (CC BY 4.0 — commercial use + redistribution allowed, attribution
required), November 2026 edition. Stored as binary shards, one per IPv4 /8,
in Cloudflare KV (256 shards, 109.5 MB total); lookup is one KV read per cold
/8 + binary search, no upstream per request. IPv4 only in v1 — IPv6 returns a
400 with an honest message. Timezone is not available in DB-IP Lite, so it is
not included.

Country accuracy of the Lite database is lower than DB-IP's paid tiers
(index 81, stated honestly in the listing). Response includes country code +
name, continent, region/state, city, latitude/longitude, ASN + organization,
plus `is_private_or_reserved` / `special_range` flags for private/reserved
ranges. Private IPs are answered without a KV read. Attribution
("IP geolocation data © DB-IP.com (CC BY 4.0)") is included in every response.

## REST

`GET /ip/lookup?ip=8.8.8.8` — $0.001 USDC via x402 (dual rail: Gateway +
standard). `GET /ip/self` — free, Cloudflare edge data for the caller's IP.

Live test-buy verified on-chain: $0.001, tx
`0x79ee98af2fffb7a9bf9eb709f05834a5217584268402ed88b46cab0e4e1ccad6`
(block 63246050, status 1).
