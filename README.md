# AviaSeek MCP - flight metasearch for AI agents

Remote MCP server (JSON-RPC 2.0, Streamable HTTP) for flight search: find flights by IATA codes,
hot deals and the cheapest dates for a date range. No API key and no OAuth required.

Supported MCP protocol versions on the same endpoint: `2026-07-28` (modern: `server/discover`,
per-request `_meta` and standard headers `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`) and
legacy `2025-11-25` and earlier (`initialize` handshake).

![AviaSeek MCP](mcp-icon-400.png)

Official MCP Registry name: `io.github.volarai/aviaseek-mcp`.

## Endpoints

| Market / language | URL |
|---|---|
| International (en, de, fr, it, es, pt, pl, uz) | `https://aviaseek.com/mcp` |
| Russian (ru, RUB default) | `https://aviaseek.ru/mcp` |

Machine-readable discovery: `https://aviaseek.com/.well-known/mcp.json` and `https://aviaseek.ru/.well-known/mcp.json`.
Full contract for agents: `https://aviaseek.com/llms-full.txt`, `https://aviaseek.ru/llms-full.txt`.

## Tools

- `searchFlights` - flight search by IATA codes and dates, one-way or round-trip (`return_date`):
  filters (direct only, max price, departure time, airline, baggage), sorting, pagination and
  time-limited booking links. Optional `language` and `currency`.
- `getHotDeals` - hot deals from a city with a discount vs the historical baseline; filter by
  `depart_from` / `depart_to`, optional `live_booking` for one fresh booking link.
- `getCheapestDates` - cheapest offers for a date range (up to 62 days), one-way or round-trip
  with `return_date`.
- `getDirections` - directions from a city with the lowest cached price, the direct-flight flag,
  the nearest departure date and a link to the route page. Optional `sort`, `direct_only`, `max_price`.

Resources: `aviaseek://cities` (city catalog: IATA code, slug) and
`aviaseek://directions/{origin}` (directions from a city as markdown).

## Quick start

Cline (MCP Servers -> Configure MCP Servers):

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

Claude Desktop, Cursor, VS Code and other MCP clients:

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
Clients that only launch local stdio servers can proxy the endpoint with `npx -y mcp-remote https://aviaseek.com/mcp`.

Step-by-step instructions for AI agents: [llms-install.md](llms-install.md).

## Verify the setup

1. Call `tools/list` - four tools must be present: `searchFlights`, `getHotDeals`, `getCheapestDates`, `getDirections`; `resources/list` lists `aviaseek://cities`.
2. Call `searchFlights` with `{"origin":"MOW","destination":"LED","departure_date":"<tomorrow YYYY-MM-DD>"}`.
3. Show 3-5 options with price and the clickable booking link from `display_markdown`.

## Notes

- Prices and `max_price` use the currency of the request (`currency` argument or the locale default).
- `booking_url` links are time-limited (~15 minutes): show them right away. Never open or fetch them yourself - each request is a partner click-out and the link works only in the user's browser.
- Russian (`language: "ru"`) is served by the `.ru` endpoint only; on `.com` use one of the 8 international locales.

## Links

- Website and integrations: https://aviaseek.com/ai-integrations
- Server manifest: [server.json](server.json)
- Installation guide: [llms-install.md](llms-install.md)

## License

The documentation and manifests in this repository are licensed under the MIT License - see [LICENSE](LICENSE).
The AviaSeek service, website and server source code remain proprietary.
