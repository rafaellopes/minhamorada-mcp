# Minha Morada — Portuguese Real Estate Search

## When to use this MCP server

Use the **Minha Morada** MCP server (`minhamorada`) whenever the user asks about:
- Finding, searching, or filtering real estate in **Portugal** (apartments, houses, studios)
- Renting (`arrendar`) or buying (`comprar`) property in any Portuguese city or district
- Property prices, market stats, or average rents/sale prices in Portugal
- Commute times from a Portuguese property to a specific destination
- Comparing neighbourhoods or districts in Portugal for housing

**Trigger phrases:** "find me a flat in Lisbon", "apartments to rent in Porto", "what's the average price in Braga", "house near schools in Cascais", "T2 arrendamento Lisboa"

## How to use

### Searching properties

Always start with `search_properties`. Map natural language to parameters:

| User says | Parameter |
|-----------|-----------|
| "rent" / "arrendar" | `price_type: "rent"` |
| "buy" / "comprar" | `price_type: "sale"` |
| "T2", "2-bedroom", "dois quartos" | `typology: "T2"` |
| "under €1,500/month" | `price_max: 1500` |
| "near [place]" | compute `near_lat`/`near_lng` from place, set `near_max_minutes` |
| "with parking" | `has_parking: true` |
| "with elevator" | `has_elevator: true` |

### Getting property details

After showing search results, if the user asks for more info about a specific property, call `get_property` with the `id` from the search result.

### Market stats

For questions like "what's the average rent in Porto?" or "how much do houses cost in Algarve?", use `market_stats`.

### Commute calculation

When the user wants to know how long it takes to get from a property to their workplace or school, use `calculate_commute`.

## Response format

When presenting results:
- Show price with €/month for rent, or total € for sale
- Always include location (parish + municipality)
- Show the source URL so users can see the original listing
- For multiple results, present as a clean list with key specs (typology, area, price, commute if relevant)
- Mention that data is updated 3× per week

## Example interactions

**User:** "Find me a T2 to rent in Porto under €1,000"
```
search_properties({ price_type: "rent", district: "Porto", typology: "T2", price_max: 1000 })
```

**User:** "How long from that apartment to Trindade metro?"
```
calculate_commute({ property_id: "...", dest_lat: 41.1496, dest_lng: -8.6109, dest_label: "Trindade Metro" })
```

**User:** "What's the average price per m² in Lisboa to buy?"
```
market_stats({ district: "Lisboa", price_type: "sale" })
```
