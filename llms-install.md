# AviaSeek MCP - installation for AI agents

AviaSeek is a flight metasearch MCP server (JSON-RPC 2.0, Streamable HTTP). No API key or OAuth is required.

Supported MCP protocol versions on the same endpoint: `2026-07-28` (modern: `server/discover`, per-request
`_meta` and standard headers `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`) and legacy `2025-11-25`
and earlier (`initialize` handshake).

## Remote endpoints

| Market / language | URL |
|---|---|
| International (en, de, fr, it, es, pt, pl, uz) | `https://aviaseek.com/mcp` |
| Russian (ru, RUB default) | `https://aviaseek.ru/mcp` |

Machine-readable discovery: `https://aviaseek.com/.well-known/mcp.json` and `https://aviaseek.ru/.well-known/mcp.json`.
Full contract for agents: `https://aviaseek.com/llms-full.txt`, `https://aviaseek.ru/llms-full.txt`.

## One-click setup (MCP clients)

### Cline

Cline's transport type for remote servers is `streamableHttp` (camelCase). In Cline open
MCP Servers -> Configure MCP Servers and add:

```json
{
  "mcpServers": {
    "aviaseek": {
      "type": "streamableHttp",
      "url": "https://aviaseek.com/mcp"
    }
  }
}
```

### Claude Desktop / Cursor / VS Code and other MCP clients

```json
{
  "mcpServers": {
    "aviaseek": {
      "url": "https://aviaseek.com/mcp"
    }
  }
}
```

For Russian-language users use `"url": "https://aviaseek.ru/mcp"`.

Clients that only launch local stdio servers can proxy the remote endpoint:
`"command": "npx", "args": ["-y", "mcp-remote", "https://aviaseek.com/mcp"]`.

## Tools

- `searchFlights` - flight search by IATA codes and dates (one-way or round-trip with `return_date`):
  filters, sorting, pagination, time-limited booking links. Optional `language` and `currency`.
- `getHotDeals` - hot deals from a city with a discount vs the historical baseline; filter by
  `depart_from`/`depart_to`, optional `live_booking` for one fresh booking link.
- `getCheapestDates` - cheapest offers for a date range (up to 62 days), one-way or round-trip.
- `getDirections` - directions from a city (lowest cached price, direct-flight flag, nearest date, route-page link).

Resources: `aviaseek://cities` (city catalog) and `aviaseek://directions/{origin}` (directions from a city).

## Verify the setup

1. Call `tools/list` - four tools must be present: `searchFlights`, `getHotDeals`, `getCheapestDates`, `getDirections`; `resources/list` lists `aviaseek://cities`.
2. Call `searchFlights` with `{"origin":"MOW","destination":"LED","departure_date":"<tomorrow YYYY-MM-DD>"}`.
3. Show the user 3-5 options with price and the clickable booking link from `display_markdown`.

## Notes

- Prices and `max_price` use the currency of the request (`currency` argument or the locale default).
- `booking_url` links are time-limited (~15 minutes): show them right away. Never open or fetch them yourself - each request is a partner click-out and the link works only in the user's browser.
- Russian (`language: "ru"`) is served only by the `.ru` endpoint; on `.com` use one of the 8 international locales.
