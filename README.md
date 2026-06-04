# Minha Morada MCP Server

> Search 77,000+ Portuguese real estate listings via MCP. No authentication required.

**MCP URL:** `https://minhamorada.pt/api/mcp`  
**Transport:** Streamable HTTP  
**Auth:** None  
**Docs:** https://minhamorada.pt/api/docs

---

## Quick Setup

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "minhamorada": {
      "url": "https://minhamorada.pt/api/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add minhamorada --transport http https://minhamorada.pt/api/mcp
```

### Cursor / Windsurf / any MCP client

Point to `https://minhamorada.pt/api/mcp` with Streamable HTTP transport.

---

## Tools

### `search_properties`
Search apartments and houses for sale or rent in Portugal.

```json
{
  "price_type": "rent",
  "district": "Porto",
  "typology": "T2,T3",
  "price_max": 1500,
  "has_parking": true
}
```

**Parameters:**
| Name | Type | Description |
|------|------|-------------|
| `price_type` | `"sale"` \| `"rent"` | Buy or rent |
| `district` | string | e.g. `"Lisboa"`, `"Porto"`, `"Braga"` |
| `municipality` | string | e.g. `"Cascais"`, `"Gaia"` |
| `typology` | string | `T0`, `T1`, `T2`, `T3`, `T4`, `T5+` (comma-separated) |
| `price_min` / `price_max` | number | Price range in € |
| `area_min` | number | Minimum area in m² |
| `has_parking` | boolean | Requires parking |
| `has_elevator` | boolean | Requires elevator |
| `has_garden` | boolean | Requires garden |
| `near_lat` / `near_lng` | number | Search near coordinates |
| `near_max_minutes` | number | Max commute time in minutes |
| `near_transport` | string | `walking`, `cycling`, `driving`, `transit` |
| `limit` | number | Max results (default 20, max 50) |

---

### `get_property`
Get full details for a specific property by ID.

```json
{
  "id": "imovirtual_29183746",
  "near_lat": 38.7169,
  "near_lng": -9.1395
}
```

Returns: description, all photos, floor plan, energy certificate, commute times.

---

### `market_stats`
Market statistics aggregated by district.

```json
{
  "district": "Lisboa",
  "price_type": "rent"
}
```

Returns: average prices, total listings, breakdown by typology.

---

### `calculate_commute`
Walking, cycling, driving and transit times between a property and any destination.

```json
{
  "property_id": "imovirtual_29183746",
  "dest_lat": 38.7223,
  "dest_lng": -9.1393,
  "dest_label": "Cais do Sodré"
}
```

---

## Example Prompts

Once connected, try these in Claude:

- *"Find me a 2-bedroom apartment for rent in Porto under €1,200/month"*
- *"What's the average price per m² for sale in Lisboa?"*
- *"Show me houses in Braga with a garden, under €250,000"*
- *"Find rentals within 20 minutes walking from Marquês de Pombal"*
- *"Get details for property imovirtual_29183746 and calculate commute to Avenida da Liberdade"*

---

## Coverage

| Source | Listings | Districts |
|--------|----------|-----------|
| Imovirtual | ~65,000 | 18 |
| RE/MAX | ~12,000 | 18 |
| **Total** | **77,000+** | **18** |

Updated 3× per week.

---

## Discovery

- `.well-known`: https://minhamorada.pt/.well-known/mcp.json
- Smithery: https://smithery.ai/servers/rafa/minhamorada
- Docs: https://minhamorada.pt/api/docs
- Privacy Policy: https://minhamorada.pt/privacidade

---

## License

MIT — free to use, no attribution required.
