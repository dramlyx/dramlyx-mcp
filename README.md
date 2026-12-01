# Dramlyx MCP server

Search the [Dramlyx](https://dramlyx.com) library of vertical short dramas from any AI assistant that speaks the [Model Context Protocol](https://modelcontextprotocol.io). Ask for a trope, a plot or a mood, and get dramas with their episode count, how many episodes are free, a short synopsis and a link that opens episode 1 on dramlyx.com — no app needed.

| | |
|---|---|
| Endpoint | `https://dramlyx.com/mcp` (Streamable HTTP) |
| Authentication | None — public, read-only |
| Tools | `search_dramas`, `get_drama` |
| Registry name | `com.dramlyx/dramlyx` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dramlyx) |
| Docs | [dramlyx.com/developers](https://dramlyx.com/developers) |

## Tools

- **`search_dramas`** — `query` (title, plot, trope, mood or genre), optional `limit` (up to 10) and `lang`. Returns dramas with episodes, free episodes, genres, a synopsis and a watch link.
- **`get_drama`** — `slug` (from `search_dramas`). Returns the full synopsis, episodes, free episodes, genres and the watch link.

Both tools are read-only (`readOnlyHint: true`) and never change anything.

## Connect

**Claude** — Settings → Connectors → Add custom connector → URL `https://dramlyx.com/mcp`, no sign-in.

**ChatGPT** — Settings → Apps & Connectors → Advanced → Developer mode → add a connector with URL `https://dramlyx.com/mcp`, no authentication.

**Claude Code**

```sh
claude mcp add --transport http dramlyx https://dramlyx.com/mcp
```

**Cursor / VS Code / other clients** (`mcp.json`)

```json
{
  "mcpServers": {
    "dramlyx": { "type": "http", "url": "https://dramlyx.com/mcp" }
  }
}
```

## Try it

- *Find me a revenge short drama on Dramlyx.*
- *Recommend a billionaire romance I can start watching for free.*
- *What short dramas about a hidden heiress are on Dramlyx?*
- *Tell me more about "The Billionaire Heiress's Revenge".*

Example answer (from `search_dramas`, trimmed):

```
Dramas on Dramlyx for "revenge billionaire":

1. The Billionaire Heiress's Revenge (40 episodes, first 6 free)
   Elena's husband discarded her through a severe prenuptial contract and fabricated proof ...
   Watch: https://dramlyx.com/feed?slug=d-b31df33e&ep=...
```

## REST API

The same search is available without MCP:

- `GET https://dramlyx.com/api/public/v1/search?q=revenge&limit=5&lang=en`
- `GET https://dramlyx.com/api/public/v1/dramas/{slug}`
- OpenAPI 3.1: [dramlyx.com/openapi.json](https://dramlyx.com/openapi.json) (import it into a custom GPT as an Action)

See [`examples/curl.md`](examples/curl.md).

## Limits and policies

- 30 requests per minute and 2,000 per day per IP, shared by `/mcp` and the REST API; over the limit you get `429` with `Retry-After`.
- Results only include dramas suitable for general recommendations.
- Links open dramlyx.com, where the first episodes are free; later episodes may need coins or a pass.
- [Privacy policy](https://dramlyx.com/legal/privacy) · [Terms](https://dramlyx.com/legal/terms) · Support: support@dramlyx.com

## License

The documentation and examples in this repository are MIT licensed. The drama catalog, synopses and videos belong to Dramlyx and its content partners.
