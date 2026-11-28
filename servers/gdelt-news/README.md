# GDELT News — MCP server

Global news metadata from the GDELT Project 2.0 DOC API (`api.gdeltproject.org`, no key).
Tools (Streamable HTTP, protocol 2026-07-28, caller-pays via x402 on Base):

- `news_search` — $0.002: recent articles by keyword (ArtList metadata only)
- `news_timeline` — $0.002: news volume over time (TimelineVol)
- `news_geo` — $0.002: locations mentioned in coverage (GeoJSON)
- `health`, `catalog` — free

License: GDELT data is free for unlimited commercial use + redistribution
with citation to gdeltproject.org. Only article metadata is served; full
article text remains the publishers' copyright.

## Status (28 Nov 2026)

**DO NOT PUBLISH yet.** Worker is live and fully tested locally (284/284),
Groq review NO BLOCKER, live MCP handshake + payment requirement verified —
but the live test-buy FAILED 4x: GDELT answers the Cloudflare Worker egress
with HTTP 429 ("Please limit requests to one every 5 seconds"). The paywall
behaves correctly (502, no settle, no charge), but buyers would almost never
get data. Next options: ask GDELT for a higher limit
(kalev.leetaru5@gmail.com), retry later, or pivot to the next API
(IP Geolocation). Payout wallet: 0xBd6239C56a7127CD583b10eD460c4E73BC91b866.
