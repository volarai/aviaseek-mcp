# AviaSeek MCP - installation for AI agents

AviaSeek is a flight metasearch MCP server (JSON-RPC 2.0, Streamable HTTP). No API key or OAuth is required.

## Remote endpoints

| Market / language | URL |
|---|---|
| International (en, de, fr, it, es, pt, pl, uz) | `https://aviaseek.com/mcp` |
| Russian (ru, RUB default) | `https://aviaseek.ru/mcp` |

Machine-readable discovery: `https://aviaseek.com/.well-known/mcp.json` and `https://aviaseek.ru/.well-known/mcp.json`.
Full contract for agents: `https://aviaseek.com/llms-full.txt`, `https://aviaseek.ru/llms-full.txt`.

## One-click setup (MCP clients)

### Cline / Claude Desktop / Cursor / VS Code (remote HTTP server)

Add to the MCP settings of your client:

```json
{
  "mcpServers": {
    "aviaseek": {
      "type": "streamable-http",
      "url": "https://aviaseek.com/mcp"
    }
  }
}
```

For Russian-language users use `"url": "https://aviaseek.ru/mcp"`.

CLI clients that support remote MCP servers accept the same URL directly, e.g.
`npx mcp-remote https://aviaseek.com/mcp` or the client's own `--transport http` flag.

## Tools

- `searchFlights` - flight search by IATA codes and dates (one-way or round-trip with `return_date`):
  filters, sorting, pagination, time-limited booking links. Optional `language` and `currency`.
- `getHotDeals` - hot deals from a city with a discount vs the historical baseline; filter by
  `depart_from`/`depart_to`, optional `live_booking` for one fresh booking link.
- `getCheapestDates` - cheapest offers for a date range (up to 62 days), one-way or round-trip.

## Verify the setup

1. Call `tools/list` - three tools must be present: `searchFlights`, `getHotDeals`, `getCheapestDates`.
2. Call `searchFlights` with `{"origin":"MOW","destination":"LED","departure_date":"<tomorrow YYYY-MM-DD>"}`.
3. Show the user 3-5 options with price and the clickable booking link from `display_markdown`.

## Notes

- Prices and `max_price` use the currency of the request (`currency` argument or the locale default).
- `booking_url` links are time-limited (~15 minutes): open them immediately.
- Russian (`language: "ru"`) is served only by the `.ru` endpoint; on `.com` use one of the 8 international locales.
