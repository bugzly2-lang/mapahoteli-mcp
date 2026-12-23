# MapaHoteli.pl — Live Polish Hotel Prices & 30-Day History MCP Server

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%26%20stdio-16a34a)](https://mapahoteli.pl/api/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Public, read-only **Model Context Protocol (MCP)** server and **REST API** providing daily-scanned live hotel prices, 14-day price calendars, and 30-day medians across **1,650+ hotels in 45 Polish cities and mountain/seaside resorts**, powered by **[MapaHoteli.pl](https://mapahoteli.pl)**.

> **Po polsku:** Bezpłatny, publiczny serwer MCP i REST API do sprawdzania aktualnych cen hoteli w 45 miastach i kurortach Polski (Warszawa, Kraków, Trójmiasto, Wrocław, Karpacz, Szklarska Poręba, Zakopane, Kołobrzeg, Międzyzdroje i inne). Interaktywna mapa cen: **[mapahoteli.pl](https://mapahoteli.pl)**.

## Features

- **45 Polish cities & resorts:** major business hubs ([Warszawa](https://mapahoteli.pl/warszawa/), [Kraków](https://mapahoteli.pl/krakow/), [Gdańsk](https://mapahoteli.pl/gdansk/), [Gdynia](https://mapahoteli.pl/gdynia/), [Wrocław](https://mapahoteli.pl/wroclaw/)) plus mountain & Baltic resorts ([Karpacz](https://mapahoteli.pl/karpacz/), [Szklarska Poręba](https://mapahoteli.pl/szklarska-poreba/), [Zakopane](https://mapahoteli.pl/zakopane/), [Kołobrzeg](https://mapahoteli.pl/kolobrzeg/), [Międzyzdroje](https://mapahoteli.pl/miedzyzdroje/)).
- **Daily price calendars & 30-day medians:** compare nightly rates (2 adults, PLN) across the next 14 days and spot whether today's price is below or above the 30-day median.
- **Filterable amenities:** filter by star rating, swimming pool, SPA / wellness zone, and maximum nightly budget.
- **No API key required:** free read-only access (rate-limited to 120 requests/hour per IP).

---

## Quick Start: Remote MCP (Streamable HTTP)

Point any MCP-compatible client directly at:

```text
https://mapahoteli.pl/api/mcp
```

### Claude Desktop / Cursor / Windsurf Configuration

```json
{
  "mcpServers": {
    "mapahoteli": {
      "url": "https://mapahoteli.pl/api/mcp"
    }
  }
}
```

### Local `stdio` Bridge (Node.js 18+, zero dependencies)

```bash
git clone https://github.com/bugzly2-lang/mapahoteli-mcp.git
cd mapahoteli-mcp
node index.mjs
```

```json
{
  "mcpServers": {
    "mapahoteli": {
      "command": "node",
      "args": ["/path/to/mapahoteli-mcp/index.mjs"]
    }
  }
}
```

---

## Available MCP Tools

| Tool | Description | Parameters |
| --- | --- | --- |
| `list_cities` | Lists all 45 Polish cities and resorts with hotel counts and hub URLs. | *(none)* |
| `search_hotels` | Searches live hotel prices in a Polish city/resort with star, pool, SPA, and budget filters. | `city` (required), `min_stars`, `max_price_pln`, `has_pool`, `has_spa`, `limit` |
| `get_hotel_prices` | Returns the 14-day price calendar, cheapest upcoming date, 30-day median, and rating for a specific hotel. | `query` (required), `city` (optional) |

### Test with `curl` (JSON-RPC 2.0)

```bash
curl -s -X POST https://mapahoteli.pl/api/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "get_hotel_prices",
      "arguments": { "query": "Mövenpick Karpacz" }
    }
  }'
```

---

## Public REST API

- `GET https://mapahoteli.pl/api/public/cities` — all 45 cities & resorts.
- `GET https://mapahoteli.pl/api/public/hotels?city=karpacz&pool=1&stars=5&limit=10` — filtered hotel prices.
- `GET https://mapahoteli.pl/api/public/hotel?q=movenpick+karpacz` — live 14-day calendar for a single hotel.

## Featured Live Hotel Price Pages

- [Mövenpick Resort & Spa Karpacz — 14-day prices & median](https://mapahoteli.pl/hotel/movenpick-resort-spa-karpacz/)
- [Harmony Valley Resort (Szklarska Poręba, 16+) — prices & wellness](https://mapahoteli.pl/hotel/harmony-valley-resort-szklarska-poreba/)
- [Hotel Sante Warszawa — prices, hydrogen SPA & breakfast](https://mapahoteli.pl/hotel/hotel-sante/)
- [Hotel Gdynia Boutique — downtown Gdynia prices & ratings](https://mapahoteli.pl/hotel/hotel-gdynia-boutique-gdynia/)

## Links

- **Live Price Map:** [https://mapahoteli.pl](https://mapahoteli.pl)
- **Hotel Price History Tracker (PL):** [https://mapahoteli.pl/historia-cen-hoteli/](https://mapahoteli.pl/historia-cen-hoteli/)
- **Poland Hotel Price History Tracker (EN):** [https://mapahoteli.pl/en/poland-hotel-price-history/](https://mapahoteli.pl/en/poland-hotel-price-history/)
- **Mountain Resorts Price Index:** [https://mapahoteli.pl/kurorty-gorskie/](https://mapahoteli.pl/kurorty-gorskie/)
- **Baltic Sea Resorts Price Index:** [https://mapahoteli.pl/kurorty-nadmorskie/](https://mapahoteli.pl/kurorty-nadmorskie/)
- **MCP Documentation:** [https://mapahoteli.pl/mcp/](https://mapahoteli.pl/mcp/)

## License

MIT — see [LICENSE](LICENSE).
